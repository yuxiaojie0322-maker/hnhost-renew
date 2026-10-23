# 🏠 HNHost 自动续期工作流

公开运行 GitHub Actions 工作流，核心运行脚本存放于统一私有仓库 `my-private-scripts/hnhost` 中。
集成 sing-box（支持 VLESS / Reality / Hysteria2 / TUIC / VMess / Shadowsocks / 订阅链接等），自动完成 HNHost 多账号登录、每日签到、VPS 状态监控与到期自动续期，支持 Telegram 详细消息推送。

---

## 🛠️ 配置说明

### 1. 代理节点配置（推荐：使用 Variables 变量，方便随时查看和更换）

进入仓库 **Settings -> Secrets and variables -> Actions**，切换到 **Variables**（变量）选项卡：

| 变量名称（Variable） | 说明 | 示例 |
| :--- | :--- | :--- |
| **`PROXY_NODE`** | 代理节点链接或订阅地址（**明文显示，随时可查看和点击编辑更换**） | `vless://...` 或 `hysteria2://...` 或 `tuic://...` 或 `http://...` 订阅链接 |

> 💡 **优势**：保存在 **Variables** 里可以随时直接点击查看具体节点内容，无需像 Secret 那样每次盲改；如留空则会自动向下兼容旧的 `Secrets.PROXY_NODE` / `Secrets.SINGBOX_CONFIG`。

#### 支持的节点格式：
- **VLESS Reality / Vision / WebSocket / gRPC**：`vless://uuid@host:port?...`
- **Hysteria 2**：`hysteria2://auth@host:port?...` 或 `hy2://...`
- **TUIC v5**：`tuic://user:pass@host:port?...`
- **VMess (WS / TLS / Argo)**：`vmess://ey...`
- **Trojan**：`trojan://pass@host:port?...`
- **Shadowsocks**：`ss://...`
- **在线订阅链接**：`http://...` 或 `https://...`（单节点或多节点订阅均可自动拉取并提取首个有效节点）
- **完整 sing-box JSON 配置**：`{"outbounds": [...]}`

---

### 2. 账号与消息推送机密（Secrets）

进入仓库 **Settings -> Secrets and variables -> Actions -> Secrets** 选项卡配置：

| Secret 名称 | 说明 | 是否必填 |
| :--- | :--- | :--- |
| `CORE_SCRIPT_TOKEN` | 具备读取私有仓库 `my-private-scripts` 权限的 GitHub Token | 必填 |
| `DISCORD_TOKENS` | Discord 授权 Token 列表（JSON 数组格式，例如 `["token1", "token2"]`） | 必填 |
| `TG_BOT_TOKEN` | Telegram Bot Token，用于发送通知 | 选填 |
| `TG_CHAT_ID` | Telegram 接收通知的 Chat ID | 选填 |

---

## 🚀 手动测试与快速换节点

1. 打开本仓库的 **Actions** 页面；
2. 点击左侧 **HNHost 自动续期**；
3. 点击右侧 **Run workflow** 下拉框：
   - **临时测试代理**：直接在 `proxy_node` 输入框粘贴你想测试的任意新节点链接；
   - **仅测试连通性**：勾选 `仅测试代理连通性（不执行续期）`，点击运行；
   - 可以在 30 秒内快速检测当前节点是否有效，测试通过后再填入 Variables 即可！
