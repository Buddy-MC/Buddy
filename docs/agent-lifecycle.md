# Agent Lifecycle & World Presence

> 状态：部分实现 · 2026-11-30  
> 范围：Buddy-Brain、Buddy-Mod、buddy-mineflayer、Brain UI  
> 目标：Agent 身份归 Brain；身体归世界；会话是临时的；记忆按 root / world / session 分层。
>
> 已实现：world binding、world memory、world conversation、world todo；旧 root 里的 `type: world` 笔记在首次进入时迁移到当前 world，legacy root transcript 在第一次 world session 导入一次。

## 1. 一句话

**Agent 是账号，World 是服务器，Hands 是登录器，playerdata 是角色存档。**

- 身份、人格、根记忆跟着 Brain 走；
- 位置、背包、血量、经验跟着世界的 `playerdata` 走；
- 当前这次在线的运行时是 Session，退出即销毁；
- Hands 不创建、不拥有 Agent。

## 2. 非目标

- 不在 Hands 里手动创建 Agent（调试入口除外）；
- 不默认让同一个 Agent 同时进入多个世界；
- 不默认跨世界携带背包；
- 不把 Minecraft 实体 UUID 当成 Agent 身份；
- 不把对话记录、人格、长期记忆写进 Hands。

## 3. 三层状态

```text
Root（Brain 持久化）
  agentId, persona, root memory, general skills / experience
      │
      ├── World binding（Brain 持久化）
      │     worldKey, bodyUuid, world memory, conversation
      │
      └── Session（临时）
            context window, ReasonWorker, claim, in-flight tools/Lua,
            TTS queue, pending messages, current turn
```

| 层 | 生命周期 | 内容 | 退出时 |
|---|---|---|---|
| **Root** | 永久 | 身份、人格、通用技能/经验 | 保留 |
| **World** | 随世界 | 基地、坐标、物资索引、世界规则、世界对话 | 保留 |
| **Session** | 进入世界时创建 | 当前上下文、在飞工具、Lua、claim | 销毁 |

## 4. 关键标识

| 名字 | 归属 | 是否稳定 | 说明 |
|---|---|---|---|
| `agentId` | Brain | 是 | Agent 的唯一身份，不能用 MC UUID 代替 |
| `worldKey` | Brain | 是 | 世界的稳定标识 |
| `bodyUuid` | 世界 | 每个 `agentId + worldKey` 稳定 | `playerdata/<uuid>.dat` 的键 |
| `sessionId` | Brain | 每次进入新建 | 一次在线实例；退出即失效 |
| `conversationId` | Brain | 随 world | 世界内对话记录 |

### worldKey

- 单机：`mc:<level.dat worldId>`，不要用存档文件夹名；
- 服务器：`srv:<hash(host:port)>`，可附带显示名；
- 代理服：需要把后端/子服标识纳入 key，否则不同子服会共用身体存档；
- 允许用户设置别名，但底层 key 不能因改名而变。

### bodyUuid

`playerdata` 按 UUID 存。每次进入都随机 UUID 会制造孤儿存档。

建议：

```text
bodyUuid = UUIDv5(namespace = agentId, name = worldKey)
```

或由 Brain 在 world binding 中持久化映射。必须满足：

- 同一 Agent、同一 World：UUID 不变；
- 不同 World：UUID 不同；
- 不同 Agent：UUID 不同。

Mineflayer 使用真实账号时，body 身份由账号决定；Brain 需记录 `agentId ↔ account`，不能假设 UUID 可任意生成。

## 5. 生命周期

```text
offline
  │ enter(agentId, worldKey)
  ▼
entering
  │ hand spawn + claim + load memory
  ▼
active
  │ exit / world close / hand lost
  ▼
leaving
  │ flush conversation + mark in-flight tasks lost
  ▼
offline
```

失败分支：

```text
entering ──spawn/claim failure──▶ error ──retry/exit──▶ offline
active   ──hand crash──────────▶ interrupted ──re-enter──▶ entering
```

### 进入世界

1. Brain 选择 `agentId + worldKey`；
2. 检查该 Agent 是否已有 active session（默认拒绝第二个）；
3. 检查 Hands 是否可用、worldKey 是否匹配；
4. 发送 `agent.spawn { agentId, worldKey, bodyUuid, profile, presentation }`；
5. Hands 生成/登录身体，返回 `sessionId`、body generation；
6. Brain claim 身体，加载：
   - root memory；
   - world memory；
   - conversation tail；
