# Security

## MSP 默认没有认证

MSP 是本地控制面，默认只绑定 `127.0.0.1`。不要把 MSP 端口直接暴露到公网或不可信局域网。

- Buddy-Mod：默认 `127.0.0.1:8766`
- buddy-mineflayer：默认 `127.0.0.1:8767`
- 需要时配置 `claim_token`、`allow_peers`、防火墙
- 发现异常连接先断开，再检查 `~/.msp/nodes` 与运行日志

## 密钥

- LLM / TTS / STT key 只在 Brain 侧或本机钥匙串，不写进 Mod；
- 不要提交 `~/.buddy/config.json`、`keys/*.key`、账号 token、Minecraft 登录缓存；
- 泄露后立刻吊销并轮换。

## 报告漏洞

请不要公开提交可直接利用的漏洞细节。优先通过 GitHub Security Advisory 或仓库维护者私下联系，附：

- 受影响仓库与版本；
- 复现步骤；
- 影响范围；
- 建议修复方向。

## 不在范围

- 绕过服务器反作弊 / 机器人检测；
- 未授权服务器上的自动化；
- 账号共享或盗用。
