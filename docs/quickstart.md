# Quickstart

## 1. 无 Minecraft / 无 API key 的 demo

```bash
git clone https://github.com/Buddy-MC/Buddy-Brain
cd Buddy-Brain
pnpm install
pnpm --filter @buddy/runtime dev:demo     # FakeBuddy + demo provider
pnpm --filter @buddy/desktop dev          # browser UI
```

想要独立窗口：

```bash
pnpm --filter @buddy/desktop tauri dev
```

demo 用来验证 UI、session、SSE、计划/记忆面板，不需要身体。

## 2. 真实 Minecraft / NeoForge

需要：

- Minecraft 1.21.1 + NeoForge 21.1.x；
- Java 21；
- 一个 OpenAI 兼容的 LLM key（默认 DeepSeek）。

启动顺序：

1. 启动 `Buddy-Mod` 所在的 Minecraft 客户端；
2. 设好 key：

```bash
export DEEPSEEK_API_KEY=...
```

3. 启动 Brain runtime：

```bash
cd Buddy-Brain
pnpm install
pnpm --filter @buddy/runtime start
```

4. 打开 Tauri / UI，创建或连上同伴 session；
5. 在游戏内按 `V` 说话，或用 `Y` 打字。

## 3. 原版服务器 / Mineflayer

```bash
cd buddy-mineflayer
npm install
cp config/buddy/mineflayer/config.example.json config/buddy/mineflayer/config.json
# 编辑 server.host / server.port / buddies / owner
npm start
```

MSP 默认监听 `127.0.0.1:8767`，让 Brain 连这个端点即可。

限制：

- 只能做普通玩家能做的事；
- 不加载模组；
- 没有客户端 UI（气泡、思考状态、征询卡片）；
- 先取得服主同意，并遵守服务器规则。

## 选择哪种 Hands

| 场景 | 用哪个 |
|---|---|
| 单机/整合包，需要模组方块、实体、UI | Buddy-Mod |
| 原版多人服务器，无客户端 | buddy-mineflayer |
| 想换 Brain / 写自己的 MSP 客户端 | 两者都说 MSP，任选 |
