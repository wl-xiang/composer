# syntax=docker/dockerfile:1
# NGINX 预置镜像:基于官方 alpine 镜像,配置与站点内容均由宿主机只读映射。
# 基础镜像 nginx:1.30.8-alpine 为多架构镜像(linux/amd64 + linux/arm64),构建时自动匹配宿主机架构。
# 映射关系(见 docker-compose.yml):
#   - ./nginx.conf  → /etc/nginx/nginx.conf
#   - ./conf.d/     → /etc/nginx/conf.d/
#   - ./html/       → /usr/share/nginx/html/
FROM nginx:1.30.8-alpine

ENV TZ=Asia/Shanghai
