# 客户端存档模式（clientCloud）

## 目录

1. [职责划分](#职责划分)
2. [SettingsManager 完整模块](#settingsmanager-完整模块)
3. [深拷贝快照](#深拷贝快照)
4. [防抖保存](#防抖保存)
5. [多槽位存档](#多槽位存档)
6. [客户端排行榜显示](#客户端排行榜显示)
7. [RemoteEvent 与服务端交互](#remoteevent-与服务端交互)

---

## 职责划分

| 数据 | 存储 | 说明 |
|------|------|------|
| 音量/音效 | clientCloud | 纯客户端偏好 |
| 画质设置 | clientCloud | 纯客户端偏好 |
| 键位绑定 | clientCloud | 纯客户端偏好 |
| 语言选择 | clientCloud | 纯客户端偏好 |
| 教程进度 | clientCloud | 不影响游戏平衡 |
| 金币/钻石 | serverCloud | 防作弊 |
| 道具/装备 | serverCloud | 防作弊 |
| 战绩/排名 | serverCloud | 防作弊 |
| 每日签到 | serverCloud(Quota) | 防刷 |

## 客户端常用属性

```lua
-- 当前用户 ID（与排行榜 item.userId 同类型）
local myId = clientCloud.userId

-- 当前地图名称
local map = clientCloud.mapName

-- 通过 lobby 获取用户 ID（同步）
local myId2 = lobby:GetMyUserId()
```

| 属性/方法 | 返回值 | 说明 |
|-----------|--------|------|
| `clientCloud.userId` | 用户 ID | 当前登录用户，用于 `GetUserRank` 等 |
| `clientCloud.mapName` | 字符串 | 当前地图名 |
| `lobby:GetMyUserId()` | 用户 ID | 同步获取，等价于 `clientCloud.userId` |

## clientCloud:Add 支持负数

`clientCloud:Add(key, delta)` 的 delta 支持负数，可用于减少数值：

```lua
clientCloud:Add("gold", 100)   -- 增加 100
clientCloud:Add("gold", -50)   -- 减少 50（无余额校验）
```

> ⚠️ **与 serverCloud Money:Cost 的区别**：
> - `clientCloud:Add(key, -n)` — 无余额校验，可能变负数
> - `serverCloud.money:Cost(uid, key, n)` — 余额不足时触发 error 回调并回滚
>
> 客户端扣费需自行检查余额或依赖服务端 Money:Cost 保证安全。

## SettingsManager 完整模块

```lua
-- scripts/managers/SettingsManager.lua
local SettingsManager = {}

local DEFAULTS = {
    volume = 80,
    sfxVolume = 100,
    quality = "high",
    language = "zh-CN",
    keybinds = {
        jump = "SPACE",
        attack = "MOUSE_LEFT",
        interact = "E",
    },
    tutorialCompleted = false,
}

local settings = nil
local loaded = false
local saving = false

local function deepCopy(orig)
    if type(orig) ~= "table" then return orig end
    local copy = {}
    for k, v in pairs(orig) do
        copy[k] = deepCopy(v)
    end
    return copy
end

-- 初始化：从 clientCloud 加载
function SettingsManager.Init(onReady)
    clientCloud:BatchGet():Key("user_settings"):Fetch({
        ok = function(values, iscores)
            if values.user_settings then
                settings = deepCopy(DEFAULTS)
                for k, v in pairs(values.user_settings) do
                    settings[k] = v
                end
            else
                settings = deepCopy(DEFAULTS)
            end
            loaded = true
            if onReady then onReady(settings) end
        end,
        error = function(code, reason)
            print("[Settings] 加载失败，使用默认值:", reason)
            settings = deepCopy(DEFAULTS)
            loaded = true
            if onReady then onReady(settings) end
        end
    })
end

-- 读取（同步，零延迟）
function SettingsManager.Get(key)
    if not settings then return DEFAULTS[key] end
    return settings[key]
end

-- 写入（修改内存 + 异步保存）
function SettingsManager.Set(key, value)
    if not settings then return end
    settings[key] = value
    SettingsManager.Save()
end

-- 保存到云端（深拷贝防并发）
function SettingsManager.Save(callback)
    if saving then return end
    saving = true
    local snapshot = deepCopy(settings)
    clientCloud:Set("user_settings", snapshot, {
        ok = function()
            saving = false
            if callback then callback(true) end
        end,
        error = function(code, reason)
            saving = false
            if callback then callback(false, reason) end
        end
    })
end

-- 重置为默认值
function SettingsManager.Reset()
    settings = deepCopy(DEFAULTS)
    SettingsManager.Save()
end

-- 获取全部设置（返回深拷贝，防止外部修改）
function SettingsManager.GetAll()
    return deepCopy(settings or DEFAULTS)
end

return SettingsManager
```

### 使用示例

```lua
local SettingsManager = require("managers.SettingsManager")

SettingsManager.Init(function(s)
    audio.masterGain = s.volume / 100.0
end)

SettingsManager.Set("volume", 60)
```

## 深拷贝快照

**为什么需要深拷贝？** clientCloud:Set() 是异步操作，传输期间原 table 可能被修改。

```lua
-- ❌ 错误：直接传引用
clientCloud:Set("settings", settings)  -- 异步传输中 settings 可能被修改

-- ✅ 正确：深拷贝快照
local snapshot = deepCopy(settings)
clientCloud:Set("settings", snapshot)
```

**深拷贝实现**：

```lua
local function deepCopy(orig)
    if type(orig) ~= "table" then return orig end
    local copy = {}
    for k, v in pairs(orig) do
        copy[k] = deepCopy(v)
    end
    return copy
end
```

| 场景 | 需要深拷贝？ | 原因 |
|------|------------|------|
| 保存到 clientCloud/serverCloud | 是 | 异步操作 |
| 返回给外部使用 | 建议 | 防止外部修改内部状态 |
| 临时计算 | 否 | 不涉及异步 |

## 防抖保存

滑块等连续变化的 UI 控件，需要防抖避免频繁保存。

```lua
local pendingSave = false
local debounceElapsed = 0
local DEBOUNCE_DELAY = 1.0  -- 秒

function HandleUpdate(eventType, eventData)
    if pendingSave then
        debounceElapsed = debounceElapsed + eventData:GetFloat("TimeStep")
        if debounceElapsed >= DEBOUNCE_DELAY then
            pendingSave = false
            debounceElapsed = 0
            SettingsManager.Save()
        end
    end
end

function OnAnySettingChanged(key, value)
    settings[key] = value
    pendingSave = true
    debounceElapsed = 0  -- 重置计时器
end
```

## 多槽位存档

> ⚠️ **clientCloud 不适合承载联机权威进度**。
> 多槽位存档仅适用于：(1) 纯单机游戏的本地存档；(2) 非对抗性、无防作弊要求的轻量进度。
> 联机游戏的核心进度（金币、装备、等级）必须使用 serverCloud，由服务端权威管理。

支持多个存档槽位（如 RPG 游戏的多存档）。

```lua
local SaveSlotManager = {}
local MAX_SLOTS = 5

function SaveSlotManager.LoadSlotList(callback)
    clientCloud:Get("save_slots_meta", {
        ok = function(values, iscores)
            callback(values.save_slots_meta or {})
        end,
        error = function() callback({}) end
    })
end

function SaveSlotManager.SaveToSlot(slotIndex, gameData, callback)
    if slotIndex < 1 or slotIndex > MAX_SLOTS then
        if callback then callback(false, "无效槽位") end
        return
    end
    local slotKey = "save_slot_" .. slotIndex
    local snapshot = deepCopy(gameData)
    snapshot._saveTime = os.date()

    clientCloud:Set(slotKey, snapshot, {
        ok = function()
            -- 更新元数据
            clientCloud:Get("save_slots_meta", {
                ok = function(values, iscores)
                    local meta = values.save_slots_meta or {}
                    meta[tostring(slotIndex)] = {
                        time = os.date(),
                        level = gameData.level or 1,
                    }
                    clientCloud:Set("save_slots_meta", meta)
                end
            })
            if callback then callback(true) end
        end,
        error = function(code, reason)
            if callback then callback(false, reason) end
        end
    })
end

function SaveSlotManager.LoadFromSlot(slotIndex, callback)
    local slotKey = "save_slot_" .. slotIndex
    clientCloud:Get(slotKey, {
        ok = function(values, iscores)
            local data = values[slotKey]
            if data then callback(data)
            else callback(nil, "槽位为空") end
        end,
        error = function(code, reason)
            callback(nil, reason)
        end
    })
end

function SaveSlotManager.DeleteSlot(slotIndex, callback)
    local slotKey = "save_slot_" .. slotIndex
    clientCloud:BatchSet()
        :Delete(slotKey)
        :Save("删除存档", {
            ok = function()
                if callback then callback(true) end
            end,
            error = function(code, reason)
                if callback then callback(false, reason) end
            end
        })
end

return SaveSlotManager
```

## 客户端排行榜显示

> ⚠️ **clientCloud 的 `start` 从 0 开始**（`serverCloud` 从 1 开始），切勿混淆！

客户端直接查询排行榜（无需经过服务端转发）。

```lua
function ShowLeaderboard(rankKey, topN, callback)
    clientCloud:GetRankList(rankKey, 0, topN or 10, {
        ok = function(rankList)
            local entries = {}
            local userIds = {}
            for i, item in ipairs(rankList) do
                entries[#entries + 1] = {
                    rank = i,
                    userId = item.userId,
                    score = item.iscore[rankKey] or 0,
                    isMe = item.userId == clientCloud.userId,
                    nickname = "",
                }
                userIds[#userIds + 1] = item.userId
            end

            if #userIds > 0 then
                GetUserNickname({
                    userIds = userIds,
                    onSuccess = function(nicknames)
                        local map = {}
                        for _, info in ipairs(nicknames) do
                            map[info.userId] = info.nickname or ""
                        end
                        for _, entry in ipairs(entries) do
                            entry.nickname = map[entry.userId] or "未知"
                        end
                        if callback then callback(entries) end
                    end,
                    onError = function()
                        if callback then callback(entries) end
                    end
                })
            else
                if callback then callback(entries) end
            end
        end
    }, "games_played")  -- 附加字段

-- ⚠️ otherKey 附加字段说明：
-- GetRankList 的 events 回调参数之后，可追加额外 key 名（字符串）
-- 这些附加 key 的 iscore 值会出现在每个 item.iscore 中
-- 签名: clientCloud:GetRankList(key, start, count, [orderAsc,] events, otherKey1, otherKey2, ...)
end

function GetMyRank(rankKey, callback)
    clientCloud:GetUserRank(clientCloud.userId, rankKey, {
        ok = function(rank, scoreValue)
            callback(rank, scoreValue)
        end,
        error = function(code, reason)
            callback(nil, nil, reason)
        end
    })
end
```

## RemoteEvent 与服务端交互

客户端通过 RemoteEvent 请求服务端执行存档操作。

```lua
-- Client.lua
function RequestPurchase(itemKey, price)
    local reqData = VariantMap()
    reqData["ItemKey"] = Variant(itemKey)
    reqData["Price"] = Variant(price)
    network:GetServerConnection():SendRemoteEvent("PurchaseRequest", true, reqData)
end

SubscribeToEvent("PurchaseResponse", function(eventType, eventData)
    local success = eventData["Success"]:GetBool()
    local message = eventData["Message"]:GetString()
    if success then
        print("[Client] 购买成功:", message)
    else
        print("[Client] 购买失败:", message)
    end
end)
```

```lua
-- Server.lua
SubscribeToEvent("PurchaseRequest", function(eventType, eventData)
    local connection = eventData["Connection"]:GetPtr("Connection")
    local uid = connection.identity["user_id"]:GetInt64()
    local itemKey = eventData["ItemKey"]:GetString()
    local price = eventData["Price"]:GetInt()

    local c = serverCloud:BatchCommit("购买道具")
    c:MoneyCost(uid, "gold", price)
    c:ListAdd(uid, "inventory", { key = itemKey, time = os.time() })
    c:Commit({
        ok = function()
            local resData = VariantMap()
            resData["Success"] = Variant(true)
            resData["Message"] = Variant(itemKey)
            connection:SendRemoteEvent("PurchaseResponse", true, resData)
        end,
        error = function(code, reason)
            local resData = VariantMap()
            resData["Success"] = Variant(false)
            resData["Message"] = Variant(reason)
            connection:SendRemoteEvent("PurchaseResponse", true, resData)
        end
    })
end)
```
