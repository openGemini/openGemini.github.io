---
title: Release notes (v1.5.3)
order: 9
---

Released December 2, 2026.

## Ingestion and operations

- **Graphite plaintext ingestion.** Configure one `[[graphite]]` section per listener on `ts-sql` or `ts-server`. Each listener accepts TCP or UDP and writes to its configured database. Graphite listeners are disabled by default. [Configuration example](https://github.com/openGemini/openGemini/blob/v1.5.3/config/openGemini.conf#L618) · [#1007](https://github.com/openGemini/openGemini/pull/1007)
- **HTTP liveness probes.** `ts-meta` and `ts-store` return `204 No Content` for `GET /ping` and `HEAD /ping` on their HTTP listeners. [#1010](https://github.com/openGemini/openGemini/pull/1010)
- **Metadata shutdown.** `ts-meta` waits for in-flight leadership changes before stopping its managers. This fixes a shutdown hang during a leadership transition. [#1012](https://github.com/openGemini/openGemini/pull/1012)

## Query and write fixes

- `SELECT INTO` now reports a write failure without crashing `ts-sql`. `EXPLAIN ANALYZE` also supports `SELECT INTO`. [#973](https://github.com/openGemini/openGemini/pull/973) · [#948](https://github.com/openGemini/openGemini/pull/948)
- Subscriptions preserve the incoming timestamp precision when forwarding writes. [#964](https://github.com/openGemini/openGemini/pull/964)

## Build and downloads

Source builds use Go 1.26.10. The `ts_udf` package requires Python 3.10 or later. [Go toolchain update](https://github.com/openGemini/openGemini/pull/998) · [Python update](https://github.com/openGemini/openGemini/pull/979)

Download the archive for Linux or macOS (amd64 and arm64), or Windows (amd64). Verify its SHA-256 digest against `checksums.txt`. For Linux containers, use `docker pull opengeminidb/opengemini-server:1.5.3` on amd64 or arm64. [Release downloads and checksums](https://github.com/openGemini/openGemini/releases/tag/v1.5.3) · [Docker image](https://hub.docker.com/r/opengeminidb/opengemini-server/tags?name=1.5.3)
