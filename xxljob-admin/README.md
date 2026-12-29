# XXL-JOB Admin(任务调度中心)部署

基于 XXL-JOB 官方发布镜像 `xuxueli/xxl-job-admin` 与 MySQL 8.4 的调度中心部署,
提供任务调度控制台与数据库的一体化编排。仓库同时提供两个编排文件:

| 文件 | Admin 镜像 tag | 用途 |
| --- | --- | --- |
| `docker-compose.yml` | `3.5.0`(当前 GA 稳定版) | 推荐,版本固定、可复现 |
| `docker-compose.latest.yml` | `latest` | 跟进上游最新版本,仅用于尝鲜/验证 |

| 项目 | 值 |
| --- | --- |
| 版本 | XXL-JOB 3.5.0(GA 稳定版) |
| Admin 镜像 | [`xuxueli/xxl-job-admin`](https://hub.docker.com/r/xuxueli/xxl-job-admin)(GPLv3) |
| 数据库镜像 | [`mysql:8.4`](https://hub.docker.com/_/mysql)(官方镜像,GPLv2) |
| 容器名 | `xxl-job-admin`、`xxl-job-mysql` |
| 默认端口 | `8080`(Admin Web)/ `3306`(MySQL) |
| 默认上下文路径 | `/`(3.x 默认;2.x 为 `/xxl-job-admin`) |
| 默认账号 | `admin` / `123456`(首次登录后请立即修改) |

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `docker-compose.yml` | 编排文件,Admin 镜像固定 `3.5.0` |
| `docker-compose.latest.yml` | 同上,Admin 镜像为 `latest` |
| `.env.example` | 环境变量模板,复制为 `.env` 后使用 |
| `init/tables_xxl_job.sql` | 官方建表脚本(取自 xxl-job `3.5.0` tag),首次初始化时自动执行 |
| `README.md` | 本文件 |

## 前置要求

- Docker 与 Compose V2(`docker compose` 子命令);
- 宿主机 `8080`、`3306` 端口未被占用(可在 `.env` 中修改);
- 磁盘空间:MySQL 数据目录建议预留至少 1GB。

## 快速开始

```bash
cd xxljob-admin
cp .env.example .env

# 启动(默认使用 3.5.0 稳定版)
docker compose up -d

# 查看状态与日志
docker compose ps
docker compose logs -f xxl-job-admin

# 访问控制台(默认上下文路径为 /)
open http://localhost:8080
```

如需使用最新版:

```bash
# 切换版本前先停掉旧版本(容器名/端口/数据目录会冲突)
docker compose down
docker compose -f docker-compose.latest.yml up -d
```

## 连接信息与初始化

- 控制台地址:`http://localhost:${XXL_JOB_ADMIN_PORT:-8080}${XXL_JOB_ADMIN_CONTEXT_PATH:-/}`
- 默认账号:`admin` / `123456`(登录后请在「用户管理」中修改密码)
- MySQL:宿主机 `${MYSQL_PORT:-3306}`,`root` / `${MYSQL_ROOT_PASSWORD:-root_pwd}`,库名 `xxl_job`
- 建库建表由 `init/tables_xxl_job.sql` 在 MySQL **首次初始化(数据目录为空)时自动完成**;
  已有数据目录后修改该脚本不会重新执行,需手工导入。

> 最佳实践:生产环境请将 `.env` 中的 `MYSQL_ROOT_PASSWORD` 改为强密码,并为调度中心创建独立的
> 数据库账号(在 MySQL 中建用户并授予 `xxl_job` 库权限),不要长期使用 root 连接。

## 常用运维命令

```bash
docker compose ps
docker compose logs -f xxl-job-admin
docker compose restart xxl-job-admin
docker compose down                      # 停止并删除容器(数据在 ./volumes/ 下,不受影响)
docker compose up -d                     # 重新启动

# 备份数据库
docker compose exec mysql sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" xxl_job' > xxl_job_backup.sql

# 进入 MySQL
docker compose exec mysql mysql -uroot -p"$MYSQL_ROOT_PASSWORD" xxl_job
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 启动后访问 404 | 确认访问路径包含 `XXL_JOB_ADMIN_CONTEXT_PATH`(默认 `/`);查看 `docker compose logs xxl-job-admin` |
| 控制台报数据库连接失败 | 确认 `.env` 中 `MYSQL_ROOT_PASSWORD` 与首次初始化时一致;修改密码后需同步已有数据目录中的密码 |
| 首次启动等待较久 | MySQL 需完成初始化与建表,`xxl-job-admin` 依赖 MySQL healthcheck 通过后才启动,属正常现象 |
| 端口冲突 | 修改 `.env` 中 `XXL_JOB_ADMIN_PORT` 或 `MYSQL_PORT` 后 `docker compose up -d` |
| macOS/Windows 启动报 `/etc/timezone` 不存在 | 注释 `docker-compose.yml` 中 `/etc/timezone` 挂载行 |
| 需要挂在子路径(如 `/xxl-job-admin`) | 修改 `.env` 中 `XXL_JOB_ADMIN_CONTEXT_PATH=/xxl-job-admin`,反向代理按同路径转发 |
| 切换 `latest` 后数据异常 | 跨大版本升级前先备份 `./volumes/mysql` 与数据库;先 `down` 再启动另一份编排 |
| 修改 `init/tables_xxl_job.sql` 不生效 | 初始化脚本仅在数据目录为空时执行,已有数据需手工导入 |
