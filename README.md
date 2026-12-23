# search

Pure-Lin unified search client for **Meilisearch v1** and **Elasticsearch / OpenSearch 8.x**, featuring Sans-IO request/response codecs, strict index/ID traversal guards, bounded JSON parsing, and connection pooling via `grove.http`.

## Features

- Unified `SearchClient` covering both `SearchBackend.Meilisearch` (v1) and `SearchBackend.Elasticsearch` (Elasticsearch / OpenSearch 8.x):
  - `CreateIndex` / `CreateIndexWithPrimaryKey` / `DeleteIndex`
  - `IndexDocs` / `Bulk` (JSON array batch for Meilisearch, NDJSON `_bulk` with partial-error inspection for Elasticsearch)
  - `Search` / `GetDoc` / `DeleteDoc` / `Close`
- **Sans-IO core** (`errors.lin`, `types.lin`, `meilisearch.lin`, `elasticsearch.lin`) isolated from the `@file:When(BuildTarget.HAS_NET)` HTTP client (`client.lin`).
- **Security by default**:
  - `baseUrl` accepts only `http://` or `https://` with a non-empty host (rejects `file://`, `javascript:`, `data:`, embedded userinfo, query/fragment, backslashes, and control bytes).
  - `apiKey`, `basicUser`, and `basicPass` reject `\r`, `\n`, and `\0` (`:` is also rejected in `basicUser`).
  - `index` and `id` reject empty strings, `.`, `..`, `/`, `\`, `?`, `#`, `\r`, `\n`, `\0`, and control bytes (`index` also rejects whitespace; max 255B for `index`, 512B for `id`).
  - Percent-encodes path segments after validation.
  - Rejects unescaped `\r`, `\n`, and `\0` inside JSON string literals when encoding Elasticsearch NDJSON `_bulk` payloads.
  - Disables HTTP redirects to prevent auth header leaks and redirect-based SSRF.
  - Maps HTTP `401` / `403` to `SearchErrorKind.Auth`, `404` to `SearchErrorKind.NotFound`, and enforces `maxResponseBytes`.
  - Parses JSON with duplicate-key rejection and a bounded nesting depth (`64`).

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

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2 (aarch64-macos)`:

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| --- | --- | --- | --- | --- | --- |
| `BenchBuildMeiliQuery` | 7.6 us | 8.9 us | - | 153 B | 2 |
| `BenchParseMeiliHits100` | 4.6 ms | 4.8 ms | 1.7 MB/s | 108.3 KB | 709 |
| `BenchBuildEsBulk100` | 237.3 us | 276.8 us | 38.9 MB/s | 10.1 KB | 4 |
| `BenchParseEsHits100` | 6.2 ms | 9.1 ms | 1.6 MB/s | 172.7 KB | 1021 |

## Known Limitations

- Covers the high-frequency CRUD, search, and bulk indexing subset only; does not include the full Elasticsearch aggregation DSL or index template management.
- `Bulk` accepts a `List[String]` of JSON documents for uniform cross-backend usage; custom mixed delete/update NDJSON action batches are not exposed in `0.1.0`.
- Does not include an embedded inverted-index engine.
- `src/client.lin` is gated behind `@file:When(BuildTarget.HAS_NET)`; non-network targets (`wasm32`/`js`) compile only the Sans-IO types and codecs.

## License

Apache-2.0 — see [LICENSE](LICENSE). Official toolchain: [linlang-dev/lin](https://github.com/linlang-dev/lin).
