# NGINX 预置镜像部署

基于 NGINX 官方 alpine 镜像 `nginx:1.30.8-alpine` 构建的预置服务:配置与站点内容全部通过宿主机
只读映射,修改后无需重新构建镜像;内置默认站点、健康检查端点与样例首页,开箱即用。

| 项目 | 值 |
| --- | --- |
| 版本 | NGINX 1.30.8 |
| 基础镜像 | [`nginx:1.30.8-alpine`](https://hub.docker.com/_/nginx)(官方镜像,BSD-2-Clause) |
| 支持架构 | `linux/amd64`、`linux/arm64`(多架构镜像,构建时自动匹配) |
| 容器名 | `nginx` |
| 默认端口 | `80`(HTTP) |
| 配置文件 | `./nginx.conf` → `/etc/nginx/nginx.conf`(只读) |
| 站点配置 | `./conf.d/` → `/etc/nginx/conf.d/`(只读) |
| 站点目录 | `./html/` → `/usr/share/nginx/html/`(只读) |

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `docker-compose.yml` | 编排文件,含镜像、端口、配置映射等默认值与环境变量注入 |
| `Dockerfile` | 预置镜像,基于官方镜像(配置由宿主机映射,不内嵌) |
| `nginx.conf` | 主配置,修改后 `docker compose restart` 生效 |
| `conf.d/default.conf` | 默认站点(含 `/healthz` 健康检查端点) |
| `html/index.html` | 样例首页,直接替换即可更新站点内容 |
| `.env.example` | 环境变量模板,复制为 `.env` 后使用 |
| `README.md` | 本文件 |

## 预置内容

| 类型 | 名称 | 说明 |
| --- | --- | --- |
| 默认站点 | `http://localhost/` | 返回 `html/index.html` 样例首页 |
| 健康检查 | `/healthz` | 返回 `200 ok`,供 compose healthcheck 与探活使用 |
| 静态目录 | `/usr/share/nginx/html` | 对应宿主机 `./html/`,只读映射,替换文件即时生效 |

> 与数据库服务不同,NGINX 无预置账号;如需鉴权请自行配置 `auth_basic` 或接入上游服务。

## 快速开始

```bash
cd nginx
cp .env.example .env

# 构建并启动
docker compose up -d --build

# 查看状态与日志
docker compose ps
docker compose logs -f nginx

# 访问验证
curl -i http://localhost/
curl -i http://localhost/healthz
```

## 修改配置与站点

```bash
# 1) 修改主配置或站点配置(nginx.conf / conf.d/*.conf)
vim nginx.conf
# 校验并重载(restart 会重新读取映射的配置)
docker compose exec nginx nginx -t
docker compose restart nginx

# 2) 修改静态文件(html/ 下),无需重启
vim html/index.html
curl -i http://localhost/
```

> 配置为只读挂载,容器内无法直接改写;请修改宿主机文件。`nginx -t` 会读取容器内当前挂载的配置,
> 可用于启动前/重载前的语法校验。

## 常用运维命令

```bash
docker compose ps
docker compose logs -f nginx
docker compose restart
docker compose down          # 停止并删除容器(配置与站点在宿主机,不受影响)
docker compose build         # 仅在 Dockerfile 变更时需要
docker compose up -d --build
```

进入容器:

```bash
docker exec -it nginx sh
nginx -t                     # 校验配置
nginx -s reload              # 重载配置(映射文件更新后也可用)
```

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 访问返回 403 | 检查 `html/` 目录与文件权限(容器内以 `nginx` 用户读取,需可读) |
| 访问返回 404 | 确认 `html/index.html` 存在,或 `conf.d/default.conf` 中 `root` 指向正确 |
| 修改配置不生效 | 配置为只读映射,修改宿主机文件后执行 `docker compose restart nginx` 或容器内 `nginx -s reload` |
| 启动失败,日志提示配置错误 | `docker compose exec nginx nginx -t` 查看具体行号,修正 `nginx.conf` / `conf.d` 后重启 |
| 端口冲突 | 修改 `.env` 中 `NGINX_HTTP_PORT`(例如 `8080`)后 `docker compose up -d` |
| macOS/Windows 启动报 `/etc/timezone` 不存在 | 注释 `docker-compose.yml` 中 `/etc/timezone` 挂载行 |
| 需要 HTTPS | 自行准备证书并挂载到容器(如 `./certs:/etc/nginx/certs:ro`),在 `conf.d` 增加 443 server 并在 compose 中映射 443 端口 |
