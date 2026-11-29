# PostgreSQL 19 预置镜像部署

基于 PostgreSQL 官方镜像 `postgres:19` 构建的预置镜像,首次初始化时自动创建管理员账号、业务用户、
数据库与样例表,开箱即用。

| 项目 | 值 |
| --- | --- |
| 数据库版本 | PostgreSQL 19 |
| 基础镜像 | [`postgres:19`](https://hub.docker.com/_/postgres)(官方镜像,PostgreSQL License) |
| 支持架构 | `linux/amd64`、`linux/arm64`(多架构镜像,构建时自动匹配) |
| 容器名 | `postgres` |
| 默认端口 | `5432` |
| 数据目录 | `./volumes/data` → 容器 `/var/lib/postgresql` |
| PGDATA | `/var/lib/postgresql/19/docker`(18+ 官方镜像布局) |

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `docker-compose.yml` | 编排文件,含账号、端口、数据目录等默认值与环境变量注入 |
| `Dockerfile` | 预置镜像,内嵌初始化 SQL(挂载到 `/docker-entrypoint-initdb.d/`) |
| `.env.example` | 环境变量模板,复制为 `.env` 后使用 |
| `README.md` | 本文件 |

数据一律落在服务目录 `./volumes/data` 下,`docker compose down` 不丢数据;
删除 `volumes/` 才会真正重置(下次启动会重新初始化并重建预置对象)。

## 预置内容

初始化 SQL 在 **数据目录为空(首次初始化)时执行一次**,预置如下内容:

| 类型 | 名称 | 账号 / 密码 | 权限 / 说明 |
| --- | --- | --- | --- |
| 系统管理员 | `postgres` | `postgres` / `root@1234`(可用 `.env` 中 `POSTGRES_PASSWORD` 修改) | 超级用户 |
| 业务用户 | `dev` | `dev` / `dev@1234` | `devdb` 的属主,对库内对象拥有全部权限 |
| 数据库 | `devdb` | — | 编码 UTF8,属主 `dev` |
| 样例表 | `devdb.t_dev_example` | — | 字段 `id`/`name`/`remark`/`created_at`,含 1 条样例记录 |

样例记录:`id=1, name='sample', remark='seeded by init script'`。

> 上述默认密码仅用于本地开发/测试,**请在生产或对外暴露前修改**;
> `dev` 账号仅拥有业务库权限,遵循最小权限原则。

## 快速开始

```bash
cd postgres
cp .env.example .env

# 构建并启动(首次会构建预置镜像)
docker compose up -d --build

# 查看状态与日志
docker compose ps
docker compose logs -f postgres

# 等到 healthcheck 变为 healthy 即就绪
```

首次启动时,容器入口会先完成初始化(建库、建用户、建表)再开放服务;
`docker compose logs postgres` 中出现 `database system is ready to accept connections` 即表示就绪。

## 连接信息

| 参数 | 值 |
| --- | --- |
| 主机 / 端口 | `localhost:5432` |
| 数据库 | `devdb` |
| 业务用户 | `dev` / `dev@1234` |
| 管理员 | `postgres` / `root@1234`(或 `.env` 中的 `POSTGRES_PASSWORD`) |

容器内验证(用业务用户查询样例表):

```bash
docker exec -it postgres psql -U dev -d devdb -c "SELECT * FROM t_dev_example;"

# 输出示例
#  id |  name  |        remark         |          created_at
# ----+--------+-----------------------+-------------------------------
#   1 | sample | seeded by init script | 2026-...
# (1 row)
```

宿主机已安装 psql 时:

```bash
psql "postgresql://dev:dev%401234@localhost:5432/devdb"
psql "postgresql://postgres:root%401234@localhost:5432/postgres"
```

JDBC 连接串示例:

```
jdbc:postgresql://localhost:5432/devdb
```

> 密码中的 `@` 在 URI 中必须转义为 `%40`(即 `dev@1234` → `dev%401234`);
> JDBC 等使用独立用户名/密码参数的场景无需转义。

## 初始化说明

- 初始化 SQL 由官方镜像机制在 `/docker-entrypoint-initdb.d/` 下执行,**只在数据目录为空时运行一次**;
- 之后重启、`docker compose down` 后再 `up` 都不会重复执行,已有数据保持不变;
- 修改 `POSTGRES_PASSWORD` 只对**首次初始化**生效,已有数据下改 `.env` 不会改密码
  (如需改密码见下方「常见问题」);
- `dev` 用户的密码与 `devdb`、样例表均由初始化 SQL 固定创建,如需调整请改 `Dockerfile` 后重建并重置数据;
- PostgreSQL 18+ 官方镜像将 `PGDATA` 改为 `/var/lib/postgresql/<大版本>/docker`,
  因此数据目录挂载的是父目录 `/var/lib/postgresql`,请勿改回旧版的 `/var/lib/postgresql/data`。

完全重置(会清空数据,重新初始化):

```bash
docker compose down
sudo rm -rf volumes/
docker compose up -d --build
```

## 常用运维命令

```bash
docker compose ps
docker compose logs -f postgres
docker compose restart
docker compose down          # 停止并删除容器,数据保留
docker compose build         # 改 Dockerfile 后重建镜像
docker compose up -d --build # 重建并启动
```

进入容器:

```bash
docker exec -it postgres bash
docker exec -it postgres psql -U postgres -d postgres
```

## 数据备份与恢复

数据文件在 `./volumes/data`,可直接停库后打包备份;更推荐逻辑备份:

```bash
# 备份 devdb
docker exec postgres pg_dump -U postgres -d devdb > devdb.sql

# 仅备份 schema
docker exec postgres pg_dump -U postgres -d devdb --schema-only > devdb-schema.sql

# 恢复
cat devdb.sql | docker exec -i postgres psql -U postgres -d devdb
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 启动后连不上,日志还在初始化 | 首次初始化需要一点时间,等待 healthcheck 变 healthy;`docker compose logs -f postgres` 观察 |
| 连接报密码认证失败 | 确认用户名/密码;URI 中密码的 `@` 需转义为 `%40`;首次初始化后改 `.env` 不会改密码 |
| 改了 `POSTGRES_PASSWORD` 但密码没变 | 该变量只在数据目录为空时生效;可进入容器执行 `ALTER USER postgres WITH PASSWORD '新密码';` 或重置数据目录 |
| 数据目录权限错误 / 无法写入 | 容器内用户为 `postgres`(uid 999),可执行 `sudo chown -R 999:999 volumes/data` 后重启 |
| 端口冲突 | 修改 `.env` 中 `POSTGRES_PORT`(例如 `5433`)后 `docker compose up -d` |
| 旧教程挂载 `/var/lib/postgresql/data` 导致启动异常 | PostgreSQL 18+ 的 `PGDATA` 已变更,请保持挂载 `/var/lib/postgresql`(本仓库已按此配置) |
| 中文乱码 | 库编码为 UTF8,客户端连接时设置 `client_encoding=UTF8`(psql 默认跟随 `LANG`) |
| 忘记 postgres 密码 | 保留数据时进入容器重置;无法登录则重置数据目录(会丢数据) |
