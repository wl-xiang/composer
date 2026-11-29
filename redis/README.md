# Redis 8.12 预置镜像部署

基于 Redis 官方镜像 `redis:8.12` 构建的预置镜像,容器启动时自动生成 ACL 用户,并通过一次性
`redis-seed` 服务写入样例数据,开箱即用。

| 项目 | 值 |
| --- | --- |
| 数据库版本 | Redis 8.12 |
| 基础镜像 | [`redis:8.12`](https://hub.docker.com/_/redis)(官方镜像,RSALv2 / SSPLv1 双许可) |
| 支持架构 | `linux/amd64`、`linux/arm64`(多架构镜像,构建时自动匹配) |
| 容器名 | `redis` |
| 默认端口 | `6379` |
| 数据目录 | `./volumes/data` → 容器 `/data`(AOF/RDB 均在此) |

> ⚠️ Redis 8 采用 RSALv2 / SSPLv1 双许可证,仅限开发、测试与学习使用;
> 对外提供服务或商业使用前请自行确认许可要求。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `docker-compose.yml` | 编排文件,含账号、端口、数据目录等默认值与环境变量注入 |
| `Dockerfile` | 预置镜像,内嵌启动脚本(启动时按环境变量生成 ACL) |
| `redis.conf` | Redis 配置,只读映射到容器 `/usr/local/etc/redis/redis.conf`,修改后 `restart` 生效 |
| `.env.example` | 环境变量模板,复制为 `.env` 后使用 |
| `README.md` | 本文件 |

数据一律落在服务目录 `./volumes/data` 下,`docker compose down` 不丢数据;
删除 `volumes/` 才会真正重置(下次启动会重新初始化并写入样例数据)。

## 预置内容

| 类型 | 名称 | 账号 / 密码 | 权限 / 说明 |
| --- | --- | --- | --- |
| 系统管理员 | `root` | `root` / `root@1234`(可用 `.env` 中 `REDIS_ROOT_PASSWORD` 修改) | `+@all`,可访问全部键(`~*`) |
| 业务用户 | `dev` | `dev` / `dev@1234`(可用 `.env` 中 `REDIS_DEV_PASSWORD` 修改) | `+@all`,但仅限 `devdb:*` 键空间(`~devdb:*`) |
| 默认用户 | `default` | — | 已禁用(`off`),禁止匿名访问 |
| 样例数据 | `devdb:t_dev_example` | — | Hash,字段 `id`/`name`/`remark`/`created_at`,含 1 条记录 |

样例记录:`id=1, name=sample, remark='seeded by init script'`。

> Redis 没有 MySQL 那种「命名数据库」,这里用键前缀 `devdb:` 对应业务库 `devdb`,
> `dev` 用户只能读写该前缀下的键。上述默认密码仅用于本地开发/测试,请在生产或对外暴露前修改。

## 快速开始

```bash
cd redis
cp .env.example .env

# 构建并启动(会先启动 redis,healthy 后由 redis-seed 写入样例数据)
docker compose up -d --build

# 查看状态与日志
docker compose ps
docker compose logs -f redis
docker compose logs redis-seed

# 等到 redis 的 healthcheck 变为 healthy 即就绪
```

## 连接信息

| 参数 | 值 |
| --- | --- |
| 主机 / 端口 | `localhost:6379` |
| 业务用户 | `dev` / `dev@1234`(仅 `devdb:*`) |
| 管理员 | `root` / `root@1234`(全部权限) |
| 认证方式 | Redis ACL(`--user` / `--pass`) |

容器内验证(用业务用户读取样例数据):

```bash
docker exec -it redis redis-cli --user dev --pass 'dev@1234' --no-auth-warning \
  HGETALL devdb:t_dev_example

# 输出示例
# 1) "id"
# 2) "1"
# 3) "name"
# 4) "sample"
# ...
```

宿主机已安装 redis-cli 时:

```bash
redis-cli -h 127.0.0.1 -p 6379 --user root --pass 'root@1234' --no-auth-warning ping
redis-cli -h 127.0.0.1 -p 6379 --user dev  --pass 'dev@1234'  --no-auth-warning HGETALL devdb:t_dev_example
```

URI 形式(密码中的 `@` 需转义为 `%40`):

```
redis://dev:dev%401234@localhost:6379/0
redis://root:root%401234@localhost:6379/0
```

## 初始化说明

- **ACL 用户**:容器每次启动都会根据 `REDIS_ROOT_PASSWORD` / `REDIS_DEV_PASSWORD` 重新生成 ACL
  文件,因此修改 `.env` 后 `docker compose up -d` 重启即可生效(无需清空数据);
- **配置文件**:`redis.conf` 以只读方式映射到容器,修改后执行 `docker compose restart` 即可生效,
  无需重新 `build`;由于是只读挂载,容器内 `CONFIG REWRITE` 会失败(请直接改宿主机文件);
- **样例数据**:由一次性 `redis-seed` 服务在 `redis` 健康后写入,已存在则跳过;
  `redis-seed` 正常退出(exit 0)属预期行为,`docker compose ps -a` 可看到;
- 默认用户 `default` 已禁用,所有连接都必须携带用户名和密码;
- `dev` 用户仅能访问 `devdb:*` 前缀的键,其余键会返回 `NOPERM`。

完全重置(会清空数据,重新初始化):

```bash
docker compose down
sudo rm -rf volumes/
docker compose up -d --build
```

## 常用运维命令

```bash
docker compose ps -a
docker compose logs -f redis
docker compose restart
docker compose down          # 停止并删除容器,数据保留
docker compose build         # 改 Dockerfile 后重建镜像
docker compose up -d --build # 重建并启动
```

进入容器:

```bash
docker exec -it redis bash
docker exec -it redis redis-cli --user root --pass 'root@1234' --no-auth-warning
```

## 数据备份与恢复

数据文件在 `./volumes/data`(开启 AOF 后位于 `appendonlydir/`,同时可能有 `dump.rdb`)。

```bash
# 触发一次快照后,直接打包数据目录(建议先停写或停容器)
docker exec redis redis-cli --user root --pass 'root@1234' --no-auth-warning BGSAVE
docker compose stop redis
sudo tar -czf redis-data.tgz -C volumes data

# 恢复:停容器,清空并解压回 volumes/data 后启动
docker compose down
sudo rm -rf volumes/data && sudo tar -xzf redis-data.tgz -C volumes
docker compose up -d
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 连接报 `NOAUTH` / `WRONGPASS` | 默认用户已禁用,必须使用 `--user root|dev --pass ...`;确认密码与 `.env` 一致 |
| 业务用户报 `NOPERM` | `dev` 只能访问 `devdb:*` 键,请给键加 `devdb:` 前缀,或改用 `root` |
| URI 连接失败 | 密码中的 `@` 需转义为 `%40`(如 `dev%401234`) |
| 改了 `.env` 密码但没生效 | ACL 在容器启动时生成,需 `docker compose up -d` 重建/重启容器 |
| 改了 `redis.conf` 但没生效 | 配置为只读映射,修改宿主机 `redis.conf` 后需 `docker compose restart`;`CONFIG REWRITE` 会因只读失败 |
| `redis-seed` 显示 exited | 正常:初始化完成后一次性退出(exit 0);若失败请看 `docker compose logs redis-seed` |
| 数据目录权限错误 / 无法写入 | 容器内用户为 `redis`(uid 999),可执行 `sudo chown -R 999:999 volumes/data` 后重启 |
| 端口冲突 | 修改 `.env` 中 `REDIS_PORT`(例如 `6380`)后 `docker compose up -d` |
| 忘记 root 密码 | 修改 `.env` 中 `REDIS_ROOT_PASSWORD` 后重启容器(ACL 会重新生成) |
