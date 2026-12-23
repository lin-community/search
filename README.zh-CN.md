# search

纯 Lin 统一搜索引擎客户端，同时支持 **Meilisearch v1** 与 **Elasticsearch / OpenSearch 8.x**。底层基于 `grove.http` 提供连接池与超时控制，核心编解码采用 Sans-IO 分层，并默认开启严格的索引/ID 防穿越校验与有界 JSON 解析。

## 特性

- 统一的 `SearchClient` 接口，覆盖 `SearchBackend.Meilisearch`（v1）与 `SearchBackend.Elasticsearch`（Elasticsearch / OpenSearch 8.x）：
  - `CreateIndex` / `CreateIndexWithPrimaryKey` / `DeleteIndex`
  - `IndexDocs` / `Bulk`（Meilisearch 发送 JSON 数组批量写入；Elasticsearch 发送 NDJSON `_bulk` 并检查部分失败项 `errors: true`）
  - `Search` / `GetDoc` / `DeleteDoc` / `Close`
- **Sans-IO 分层**：`errors.lin`、`types.lin`、`meilisearch.lin`、`elasticsearch.lin` 为零网络依赖的纯核心，HTTP 传输层隔离在 `@file:When(BuildTarget.HAS_NET)` 的 `client.lin` 中。
- **默认安全约束**：
  - `baseUrl` 仅允许 `http://` 与 `https://` 且必须包含主机名，拒绝 `file://`、`javascript:`、`data:`、内嵌 `user:pass@`、`?`/`#`/`\` 及控制字节。
  - `apiKey`、`basicUser`、`basicPass` 严拒 `\r`、`\n`、`\0`（`basicUser` 同时拒绝 `:`）。
  - `index` 与 `id` 严拒空串、`.`、`..`、`/`、`\`、`?`、`#`、`\r`、`\n`、`\0` 与控制字节（`index` 额外拒绝空格；长度上限分别为 255B / 512B）。
  - 校验通过后对路径段做百分比编码，彻底阻断路径穿越与双编码风险。
  - Elasticsearch NDJSON `_bulk` 编码会剔除字符串字面量外的 `\r`/`\n`，并拒绝字符串内未转义的 `\r`/`\n`/`\0` 防 NDJSON 注入。
  - 默认关闭 HTTP 自动重定向（`followRedirects: false`），避免认证头泄漏或重定向 SSRF。
  - 统一映射 HTTP `401`/`403` → `SearchErrorKind.Auth`，`404` → `SearchErrorKind.NotFound`，并严格执行 `maxResponseBytes` 上限。
  - JSON 响应解析关闭重复键并限制最大嵌套深度为 `64`。

## 快速开始

```lin
import search

let client = try search.SearchClient.New(search.SearchConfig{
	backend: .Elasticsearch
	baseUrl: "http://127.0.0.1:9200"
	basicUser: "elastic"
	basicPass: "changeme"
	timeoutMs: 10000
	maxResponseBytes: 16777216
})
defer {
	client.Close()
}

try client.CreateIndex("articles")
try client.Bulk("articles", ["{\"title\":\"Lin 搜索客户端\"}"])

let res = try client.Search("articles", search.SearchQuery{
	query: "Lin"
	limit: 20
	offset: 0
})
for hit in res.hits {
	println(hit.id + " => " + hit.sourceJson)
}
```

## 公开契约

- `SearchErrorKind`：`InvalidIndex`、`InvalidId`、`Http`、`Auth`、`NotFound`、`Parse`、`LimitExceeded`、`Timeout`、`Io`
- `SearchError`：`{ kind: SearchErrorKind; status: I64 = 0; message: String }`
- `SearchBackend`：`Meilisearch`、`Elasticsearch`
- `SearchConfig`：`{ backend, baseUrl, apiKey, basicUser, basicPass, timeoutMs = 10000, maxResponseBytes = 16777216 }`
- `SearchQuery`：`{ query, limit = 20, offset = 0, filter = "", sort = [] }`
- `SearchHit`：`{ id, score = 0.0, sourceJson }`
- `SearchResult`：`{ hits, total = 0, tookMs = 0 }`
- `SearchClient`：`New`、`CreateIndex`、`CreateIndexWithPrimaryKey`、`DeleteIndex`、`IndexDocs`、`Bulk`、`Search`、`GetDoc`、`DeleteDoc`、`Close`

## Performance Baselines

使用 `lin bench . --samples 5 --time 200ms` 在 `lin 0.20.2 (aarch64-macos)` 实测：

| 基准用例 | 中位数 | 均值 | 吞吐 | B/op | allocs/op |
| --- | --- | --- | --- | --- | --- |
| `BenchBuildMeiliQuery` | 7.6 us | 8.9 us | - | 153 B | 2 |
| `BenchParseMeiliHits100` | 4.6 ms | 4.8 ms | 1.7 MB/s | 108.3 KB | 709 |
| `BenchBuildEsBulk100` | 237.3 us | 276.8 us | 38.9 MB/s | 10.1 KB | 4 |
| `BenchParseEsHits100` | 6.2 ms | 9.1 ms | 1.6 MB/s | 172.7 KB | 1021 |

## Known Limitations

- 仅覆盖高频 CRUD、检索与批量写入子集，不包含完整的 Elasticsearch 聚合 DSL 与 Index Template 管理。
- `Bulk` 接收统一跨后端的 `List[String]` 文档 JSON 列表，`0.1.0` 暂不暴露混合 delete/update 动作的原生 NDJSON 编排接口。
- 不内置倒排索引引擎。
- `src/client.lin` 受 `@file:When(BuildTarget.HAS_NET)` 约束，无网络目标（`wasm32`/`js`）仅编译 Sans-IO 类型与编解码核。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。官方语言仓库：[linlang-dev/lin](https://github.com/linlang-dev/lin)。
