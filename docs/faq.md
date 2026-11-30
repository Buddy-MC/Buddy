# FAQ

### Buddy 是“把 LLM 塞进模组”吗？

不是。模组是身体，只负责在 Minecraft 里做；LLM、记忆、计划都在游戏外的 Buddy-Brain。

### 为什么模组里没有 API key / 模型选择？

因为 Mod 是 body-only。模型配置、key、provider 都在 Brain 侧；身体只暴露 MSP 工具面。

### 一个 Brain 能带几只同伴？

同一个身体节点可以承载多只 companion。每只同伴一个 `ReasonWorker`、独立上下文、独立 claim 和任务队列。

### 能同时接模组端和 Mineflayer 吗？

协议支持多个 endpoint，但当前 runtime 默认只连一个 MSP endpoint。多 Hands 同时接入属于部署扩展，需要 hub/多实例。

### 能把同伴带进别人的服务器吗？

可以，用 `buddy-mineflayer`：它用普通客户端账号登录 vanilla 服务器。限制是：

- 不支持模组内容；
- 没有客户端 UI；
- 需要服主同意，遵守服务器规则；
- 反作弊可能把机器人踢掉。

### Buddy 会自动绕过反作弊吗？

不会，也不应该。它只做普通玩家能做的事。

### MSP 安全吗？

MSP 没有认证，默认只绑定 `127.0.0.1`。不要直接暴露到公网；必要时使用 `claim_token` 和防火墙。

### MAPS 和 MSP 是一回事吗？

不是：

- **MSP**：Brain ↔ Hands 的通信协议；
- **MAPS**：模组向 Agent 描述“是什么、会什么、现在什么状态、为什么失败”的规范。

### 我可以只做自己的 Brain 或 Hands 吗？

可以。MSP 是公开的 wire 格式；你可以写任何说 MSP 的客户端或身体。MAPS 让模组侧更容易被 Agent 读取和操作。
