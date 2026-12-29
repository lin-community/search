# search

English | [简体中文](README.zh-CN.md)

Pure-Lin unified search client for **Meilisearch v1** and **Elasticsearch / OpenSearch 8.x**, featuring Sans-IO request/response codecs, aggregations, highlighting, mapping/mixed-bulk helpers, facets, strict index/ID traversal guards, bounded JSON parsing, and connection pooling via `grove.http`. Requires [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Features

- Unified `SearchClient` covering both `SearchBackend.Meilisearch` (v1) and `SearchBackend.Elasticsearch` (Elasticsearch / OpenSearch 8.x):
  - `CreateIndex` / `CreateIndexWithPrimaryKey` / `DeleteIndex`
  - `IndexDocs` / `Bulk` (JSON array batch for Meilisearch, NDJSON `_bulk` with partial-error inspection for Elasticsearch)
  - `Search` / `GetDoc` / `DeleteDoc` / `Close`
- **Elasticsearch Extensions (`src/es_ext.lin`)**: metric/bucket aggregations (`Terms`, `Avg`, `Sum`, `Min`, `Max`, `Cardinality`, `DateHistogram`, nested `WithSubAgg`), `EsHighlightSpec`, `EsIndexMapping`/`EsFieldMapping` (`BuildEsMappingBody`), and mixed `Index`/`Create`/`Update`/`Delete` NDJSON bulk encoding/parsing (`BuildEsMixedBulkBody`, `ParseEsBulkResponse`).
- **Meilisearch Extensions (`src/meili_ext.lin`)**: faceted search and highlight query/response helpers (`MeiliFacetQuery`, `MeiliFacetResult`, `BuildMeiliFacetQueryBody`, `ParseMeiliFacetResponse`).
- **Zero-DOM streaming JSON scanner (`src/json_scan.lin`)**: `@NoGC` 64-bit SWAR single-pass RFC 8259 parser for `ParseMeiliSearchResponse`, `ParseEsSearchResponse`, and reusable-buffer `ParseMeiliSearchResponseInto` / `ParseEsSearchResponseInto` — extracts hit IDs, scores, and raw `_source` slices directly without materializing `json.Value` DOM trees or re-stringifying hit payloads, while preserving strict `maxDepth = 64` and duplicate-key rejection at every nesting level.
- **Single-pass extended codecs**: `ParseEsSearchResponseWithExt` and `ParseMeiliFacetResponse` parse the JSON document once instead of twice; `BuildMeiliQueryBodyInto`, `BuildEsQueryBodyInto`, and `BuildEsBulkBodyInto` support caller-reused `StringBuilder` buffers.
- **Sans-IO core** (`errors.lin`, `types.lin`, `json_scan.lin`, `meilisearch.lin`, `elasticsearch.lin`, `es_ext.lin`, `meili_ext.lin`) isolated from the `@file:When(BuildTarget.HAS_NET)` HTTP client (`client.lin`).
- **Security by default**:
  - `baseUrl` accepts only `http://` or `https://` with a non-empty host (rejects `file://`, `javascript:`, `data:`, embedded userinfo, query/fragment, backslashes, and control bytes).
  - `apiKey`, `basicUser`, and `basicPass` reject `\r`, `\n`, and `\0` (`:` is also rejected in `basicUser`).
  - `index` and `id` reject empty strings, `.`, `..`, `/`, `\`, `?`, `#`, `\r`, `\n`, `\0`, and control bytes (`index` also rejects whitespace; max 255B for `index`, 512B for `id`).
  - Percent-encodes path segments after validation.
  - Rejects unescaped `\r`, `\n`, and `\0` inside JSON string literals when encoding Elasticsearch NDJSON `_bulk` payloads.
  - Disables HTTP redirects to prevent auth header leaks and redirect-based SSRF.
  - Maps HTTP `401` / `403` to `SearchErrorKind.Auth`, `404` to `SearchErrorKind.NotFound`, and enforces `maxResponseBytes`.
  - Parses JSON with duplicate-key rejection and a bounded nesting depth (`64`).

## Installation

Add `lin-community/search` to your `lin.toml`:

```toml
[dependencies]
"lin-community/search" = "0.1.4"
```

## Quick Start

```lin
import search

let client = try search.SearchClient.New(search.SearchConfig{
	backend: .Meilisearch
	baseUrl: "http://127.0.0.1:7700"
	apiKey: "your-master-key"
	timeoutMs: 10000
	maxResponseBytes: 16777216
})
defer {
	client.Close()
}

try client.CreateIndex("books")
try client.IndexDocs("books", ["{\"id\":\"1\",\"title\":\"Programming in Lin\"}"])

let res = try client.Search("books", search.SearchQuery{
	query: "lin"
	limit: 20
	offset: 0
})
for hit in res.hits {
	println(hit.id + " => " + hit.sourceJson)
}
```

## Public Contract

- `SearchErrorKind`: `InvalidIndex`, `InvalidId`, `Http`, `Auth`, `NotFound`, `Parse`, `LimitExceeded`, `Timeout`, `Io`
- `SearchError`: `{ kind: SearchErrorKind; status: I64 = 0; message: String }`
- `SearchBackend`: `Meilisearch`, `Elasticsearch`
- `SearchConfig`: `{ backend, baseUrl, apiKey, basicUser, basicPass, timeoutMs = 10000, maxResponseBytes = 16777216 }`
- `SearchQuery`: `{ query, limit = 20, offset = 0, filter = "", sort = [] }`
- `SearchHit`: `{ id, score = 0.0, sourceJson }`
- `SearchResult`: `{ hits, total = 0, tookMs = 0 }`
- `SearchClient`: `New`, `CreateIndex`, `CreateIndexWithPrimaryKey`, `DeleteIndex`, `IndexDocs`, `Bulk`, `Search`, `GetDoc`, `DeleteDoc`, `Close`
- Elasticsearch extensions: `EsAggKind`, `EsAggSpec` (`EsAggTerms`, `EsAggAvg`, `EsAggSum`, `EsAggMin`, `EsAggMax`, `EsAggCardinality`, `EsAggDateHistogram`, `WithSubAgg`), `EsAggBucket`, `EsAggResult`, `EsHighlightSpec`, `EsSearchExtResult`, `EsFieldMapping`, `EsIndexMapping`, `EsBulkOpKind`, `EsBulkOp`, `EsBulkItemResult`, `EsBulkResponse`, `BuildEsSearchRequestWithExt`, `ParseEsAggregations`, `ParseEsSearchResponseWithExt`, `BuildEsMappingBody`, `BuildEsMixedBulkBody`, `ParseEsBulkResponse`
- Meilisearch extensions: `MeiliFacetQuery`, `MeiliFacetResult`, `BuildMeiliFacetQueryBody`, `ParseMeiliFacetResponse`

## Performance Benchmarks

Measured on Apple M6 (`aarch64-macos`), Lin `0.22.0-rc.1`, `lin bench . --samples 5 --time 200ms` (`0.1.3` DOM+`Stringify` baseline vs `0.1.4` zero-DOM `@NoGC` SWAR streaming parser):

| Benchmark | `0.1.3` Baseline | `0.1.4` After | Speedup | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchBuildMeiliQuery` | 513.8 ns | 572.2 ns | 0.90× | - | 153 B | 2 |
| `BenchBuildEsBulk100` | 19.2 us | **15.4 us** | **1.25×** | **598.7 MB/s** | 10.1 KB | 4 |
| `BenchParseMeiliHits100` | 332.4 us | **67.7 us** | **4.91×** | **115.9 MB/s** | 20.5 KB (was 108.7 KB) | 206 (was 713) |
| `BenchParseMeiliHits100Into` | 332.4 us | **65.6 us** | **5.07×** | **119.6 MB/s** | **10.9 KB** | **201** |
| `BenchParseEsHits100` | 418.6 us | **82.2 us** | **5.09×** | **124.6 MB/s** | 17.5 KB (was 173.2 KB) | 207 (was 1024) |
| `BenchParseEsHits100Into` | 418.6 us | **79.3 us** | **5.28×** | **129.3 MB/s** | **7.9 KB** | **201** |

## Known Limitations

- `SearchClient.Bulk` accepts a uniform `List[String]` of JSON documents; for mixed `index`/`create`/`update`/`delete` Elasticsearch `_bulk` batches, use the Sans-IO `BuildEsMixedBulkBody` and `ParseEsBulkResponse` helpers.
- Does not include an embedded inverted-index engine or full Elasticsearch index template management.
- `src/client.lin` is gated behind `@file:When(BuildTarget.HAS_NET)`; non-network targets (`wasm32`/`js`) compile only the Sans-IO types and codecs.

## License

Apache-2.0 — see [LICENSE](LICENSE). Official toolchain: [linlang-dev/lin](https://github.com/linlang-dev/lin).
