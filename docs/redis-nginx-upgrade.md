# 私有化安装升级 Redis 和 Runtime 网关

新装使用 redis:7.2.17-alpine 和 nginx:1.30.9-alpine。发布时将 deploy.sh、两个环境模板和 compose/cache.yaml 一起交付。离线环境按目标 CPU 架构预拉取这两个镜像并随包导入，核对镜像摘要。保留上一版安装包和镜像。

已有安装不会自动替换本地环境文件。先备份安装目录中的配置，逐项合并变更，保留密码、端口、网络、镜像代理和业务参数。使用私有仓库时先同步对应的官方镜像，确认标签和镜像内容匹配。

## 本地 Redis

外部 Redis 跳过本节。以下步骤适用于默认启用 AOF 的 7.2.4。只有 RDB、禁用 AOF、使用自定义模块或不同持久化路径的实例需另行迁移，禁止直接套用。

1. 进入维护窗口，暂停业务写入。用已认证的 redis-cli 检查 INFO persistence、CONFIG GET dir 和 INFO keyspace，确认 AOF 已开启且写入正常，记录各库键数和抽样值。停止 Redis，完整备份宿主机 data/redis（含 appendonlydir 及权限），确认备份可恢复。
2. 一并更新 compose/cache.yaml 和 .env.middleware。将 REDIS_IMAGE 设为 redis 或其私有镜像地址，REDIS_VERSION 设为 7.2.17-alpine。旧版 Compose 未给官方镜像设置认证，禁止只换镜像。宿主机仍用 data/redis，容器挂载点从 /bitnami/redis/data 变为 /data，确保 UID/GID 1001:1001 可读写。
3. 在安装根目录使用原 Compose 项目名执行以下命令，离线已导入镜像时跳过 pull。

```sh
docker compose --project-directory . --env-file .env.middleware -f compose/middleware.yaml -f compose/cache.yaml pull redis
docker compose --project-directory . --env-file .env.middleware -f compose/middleware.yaml -f compose/cache.yaml up -d --no-deps --wait redis
```

4. 核对运行版本、健康检查、未认证请求返回 NOAUTH、认证后 PING 返回 PONG。对比各库数据，写入测试键并重启确认可读，清理测试键，验证应用连接后再恢复写入。
5. 回滚时停止新容器，保留现场，恢复旧 Compose、镜像配置和停机备份后重建。恢复写入后如需回滚，先核对并迁移新增数据，避免覆盖。

## Runtime 网关

在 .env.workbench 保留 RUNTIME_NGINX_IMAGE，将 RUNTIME_NGINX_VERSION 改为 1.30.9-alpine。也可使用 deploy.sh 更新菜单的 AosWork Runtime Gateway。在线拉取或离线导入后，用原 Workbench Compose 项目重建 workbench-runtime。检查 nginx -v、nginx -t、/nginx-health 和 Runtime 请求，确认流式事件逐条到达。失败时恢复旧镜像标签及摘要对应的镜像并重建网关。
