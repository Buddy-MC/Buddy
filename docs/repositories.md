# Repository map

| 仓库 | 角色 | 技术 | 入口 |
|---|---|---|---|
| **[Buddy](https://github.com/Buddy-MC/Buddy)** | 门面 / 文档 / 品牌 | Markdown、assets | 本 README |
| **[Buddy-Brain](https://github.com/Buddy-MC/Buddy-Brain)** | 外部大脑 / runtime / UI | TypeScript、Node 24、React 19、Tauri 2 | `pnpm --filter @buddy/runtime dev:demo` |
| **[Buddy-Mod](https://github.com/Buddy-MC/Buddy-Mod)** | NeoForge 身体 | Java 21、NeoForge 1.21.1 | 构建 `buddy-neoforge` jar |
| **[buddy-mineflayer](https://github.com/Buddy-MC/buddy-mineflayer)** | 原版服务器身体 | Node、mineflayer、wasmoon | `npm start` |
| **[MAPS-spec](https://github.com/Buddy-MC/MAPS-spec)** | 模组 Agent 可玩性规范 | Markdown、JSON Schema | 阅读 MAPS-0 → 3 |

## 边界

- 门面仓库不放运行代码；这里只做总入口、架构和媒体。
- Brain 不依赖 Mod 的源码，只依赖 MSP wire 格式。
- Mod Hand、mineflayer 与规划中的 Native Client 是互补的可替换 Hands，不共享服务端实现。
- MAPS 是模组对 Agent 的接口规范，不绑定 Buddy。

## 相关文档

- [Architecture](architecture.md)
- [Quickstart](quickstart.md)
- [MAPS 规范](https://github.com/Buddy-MC/MAPS-spec)
