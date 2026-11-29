# MySQL 9.7 预置镜像部署

基于 MySQL 官方镜像 `mysql:9.7` 构建的预置镜像,首次初始化时自动创建管理员账号、业务用户、
数据库与样例表,开箱即用。

| 项目 | 值 |
| --- | --- |
| 数据库版本 | MySQL 9.7 |
| 基础镜像 | [`mysql:9.7`](https://hub.docker.com/_/mysql)(官方镜像,GPLv2) |
| 支持架构 | `linux/amd64`、`linux/arm64`(多架构镜像,构建时自动匹配) |
| 容器名 | `mysql` |
| 默认端口 | `3306` |
| 字符集 / 排序规则 | `utf8mb4` / `utf8mb4_0900_ai_ci` |
| 数据目录 | `./volumes/data` → 容器 `/var/lib/mysql` |

> ⚠️ MySQL 9.x 为 Innovation(创新)发行版,适合开发、测试与尝鲜;生产环境建议使用 8.4 LTS
> 等长期支持版本。镜像与版本许可请以 MySQL 官方说明为准。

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
| 系统管理员 | `root` | `root` / `root@1234`(可用 `.env` 中 `MYSQL_ROOT_PASSWORD` 修改) | 全部权限;允许从任意主机登录(`root@'%'`) |
| 业务用户 | `dev` | `dev` / `dev@1234` | 仅对 `devdb` 拥有全部权限;允许从任意主机登录(`dev@'%'`) |
| 数据库 | `devdb` | — | `utf8mb4` / `utf8mb4_0900_ai_ci` |
| 样例表 | `devdb.t_dev_example` | — | 字段 `id`/`name`/`remark`/`created_at`,含 1 条样例记录 |

样例记录:`id=1, name='sample', remark='seeded by init script'`。

> 上述默认密码仅用于本地开发/测试,**请在生产或对外暴露前修改**;
> `dev` 账号只有 `devdb` 的权限,遵循最小权限原则。

## 快速开始

```bash
cd mysql
cp .env.example .env

# 构建并启动(首次会构建预置镜像)
docker compose up -d --build

# 查看状态与日志
docker compose ps
docker compose logs -f mysql

# 等到 healthcheck 变为 healthy 即就绪
```

首次启动时,容器入口会先完成初始化(建库、建用户、建表)再开放服务;
`docker compose logs mysql` 中出现 `ready for connections` 即表示就绪。

## 连接信息

| 参数 | 值 |
| --- | --- |
| 主机 / 端口 | `localhost:3306` |
| 数据库 | `devdb` |
| 业务用户 | `dev` / `dev@1234` |
| 管理员 | `root` / `root@1234`(或 `.env` 中的 `MYSQL_ROOT_PASSWORD`) |

容器内验证(用业务用户登录并查询样例表):

```bash
docker exec -it mysql mysql -udev -p'dev@1234' devdb \
  -e "SELECT * FROM t_dev_example;"

# 输出示例
# +----+--------+----------------------+---------------------+
# | id | name   | remark               | created_at          |
# +----+--------+----------------------+---------------------+
# |  1 | sample | seeded by init script| 2026-...            |
# +----+--------+----------------------+---------------------+
```

宿主机已安装 mysql 客户端时(注意 `-p` 与密码之间不要有空格):

```bash
mysql -h 127.0.0.1 -P 3306 -udev -p'dev@1234' devdb
mysql -h 127.0.0.1 -P 3306 -uroot -p'root@1234' -e "SHOW DATABASES;"
```

JDBC 连接串示例:

```
jdbc:mysql://localhost:3306/devdb?characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true
```

> MySQL 9.x 默认认证插件为 `caching_sha2_password`。使用较旧的客户端或驱动时,请在连接串中
> 加上 `allowPublicKeyRetrieval=true&useSSL=false`(仅限本地/测试环境),或升级客户端。

Navicat 等图形化工具使用 MySQL 驱动即可,连接密码填写上面表格中的密码;
若提示认证方式不支持,请升级到较新版本或用上述 JDBC/CLI 方式验证。

## 初始化说明

- 初始化 SQL 由官方镜像机制在 `/docker-entrypoint-initdb.d/` 下执行,**只在数据目录为空时运行一次**;
- 之后重启、`docker compose down` 后再 `up` 都不会重复执行,已有数据保持不变;
- 修改 `MYSQL_ROOT_PASSWORD` 只对**首次初始化**生效,已有数据下改 `.env` 不会改密码
  (如需改密码见下方「常见问题」);
- `dev` 用户的密码与 `devdb`、样例表均由初始化 SQL 固定创建,如需调整请改 `Dockerfile` 后重建并重置数据。

完全重置(会清空数据,重新初始化):

```bash
docker compose down
sudo rm -rf volumes/
docker compose up -d --build
```

## 常用运维命令

```bash
docker compose ps
docker compose logs -f mysql
docker compose restart
docker compose down          # 停止并删除容器,数据保留
docker compose build         # 改 Dockerfile 后重建镜像
docker compose up -d --build # 重建并启动
```

进入容器:

```bash
docker exec -it mysql bash
docker exec -it mysql mysql -uroot -p'root@1234'
```

## 数据备份与恢复

数据文件在 `./volumes/data`,可直接停库后打包备份;更推荐逻辑备份:

```bash
# 备份整个实例
docker exec mysql sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" \
  --all-databases --single-transaction --routines --triggers' > backup.sql

# 备份 devdb
docker exec mysql sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" \
  --single-transaction --routines --triggers devdb' > devdb.sql

# 恢复
docker exec -i mysql sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < backup.sql
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 启动后连不上,日志还在初始化 | 首次初始化需要一点时间,等待 healthcheck 变 healthy;`docker compose logs -f mysql` 观察 |
| 改了 `MYSQL_ROOT_PASSWORD` 但密码没变 | 该变量只在数据目录为空时生效;可进入容器 `ALTER USER 'root'@'%' IDENTIFIED BY '新密码';` 或重置数据目录后重启 |
| 客户端报 `Public Key Retrieval is not allowed` | 连接串加 `allowPublicKeyRetrieval=true&useSSL=false`(仅本地/测试) |
| 客户端报认证插件不支持 | MySQL 9.x 默认 `caching_sha2_password`,升级客户端/驱动到较新版本 |
| 数据目录权限错误 / 无法写入 | 容器内用户为 `mysql`(uid 999),可执行 `sudo chown -R 999:999 volumes/data` 后重启 |
| 端口冲突 | 修改 `.env` 中 `MYSQL_PORT`(例如 `3307`)后 `docker compose up -d` |
| 中文乱码 | 服务端已默认 `utf8mb4`,客户端连接时也指定 `utf8mb4`(JDBC 用 `characterEncoding=utf8`) |
| 忘记 root 密码 | 保留数据时进入容器重置:`docker exec -it mysql mysql -uroot -p'旧密码' -e "ALTER USER 'root'@'%' IDENTIFIED BY '新密码';"`;无法登录则重置数据目录(会丢数据) |
