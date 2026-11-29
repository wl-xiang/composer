# MongoDB 9.0 预置镜像部署

基于 MongoDB 官方镜像 `mongo:9.0` 构建的预置镜像,首次初始化时自动创建管理员账号、业务用户、
数据库与样例集合,开箱即用。

| 项目 | 值 |
| --- | --- |
| 数据库版本 | MongoDB 9.0 |
| 基础镜像 | [`mongo:9.0`](https://hub.docker.com/_/mongo)(官方镜像,SSPL) |
| 支持架构 | `linux/amd64`、`linux/arm64`(多架构镜像,构建时自动匹配) |
| 容器名 | `mongodb` |
| 默认端口 | `27017` |
| 数据目录 | `./volumes/data` → 容器 `/data/db` |

> ⚠️ MongoDB Community Server 使用 SSPL 许可证,仅限开发、测试与学习使用;
> 对外提供服务或商业使用前请自行确认许可要求。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `docker-compose.yml` | 编排文件,含账号、端口、数据目录等默认值与环境变量注入 |
| `Dockerfile` | 预置镜像,内嵌初始化脚本(挂载到 `/docker-entrypoint-initdb.d/`) |
| `.env.example` | 环境变量模板,复制为 `.env` 后使用 |
| `README.md` | 本文件 |

数据一律落在服务目录 `./volumes/data` 下,`docker compose down` 不丢数据;
删除 `volumes/` 才会真正重置(下次启动会重新初始化并重建预置对象)。

## 预置内容

初始化脚本在 **数据目录为空(首次初始化)时执行一次**,预置如下内容:

| 类型 | 名称 | 账号 / 密码 | 权限 / 说明 |
| --- | --- | --- | --- |
| 系统管理员 | `root` | `root` / `root@1234`(可用 `.env` 中 `MONGO_ROOT_PASSWORD` 修改) | 创建在 `admin` 库,拥有所有权限 |
| 业务用户 | `dev` | `dev` / `dev@1234` | 仅对 `devdb` 拥有 `readWrite` 权限 |
| 数据库 | `devdb` | — | 业务库 |
| 样例集合 | `devdb.t_dev_example` | — | 字段 `_id`/`name`/`remark`/`created_at`,含 1 条样例记录 |

样例记录:`_id=1, name='sample', remark='seeded by init script'`。

> 上述默认密码仅用于本地开发/测试,**请在生产或对外暴露前修改**;
> `dev` 账号只有 `devdb` 的读写权限,遵循最小权限原则。

## 快速开始

```bash
cd mongodb
cp .env.example .env

# 构建并启动(首次会构建预置镜像)
docker compose up -d --build

# 查看状态与日志
docker compose ps
docker compose logs -f mongodb

# 等到 healthcheck 变为 healthy 即就绪
```

首次启动时,容器入口会先完成初始化(建库、建用户、建集合)再开放服务;
`docker compose logs mongodb` 中出现 `Waiting for connections` 即表示就绪。

## 连接信息

| 参数 | 值 |
| --- | --- |
| 主机 / 端口 | `localhost:27017` |
| 数据库 | `devdb` |
| 业务用户 | `dev` / `dev@1234`(认证库 `devdb`) |
| 管理员 | `root` / `root@1234`(认证库 `admin`) |

容器内验证(用业务用户查询样例集合):

```bash
docker exec -it mongodb mongosh -u dev -p 'dev@1234' --authenticationDatabase devdb devdb \
  --quiet --eval 'printjson(db.t_dev_example.find().toArray())'
```

宿主机已安装 mongosh 时:

```bash
mongosh "mongodb://dev:dev%401234@localhost:27017/devdb?authSource=devdb"
mongosh "mongodb://root:root%401234@localhost:27017/?authSource=admin"
```

> 密码中的 `@` 在 URI 中必须转义为 `%40`(即 `dev@1234` → `dev%401234`)。
> 客户端支持时也可分开传用户名/密码,避免转义问题。

## 初始化说明

- 初始化脚本由官方镜像机制在 `/docker-entrypoint-initdb.d/` 下执行,**只在数据目录为空时运行一次**;
- 之后重启、`docker compose down` 后再 `up` 都不会重复执行,已有数据保持不变;
- 修改 `MONGO_ROOT_PASSWORD` 只对**首次初始化**生效,已有数据下改 `.env` 不会改密码
  (如需改密码见下方「常见问题」);
- `dev` 用户的密码与 `devdb`、样例集合均由初始化脚本固定创建,如需调整请改 `Dockerfile` 后重建并重置数据。

完全重置(会清空数据,重新初始化):

```bash
docker compose down
sudo rm -rf volumes/
docker compose up -d --build
```

## 常用运维命令

```bash
docker compose ps
docker compose logs -f mongodb
docker compose restart
docker compose down          # 停止并删除容器,数据保留
docker compose build         # 改 Dockerfile 后重建镜像
docker compose up -d --build # 重建并启动
```

进入容器:

```bash
docker exec -it mongodb bash
docker exec -it mongodb mongosh -u root -p 'root@1234' --authenticationDatabase admin
```

## 数据备份与恢复

数据文件在 `./volumes/data`,可直接停库后打包备份;更推荐逻辑备份:

```bash
# 备份 devdb
docker exec mongodb mongodump \
  --uri="mongodb://dev:dev%401234@localhost:27017/devdb?authSource=devdb" \
  --archive > devdb.archive

# 恢复
docker exec -i mongodb mongorestore \
  --uri="mongodb://dev:dev%401234@localhost:27017/devdb?authSource=devdb" \
  --archive < devdb.archive
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 启动后连不上,日志还在初始化 | 首次初始化需要一点时间,等待 healthcheck 变 healthy;`docker compose logs -f mongodb` 观察 |
| 连接报认证失败 | 确认认证库:业务用户用 `authSource=devdb`,管理员用 `authSource=admin`;密码中的 `@` 需转义为 `%40` |
| 改了 `MONGO_ROOT_PASSWORD` 但密码没变 | 该变量只在数据目录为空时生效;可进入容器执行 `db.getSiblingDB('admin').changeUserPassword('root', '新密码')` 或重置数据目录 |
| 数据目录权限错误 / 无法写入 | 容器内用户为 `mongodb`(uid 999),可执行 `sudo chown -R 999:999 volumes/data` 后重启 |
| 端口冲突 | 修改 `.env` 中 `MONGO_PORT`(例如 `27018`)后 `docker compose up -d` |
| 忘记 root 密码 | 保留数据时进入容器重置;无法登录则重置数据目录(会丢数据) |
