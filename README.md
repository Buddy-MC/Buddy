<h3 align="center">Minecraft 同伴的「身体」与「大脑」</h3>

<p align="center">
  <b>外部大脑 · MSP/TCP · 事件驱动 · 像素控制台</b><br/>
  <sub>Buddy-MC organization · Minecraft 1.21.1 / NeoForge</sub>
</p>

<p align="center">
  <img src="assets/banner.png" alt="Buddy — Your Blocky Companions" width="720" />
</p>

<p align="center">
  <a href="#"><img alt="status" src="https://img.shields.io/badge/status-active-36d6d0?style=flat-square"></a>
  <a href="#"><img alt="minecraft" src="https://img.shields.io/badge/Minecraft-1.21.1-3C8527?style=flat-square&logo=minecraft&logoColor=white"></a>
  <a href="#"><img alt="neoforge" src="https://img.shields.io/badge/NeoForge-21.1.x-F16436?style=flat-square"></a>
  <a href="https://github.com/Buddy-MC/Buddy-Brain"><img alt="brain" src="https://img.shields.io/badge/brain-TypeScript%20%2F%20Node%2024-3178C6?style=flat-square&logo=typescript&logoColor=white"></a>
  <a href="https://github.com/Buddy-MC/Buddy-Brain"><img alt="ui" src="https://img.shields.io/badge/UI-React%2019%20%2B%20Tauri%202-61DAFB?style=flat-square&logo=react&logoColor=white"></a>
  <a href="#架构"><img alt="msp" src="https://img.shields.io/badge/protocol-MSP%20%2F%20TCP%208766-36d6d0?style=flat-square"></a>
  <a href="https://github.com/Buddy-MC/MAPS-spec"><img alt="maps" src="https://img.shields.io/badge/MAPS-Draft%200.1-8957e5?style=flat-square"></a>
  <a href="https://github.com/Buddy-MC/Buddy-Mod/blob/main/LICENSE"><img alt="license" src="https://img.shields.io/badge/license-LGPL--3.0--only-2ea44f?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/Buddy-MC/Buddy"><img alt="last commit" src="https://img.shields.io/github/last-commit/Buddy-MC/Buddy?style=flat-square&label=last%20commit"></a>
  <a href="https://github.com/Buddy-MC/Buddy/stargazers"><img alt="stars" src="https://img.shields.io/github/stars/Buddy-MC/Buddy?style=flat-square"></a>
  <a href="https://github.com/Buddy-MC/Buddy/issues"><img alt="issues" src="https://img.shields.io/github/issues/Buddy-MC/Buddy?style=flat-square"></a>
  <a href="https://github.com/Buddy-MC/Buddy/network/members"><img alt="forks" src="https://img.shields.io/github/forks/Buddy-MC/Buddy?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/Buddy-MC/Buddy-Brain"><b>Buddy-Brain</b></a>
  ·
  <a href="https://github.com/Buddy-MC/Buddy-Mod"><b>Buddy-Mod</b></a>
  ·
  <a href="https://github.com/Buddy-MC/MAPS-spec"><b>MAPS-spec</b></a>
</p>

---

## 这是什么

Buddy 不是一个把 LLM 塞进 Minecraft 模组的项目。

它把「身体」和「大脑」拆开：

```text
Tauri UI  ⇄  Buddy-Brain runtime  ⇄  MSP/TCP  ⇄  Buddy-Mod client  ⇄  fake player
   UI           TypeScript 大脑         8766          NeoForge 身体
```

- **Buddy-Mod** 是其中一种身体：服务端假玩家、寻路、挖掘、建造、容器、Lua 沙箱、任务；
- **Buddy-Brain** 是大脑：TypeScript runtime、reason worker、body facade、记忆/计划、HTTP/SSE、Tauri 控制台；
- **MAPS-spec** 是规范：让模组对 Agent 可读、可操作、可排错、可规划。

身体只负责“做”，大脑负责“想”和“记”。模组没有内置 LLM、API key、MCP server 或 provider UI。

