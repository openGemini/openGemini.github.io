---
title: v1.5.3 版本说明
order: 9
---

发布日期：2026 年 12 月 2 日。

## 数据写入与运维

- **支持 Graphite 明文协议写入。** 在 `ts-sql` 或 `ts-server` 上，每个监听器对应一个 `[[graphite]]` 配置段。监听器可使用 TCP 或 UDP，将数据写入指定数据库。默认关闭 Graphite 监听。[配置示例](https://github.com/openGemini/openGemini/blob/v1.5.3/config/openGemini.conf#L618) · [#1007](https://github.com/openGemini/openGemini/pull/1007)
- **新增 HTTP 存活探针。** 向 `ts-meta` 或 `ts-store` 的 HTTP 端口发送 `GET /ping` 或 `HEAD /ping` 请求，服务会返回 `204 No Content`。[#1010](https://github.com/openGemini/openGemini/pull/1010)
- **修复元数据服务关闭时可能卡住的问题。** `ts-meta` 关闭时会先等待正在处理的主节点切换完成，再停止相关管理组件。[#1012](https://github.com/openGemini/openGemini/pull/1012)

## 查询与写入修复

- `SELECT INTO` 写入失败时会返回错误，避免 `ts-sql` 进程崩溃。`EXPLAIN ANALYZE` 也支持 `SELECT INTO`。[#973](https://github.com/openGemini/openGemini/pull/973) · [#948](https://github.com/openGemini/openGemini/pull/948)
- 数据订阅向目标端转发写入请求时，会保留原请求的时间戳精度。[#964](https://github.com/openGemini/openGemini/pull/964)

## 构建与下载

源码构建使用 Go 1.26.10。`ts_udf` 包需要 Python 3.10 或更高版本。[Go 工具链更新](https://github.com/openGemini/openGemini/pull/998) · [Python 依赖更新](https://github.com/openGemini/openGemini/pull/979)

Linux 和 macOS 提供 amd64、arm64 安装包，Windows 提供 amd64 安装包。下载后可使用 `checksums.txt` 核对 SHA-256 校验值。在 amd64 或 arm64 的 Linux 环境中，可运行 `docker pull opengeminidb/opengemini-server:1.5.3` 获取镜像。[安装包与校验文件](https://github.com/openGemini/openGemini/releases/tag/v1.5.3) · [Docker 镜像](https://hub.docker.com/r/opengeminidb/opengemini-server/tags?name=1.5.3)
