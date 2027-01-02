# search

[English](README.md) | 简体中文

纯 Lin 统一搜索引擎客户端，同时支持 **Meilisearch v1** 与 **Elasticsearch / OpenSearch 8.x**。底层基于 `grove.http` 提供连接池与超时控制，核心编解码采用 Sans-IO 分层，提供聚合、高亮、映射、混合批量操作与分面检索辅助，并默认开启严格的索引/ID 防穿越校验与有界 JSON 解析。要求 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 特性

- 统一的 `SearchClient` 接口，覆盖 `SearchBackend.Meilisearch`（v1）与 `SearchBackend.Elasticsearch`（Elasticsearch / OpenSearch 8.x）：
  - `CreateIndex` / `CreateIndexWithPrimaryKey` / `DeleteIndex`
  - `IndexDocs` / `Bulk`（Meilisearch 发送 JSON 数组批量写入；Elasticsearch 发送 NDJSON `_bulk` 并检查部分失败项 `errors: true`）
  - `Search` / `GetDoc` / `DeleteDoc` / `Close`
- **Elasticsearch 扩展（`src/es_ext.lin`、`src/es_mapping_bulk.lin`）**：指标与分桶聚合（`Terms`、`Avg`、`Sum`、`Min`、`Max`、`Cardinality`、`DateHistogram` 及嵌套 `WithSubAgg`）、`EsHighlightSpec`、索引映射（`EsIndexMapping` / `EsFieldMapping` / `BuildEsMappingBody`）以及混合 `Index`/`Create`/`Update`/`Delete` NDJSON 批量编解码（`BuildEsMixedBulkBody`、`ParseEsBulkResponse`）。
- **Meilisearch 扩展（`src/meili_ext.lin`）**：分面检索与高亮查询/响应解析辅助（`MeiliFacetQuery`、`MeiliFacetResult`、`BuildMeiliFacetQueryBody`、`ParseMeiliFacetResponse`）。
- **零 DOM 流式 JSON 扫描器（`src/json_scan.lin`、`src/json_decode.lin`、`src/json_skip.lin`、`src/meili_scan.lin`、`src/es_scan.lin`）**：`@NoGC` 64 位 SWAR 单趟 RFC 8259 解析核，结合单趟精确 Clinger 小数分值解析，支撑 `ParseMeiliSearchResponse`、`ParseEsSearchResponse` 及可复用缓冲的 `ParseMeiliSearchResponseInto` / `ParseEsSearchResponseInto`——无需构造 `json.Value` DOM 树或二次 `Stringify()`，同时在每一层严格执行 `maxDepth = 64` 与重复键拒绝。
- **单趟扩展解析与缓冲复用**：`ParseEsSearchResponseWithExt` 与 `ParseMeiliFacetResponse` 消除重复 JSON 解析；新增 `BuildMeiliQueryBodyInto`、`BuildEsQueryBodyInto` 与 `BuildEsBulkBodyInto` 支持复用 `StringBuilder`。
- **Sans-IO 分层**：`errors.lin`、`types.lin`、`json_scan.lin`、`json_decode.lin`、`json_skip.lin`、`meili_scan.lin`、`es_scan.lin`、`meilisearch.lin`、`elasticsearch.lin`、`es_ext.lin`、`es_mapping_bulk.lin`、`meili_ext.lin` 为零网络依赖的纯核心，HTTP 传输层隔离在 `@file:When(BuildTarget.HAS_NET)` 的 `client.lin` 中。
- **默认安全约束**：
  - `baseUrl` 仅允许 `http://` 与 `https://` 且必须包含主机名，拒绝 `file://`、`javascript:`、`data:`、内嵌 `user:pass@`、`?`/`#`/`\` 及控制字节。
  - `apiKey`、`basicUser`、`basicPass` 严拒 `\r`、`\n`、`\0`（`basicUser` 同时拒绝 `:`）。
  - `index` 与 `id` 严拒空串、`.`、`..`、`/`、`\`、`?`、`#`、`\r`、`\n`、`\0` 与控制字节（`index` 额外拒绝空格；长度上限分别为 255B / 512B）。
  - 校验通过后对路径段做百分比编码，彻底阻断路径穿越与双编码风险。
  - Elasticsearch NDJSON `_bulk` 编码会剔除字符串字面量外的 `\r`/`\n`，并拒绝字符串内未转义的 `\r`/`\n`/`\0` 防 NDJSON 注入。
  - 默认关闭 HTTP 自动重定向（`followRedirects: false`），避免认证头泄漏或重定向 SSRF。
  - 统一映射 HTTP `401`/`403` → `SearchErrorKind.Auth`，`404` → `SearchErrorKind.NotFound`，并严格执行 `maxResponseBytes` 上限。
  - JSON 响应解析关闭重复键并限制最大嵌套深度为 `64`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/search" = "0.1.6"
