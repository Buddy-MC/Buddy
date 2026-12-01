# Architecture

Buddy 把「会想」和「会做」拆开，中间只走 MSP。

```text
Tauri UI  ⇄  Buddy-Brain  ⇄  MSP/TCP  ⇄  Hands
                │                         ├─ Buddy-Mod (NeoForge, modded world)
                │                         └─ buddy-mineflayer (vanilla server)
                └─ ~/.buddy: transcript / memory / plan / usage
```

## 两条边界

1. **UI 不直连 MSP**。Tauri 只连 Buddy-Brain 的 HTTP + SSE（默认 `:8790`）。
2. **Brain 不直接读 Minecraft**。所有身体操作都经过 `BodyFacade → MspLink → Hands`。

## 组件

| 组件 | 角色 | 关键责任 |
|---|---|---|
| **Buddy-Brain** | 大脑 | LLM、ReasonWorker、上下文、记忆、计划、Agent 协作、MSP 客户端 |
| **Buddy-Mod** | 模组身体 | 服务端假玩家、Lua 沙箱、任务、seat、气泡/UI、MSP server `:8766` |
| **buddy-mineflayer** | 原版身体 | mineflayer 无头玩家、pathfinder、Lua 桥、MSP node `:8767` |
| **MAPS-spec** | 模组地图 | 让模组对 Agent 可读、可操作、可排错、可规划 |

## Session 模型

```text
bodyId:companionId  =  一个 BuddySession
                         ├─ ReasonWorker   （独立上下文）
                         ├─ BodyFacade     （独立 claim / 任务映射）
                         └─ InboxWorker    （独立收件箱）
```

同一只身体可以承载多个同伴；每个同伴有自己的 ReasonWorker、上下文、claim、任务 FIFO。
MSP 的 **node 是 endpoint 级**，不是每个 Agent 一个 node；companion UUID 才是内部身份。

## 一个 Brain，几个 Hands？

![Buddy 三种 Hand](../assets/hands.png)

三种 Hand 的区别，实际上是三个不同的技术取舍：

- Mod Hand：模组能力强、资源开销相对较低，但需要服务端和客户端同时安装。
- mineflayer：轻量、可以加入任意原版服务器，但不支持模组服务器。
- Native Client：可以加入各种服务器，能截图，视觉效果最好，但资源占用较高。

重新整理后的能力对比

| 维度 | Mod Hand | Mineflayer | Native Client |
|---|---|---|---|
| 原版服务器 | 视安装条件 | 支持 | 支持 |
| 模组服务器 | 支持 | 不支持 | 支持 |
| 模组服务端 API | 强 | 不支持 | 通过客户端桥接 |
| 截图 | 不擅长 | 不擅长 | 支持 |
| 视觉效果 | 有限 | 有限 | 最好 |
| 资源开销 | 较低 | 较低 | 较高 |
| 安装要求 | 服务端和客户端都安装 | 无需模组客户端 | 需要独立客户端 |

**Buddy 的设计哲学：One Brain, Multiple Hands. Use the right Hand for the right world.**

当前 runtime 默认连 **一个 MSP endpoint**。Endpoint 是身体节点：

- `Buddy-Mod` 一个客户端 = 一个节点；
- `buddy-mineflayer` 一个进程 = 一个节点（默认 `:8767`）；
- `Native Client` 是规划中的第三种身体；
- 多个 Hands 同时接入属于部署扩展，不是 MSP 协议改动。

## 为什么模组里没有 LLM

Buddy-Mod 是 **body-only**：没有内置 LLM、API key、provider UI 或 MCP server。
它只暴露身体能力与 MSP 工具面。这样身体可以换 Brain，Brain 也可以换身体。

## 相关文档

- [Agent lifecycle](agent-lifecycle.md)
- [Quickstart](quickstart.md)
- [仓库地图](repositories.md)
- [FAQ](faq.md)
- [MAPS 规范](https://github.com/Buddy-MC/MAPS-spec)
