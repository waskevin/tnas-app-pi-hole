# Pi-hole for TerraMaster TOS

## 应用信息

- 上游项目：https://pi-hole.net/
- 官方 Docker 项目：https://github.com/pi-hole/docker-pi-hole
- Docker 镜像：`pihole/pihole:2026.11.0`
- 架构：linux/amd64、linux/arm64（官方多架构镜像）
- 官方 Docker 文档：https://docs.pi-hole.net/docker/

## 运行示例

```bash
docker compose up -d
```

TOS 入口为宿主 `10018` → 容器 `80`；配置和过滤数据库持久化到 `./etc-pihole`，兼容 dnsmasq 配置的 `./etc-dnsmasq.d`。本包不占用宿主 53 端口，避免与 NAS DNS 服务冲突；仓库不包含密码、令牌或私钥。

## 双架构支持

应用材料按 linux/amd64 和 linux/arm64（aarch64）维护；镜像从 nightly 固定为官方发布标签 `2026.11.0`，重新预检后再发布。

## 合规与维护

镜像版本按固定标签维护；Web 端口为 80，配置和数据库目录持久化。问题反馈请使用 GitHub Issues。本仓库只包含 TerraMaster 应用说明与打包准备文件，不代表已提交 TerraMaster 审核。
