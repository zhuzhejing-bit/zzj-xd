# 服务端存档模式（serverCloud）

## 目录

1. [内存缓存设计](#内存缓存设计)
2. [BatchGet 批量加载](#batchget-批量加载)
3. [持久化策略](#持久化策略)
4. [房间结算事务](#房间结算事务)
5. [断线重连恢复](#断线重连恢复)
6. [错误降级](#错误降级)
7. [多人 BatchGet](#多人-batchget)
8. [Dirty Flag 优化](#dirty-flag-优化)
9. [使用限制](#使用限制)

---

## 内存缓存设计

> ⚠️ **单实例前提**：以下模式假设每个房间由单个服务端进程管理，玩家数据不会被多个实例并发修改。
> 若涉及多实例/跨服场景，需额外的分布式锁或会话路由机制，本文不覆盖。

核心原则：**读内存、写云端**。运行时所有数据操作针对内存缓存，异步批量写入云端。

```lua
-- Server.lua
local PlayerDataManager = {}
local playerCache = {}  -- uid → PlayerData

---@class PlayerData
---@field gold number
---@field kills number
---@field level number
---@field dirty boolean
---@field lastSaveTime number

-- 读取：直接从内存返回（零延迟）
function PlayerDataManager.GetGold(uid)
    local data = playerCache[uid]
    return data and data.gold or 0
end

-- 写入：修改内存 + 标记 dirty
function PlayerDataManager.AddGold(uid, amount)
    local data = playerCache[uid]
    if not data then return false end
    data.gold = data.gold + amount
    data.dirty = true
    return true
end

-- 批量修改
function PlayerDataManager.ApplyKillReward(uid, kills, goldReward)
    local data = playerCache[uid]
    if not data then return false end
    data.kills = data.kills + kills
    data.gold = data.gold + goldReward
    data.dirty = true
    return true
end
```

## BatchGet 批量加载

玩家加入时用 BatchGet 一次性加载所有需要的 key，避免逐个 Get。

```lua
-- 需要持久化的 key 列表（集中管理）
local SAVE_KEYS = { "gold", "kills", "level", "games_played", "high_score" }

function PlayerDataManager.LoadPlayer(uid, connection, onReady)
    local builder = serverCloud:BatchGet(uid)
    for _, key in ipairs(SAVE_KEYS) do
        builder:Key(key)
    end
    builder:Fetch({
        ok = function(scores, iscores)
            playerCache[uid] = {
                gold = iscores.gold or 0,
                kills = iscores.kills or 0,
                level = iscores.level or 1,
                games_played = iscores.games_played or 0,
                high_score = iscores.high_score or 0,
                dirty = false,
                lastSaveTime = os.time(),
                connection = connection,
            }
            print(string.format("[Server] 玩家 %s 数据加载完成: gold=%d kills=%d",
                tostring(uid), iscores.gold or 0, iscores.kills or 0))
            if onReady then onReady(playerCache[uid]) end
        end,
        error = function(code, reason)
            print("[Server] 玩家数据加载失败:", code, reason)
            -- 降级：使用默认值
            playerCache[uid] = {
                gold = 0, kills = 0, level = 1,
                games_played = 0, high_score = 0,
                dirty = false, lastSaveTime = os.time(),
                connection = connection,
            }
            if onReady then onReady(playerCache[uid]) end
        end
    })
end
```

## 持久化策略

### 策略 A：事件驱动（玩家离开时保存）

最简单，适用于短对局游戏。

```lua
function PlayerDataManager.SaveAndRemovePlayer(uid)
    local data = playerCache[uid]
    if not data then return end
    if data.dirty then
        local builder = serverCloud:BatchSet(uid)
        for _, key in ipairs(SAVE_KEYS) do
            if data[key] ~= nil then
                builder:SetInt(key, data[key])
            end
        end
        builder:Save("玩家离开保存", {
            ok = function()
                print("[Server] 玩家", tostring(uid), "数据保存成功")
            end,
            error = function(code, reason)
                print("[Server] 保存失败:", code, reason)
            end
        })
    end
    playerCache[uid] = nil
end
```

### 策略 B：定时批量保存

适用于长时间运行的游戏（MMO/沙盒）。

```lua
local SAVE_INTERVAL = 60  -- 秒
local saveTimer = 0

function HandleUpdate(eventType, eventData)
    local dt = eventData:GetFloat("TimeStep")
    saveTimer = saveTimer + dt
    if saveTimer >= SAVE_INTERVAL then
        saveTimer = 0
        PlayerDataManager.SaveAllDirty()
    end
end

function PlayerDataManager.SaveAllDirty()
    for uid, data in pairs(playerCache) do
        if data.dirty then
            local builder = serverCloud:BatchSet(uid)
            for _, key in ipairs(SAVE_KEYS) do
                if data[key] ~= nil then
                    builder:SetInt(key, data[key])
                end
            end
            builder:Save("定时保存")
            data.dirty = false
            data.lastSaveTime = os.time()
        end
    end
end
```

### 策略 C：关键事件立即写入

交易、充值等不可丢失的操作立即持久化。

```lua
function PlayerDataManager.ProcessPurchase(uid, itemKey, price)
    local data = playerCache[uid]
    if not data or data.gold < price then
        return false, "余额不足"
    end

    -- 1. 先修改内存
    data.gold = data.gold - price

    -- 2. 立即用 BatchCommit 持久化（原子操作）
    local c = serverCloud:BatchCommit("购买道具")
    c:MoneyCost(uid, "gold", price)
    c:ListAdd(uid, "inventory", { key = itemKey, time = os.time() })
    c:Commit({
        ok = function()
            print("[Server] 购买成功:", itemKey)
            data.dirty = false  -- 已保存
        end,
        error = function(code, reason)
            -- 回滚内存
            data.gold = data.gold + price
            print("[Server] 购买失败，已回滚:", reason)
        end
    })
    return true
end
```

## 房间结算事务

对局结束时用 BatchCommit 原子提交所有玩家的结算数据。

```lua
function PlayerDataManager.SettleGame(results)
    -- results = { { uid=..., kills=..., deaths=..., reward=..., won=... }, ... }
    local c = serverCloud:BatchCommit("对局结算")

    for _, r in ipairs(results) do
        c:ScoreAddInt(r.uid, "total_kills", r.kills)
        c:ScoreAddInt(r.uid, "total_deaths", r.deaths)
        c:ScoreAddInt(r.uid, "games_played", 1)
        c:MoneyAdd(r.uid, "gold", r.reward)
        if r.won then
            c:ScoreAddInt(r.uid, "wins", 1)
        end

        -- 更新内存缓存
        local data = playerCache[r.uid]
        if data then
            data.kills = data.kills + r.kills
            data.games_played = data.games_played + 1
            data.gold = data.gold + r.reward
            data.dirty = false  -- BatchCommit 会保存
        end
    end

    c:Commit({
        ok = function()
            print("[Server] 对局结算完成，玩家数:", #results)
        end,
        error = function(code, reason)
            print("[Server] 结算失败:", reason)
            for _, r in ipairs(results) do
                local data = playerCache[r.uid]
                if data then data.dirty = true end
            end
        end
    })
end
```

## 断线重连恢复

> ⚠️ **单实例房间服缓存恢复**：此方案将断线玩家数据保留在当前进程内存中。
> 前提条件：(1) 玩家重连后仍回到同一服务端实例；(2) 服务端进程在超时窗口内不会重启。
> 若服务端实例重启或玩家被分配到其他实例，内存缓存将丢失，需从云端重新加载。

玩家断线后短时间内重连，从内存缓存恢复数据，无需重新加载。

```lua
local RECONNECT_TIMEOUT = 120  -- 秒
local disconnectedPlayers = {}  -- uid → { data=..., disconnectTime=... }

function OnPlayerDisconnected(uid)
    local data = playerCache[uid]
    if not data then return end
    disconnectedPlayers[uid] = {
        data = data,
        disconnectTime = os.time(),
    }
    playerCache[uid] = nil
    print("[Server] 玩家断线，保留数据:", tostring(uid))
end

function OnPlayerReconnected(uid, connection)
    local cached = disconnectedPlayers[uid]
    if cached and (os.time() - cached.disconnectTime) < RECONNECT_TIMEOUT then
        playerCache[uid] = cached.data
        playerCache[uid].connection = connection
        disconnectedPlayers[uid] = nil
        print("[Server] 玩家重连，从缓存恢复:", tostring(uid))
        return true
    else
        disconnectedPlayers[uid] = nil
        PlayerDataManager.LoadPlayer(uid, connection)
        return false
    end
end

-- 定时清理过期断线数据
function PlayerDataManager.CleanupDisconnected()
    local now = os.time()
    for uid, info in pairs(disconnectedPlayers) do
        if now - info.disconnectTime >= RECONNECT_TIMEOUT then
            if info.data.dirty then
                local builder = serverCloud:BatchSet(uid)
                for _, key in ipairs(SAVE_KEYS) do
                    if info.data[key] ~= nil then
                        builder:SetInt(key, info.data[key])
                    end
                end
                builder:Save("断线超时保存")
            end
            disconnectedPlayers[uid] = nil
        end
    end
end
```

## 错误降级

> **注意**：内存回滚+重试策略适用于单进程场景。对于需要幂等保证或跨实例一致性的场景，需额外设计补偿机制。

```lua
-- 原则：云端失败不阻塞游戏
-- 1. 读取失败 → 使用默认值（已在 LoadPlayer 中实现）
-- 2. 写入失败 → 保持 dirty=true，下次重试
-- 3. 事务失败 → 回滚内存，标记 dirty

function PlayerDataManager.SafeSave(uid, description)
    local data = playerCache[uid]
    if not data or not data.dirty then return end

    local snapshot = {}
    for _, key in ipairs(SAVE_KEYS) do
        snapshot[key] = data[key]
    end

    local builder = serverCloud:BatchSet(uid)
    for _, key in ipairs(SAVE_KEYS) do
        if snapshot[key] ~= nil then
            builder:SetInt(key, snapshot[key])
        end
    end
    builder:Save(description or "安全保存", {
        ok = function()
            data.dirty = false
            data.lastSaveTime = os.time()
        end,
        error = function(code, reason)
            print("[Server] 保存失败，将重试:", code, reason)
        end
    })
end
```

## 多人 BatchGet

一次查询多个玩家的数据。

```lua
function PlayerDataManager.LoadMultiplePlayers(uids, onAllReady)
    local builder = serverCloud:BatchGet()
    for _, uid in ipairs(uids) do
        builder:Player(uid)
    end
    for _, key in ipairs(SAVE_KEYS) do
        builder:Key(key)
    end
    builder:Fetch({
        ok = function(results)
            for _, r in ipairs(results) do
                playerCache[r.userId] = {
                    gold = r.iscore.gold or 0,
                    kills = r.iscore.kills or 0,
                    level = r.iscore.level or 1,
                    games_played = r.iscore.games_played or 0,
                    high_score = r.iscore.high_score or 0,
                    dirty = false,
                    lastSaveTime = os.time(),
                }
            end
            if onAllReady then onAllReady() end
        end
    })
end
```

## Dirty Flag 优化

只持久化修改过的字段，减少不必要的写请求。

```lua
function PlayerDataManager.SetField(uid, key, value)
    local data = playerCache[uid]
    if not data then return end
    if data[key] == value then return end
    data[key] = value
    data.dirty = true
    if not data.dirtyKeys then data.dirtyKeys = {} end
    data.dirtyKeys[key] = true
end

function PlayerDataManager.SaveDirtyFields(uid)
    local data = playerCache[uid]
    if not data or not data.dirty then return end

    local builder = serverCloud:BatchSet(uid)
    local count = 0
    if data.dirtyKeys then
        for key, _ in pairs(data.dirtyKeys) do
            if data[key] ~= nil then
                builder:SetInt(key, data[key])
                count = count + 1
            end
        end
    end

    if count > 0 then
        builder:Save("增量保存", {
            ok = function()
                data.dirty = false
                data.dirtyKeys = nil
            end
        })
    end
end
```

## 单房间服 vs 多实例服

本文档所有模式基于 **单房间服（单实例）** 架构，即每个房间由一个独立服务端进程管理。

| 特性 | 单房间服（本文覆盖） | 多实例/常驻服 |
|------|---------------------|---------------|
| 玩家数据归属 | 单进程独占 | 可能被多实例并发访问 |
| 内存缓存 | 安全，无竞争 | 需分布式锁或会话路由 |
| 断线重连 | 内存恢复即可 | 需判断是否回到同一实例 |
| 事务失败回滚 | 内存回滚即可 | 需幂等设计或补偿机制 |
| 进程重启 | 缓存丢失，从云端重加载 | 同左，但影响范围更大 |

> 若项目使用 `persistent_world` 模式或自行管理多实例，需在本文模式基础上增加会话亲和性（session affinity）和数据冲突处理。

## 使用限制

| 限制项 | 值 | 超限行为 |
|--------|-----|---------|
| 读请求频率 | 300 次/分钟 | error 回调, code=-429 |
| 写请求频率 | 300 次/分钟 | error 回调, code=-429 |
| 数据量 | 48 MB/分钟 | error 回调, code=-429 |
| 单次 BatchCommit/BatchSet 操作数 | 1000 | error 回调, code=-429 |

**优化建议**：
- 使用 BatchGet/BatchSet 合并请求
- 定时批量保存（每 30-60 秒）代替每次修改都保存
- Dirty Flag 减少不必要的写入
- 20 人房间每分钟最多 15 次全员保存（300/20=15）
