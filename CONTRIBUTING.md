# Contributing

## 先选对仓库

| 改动 | 去哪个仓库 |
|---|---|
| LLM、记忆、计划、Agent 协作、UI | `Buddy-Brain` |
| 模组身体、Lua API、MSP server、HUD | `Buddy-Mod` |
| 原版服务器 / mineflayer 身体 | `buddy-mineflayer` |
| 模组可玩性规范、schema | `MAPS-spec` |
| 门面、架构、媒体 | `Buddy` |

## 硬约束

- `Buddy-Mod` 是 body-only：不要加入内置 LLM、API key UI、provider 或 MCP server；
- MSP 帧格式必须与 `msp-ts` / `msp-py` byte-compatible：
  4 字节大端帧、8 字段信封、HELLO/ACK、节点 id 去重；
- 任务反馈必须完整：started / progress / done / failed / cancelled / stalled，带 task id；
- 保留 LGPL-3.0-only 与 Numen attribution；
- 不要提交 API key、账号 token、`config.local.*`。

## 开发

```bash
# Brain
cd Buddy-Brain && pnpm install && pnpm typecheck && pnpm test

# Mod
cd Buddy-Mod && ./gradlew --no-daemon :buddy:neoforge:jar

# Mineflayer
cd buddy-mineflayer && npm install && npm test
```

## PR

- 一个 PR 只做一件事；
- 行为变化带测试，协议变化带兼容说明；
- UI/媒体改动附截图或预览帧；
- 先读相关 `docs/` 与 `AGENTS.md`。
