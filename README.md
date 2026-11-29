# Pi-hole for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。Pi-hole 是网络级 DNS 广告与跟踪拦截服务，提供 Web 管理界面、过滤列表和查询日志。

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

- 本地说明材料已准备。
- x86_64 运行预检：已通过（管理页面可访问）。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