```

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
- Elasticsearch 扩展：`EsAggKind`、`EsAggSpec`（`EsAggTerms`、`EsAggAvg`、`EsAggSum`、`EsAggMin`、`EsAggMax`、`EsAggCardinality`、`EsAggDateHistogram`、`WithSubAgg`）、`EsAggBucket`、`EsAggResult`、`EsHighlightSpec`、`EsSearchExtResult`、`EsFieldMapping`、`EsIndexMapping`、`EsBulkOpKind`、`EsBulkOp`、`EsBulkItemResult`、`EsBulkResponse`、`BuildEsSearchRequestWithExt`、`ParseEsAggregations`、`ParseEsSearchResponseWithExt`、`BuildEsMappingBody`、`BuildEsMixedBulkBody`、`ParseEsBulkResponse`
- Meilisearch 扩展：`MeiliFacetQuery`、`MeiliFacetResult`、`BuildMeiliFacetQueryBody`、`ParseMeiliFacetResponse`

## 性能基准

测于 Apple Silicon（`aarch64-macos`）、Lin `0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`（对比 `0.1.5` 基线与 `0.1.6` 模块化 SWAR + 单趟分值解析优化）：

| 基准用例 | `0.1.5` 基线 | `0.1.6` 优化后 | 变化 | 吞吐 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchBuildMeiliQuery` | 569.1 ns | **550.3 ns** | **-3.3%** | - | 153 B | 2 |
| `BenchBuildEsBulk100` | 16.8 us | **15.2 us** | **-9.3%** | **606.2 MB/s** | 10.1 KB | 4 |
| `BenchParseMeiliHits100` | 65.1 us | **60.9 us** | **-6.5%** | **128.8 MB/s** | **15.9 KB**（原 20.5 KB） | **202**（原 207） |
| `BenchParseMeiliHits100Into` | 63.2 us | **59.7 us** | **-5.6%** | **131.4 MB/s** | 10.9 KB | 202 |
| `BenchParseEsHits100` | 79.0 us | **75.9 us** | **-3.9%** | **135.0 MB/s** | **14.2 KB**（原 17.6 KB） | **199**（原 208） |
| `BenchParseEsHits100Into` | 77.4 us | **73.7 us** | **-4.9%** | **139.1 MB/s** | **7.7 KB** | **197** |

## Known Limitations

- `SearchClient.Bulk` 接收统一跨后端的 `List[String]` 文档 JSON 列表；如需混合 `index`/`create`/`update`/`delete` 的 Elasticsearch `_bulk` 批次，请使用 Sans-IO `BuildEsMixedBulkBody` 与 `ParseEsBulkResponse`。
- 不内置倒排索引引擎，不包含完整的 Elasticsearch Index Template 管理。
- `src/client.lin` 受 `@file:When(BuildTarget.HAS_NET)` 约束，无网络目标（`wasm32`/`js`）仅编译 Sans-IO 类型与编解码核。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。官方语言仓库：[linlang-dev/lin](https://github.com/linlang-dev/lin)。
