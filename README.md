# nats for TerraMaster TOS

在 NAS 终端把 NATS JetStream 流备份到本地，校验备份或将其恢复到 JetStream。上游开发者为 The NATS Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载符合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-natscli/releases)

```sh
nats --server nats://localhost:4222 backup stream ORDERS ./orders-backup
nats backup validate ./orders-backup
```

创建备份或恢复时，需连接启用了 JetStream 的 NATS 服务并提供适当的访问配置。校验已有备份可离线执行。

## 来源

本安装包使用已核对摘要的官方 Linux 可执行文件，并附带对应版本的上游许可。 [官方 Release](https://github.com/nats-io/natscli/releases/tag/v0.5.2) · [对应版本源码](https://github.com/nats-io/natscli/tree/v0.5.2)
