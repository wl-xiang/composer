# syntax=docker/dockerfile:1
# Redis 8.12 预置镜像:在官方镜像基础上内嵌基础配置与启动脚本。
# 基础镜像 redis:8.12 为多架构镜像(linux/amd64 + linux/arm64),构建时自动匹配宿主机架构。
# 预置(容器每次启动时按环境变量生成 ACL):
#   - 管理员用户 root(默认密码 root@1234,全部权限)
#   - 业务用户 dev(默认密码 dev@1234,仅 devdb:* 键空间)
#   - 默认用户 default 禁用
FROM redis:8.12

ENV TZ=Asia/Shanghai

# 基础配置:开启 AOF 持久化、加载 ACL 文件
COPY --chmod=644 <<'EOF' /usr/local/etc/redis/redis.conf
bind 0.0.0.0
protected-mode no
port 6379
dir /data
appendonly yes
aclfile /usr/local/etc/redis/users.acl
EOF

# 启动脚本:按环境变量生成 ACL(每次启动生效,支持通过 .env 修改密码)
COPY --chmod=755 <<'EOF' /usr/local/bin/redis-preset-entrypoint.sh
#!/bin/sh
set -eu

ACL_FILE=/usr/local/etc/redis/users.acl
mkdir -p /usr/local/etc/redis

cat > "$ACL_FILE" <<ACL
user root on >${REDIS_ROOT_PASSWORD:-root@1234} ~* &* +@all
user dev on >${REDIS_DEV_PASSWORD:-dev@1234} ~devdb:* &* +@all
user default off
ACL

chmod 644 "$ACL_FILE"
echo "redis-preset: ACL users root/dev ready (default user disabled)"

exec docker-entrypoint.sh "$@"
EOF

ENTRYPOINT ["/usr/local/bin/redis-preset-entrypoint.sh"]
CMD ["redis-server", "/usr/local/etc/redis/redis.conf"]
