# docker-compose 服务部署集(Monorepo)

本仓库是一个 **monorepo**,集中存放多个服务的 **Docker Compose** 部署配置。
每个服务独占一个目录,目录内包含编排文件、环境变量模板与说明文档;仓库根目录提供统一的
目录规范、访问入口与 CI 打包 Action。

> 本仓库原本只用于部署 Gitea,现重构为 monorepo,以便后续新增 Redis、MySQL、Nginx 等服务时
> **不需要再单独建仓**。

## 服务清单

| 服务 | 目录 | Action Choice | 默认端口 | 默认账号 | 说明 |
| --- | --- | --- | --- | --- | --- |
| Gitea + PostgreSQL | [`gitea/`](gitea/) | `gitea` | `44180`(Web)/`222`(SSH) | 首次访问走安装向导 | [Gitea 官方文档](https://docs.gitea.com/installation/install-with-docker/) |
| Oracle 11g / 19c / 23ai | [`oracle/`](oracle/) | `oracle` | `1522`(11g)/`1523`(19c)/`1521`(23ai) | `dev` / `dev@1234`(管理员 `system`) | 预置用户/表空间/样例表;11g 仅 amd64,19c 仅 arm64,23ai 不限架构 |
| MySQL 9.7 | [`mysql/`](mysql/) | `mysql` | `3306` | 管理员 `root` / `root@1234`;业务用户 `dev` / `dev@1234` | 预置数据库 `devdb` 与样例表 `t_dev_example`,开箱即用 |
| MongoDB 9.0 | [`mongodb/`](mongodb/) | `mongodb` | `27017` | 管理员 `root` / `root@1234`;业务用户 `dev` / `dev@1234` | 预置数据库 `devdb` 与样例集合 `t_dev_example` |
| PostgreSQL 19 | [`postgres/`](postgres/) | `postgres` | `5432` | 管理员 `postgres` / `root@1234`;业务用户 `dev` / `dev@1234` | 预置数据库 `devdb` 与样例表 `t_dev_example` |
| Redis 8.12 | [`redis/`](redis/) | `redis` | `6379` | 管理员 `root` / `root@1234`;业务用户 `dev` / `dev@1234` | 预置 `devdb:*` 键空间与样例 Hash `t_dev_example`;default 用户禁用 |
| NGINX 1.30 | [`nginx/`](nginx/) | `nginx` | `80` | 无(静态站点) | 预置默认站点、`/healthz` 与样例首页;配置/站点均宿主机映射 |
| RustFS 对象存储 | [`rustfs/`](rustfs/) | `rustfs` | `9000`(S3 API)/`9001`(Console) | `rustfsadmin` / `rustfsadmin`(务必修改) | [RustFS 官方仓库](https://github.com/rustfs/rustfs) |
| SiYuan 思源笔记 | [`siyuan/`](siyuan/) | `siyuan` | `6806`(Web) | 无默认账号,登录使用访问授权码(`.env` 中设置) | [SiYuan 官方仓库](https://github.com/siyuan-note/siyuan) |
| XXL-JOB Admin 任务调度中心 | [`xxljob-admin/`](xxljob-admin/) | `xxljob-admin` | `8080`(Web)/`3306`(MySQL) | `admin` / `123456`(请登录后修改) | 固定 GA 稳定版 `3.5.0`,另提供 `docker-compose.latest.yml` 跟进最新版 |

每个服务的完整使用说明(启动、连接、初始化、备份、常见问题)请查看其目录下的 `README.md`。

## 目录结构

```
.
├── README.md                    # 本文件:服务清单、目录规范、新增服务指引
├── .gitignore
├── .github/
│   └── workflows/
│       └── pack.yml             # 打包 Action:下拉选择服务 → 生成压缩包
├── gitea/                       # 服务:目录名即服务名
│   ├── README.md
│   ├── docker-compose.yml
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       ├── gitea/               # → 容器 /data
│       └── postgres/            # → 容器 /var/lib/postgresql
├── mongodb/                     # 服务:MongoDB 9.0 预置镜像(预置管理员/业务用户、devdb 与样例集合)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── Dockerfile               # 预置镜像,内嵌初始化脚本
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       └── data/                # → 容器 /data/db
├── mysql/                       # 服务:MySQL 9.7 预置镜像(预置管理员/业务用户、devdb 与样例表)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── Dockerfile               # 预置镜像,内嵌初始化 SQL
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       └── data/                # → 容器 /var/lib/mysql
├── nginx/                       # 服务:NGINX 1.30 预置镜像(默认站点、/healthz 与样例首页)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── Dockerfile               # 基于官方镜像,配置/站点由宿主机映射
│   ├── nginx.conf               # 主配置(只读映射)
│   ├── conf.d/                  # 站点配置(只读映射)
│   ├── html/                    # 站点静态文件(只读映射)
│   └── .env.example
├── oracle/                      # 服务:Oracle 11g / 19c / 23ai 三套等价部署,选一套启动
│   ├── README.md
│   ├── docker-compose.11g-amd64.yml  # Oracle 11g XE(仅 amd64,含 seed 服务)
│   ├── docker-compose.19c-arm64.yml  # Oracle 19c(仅 arm64,社区 ARM64 构建)
│   ├── docker-compose.23ai-none.yml  # Oracle 23ai Free(不限架构,amd64+arm64)
│   ├── Dockerfile.11g-amd64          # 11g 预置镜像(内嵌 entrypoint 与初始化 SQL)
│   ├── Dockerfile.19c-arm64          # 19c 预置镜像(内嵌 entrypoint 与初始化 SQL)
│   ├── Dockerfile.23ai-none          # 23ai 预置镜像(内嵌初始化 SQL)
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       ├── oradata/             # → 11g: /u01/app/oracle/oradata;19c: /opt/oracle/oradata;23ai: /opt/oracle/oradata
│       └── fra/                 # → 11g: /u01/app/oracle/fast_recovery_area
├── postgres/                    # 服务:PostgreSQL 19 预置镜像(预置管理员/业务用户、devdb 与样例表)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── Dockerfile               # 预置镜像,内嵌初始化 SQL
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       └── data/                # → 容器 /var/lib/postgresql(PGDATA 为 /var/lib/postgresql/19/docker)
├── redis/                       # 服务:Redis 8.12 预置镜像(预置 ACL 用户、devdb:* 键空间与样例数据)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── Dockerfile               # 预置镜像,内嵌 redis.conf 与 ACL 启动脚本
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       └── data/                # → 容器 /data(AOF/RDB)
├── rustfs/                      # 服务:RustFS 对象存储(S3 兼容)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── .env.example
│   └── volumes/                 # 运行时数据(需提前创建,不入库)
│       ├── rustfs0/             # → 容器 /data/rustfs0
│       ├── rustfs1/             # → 容器 /data/rustfs1
│       ├── rustfs2/             # → 容器 /data/rustfs2
│       ├── rustfs3/             # → 容器 /data/rustfs3
│       └── logs/                # → 容器 /app/logs
├── siyuan/                      # 服务:思源笔记(SiYuan)
│   ├── README.md
│   ├── docker-compose.yml
│   ├── .env.example
│   └── volumes/                 # 运行时数据(自动生成,不入库)
│       └── workspace/           # → 容器 /siyuan/workspace
└── xxljob-admin/                # 服务:XXL-JOB Admin 任务调度中心(3.5.0 固定版 + latest 版)
    ├── README.md
    ├── docker-compose.yml            # Admin 镜像固定 3.5.0(GA 稳定版)
    ├── docker-compose.latest.yml     # Admin 镜像为 latest
    ├── init/
    │   └── tables_xxl_job.sql        # 官方建表脚本(首次初始化时自动执行)
    ├── .env.example
    └── volumes/                 # 运行时数据(自动生成,不入库)
        └── mysql/               # → conf/logs/data 三个子目录
```

## 通用约定

1. **一个服务一个目录**:目录内必须包含 `docker-compose.yml`、`.env.example`、`README.md` 三个文件。
2. **目录命名**:
   - 顶层目录名即服务名(如 `gitea`);
   - 需要归类时使用「类别/服务名」两级结构(如 `cache/redis`),**最多两级**。
3. **数据一律使用宿主机本地目录映射(强制规则)**:
   - 所有 `docker-compose.yml` 中用于**持久化数据与日志**的 `volumes` **必须**写成
     `./volumes/xxx:容器内路径` 的本地目录映射,**禁止使用 Docker 具名卷**
     (即禁止在 compose 顶层声明 `volumes:` 并在服务中引用卷名);
   - 每个服务的数据目录统一放在**该服务目录下**的 `volumes/` 中,按用途分子目录,
     例如 `gitea/volumes/gitea`、`gitea/volumes/postgres`、`oracle/volumes/oradata`;
   - 数据目录名建议与用途对应:`oradata`(数据文件)、`fra`(快速恢复区)、`dump`(导入导出)、`data`(通用数据)、`logs`(日志);
   - 该目录由根目录 `.gitignore` 忽略,**不得提交**到仓库;
   - 目录映射路径需通过环境变量注入并带默认值,例如 `${REDIS_DATA_DIR:-./volumes/data}:/data`,
     方便使用者按需调整;
   - **例外**:时区等系统文件的只读挂载(如 `/etc/localtime:/etc/localtime:ro`)不属于数据卷,可原样保留。
4. **密钥不入库**:真实配置写在服务目录的 `.env`(已被忽略),仓库中只保留 `.env.example` 模板。
5. **compose 文件必须支持环境变量覆盖**:镜像、端口、数据目录等通过 `${VAR:-default}` 形式注入。
6. **命令在服务目录内执行**:所有 `docker compose` 命令都在对应服务目录下运行(Compose 以文件所在目录为项目根)。
7. **子目录 README 至少包含**:用途说明、镜像与许可提示、前置要求、启动步骤、连接信息、常用运维命令、常见问题。

---

## 如何新增一个服务

以新增 `redis` 服务为例,完整步骤如下:

### 1. 创建服务目录

```bash
mkdir -p redis
```

(若需归类,例如 `cache/redis`,则创建 `cache/redis`,深度最多两级。)

### 2. 编写 `redis/docker-compose.yml`

```yaml
name: redis

services:
  redis:
    image: ${REDIS_IMAGE:-redis:7-alpine}
    container_name: ${REDIS_CONTAINER_NAME:-redis}
    restart: unless-stopped
    ports:
      - "${REDIS_PORT:-6379}:6379"
    volumes:
      # 本地目录映射,统一放在服务目录的 ./volumes/ 下
      - ${REDIS_DATA_DIR:-./volumes/data}:/data
      - ${REDIS_LOG_DIR:-./volumes/logs}:/var/log/redis
```

要求:
- 顶层写 `name:`;
- 敏感信息通过环境变量注入;
- **数据必须使用 `./volumes/xxx` 本地目录映射,禁止使用 Docker 具名卷**;
- 不要在 compose 顶层声明 `volumes:`(具名卷)。

### 3. 编写 `redis/.env.example`

列出所有可调参数,每项附中文注释,便于使用者复制为 `.env` 后修改。

### 4. 编写 `redis/README.md`

说明用途、镜像来源与许可、前置要求(端口/内存/磁盘)、启动步骤、连接方式、默认账号密码、
常用运维命令、数据备份与常见问题。**若服务需要初始化配置(建库、建用户、建表等),
必须把初始化步骤写清楚,并给出「建议用户自行创建独立账号」之类的最佳实践。**

### 5. 在根目录 `README.md` 的「服务清单」中登记一行

| 服务 | 目录 | Action Choice | 默认端口 | 默认账号 | 说明 |
| --- | --- | --- | --- | --- | --- |
| Redis | [`redis/`](redis/) | `redis` | `6379` | 无 | 内存数据库 |

### 6. 在 Action 中新增 choice

编辑 [`.github/workflows/pack.yml`](.github/workflows/pack.yml),在 `options` 中追加一个选项:

```yaml
        options:
          - gitea
          - oracle
          - rustfs
          - redis        # ← 新增
```

**命名规则:choice 名称 = 服务目录路径中的 `/` 替换为 `-`。**

| 服务目录 | Action Choice |
| --- | --- |
| `gitea` | `gitea` |
| `oracle` | `oracle` |
| `cache/redis` | `cache-redis` |

打包 Action 会按该规则在仓库中查找对应目录,找不到(或匹配到多个目录)时会直接报错,
因此**新增服务时务必同步新增 choice,并保证 choice 名称与目录路径一致**。

### 7. 自检清单

- [ ] 服务目录下三个文件齐全:`docker-compose.yml`、`.env.example`、`README.md`
- [ ] 所有 `volumes` 均为 `./volumes/xxx` 本地目录映射,compose 顶层**没有**声明具名卷
- [ ] `docker compose config` 可通过(compose 文件语法正确、变量默认值齐全)
- [ ] 服务 README 含启动/连接/运维/常见问题
- [ ] 根目录 README 的「服务清单」已登记
- [ ] `.github/workflows/pack.yml` 的 `options` 已新增对应 choice

---

## 打包 Action(Pack Service)

文件:[`.github/workflows/pack.yml`](.github/workflows/pack.yml)

### 使用方式

1. 打开仓库的 **Actions** 标签页,选择 **Pack Service**;
2. 点击 **Run workflow**,在下拉框中选择要打包的服务;
3. 等待运行结束,在运行详情页底部下载 `artifact`(形如 `oracle.tar.gz`)。

### 行为说明

- 输入 `service` 为 `type: choice` 的下拉菜单,选项即「服务清单」中的 Action Choice;
- 打包内容为该服务目录的完整内容,**自动排除**运行时数据(`volumes/`)与含真实密码的 `.env`;
- 打包结果以 artifact 形式上传,保留 14 天。

## 注意事项

- Oracle 11g / 19c / 23ai 服务使用的都是**社区/官方免费镜像**,仅限开发、测试与学习使用;
  生产环境请使用受支持的 Oracle 版本、官方镜像并自行解决授权。
- 同一台机器上部署多个服务时,请确认端口不冲突(可在各自 `.env` 中修改)。
- 各服务数据目录互相独立,备份时请分别处理。
