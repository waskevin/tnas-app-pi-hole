# Pi-hole for TerraMaster TOS


## 应用信息

- 上游项目：https://pi-hole.net/
- 官方 Docker 项目：https://github.com/pi-hole/docker-pi-hole
- Docker 镜像：`pihole/pihole:nightly`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name pi-hole --restart unless-stopped -e TZ=Asia/Shanghai pihole/pihole:nightly
```

TOS 入口为宿主 `10018` → 容器 `80`；配置和过滤数据库持久化到 `./etc-pihole`，兼容 dnsmasq 配置的 `./etc-dnsmasq.d`。本准备包不占用宿主 53 端口，避免与 NAS DNS 服务冲突；仓库不包含密码、令牌或私钥。

## 状态

- x86_64 运行预检：已通过（管理页面可访问）。
