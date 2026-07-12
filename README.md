# railway-variation

基于 Xray + Cloudflare Tunnel 的 VLESS+WebSocket 代理，集成哪吒探针监控。

## 环境变量

| 变量 | 说明 | 必填 |
|------|------|------|
| `TUNNEL_TOKEN` | Cloudflare Tunnel token | ✅ |
| `UUID` | VLESS UUID（默认 `a29738e5-bee1-c0fc-b484-ae7c49cbc828`） | ❌ |
| `NEZHA_SERVER` | 哪吒探针服务器地址 | ❌ |
| `NEZHA_KEY` | 哪吒探针密钥 | ❌ |

> 不填 `NEZHA_SERVER` 和 `NEZHA_KEY` 则不启动探针，不影响代理服务。

## Docker 镜像

```
ghcr.io/2061969365/railway-variation:latest
```

## 部署

在 Railway 创建服务 → 选择该仓库 → 添加 `TUNNEL_TOKEN` 环境变量即可。
