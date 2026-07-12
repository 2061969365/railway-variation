# railway-variation

Xray VLESS+WS 代理 + Cloudflare Tunnel + 哪吒探针

## 环境变量

| 变量 | 说明 | 必填 |
|------|------|------|
| `TUNNEL_TOKEN` | Cloudflare Tunnel token | ✅ |
| `UUID` | VLESS UUID（留空则自动生成） | ❌ |
| `NEZHA_SERVER` | 哪吒探针服务器地址 | ❌ |
| `NEZHA_KEY` | 哪吒探针密钥 | ❌ |

> 不填 `NEZHA_SERVER` / `NEZHA_KEY` 则不启动探针，不影响代理。

## Docker 镜像

```
ghcr.io/2061969365/railway-variation:latest
```

## Cloudflare 路由

在隧道 Public Hostname 中按顺序添加：

**规则 1 — VLESS 节点（必须在第一条）**

| 字段 | 值 |
|------|-----|
| Subdomain | `sg` |
| Domain | 你的域名 |
| Path | `ws-node` |
| Type | HTTP |
| URL | `127.0.0.1:8080` |

> 展开 **Additional application settings → HTTP2**，将 **Websockets** 设为 **Enabled**

**规则 2 — 伪装页面（必须在第二条）**

| 字段 | 值 |
|------|-----|
| Subdomain | `sg` |
| Domain | 你的域名 |
| Path | (留空) |
| Type | HTTP |
| URL | `127.0.0.1:8081` |

## 访问

| 地址 | 效果 |
|------|------|
| `https://你的域名` | 显示 404 伪装页面 |
| `https://你的域名/?mirror` | 进入控制面板 |

## 客户端

VLESS + WebSocket + TLS，端口 443，Host/SNI: `你的域名`，Path: `/ws-node`
