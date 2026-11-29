# syntax=docker/dockerfile:1
# MongoDB 9.0 预置镜像:在官方镜像基础上内嵌初始化脚本。
# 基础镜像 mongo:9.0 为多架构镜像(linux/amd64 + linux/arm64),构建时自动匹配宿主机架构。
# 初始化脚本仅在数据目录为空(首次初始化)时执行一次,预置:
#   - 业务用户 dev(密码 dev@1234)
#   - 数据库 devdb
#   - 样例集合 devdb.t_dev_example(含一条样例记录)
FROM mongo:9.0

ENV TZ=Asia/Shanghai

COPY --chmod=644 <<'EOF' /docker-entrypoint-initdb.d/01-preset.js
// MongoDB 9.0 preset. Runs once on first initialization (empty data dir).
const presetDb = db.getSiblingDB('devdb');

// 样例集合
if (!presetDb.getCollectionNames().includes('t_dev_example')) {
  presetDb.createCollection('t_dev_example');
}

// 样例数据(_id=1 已存在则不重复插入)
presetDb.t_dev_example.updateOne(
  { _id: 1 },
  {
    $setOnInsert: {
      name: 'sample',
      remark: 'seeded by init script',
      created_at: new Date(),
    },
  },
  { upsert: true }
);

// 业务用户:dev / dev@1234,仅授予 devdb 的 readWrite 权限
const adminDb = db.getSiblingDB('admin');
if (!adminDb.getUser('dev')) {
  adminDb.createUser({
    user: 'dev',
    pwd: 'dev@1234',
    roles: [{ role: 'readWrite', db: 'devdb' }],
  });
}
EOF