7. Session 置为 `active`，UI 出现 console。

### 退出世界

1. Brain 发送 `agent.despawn`；
2. Hands 下线/移除实体；Minecraft 保存 `playerdata`；
3. Brain：
   - 把本轮新对话写回 world conversation；
   - 把世界事实写回 world memory；
   - 把在飞工具/Lua 标记为 `cancelled/lost`；
   - 写入 `session.end` 事件；
4. 销毁 Session，Agent 变 `offline`。

### Brain 重启

默认 **不自动重进世界**。重启后所有 Session 置 `offline`，并把上次未正常结束的 session 标为 `interrupted`。是否恢复由显式 `resume` 或配置决定。

### Hand 崩溃 / 世界关闭

- 身体直接消失；
- 当前 Session 标 `interrupted`；
- 对话保留到最后一次落盘；
- 在飞任务不能假装完成；
- 下次进入创建新 Session，`playerdata` 由世界恢复。

## 6. Hands 协议

Hands 只负责“当前这场”的身体，不拥有 Agent。

### Hands 广告世界

```json
{
  "worldKey": "mc:61e4dfb3-12d7-4095-97e2-2963b43c8521",
  "displayName": "BuddyWorld",
  "kind": "neoforge",
  "capabilities": ["lua", "build", "container", "skin", "voice"],
  "maxAgents": 16
}
```

### Brain 请求

```text
agent.spawn   { agentId, worldKey, bodyUuid, profile, presentation }
agent.despawn { sessionId }
agent.status  { sessionId }
```

`profile` 包含显示名、皮肤、声音；`presentation` 由 Brain 持有，Hands 只应用，不持久化。

### 两种 Hands 的差异

两者共用 Agent 生命周期，但不能假设能力完全一样。Hands 必须在 `world.describe` 里广告 capabilities，Brain 只使用已广告的工具。

| | Buddy-Mod | buddy-mineflayer |
|---|---|---|
| 身体 | 服务端假玩家 | 真实客户端账号 |
| 创建 | 新建实体 | 登录已有账号 |
| `bodyUuid` | 可由 `agentId+worldKey` 生成 | 由账号决定 |
| 退出 | 移除实体，playerdata 留本地 | 断开连接，playerdata 留服务器 |
| 模组内容 | 支持 | 不支持 |
| 客户端 UI | 气泡/思考/征询/HUD | 无 |
| 工具面 | 完整 Lua API | 核心子集 |

**Core capability**（两边都应实现）：

```text
status / scan / move / work / fight / inv / container / furnace / time / use
claim / task / progress / cancel
agent.spawn / despawn / status
```

**Optional capability**（按 Hands 广告）：

```text
build.place / shape.* / locate.* / use.sign / creative.* / stations
bubble / think / consent / skin / voice
```

Mineflayer 的 `agent.spawn` 语义是“登录已有账号”，不是“创建任意 UUID 的身体”；Brain 需要维护 `agentId ↔ account`。当前 runtime 默认只连一个 MSP endpoint，两个 Hands 同时在线属于 multi-endpoint 扩展。

### 手动创建

正常路径删除：

```text
buddy_create / /buddy player summon / UI “创建同伴”
```

保留一个隐藏的管理员调试入口，并要求显式 token；不能是日常路径。

## 7. 记忆分区

```text
~/.buddy/agents/<agentId>/
├── agent.json                 # agentId, displayName, createdAt
├── persona.md
├── root/
│   ├── memory.jsonl
│   └── experience.jsonl
├── skills/
└── worlds/<worldKey>/
    ├── binding.json           # bodyUuid, lastSeen, displayName
    ├── memory.jsonl           # 基地、坐标、物资索引、世界规则
    └── conversation.jsonl     # 世界内对话
```

### Root

- 人格、身份、跨世界通用技能；
- 长期偏好、沟通风格；
- 跨世界经验；
- **禁止**世界坐标、基地、服务器规则。

### World

- 基地/箱子/矿道坐标；
- 世界内物资索引；
- 服务器规则、插件/模组特性；
- 世界内关系与计划；
- 世界对话。

