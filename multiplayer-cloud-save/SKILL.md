---
name: multiplayer-cloud-save
description: UrhoX 多人联机游戏云存档架构指南与实现模式集，覆盖 serverCloud（服务端权威数据：积分、货币、背包、排行榜、事务）和 clientCloud（客户端本地偏好：音量、画质、键位）。提供内存缓存+异步持久化架构、存档时机策略（房间结算/实时/混合）、断线重连恢复、错误降级、子对象系统（Money/List/Item/Message/Quota）、BatchCommit 原子事务的参考实现模式。Use when users need to (1) 实现多人游戏云端存档/读档系统, (2) 设计服务端权威数据持久化, (3) 使用 serverCloud/clientCloud 做数据存储, (4) 实现内存缓存+异步云端写入架构, (5) 处理断线重连的数据恢复, (6) 使用 BatchCommit 原子事务保证数据一致性, (7) 实现货币/背包/道具/配额等子对象存储, (8) 客户端本地设置保存（音量/画质/键位）。
---

# 多人联机云存档系统

## 架构总览

```
┌─────────────────────┐     ┌─────────────────────────┐
│     Client 端        │     │       Server 端           │
│                     │     │                         │
│  clientCloud        │     │  serverCloud             │
│  ├─ 音量/画质/键位   │     │  ├─ 积分/等级/击杀        │
│  └─ 本地偏好设置     │     │  ├─ 货币（Money）         │
│                     │     │  ├─ 背包（List/Item）     │
│  内存缓存            │     │  ├─ 配额（Quota）         │
│  └─ 读=同步(0延迟)   │     │  ├─ 消息（Message）       │
│                     │     │  └─ BatchCommit 原子事务   │
│  RemoteEvent ←──────┼─────┼─→ RemoteEvent            │
└─────────────────────┘     └─────────────────────────┘
```

**职责分工**：
| 数据类型 | 存储位置 | 原因 |
|---------|---------|------|
| 游戏核心数据（分数/货币/道具） | serverCloud | 防作弊，服务端权威 |
| 排行榜 | serverCloud（写）+ clientCloud（读） | 服务端写入，两端均可查询 |
| 本地偏好（音量/画质/键位） | clientCloud | 个性化，无需服务端参与 |
| 临时运行状态（HP/位置） | 内存变量 | 不需要持久化 |

## 存档时机选择

### 策略 A：房间结算制（推荐大多数对局游戏）

游戏结束时一次性 BatchCommit，保证原子性。

```lua
-- Server.lua - 对局结束时结算
function OnGameOver(results)
    local c = serverCloud:BatchCommit("对局结算")
    for _, r in ipairs(results) do
        c:ScoreAddInt(r.uid, "total_kills", r.kills)
        c:ScoreAddInt(r.uid, "games_played", 1)
        c:MoneyAdd(r.uid, "gold", r.reward)
    end
    c:Commit({
        ok = function() print("[Server] 结算完成") end,
        error = function(code, reason) print("[Server] 结算失败:", reason) end
    })
end
```

### 策略 B：实时持久化（推荐 MMO/沙盒）

关键事件立即写入 + 定时批量保存。

```lua
-- 关键事件立即写入
function OnItemPurchased(uid, itemKey, price)
    local c = serverCloud:BatchCommit("购买道具")
    c:MoneyCost(uid, "gold", price)
    c:ListAdd(uid, "inventory", { key = itemKey, time = os.time() })
    c:Commit()
end

-- 定时批量保存（每60秒）
local saveTimer = 0
function HandleUpdate(eventType, eventData)
    saveTimer = saveTimer + eventData:GetFloat("TimeStep")
    if saveTimer >= 60 then
        saveTimer = 0
        SaveAllDirtyPlayers()
    end
end
```

### 策略 C：混合制

对局结算 + 关键事件实时写入（如充值、交易）。适用于有对局但也有持续经济系统的游戏。

## 服务端快速开始

```lua
-- Server.lua
local playerCache = {}  -- uid → { gold=0, kills=0, ... }

-- 玩家加入：BatchGet 加载到内存
function OnPlayerJoined(uid, connection)
    serverCloud:BatchGet(uid)
        :Key("gold"):Key("kills"):Key("level")
        :Fetch({
            ok = function(scores, iscores)
                playerCache[uid] = {
                    gold = iscores.gold or 0,
                    kills = iscores.kills or 0,
                    level = iscores.level or 1,
                    dirty = false,
                }
            end
        })
end

-- 玩家离开：BatchSet 持久化
function OnPlayerLeft(uid)
    local data = playerCache[uid]
    if data and data.dirty then
        serverCloud:BatchSet(uid)
            :SetInt("gold", data.gold)
            :SetInt("kills", data.kills)
            :SetInt("level", data.level)
            :Save("玩家离开保存")
    end
    playerCache[uid] = nil
end
```

## 客户端快速开始

```lua
-- Client.lua 或 Standalone.lua
local settings = { volume = 80, quality = "high" }  -- 内存缓存

-- 加载设置
clientCloud:BatchGet():Key("settings"):Fetch({
    ok = function(values, iscores)
        if values.settings then
            settings = values.settings
        end
    end
})

-- 保存设置（深拷贝防并发）
function SaveSettings()
    local snapshot = {}
    for k, v in pairs(settings) do snapshot[k] = v end
    clientCloud:Set("settings", snapshot, {
        ok = function() print("设置已保存") end
    })
end
```

## 参考文件

根据具体需求加载对应参考文件：

| 文件 | 内容 | 何时阅读 |
|------|------|---------|
| [server-patterns.md](references/server-patterns.md) | 服务端内存缓存、持久化策略、断线重连、错误降级、dirty flag | 实现服务端存档逻辑时 |
| [client-patterns.md](references/client-patterns.md) | 客户端设置管理、深拷贝快照、多槽位存档、排行榜显示 | 实现客户端存档/设置时 |
| [subsystems.md](references/subsystems.md) | Money/List/Item/Message/Quota 子对象、排行榜+昵称、BatchCommit 事务 | 使用子对象系统或事务时 |

## 适用场景与局限

**✅ 适用**：
- 单房间服/单实例架构的对局制游戏（如 LoL、CS2、PUBG 风格）
- UrhoX match_info 匹配模式下的标准联机游戏
- 需要 serverCloud 做权威存档 + clientCloud 做本地偏好的典型分层

**⚠️ 需额外设计**：
- 多实例/跨服数据同步（本指南的内存缓存方案假设单实例）
- 分布式事务、幂等补偿（BatchCommit 仅保证单次原子性）
- persistent_world 常驻服模式（玩家跨实例迁移时缓存失效）

**❌ 不覆盖**：
- 自建数据库/第三方后端集成
- 跨游戏账号数据共享

## 要点速记

1. **服务端权威** — 游戏核心数据只在 serverCloud 读写，防作弊
2. **内存缓存** — 运行时读内存（零延迟），异步写云端
3. **BatchGet 初始化** — 玩家加入时批量加载，避免逐个 Get
4. **BatchCommit 结算** — 对局结束用原子事务保证一致性
5. **Dirty Flag** — 只持久化修改过的数据，减少写请求
6. **深拷贝快照** — 异步写入期间防止内存数据被修改
7. **错误降级** — 云端失败不阻塞游戏，内存数据仍可用
8. **客户端偏好** — 音量/画质/键位用 clientCloud，与游戏逻辑分离
