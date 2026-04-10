# serverCloud 子对象与事务

> 本文档覆盖 serverCloud 的子对象系统（Money/List/Item/Message/Quota）、排行榜完整流程、BatchCommit 原子事务。
> 所有子对象操作均需传入 `uid`（用户ID），服务端可操作任意玩家数据。

## 目录

1. [子对象总览](#子对象总览)
2. [Money — 货币](#money--货币)
3. [List — 列表存储](#list--列表存储)
4. [Item — 道具](#item--道具)
5. [Message — 消息](#message--消息)
6. [Quota — 配额计数器](#quota--配额计数器)
7. [排行榜完整流程](#排行榜完整流程)
8. [BatchCommit 原子事务](#batchcommit-原子事务)
9. [使用限制](#使用限制)

---

## 子对象总览

| 子对象 | 访问方式 | 用途 | 典型场景 |
|--------|---------|------|---------|
| **Money** | `serverCloud.money` | 货币增减 | 金币、钻石、体力 |
| **List** | `serverCloud.list` | 有序列表 CRUD | 背包、日志、好友 |
| **Item** | `serverCloud.item` | 可堆叠道具 | 武器、消耗品 |
| **Message** | `serverCloud.message` | 玩家间消息 | 礼物、邮件 |
| **Quota** | `serverCloud.quota` | 限次计数器 | 每日签到、每周挑战 |

**与 Score 的关系**：
- Score（顶层）：通用键值对，支持任意类型（scores）和整数（iscores），排行榜基于 iscores
- 子对象：特定领域的封装，提供更安全的语义化操作（如 Cost 自动检查余额）

---

## Money — 货币

适用于需要"增减余额 + 余额校验"的场景。与直接用 Score 存数字相比，`Cost` 会自动校验余额不足。

### API

```lua
-- 查询所有货币余额
serverCloud.money:Get(uid, {
    ok = function(moneys)
        -- moneys 是 table，key=货币名, value=余额
        print("金币:", moneys.gold or 0)
        print("钻石:", moneys.diamond or 0)
    end
})

-- 增加货币（amount > 0）
serverCloud.money:Add(uid, "gold", 100)

-- 扣除货币（amount > 0，余额不足时触发 error）
serverCloud.money:Cost(uid, "gold", 50, {
    ok = function() print("扣除成功") end,
    error = function(code, reason) print("余额不足:", reason) end
})
```

### Money vs Score 对比

| 操作 | Money | Score |
|------|-------|-------|
| 增加 | `money:Add(uid, key, n)` | `serverCloud:Add(uid, key, n)` |
| 扣除(安全) | `money:Cost(uid, key, n)` — 余额不足自动 error | 无内置检查，需手动判断 |
| 查询 | `money:Get(uid, cb)` — 返回所有货币 | `serverCloud:Get(uid, key, cb)` — 单个 |
| 事务 | 支持 BatchCommit | 支持 BatchCommit |

**选择建议**：涉及"消费/扣除"的数值用 Money（自动余额检查）；纯累加的数值（击杀数、得分）用 Score。

---

## List — 列表存储

适用于有序集合：背包物品、操作日志、好友列表等。每条记录有唯一 `list_id`。

### API

```lua
-- 添加项（返回 listId，可用于后续修改/删除）
local listId = serverCloud.list:Add(uid, "inventory", {
    name = "sword", level = 5
})

-- 查询列表
serverCloud.list:Get(uid, "inventory", {
    ok = function(list)
        for _, item in ipairs(list) do
            -- item.list_id: 唯一标识
            -- item.key: 列表名
            -- item.value: 存储的数据（table）
            print(item.list_id, item.value.name)
        end
    end
})

-- 通过 ID 查询单条
serverCloud.list:GetById(listId, {
    ok = function(items) ... end
})

-- 修改（整体替换 value）
serverCloud.list:Modify(listId, { name = "sword", level = 10 })

-- 删除
serverCloud.list:Delete(listId)
```

### List vs Item 对比

| 特性 | List | Item |
|------|------|------|
| 数据结构 | 自由 table | name + count + 自定义属性 |
| 堆叠 | 不支持，每条独立 | 自动堆叠同名道具 |
| 适用 | 背包、日志、任意列表 | 可消耗/可堆叠的道具 |

---

## Item — 道具

适用于可堆叠、可消耗的游戏道具。同名道具自动合并数量。

### API

```lua
-- 添加道具（返回 itemId）
-- 参数: uid, category, name, count, extraData
local itemId = serverCloud.item:Add(uid, "weapon", "火焰剑", 1, {
    damage = 100
})

-- 查询道具（category 可选，不传则查全部）
serverCloud.item:Get(uid, "weapon", {
    ok = function(items)
        for _, item in ipairs(items) do
            print(item.name, item.count)
        end
    end
})

-- 使用/消耗道具（减少数量，默认消耗 1）
serverCloud.item:Use(uid, itemId, 1)
```

---

## Message — 消息

适用于玩家间异步通信：礼物系统、邮件系统、通知推送。

### API

```lua
-- 发送消息
-- 参数: senderUid, messageType, targetUid, data, events
serverCloud.message:Send(senderUid, "gift", targetUid, {
    item = "sword", count = 1
}, {
    ok = function(errorCode, errorDesc)
        if errorCode == 0 or errorCode == nil then
            print("发送成功")
        end
    end
})

-- 查询消息（read: false=未读, true=已读）
serverCloud.message:Get(uid, "gift", false, {
    ok = function(messages)
        for _, msg in ipairs(messages) do
            -- msg.message_id: 唯一标识
            -- msg.value: 消息内容（table）
            -- msg.time: 发送时间（字符串）
            print(msg.message_id, msg.value.item)
        end
    end
})

-- 标记已读（支持回调）
serverCloud.message:MarkRead(messageId, {
    ok = function(errCode, errDesc)
        print("标记已读成功")
    end,
    error = function(code, reason)
        print("标记失败:", reason)
    end
})

-- 删除消息（支持回调）
serverCloud.message:Delete(messageId, {
    ok = function(result, errCode, errDesc)
        print("删除成功")
    end,
    error = function(code, reason)
        print("删除失败:", reason)
    end
})
```

### 典型流程：礼物系统

```lua
-- 1. 玩家A发送礼物
function SendGift(senderUid, targetUid, giftData)
    serverCloud.message:Send(senderUid, "gift", targetUid, giftData, {
        ok = function(errorCode)
            if errorCode == 0 or errorCode == nil then
                -- 扣除发送者的道具/货币
                serverCloud.money:Cost(senderUid, "gold", giftData.cost)
            end
        end
    })
end

-- 2. 玩家B登录时检查礼物
function CheckGifts(uid)
    serverCloud.message:Get(uid, "gift", false, {
        ok = function(messages)
            for _, msg in ipairs(messages) do
                -- 发放礼物道具
                serverCloud.item:Add(uid, "gift", msg.value.item, 1, {})
                serverCloud.message:MarkRead(msg.message_id)
            end
        end
    })
end
```

---

## Quota — 配额计数器

适用于限次操作：每日签到、每周挑战、限时活动。支持自动按日/周刷新。

### API

```lua
-- 查询配额
serverCloud.quota:Get(uid, "daily_reward", {
    ok = function(datas)
        if #datas > 0 then
            local q = datas[1]
            print("已使用:", q.value, "/", q.limit)
        end
    end
})

-- 增加计数
-- 参数: uid, key, addValue, limit, refreshType, refreshCount, events
-- refreshType: "day" | "week"
-- refreshCount: 刷新间隔（1=每天/每周）
serverCloud.quota:Add(uid, "daily_reward", 1, 3, "day", 1, {
    ok = function() print("领取成功") end,
    error = function(code, reason) print("已达上限:", reason) end
})

-- 手动重置计数器
serverCloud.quota:Reset(uid, "daily_reward")
```

### 典型场景

```lua
-- 每日签到（每天最多 1 次，奖励 200 金币）
function DailyCheckIn(uid)
    serverCloud.quota:Add(uid, "daily_checkin", 1, 1, "day", 1, {
        ok = function()
            serverCloud.money:Add(uid, "gold", 200)
            print("签到成功")
        end,
        error = function(code, reason)
            print("今日已签到")
        end
    })
end

-- 每周挑战（每周最多 5 次）
function WeeklyChallenge(uid)
    serverCloud.quota:Add(uid, "weekly_challenge", 1, 5, "week", 1, {
        ok = function() print("挑战开始") end,
        error = function() print("本周次数已用完") end
    })
end
```

---

## IsOldPlayer — 判断是否老玩家

检查某用户是否已有云数据（即是否曾写入过任何 Score/Money/List 等）。
常用于首次进入时的新手引导判断。

```lua
serverCloud:IsOldPlayer(uid, {
    ok = function(isOld)
        if isOld then
            print("老玩家，跳过新手教程")
        else
            print("新玩家，启动引导")
        end
    end,
    error = function(code, reason)
        print("查询失败:", reason)
    end
})
```

---

## 排行榜完整流程

排行榜基于 **iscores 中的整数**排序（通过 `SetInt` / `Add` 写入的值）。

### 写入分数

```lua
-- 方式1: 直接写入
serverCloud:SetInt(uid, "high_score", 1500)

-- 方式2: 增量更新
serverCloud:Add(uid, "high_score", 100)

-- 方式3: 在事务中写入
local c = serverCloud:BatchCommit("结算")
c:ScoreSetInt(uid, "high_score", finalScore)
c:Commit()
```

### 查询排行榜

> ⚠️ **start 参数差异**：serverCloud `start=1`（从第1名开始），clientCloud `start=0`（从第0位开始）。两端不一致，切勿混淆！

```lua
-- 获取前 10（默认降序，分数高的在前）
serverCloud:GetRankList("high_score", 1, 10, {
    ok = function(rankList)
        for i, item in ipairs(rankList) do
            print(string.format("#%d uid:%s score:%d",
                i, tostring(item.userId), item.iscore.high_score or 0))
        end
    end
})

-- 升序排列（分数低的在前，如用时排行）
serverCloud:GetRankList("high_score", 1, 10, true, { ok = function(rankList) ... end })

-- 查询单个用户排名
serverCloud:GetUserRank(uid, "high_score", {
    ok = function(rank, score)
        if rank then print("排名:", rank) else print("未上榜") end
    end
})

-- 查询总上榜人数
serverCloud:GetRankTotal("high_score", {
    ok = function(total) print("共", total, "人") end
})
```

### 排行榜 + 昵称

> **排行榜不包含昵称**，需用 `GetUserNickname()` 全局函数批量查询。
> 服务端从 `SERVER_PLAYER_AUTH_INFOS` 同步读取（无需网络请求）。

```lua
function QueryLeaderboard(connection)
    serverCloud:GetRankList("high_score", 1, 10, {
        ok = function(rankList)
            -- 1. 收集 userId
            local userIds = {}
            local results = {}
            for i, item in ipairs(rankList) do
                userIds[#userIds + 1] = item.userId
                results[#results + 1] = {
                    rank = i,
                    userId = item.userId,
                    score = item.iscore.high_score or 0,
                    nickname = "",
                }
            end

            -- 2. 批量查昵称
            if #userIds > 0 then
                GetUserNickname({
                    userIds = userIds,
                    onSuccess = function(nicknames)
                        local map = {}
                        for _, info in ipairs(nicknames) do
                            map[info.userId] = info.nickname or ""
                        end
                        for _, entry in ipairs(results) do
                            entry.nickname = map[entry.userId] or ""
                        end
                    end,
                })
            end

            -- 3. 发给客户端
            local resData = VariantMap()
            resData["Data"] = Variant(cjson.encode({
                success = true, list = results
            }))
            connection:SendRemoteEvent("LeaderboardResponse", true, resData)
        end
    })
end
```

---

## BatchCommit 原子事务

`BatchCommit` 在一次提交中混合 Score、Money、List、Quota 操作，保证原子性（全部成功或全部回滚）。

### 基本用法

```lua
local c = serverCloud:BatchCommit("事务描述")

-- 混合各种操作
c:ScoreSetInt(uid, "level", 10)       -- Score 整数
c:ScoreAddInt(uid, "kills", 1)        -- Score 增量
c:MoneyAdd(uid, "gold", 100)          -- 增加货币
c:MoneyCost(uid, "gold", 50)          -- 扣除货币
local _, listId = c:ListAdd(uid, "log", { event = "x" }) -- 返回 listId，可用于后续 Modify/Delete
c:QuotaAdd(uid, "daily", 1, 3, "day", 1) -- 配额计数

c:Commit({
    ok = function() print("事务成功") end,
    error = function(code, reason) print("事务失败:", reason) end
})
```

### 操作方法一览

| 方法 | 说明 |
|------|------|
| `ScoreSet(uid, key, value)` | 写任意类型到 scores |
| `ScoreSetInt(uid, key, value)` | 写整数到 iscores |
| `ScoreAddInt(uid, key, delta)` | 整数增量到 iscores |
| `ScoreDelete(uid, key)` | 删除 scores key |
| `ScoreDeleteInt(uid, key)` | 删除 iscores key |
| ~~`ScoreSetStr(uid, key, value)`~~ | ⚠️ **已废弃**，勿使用 |
| ~~`ScoreDeleteStr(uid, key)`~~ | ⚠️ **已废弃**，勿使用 |
| `MoneyAdd(uid, key, amount)` | 增加货币 |
| `MoneyCost(uid, key, amount)` | 扣除货币（余额不足整体回滚） |
| `ListAdd(uid, key, value)` | 添加列表项，返回 `_, listId` |
| `ListModify(listId, value)` | 修改列表项 |
| `ListModifyKey(listId, key)` | 修改列表项 key |
| `ListDelete(listId)` | 删除列表项 |
| `QuotaAdd(uid, key, val, limit, refreshType?, refreshCount?)` | 配额增加 |
| `QuotaReset(uid, key)` | 配额重置 |

### 典型场景

**场景1: 击杀奖励**
```lua
local c = serverCloud:BatchCommit("击杀奖励")
c:ScoreAddInt(killerUid, "kills", 1)
c:MoneyAdd(killerUid, "gold", 50)
c:Commit()
```

**场景2: 商店购买**
```lua
function BuyItem(uid, itemKey, itemName, price)
    local c = serverCloud:BatchCommit("购买道具")
    c:MoneyCost(uid, "gold", price)       -- 扣钱
    c:ListAdd(uid, "inventory", {          -- 发道具
        key = itemKey, name = itemName
    })
    c:Commit({
        ok = function() print("购买成功") end,
        error = function(code, reason) print("购买失败:", reason) end
    })
end
```

**场景3: 房间结算（多玩家）**
```lua
function SettleRoom(results)
    local c = serverCloud:BatchCommit("房间结算")
    for _, r in ipairs(results) do
        c:ScoreSetInt(r.uid, "high_score", math.max(r.oldScore, r.newScore))
        c:MoneyAdd(r.uid, "gold", r.reward)
        c:ScoreAddInt(r.uid, "games_played", 1)
    end
    c:Commit({
        ok = function() print("结算完成") end,
        error = function(code, reason) print("结算失败:", reason) end
    })
end
```

**场景4: 每日签到（Quota + Money 联动）**
```lua
function DailyCheckIn(uid)
    serverCloud.quota:Add(uid, "daily_checkin", 1, 1, "day", 1, {
        ok = function()
            serverCloud.money:Add(uid, "gold", 200)
        end,
        error = function() print("今日已签到") end
    })
end
```

---

## 使用限制

| 限制项 | 值 | 超限行为 |
|--------|-----|---------|
| 读请求频率 | 300 次/分钟 | error 回调, code=-429 |
| 写请求频率 | 300 次/分钟 | error 回调, code=-429 |
| 数据量 | 48 MB/分钟 | error 回调, code=-429 |
| 单次 BatchCommit/BatchSet 操作数 | 1000 | error 回调, code=-429 |

### 优化建议

- **读**：用内存缓存，BatchGet 初始化加载，避免重复读取
- **写**：用 dirty flag，合并多次写入为一次 BatchSet；定时批量持久化（如每 60 秒）
- **事务**：相关操作合并到一个 BatchCommit，减少请求次数
- **排行榜**：缓存查询结果，不要每次用户请求都查云端
