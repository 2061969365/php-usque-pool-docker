# php-usque-pool (Docker)

zen-node `php-usque-pool` 单文件部署的 Docker 镜像：`opencode2api` 匿名网关 + 多隧道 `usque` MASQUE 池。GitHub Actions 自动构建并推送到 GHCR。

- 镜像：`ghcr.io/2061969365/php-usque-pool-docker:latest`
- 架构：`linux/amd64`
- 基线：`php:8.4-fpm-bookworm` + nginx（并发处理、SSE 直通）
- 内置：`usque`（zen-node-assets `v2026.12.02`）、`opencode2api v1.5.2-o2a.1`，按固定 sha256 校验

## 快速开始

```bash
docker run -d --name php-usque-pool \
  -p 8080:8080 \
  -e NODE_TOKEN='换成你自己的长随机口令' \
  -e USQUE_LIVE_TUNNELS=4 \
  -e USQUE_POOL_SIZE=3 \
  -v php-usque-data:/data \
  ghcr.io/2061969365/php-usque-pool-docker:latest
```

首次启动会注册 `usque` MASQUE 隧道、拉起 `opencode2api` 并预热备用池，需要出网。

### docker compose

```bash
cat > .env <<'EOF'
NODE_TOKEN=换成你自己的长随机口令
EOF
docker compose up -d
```

## 端口

| 端口 | 用途 |
| --- | --- |
| `8080` / `$PORT` | 对外：`/healthz`、`/health`、`/status`、`/v1/*`、`/log`、管理接口 |
| `18081` / `$ZEN_PORT` | 内部 opencode2api，仅 `127.0.0.1` |
| `18080+` / `$WARP_PORT` | 内部 usque 隧道端口，仅 `127.0.0.1` |

只需映射 `8080`（或自定义 `PORT`）。

## 主要环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `PORT` | `8080` | 对外监听端口 |
| `NODE_TOKEN` | 自动生成 | 管理接口 Bearer 口令，建议显式设置 |
| `LOG_DIR` | `/data/.zen` | 数据、日志、隧道状态目录 |
| `USQUE_LIVE_TUNNELS` | `4` | 活跃隧道数（1–4） |
| `USQUE_POOL_SIZE` | `3` | 备用预热池大小（0–6） |
| `USQUE_HTTP2` | `1` | `1`=usque 走 HTTP/2 over TCP+TLS（仅 TCP 出站也能用）；`0`=强制 QUIC/UDP |
| `USQUE_REG_INTERVAL_SEC` | `15` | 注册/补池间隔秒 |
| `DUP_PREFIX_PAUSE_SEC` | `300` | 重复前缀熔断暂停秒 |
| `PUBLIC_URL` | 自动学习 | 对外访问地址 |
| `PROBE_CHAT_INTERVAL_SEC` | `900` | 真实补全探测间隔（0 关闭） |

其余参数见 `index.php` 顶部配置区。

## 接口

- `GET /healthz`：存活探针
- `GET /health`：网关健康、出口 IP、隧道池状态
- `GET /status`：节点状态页
- `/v1/*`：OpenAI 兼容数据面（SSE 直通）
- `GET /log?tail=200`：日志
- 管理接口需 `Authorization: Bearer $NODE_TOKEN`（`/_zen/node/v1/*`，按模板实现）

```bash
curl -s http://127.0.0.1:8080/healthz
curl -s http://127.0.0.1:8080/health
```

## 构建

```bash
docker build -t php-usque-pool .
```

推送 `main` 或 `v*` tag 时，工作流 `.github/workflows/docker.yml` 自动构建推送：

- `ghcr.io/2061969365/php-usque-pool-docker:latest`
- `ghcr.io/2061969365/php-usque-pool-docker:2026.12.15.1`
- `ghcr.io/2061969365/php-usque-pool-docker:sha-xxxxxxx`

构建后启动容器探测 `/healthz` 做 smoke test。

> 内置二进制均为 `linux/amd64`，镜像仅发布 `amd64`。

## 注意

- 模板本身是懒启动：收到首个 `/healthz` 或 `/health` 请求才拉起隧道和网关。镜像入口会自动在容器内请求一次 `/healthz`，所以容器起来后无需手动触发；`/status` 不会触发启动。
- 容器以 root 启动入口脚本，随后 nginx/php-fpm 以非 root 运行；入口会修正 `/data` 属主，宿主机目录挂载也可用。
- 建议显式设置 `NODE_TOKEN`。
