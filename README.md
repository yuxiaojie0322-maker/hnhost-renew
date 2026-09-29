# 🏠 HNHost 自动续期工作流

公开运行 GitHub Actions 工作流，核心运行脚本存放于统一私有仓库 `my-private-scripts/hnhost` 中。
集成 sing-box（支持 TUIC / Hysteria2 / VLESS / VMess 等协议）代理绕过网络限制，自动完成 HNHost 多账号登录、每日签到、VPS 状态监控与到期自动续期，支持 Telegram 详细消息推送。

## 配置说明

需要在本仓库的 **Settings -> Secrets and variables -> Actions** 中配置以下 Secrets：

| Secret 名称 | 说明 | 是否必填 |
| :--- | :--- | :--- |
| `CORE_SCRIPT_TOKEN` 或 `REPO_TOKEN` | 具备读取私有仓库 `my-private-scripts` 权限的 GitHub Personal Access Token (PAT) | 必填 |
| `DISCORD_TOKENS` | Discord 授权 Token 列表（JSON 数组格式，例如 `["token1", "token2"]`） | 必填 |
| `SINGBOX_CONFIG` 或 `PROXY_NODE` | 代理节点配置。支持直接填入节点链接（如 `tuic://...`、`hy2://...` 等），或 sing-box 完整 JSON 配置 | 必填 |
| `TG_BOT_TOKEN` | Telegram Bot Token，用于发送通知 | 选填 |
| `TG_CHAT_ID` | Telegram 接收通知的 Chat ID | 选填 |

---

### 代理配置说明（SINGBOX_CONFIG 或 PROXY_NODE）

你可以直接在 Secret 中任选以下任意一种格式填入：

#### 格式 1：直接粘贴节点 URI 链接（推荐，最简便）
```text
tuic://4c6d0929-9845-4d4e-b467-eba64b19b7d4:4c6d0929-9845-4d4e-b467-eba64b19b7d4@35.212.241.85:39168?sni=www.bing.com&alpn=h3&congestion_control=bbr&udp_relay_mode=native&allow_insecure=1#GCP(TUIC)-1-2-AE
```

#### 格式 2：sing-box 完整 JSON 配置
```json
{
  "log": {
    "level": "info"
  },
  "inbounds": [
    {
      "type": "socks",
      "listen": "127.0.0.1",
      "listen_port": 1080
    }
  ],
  "outbounds": [
    {
      "type": "tuic",
      "tag": "tuic-out",
      "server": "35.212.241.85",
      "server_port": 39168,
      "uuid": "4c6d0929-9845-4d4e-b467-eba64b19b7d4",
      "password": "4c6d0929-9845-4d4e-b467-eba64b19b7d4",
      "congestion_control": "bbr",
      "udp_relay_mode": "native",
      "tls": {
        "enabled": true,
        "server_name": "www.bing.com",
        "alpn": [
          "h3"
        ],
        "insecure": true
      }
    }
  ]
}
```

---

## 手动触发测试

1. 打开本仓库的 **Actions** 页面。
2. 选择 **HNHost 自动续期** 工作流。
3. 点击 **Run workflow** 手动触发测试（支持勾选“仅测试代理连通性”快速验证节点有效性）。
4. 之后每天北京时间 06:00 (UTC 22:00) 自动定时执行。