### Session

- 当前上下文窗口；
- 当前 Lua / 工具调用；
- 待处理消息；
- TTS、气泡、临时计划；
- 退出即丢。

### 促进规则

世界事实不会自动进入 root。需要显式 `memory.scope=root` 或由 Agent 在总结时提升为通用经验。避免换世界后把旧坐标带过去。

## 8. Body state

`playerdata` 是世界对身体的权威快照，Brain 不复制背包作为第二真源。

- 进入：Minecraft 按 `bodyUuid` 自动加载；
- 退出：Minecraft 自动保存；
- 迁移世界：复制 `playerdata/<uuid>.dat` + `stats` + `advancements`，或由 Brain 导出 checkpoint；
- 跨服迁移：默认不带背包；需要显式 `travel with inventory`；
- `playerdata` 丢失：按新角色生成，但 root memory 不丢。

## 9. Brain UI

三栏控制台：

```text
┌──────────────────────────────────────────────────────────────────────┐
│ BUDDY // BRAIN   MSP ● :8766   WORLD BuddyWorld   deepseek-flash  ⚙ │
├──────────────┬──────────────────────────────────┬────────────────────┤
│ AGENTS       │ 大肥鱼 · LEADER                  │ WORLD / MEMORY     │
│ ● 大肥鱼 in  │ session run-0042 · playerdata ✓   │ 营地 / 箱子 / 矿道 │
│ ● 克劳德 in  │ console stream...                │ [root] [world]     │
│ ○ GPT off    │ plan / todo                      │ WORK BOARD         │
│ + 创建 Agent │ input...                         │ w-12 @克劳德       │
│ WORLDS       │                                  │ w-13 @GPT          │
│ ● BuddyWorld │                                  │                    │
│ + 进入世界   │                                  │                    │
├──────────────┴──────────────────────────────────┴────────────────────┤
│ MSP · sessions · cache · tokens · world save · version               │
└──────────────────────────────────────────────────────────────────────┘
```

关键交互：

- 创建 Agent 只创建 root，不生成实体；
- 选 Agent + World → 进入 → `agent.spawn`；
- 退出 → `agent.despawn`，Session 销毁；
- root/world 记忆分 tab；
- console 只显示当前 Session；
- session end / interrupted 必须可见。

## 10. 迁移现有四只

1. 当前 companion UUID → 保留为 `bodyUuid`（当前世界）；
2. 新建 `agentId`，映射到大肥鱼/克劳德/GPT/哈基米；
3. 现有 memory 拆分：
   - 人格、通用经验 → root；
   - 当前世界坐标/基地/物资 → world；
4. 现有 conversation → 当前 world；
5. `buddy_companions.dat` 退化为缓存或删除；
6. 旧 `/buddy player summon` 改成 Brain 调试入口。

## 11. 安全

- Hands 只接受配对 Brain 的 spawn；
- MSP 默认只绑回环；远端需要 claim token / 配对密钥；
- 校验 `worldKey`、`agentId`、`bodyUuid` 的绑定；
- 防止重复 spawn、重复 claim、跨 Agent UUID 冲突。

## 12. 验收

- 进入 → 退出 → 再进入同一世界：对话在，背包/位置恢复，Session 新；
- 进入另一个世界：root 记忆在，旧世界坐标不出现；
- Hand 崩溃：Session interrupted，任务不假装完成；
- Brain 重启：默认 offline，不偷偷重连；
- 未授权 spawn 被拒绝；
- 两个 Agent 不会共用 bodyUuid；
- 同一 Agent 第二个 active session 被拒绝（或显式 clone）。

## 13. 分期

1. **P0**：协议与标识：`agentId/worldKey/bodyUuid/sessionId`、spawn/despawn、claim；
2. **P1**：Brain 数据分层：root/world/conversation；
3. **P2**：UI 三栏与生命周期操作；
4. **P3**：Mineflayer 接入同一套协议；
5. **P4**：迁移现有四只、删除 Hands 手动创建。

## 14. 待定

- 世界记忆存 Brain 还是随世界 bundle 走；
- 是否允许 Agent 同时进多个世界（建议默认不允许）；
- Brain 重启后是否自动恢复上次在线世界（建议默认不恢复）；
- 跨世界是否携带背包（建议默认不带）。
