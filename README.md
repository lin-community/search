# search

English | [简体中文](README.zh-CN.md)

Pure-Lin unified search client for **Meilisearch v1** and **Elasticsearch / OpenSearch 8.x**, featuring Sans-IO request/response codecs, aggregations, highlighting, mapping/mixed-bulk helpers, facets, strict index/ID traversal guards, bounded JSON parsing, and connection pooling via `grove.http`. Requires [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Features

- Unified `SearchClient` covering both `SearchBackend.Meilisearch` (v1) and `SearchBackend.Elasticsearch` (Elasticsearch / OpenSearch 8.x):
  - `CreateIndex` / `CreateIndexWithPrimaryKey` / `DeleteIndex`
  - `IndexDocs` / `Bulk` (JSON array batch for Meilisearch, NDJSON `_bulk` with partial-error inspection for Elasticsearch)
  - `Search` / `GetDoc` / `DeleteDoc` / `Close`
- **Elasticsearch Extensions (`src/es_ext.lin`, `src/es_mapping_bulk.lin`)**: metric/bucket aggregations (`Terms`, `Avg`, `Sum`, `Min`, `Max`, `Cardinality`, `DateHistogram`, nested `WithSubAgg`), `EsHighlightSpec`, `EsIndexMapping`/`EsFieldMapping` (`BuildEsMappingBody`), and mixed `Index`/`Create`/`Update`/`Delete` NDJSON bulk encoding/parsing (`BuildEsMixedBulkBody`, `ParseEsBulkResponse`).
- **Meilisearch Extensions (`src/meili_ext.lin`)**: faceted search and highlight query/response helpers (`MeiliFacetQuery`, `MeiliFacetResult`, `BuildMeiliFacetQueryBody`, `ParseMeiliFacetResponse`).
- **Zero-DOM streaming JSON scanner (`src/json_scan.lin`, `src/json_decode.lin`, `src/json_skip.lin`, `src/meili_scan.lin`, `src/es_scan.lin`)**: `@NoGC` 64-bit SWAR single-pass RFC 8259 parser with exact Clinger decimal score scanning for `ParseMeiliSearchResponse`, `ParseEsSearchResponse`, and reusable-buffer `ParseMeiliSearchResponseInto` / `ParseEsSearchResponseInto` — extracts hit IDs, scores, and raw `_source` slices directly without materializing `json.Value` DOM trees or re-stringifying hit payloads, while preserving strict `maxDepth = 64` and duplicate-key rejection at every nesting level.
- **Single-pass extended codecs**: `ParseEsSearchResponseWithExt` and `ParseMeiliFacetResponse` parse the JSON document once instead of twice; `BuildMeiliQueryBodyInto`, `BuildEsQueryBodyInto`, and `BuildEsBulkBodyInto` support caller-reused `StringBuilder` buffers.
- **Sans-IO core** (`errors.lin`, `types.lin`, `json_scan.lin`, `json_decode.lin`, `json_skip.lin`, `meili_scan.lin`, `es_scan.lin`, `meilisearch.lin`, `elasticsearch.lin`, `es_ext.lin`, `es_mapping_bulk.lin`, `meili_ext.lin`) isolated from the `@file:When(BuildTarget.HAS_NET)` HTTP client (`client.lin`).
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
"lin-community/search" = "0.1.6"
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

Measured on Apple Silicon (`aarch64-macos`), Lin `0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .` (`0.1.5` baseline vs `0.1.6` optimized modular SWAR + single-pass score scanner):

| Benchmark | `0.1.5` Baseline | `0.1.6` After | Delta | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchBuildMeiliQuery` | 569.1 ns | **550.3 ns** | **-3.3%** | - | 153 B | 2 |
| `BenchBuildEsBulk100` | 16.8 us | **15.2 us** | **-9.3%** | **606.2 MB/s** | 10.1 KB | 4 |
| `BenchParseMeiliHits100` | 65.1 us | **60.9 us** | **-6.5%** | **128.8 MB/s** | **15.9 KB** (was 20.5 KB) | **202** (was 207) |
| `BenchParseMeiliHits100Into` | 63.2 us | **59.7 us** | **-5.6%** | **131.4 MB/s** | 10.9 KB | 202 |
| `BenchParseEsHits100` | 79.0 us | **75.9 us** | **-3.9%** | **135.0 MB/s** | **14.2 KB** (was 17.6 KB) | **199** (was 208) |
| `BenchParseEsHits100Into` | 77.4 us | **73.7 us** | **-4.9%** | **139.1 MB/s** | **7.7 KB** | **197** |

## Known Limitations

- `SearchClient.Bulk` accepts a uniform `List[String]` of JSON documents; for mixed `index`/`create`/`update`/`delete` Elasticsearch `_bulk` batches, use the Sans-IO `BuildEsMixedBulkBody` and `ParseEsBulkResponse` helpers.
- Does not include an embedded inverted-index engine or full Elasticsearch index template management.
- `src/client.lin` is gated behind `@file:When(BuildTarget.HAS_NET)`; non-network targets (`wasm32`/`js`) compile only the Sans-IO types and codecs.

## License

Apache-2.0 — see [LICENSE](LICENSE). Official toolchain: [linlang-dev/lin](https://github.com/linlang-dev/lin).