**Hands 是可替换的。** 不是每个任务都要装同一套身体：需要服务端模组逻辑就拿 Mod Hand，需要轻量原版客户端就拿 mineflayer，需要真实 GUI/客户端模组/截图就用 Native Client（规划中）。

## 仓库

| 仓库 | 角色 | 技术 | 从这里开始 |
|---|---|---|---|
| **[Buddy-Brain](https://github.com/Buddy-MC/Buddy-Brain)** | 大脑 / runtime / UI | TypeScript、Node 24、React 19、Tauri 2 | [Quickstart](#快速开始demo) |
| **[Buddy-Mod](https://github.com/Buddy-MC/Buddy-Mod)** | 模组身体 / NeoForge | Java 21、NeoForge 1.21.1 | [构建模组](#真实模式minecraft--deepseek) |
| **[buddy-mineflayer](https://github.com/Buddy-MC/buddy-mineflayer)** | 原版服务器身体 / 无头玩家 | Node、mineflayer、wasmoon | [原版服务器](docs/quickstart.md#3-原版服务器--mineflayer) |
| **[MAPS-spec](https://github.com/Buddy-MC/MAPS-spec)** | 模组可玩性规范 | Markdown / JSON Schema | [阅读规范](https://github.com/Buddy-MC/MAPS-spec) |

## 需要什么，就拿什么 Hand

<p align="center">
  <img src="assets/hands.png" alt="Buddy 三种 Hand：Mod Hand、Mineflayer、Native Client" width="820" />
</p>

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

不需要三种都装。  
一个世界一个 active Hand；切换世界时就切换 Hand，不要求所有 Hand 同时在线。

> Native Client 的设计记录在 Buddy-Brain 的 `plan/M17-native-client-hand.md`，尚未实现。

## 文档

| 文档 | 内容 |
|---|---|
| [Architecture](docs/architecture.md) | Brain / Hands、MSP、session、endpoint 与 companion |
| [Agent lifecycle](docs/agent-lifecycle.md) | Agent / World / Session 分层、playerdata、进入与退出 |
| [Quickstart](docs/quickstart.md) | demo、真实 Minecraft、mineflayer 三种启动方式 |
| [Repository map](docs/repositories.md) | 每个仓库负责什么、边界在哪 |
| [FAQ](docs/faq.md) | 常见问题与安全边界 |
| [Media](docs/media.md) | banner、架构视频、logo、人物卡 |
| [Plan](https://github.com/Buddy-MC/Buddy-Brain/blob/main/plan/README.md) | M0–M12 阶段计划、状态与验收 |
| [Roadmap](ROADMAP.md) | 当前 / 下一步 / 以后 |
| [Contributing](CONTRIBUTING.md) | 改动该去哪个仓库、协议与测试要求 |
| [Security](SECURITY.md) | MSP 默认无认证、密钥与漏洞报告 |

### Buddy-Brain

事件驱动的外部大脑：

- `reason` worker：一次 LLM 调用一轮，不 await 工具；
- `body` facade：claim、`lua` → task、progress/result/cancel；
- inbox / library / plan / memory；
- reconnect / re-claim / restart recovery；
- DeepSeek Flash，默认 1M context；
- HTTP + SSE 多 session runtime；
- Tauri 2 像素控制台。

### Buddy-Mod

一个 **body-only** 的 NeoForge 模组：

- 真实的服务端假玩家：原版物理、寻路、挖掘、建造、合成、战斗、容器、权限；
- 沙箱 Lua 程序 API；
- MSP 工具面 + `buddy.event` / `buddy.inbox` / `buddy.task` / `buddy.task.result` / `buddy.task.progress` / `buddy.consent` / `buddy.seat` / `buddy.node`；
- 每只 Buddy 独立 seat / inbox / task FIFO / event tap；
- 内置 Numen brain 被永久挂起，公开面只有 MSP；
- LGPL-3.0-only，保留 Numen 的 NOTICE / attribution。

### MAPS-spec

**Mod Agent Playability Specification**：一套机器可读的模组接口规范。

- Mod Card / 能力名片；
- 知识、状态、动作、反馈四层；
- 符合级别 MAPS-0 / 1 / 2 / 3；
- schema + examples（Create、Farmer's Delight）。

## 架构

```mermaid
flowchart LR
  UI["Tauri UI<br/>React 19"] <-- "HTTP + SSE :8790" --> R["Buddy-Brain runtime<br/>TypeScript"]
  R <-- "MSP/TCP :8766" --> M["Buddy-Mod client<br/>NeoForge 1.21.1"]
  R <-- "MSP/TCP :8767<br/>alternate endpoint" --> MF["buddy-mineflayer<br/>vanilla server"]
  R -. "MSP / future" .-> NC["Native Client<br/>modded client, hidden window"]
  M --> B["fake player body<br/>seat / tasks / Lua"]
  R --> S["~/.buddy<br/>transcript / memory / plan"]
```

关键边界：

- UI **不直连** MSP，只连接 runtime；
- runtime **不直接读 Minecraft**，只通过 BodyFacade → MSP；
- 一个 MSP endpoint 一个 MspLink；每只 Buddy 一个 session；
- `sessionId = bodyId:companionId`，UI 用 `session_id` 路由多 Bot；
- Hand 可以换：Mod Hand / mineflayer / Native Client 是不同身体，不是不同 Brain；
- 一个世界同一时间只保持一个 active Hand，避免两个世界互相抢 session。

## 快速开始（demo）

不需要 Minecraft、不需要 API key，用 FakeBuddy + DemoProvider 跑通 UI。

```bash
git clone git@github.com:Buddy-MC/Buddy-Brain.git
cd Buddy-Brain
pnpm install

# 终端 1：fake body + demo provider
pnpm --filter @buddy/runtime dev:demo

# 终端 2：UI
pnpm --filter @buddy/desktop dev
```

打开 <http://localhost:1420>，左侧点 Buddy 的「连接」。

## 真实模式（Minecraft + DeepSeek）

### 0. 前置

- Windows / macOS / Linux，Node **24+**
- pnpm **11+**
- JDK **21**（构建 Buddy-Mod）
- Minecraft **1.21.1**
- NeoForge **21.1.4+**（当前验证：`21.1.248`）
- DeepSeek API key

### 1. 构建身体

```bash
git clone git@github.com:Buddy-MC/Buddy-Mod.git
cd Buddy-Mod
export JAVA_HOME="C:/Users/asus/dev/jdk-21.0.12.1+1"   # 改成你的 JDK 21

./gradlew --no-daemon :buddy:neoforge:jar
```

把唯一需要安装的 jar 放进 Minecraft 实例：

```text
buddy/neoforge/build/libs/buddy-neoforge-1.21.1-*.jar
```

> Buddy API 通过 JarJar 打包，只安装这个 jar，不要再装第二个。

### 2. 打开 MSP

编辑 Minecraft 实例的：

```text
config/buddy/client/msp/msp_node.json
```

```json
{
  "enabled": true,
  "node_id": "buddy",
  "host": "127.0.0.1",
  "port": 8766,
  "nodes_dir": "",
  "allow_peers": [],
  "max_frame_bytes": 16777216,
  "sync_wait_ms": 4000,
  "stall_after_ms": 60000,
  "auto_cancel_ms": 0,
  "cancel_on_release": true,
  "claim_token": ""
}
```

MSP **没有网络认证**。保持 `host` 在 loopback；不要在不可信网络暴露 8766。

### 3. 启动大脑

```bash
git clone git@github.com:Buddy-MC/Buddy-Brain.git
cd Buddy-Brain
pnpm install

export DEEPSEEK_API_KEY=sk-...
# 可选：export DEEPSEEK_MODEL=deepseek-flash
# 可选：export BUDDY_ENDPOINT=127.0.0.1:8766

pnpm --filter @buddy/runtime start
```

runtime 默认：

| 服务 | 地址 |
|---|---|
| MSP | `127.0.0.1:8766` |
| HTTP / SSE | `127.0.0.1:8790` |
| UI dev | `127.0.0.1:1420` |

配置也可以放在 `~/.buddy/config.json`：

```json
{
  "runtime": {
    "endpoint": "127.0.0.1:8766",
    "port": 8790,
    "compactAtTokens": 800000,
    "maxToolResultChars": 4000
  },
  "provider": {
    "apiKey": "${DEEPSEEK_API_KEY}",
    "baseURL": "https://api.deepseek.com",
    "model": "deepseek-flash"
  }
}
```

### 4. 启动控制台

```bash
# 浏览器
pnpm --filter @buddy/desktop dev

# 或 Tauri 窗口（需要 Rust + WebView2）
pnpm --filter @buddy/desktop tauri dev
```

打开 UI → 左侧名册出现 Buddy → 点「连接」→ 开始对话。

## 截图

<p align="center">
  <img src="assets/preview.png" alt="Buddy console with chat, body state, plan and memory" />
</p>

更多截图与单张图片版：

- [HTML gallery](https://github.com/Buddy-MC/Buddy-Brain/blob/main/docs/gallery/index.html)
- [PNG poster](https://github.com/Buddy-MC/Buddy-Brain/blob/main/docs/gallery/buddy-gallery.png)
- [今日工作记录](https://github.com/Buddy-MC/Buddy-Brain/blob/main/docs/journal/2026-11-27.md)

## 设计原则

1. **身体与大脑分离**：模组不内置 LLM；runtime 不碰渲染。
2. **事件驱动，不是 agent loop**：`watch` + `tryReason` + 一次 `reason()`；工具不 await。
3. **park ≠ cancel**：新输入 park 工具；只有 abort 才发 cancel。
4. **claim 是权限边界**：共享 body facade 只服务 claim owner。
5. **本地优先**：MSP/HTTP 默认 loopback；不把 key 写进仓库。
6. **像素/MC 风格，但不使用 Mojang 资产**：原创图标、字体和纹理自托管。
7. **长任务可恢复**：transcript + tracker + task 状态落盘。

## 目录

```text
Buddy-Brain/
  apps/desktop      React 19 + Tauri 2 控制台
  apps/runtime      HTTP/SSE、多 session、日志
  apps/cli          doctor / chat
  packages/core     EventBus / tracker / worker / store
  packages/llm      OpenAI-compatible / DeepSeek
  packages/reason   reason worker
  packages/body     MspLink / BodyFacade
  packages/mc       BuddySession / Inbox / Library
  packages/msp      vendored msp-ts
  packages/testing  FakeBuddy

Buddy-Mod/
  buddy-api/        MSP 工具面 / seat / task / event
  buddy/            NeoForge body
  script/           Lua sandbox
  mcp/              MCP bridge（内部，body-only）

MAPS-spec/
  spec/             Mod Card + Playability
  schema/           JSON Schema
  examples/         Create / Farmer's Delight
```

## 路线图

- ✅ M0 — MSP / doctor / FakeBuddy
- ✅ M1 — reason worker / body facade / DeepSeek / CLI
- ✅ M2 — inbox / library / watchdog / reconnect / recovery
- ✅ M3 — 多 Bot runtime / Tauri 像素控制台 / token 日志
- 🚧 [M4](https://github.com/Buddy-MC/Buddy-Brain/blob/main/plan/M4.md) — 非必要任务队列（睡眠等） + 经验/记忆分离
- ⏳ 只读 Lua 沙箱（`buddy_peek`）、Tauri sidecar、完整 session registry

## 安全

- MSP 无认证：只绑 `127.0.0.1`；必要时设置 `claim_token`；
- API key 只放环境变量或 `~/.buddy/config.json`，不要提交；
- 不把 8766/8790 暴露到公网；
- 只读/写操作权限由 Mod + runtime 双层约束。

## 许可与署名

- **Buddy-Mod**：LGPL-3.0-only；fork 自 [Numen](https://github.com/Dwinovo/minecraft-numen)，保留 `NOTICE` / `ATTRIBUTION.md`。
- **MAPS-spec**：见其仓库的 `LICENSE-code` / `LICENSE-docs`。
- **Buddy-Brain**：见仓库内许可证与 README。
- 本 README 的 banner/icon 为 Buddy 项目原创；不使用 Mojang 纹理、字体、图标或 Logo。

<p align="center">
  <sub>Buddy-MC · body + brain, over MSP</sub>
</p>
