# syntax=docker/dockerfile:1
# MySQL 9.7 预置镜像:在官方镜像基础上内嵌初始化 SQL。
# 基础镜像 mysql:9.7 为多架构镜像(linux/amd64 + linux/arm64),构建时自动匹配宿主机架构。
# 初始化脚本仅在数据目录为空(首次初始化)时执行一次,预置:
#   - 业务用户 dev(密码 dev@1234)
#   - 数据库 devdb(utf8mb4)
#   - 样例表 devdb.t_dev_example(含一条样例记录)
FROM mysql:9.7

ENV TZ=Asia/Shanghai

COPY --chmod=644 <<'EOF' /docker-entrypoint-initdb.d/01-preset.sql
-- MySQL 9.7 preset. Runs once on first initialization (empty data dir).
SET NAMES utf8mb4;

-- 数据库
CREATE DATABASE IF NOT EXISTS devdb
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_0900_ai_ci;

-- 业务用户:dev / dev@1234,仅授予 devdb 的权限
CREATE USER IF NOT EXISTS 'dev'@'%' IDENTIFIED BY 'dev@1234';
ALTER USER 'dev'@'%' IDENTIFIED BY 'dev@1234';
GRANT ALL PRIVILEGES ON devdb.* TO 'dev'@'%';
FLUSH PRIVILEGES;

USE devdb;

-- 样例表
CREATE TABLE IF NOT EXISTS t_dev_example (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
  name VARCHAR(100) NOT NULL COMMENT '名称',
  remark VARCHAR(500) DEFAULT NULL COMMENT '备注',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (id)
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4
  COLLATE = utf8mb4_0900_ai_ci
  COMMENT = '样例表';

-- 样例数据(重复执行不会重复插入)
INSERT INTO t_dev_example (id, name, remark)
SELECT 1, 'sample', 'seeded by init script' FROM DUAL
WHERE NOT EXISTS (SELECT 1 FROM t_dev_example WHERE id = 1);
EOF
