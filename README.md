# Runink BARN

BARN stores application data as immutable, versioned files on an
S3-compatible object store, with the coordination kept to one atomic create
per commit. There is no database process: a table is a set of Avro data files
plus a JSON commit log. This repository holds the **connectors** that link BARN
to the observability and search tools operators already run.

Licence: Apache-2.0. Status: pre-1.0; connector APIs may change in minor
releases until 1.0.

## Where the engine lives

| | Engine | Connectors (this repository) |
|---|---|---|
| Go | [`github.com/org-runink/runi/barn`](https://pkg.go.dev/github.com/org-runink/runi/barn) | [`opensearch`](opensearch), [`otel`](otel) |
| Rust | [`runi-barn`](https://crates.io/crates/runi-barn) on crates.io | [`rust/`](rust) |

## Connectors

| Connector | What it does |
|---|---|
| **OpenSearch** | Tails a table's change feed and keeps an OpenSearch (or Elasticsearch-compatible) index in step with it through the `_bulk` API. Replays are idempotent: each document carries an external version derived from its commit position. Retries 429, 502, 503 and 504 with backoff, fails a batch rather than skipping a rejected document, and keeps its cursor in a BARN table. |
| **OpenTelemetry** | Wraps the object store and the table to emit traces and metrics: one span per store request and table operation (the table span is the parent of the store spans it causes), request counts and durations, bytes written, and a counter of commit conflicts, which is how BARN's optimistic concurrency shows up under load. Uses the OpenTelemetry API only; you choose the SDK and exporter. |

### Go

```sh
go get github.com/org-runink/barn/opensearch   # standard library plus the engine
go get github.com/org-runink/barn/otel         # adds the OpenTelemetry API
```

The two are separate Go modules so that using the OpenSearch connector does not
add the OpenTelemetry dependency tree. Both need Go 1.24 or newer. See the
runnable examples on pkg.go.dev.

```go
ix, _ := opensearch.New(opensearch.Config{
    Endpoints: []string{"https://search.example:9200"},
    Index:     "orders",
})
cur := opensearch.TableCursor{Table: stateTable, Key: "opensearch/orders"}
err := ix.Run(ctx, ordersTable, "", cur, 5*time.Second, nil)
```

```go
st, _ := barnotel.WrapStore(objectStore)      // every store request, and commit conflicts
raw, _ := barn.Open(st, "acme", "orders")
orders, _ := barnotel.WrapTable(raw)          // Put, Get, Scan, Compact, Vacuum...
```

Object keys (which contain tenant and table names) and row keys are **not**
recorded in spans unless you opt in with `WithObjectKeys` and `WithRowKeys`.

### Rust

See [`rust/README.md`](rust/README.md).

## Contributing

Contributions are welcome; read [CONTRIBUTING.md](CONTRIBUTING.md). The
connectors are deliberately small. A connector that needs a heavy dependency
belongs in its own module or crate, so that the ones who do not use it never
build it.

## Licence and trademarks

Apache-2.0 (see `LICENSE` and `NOTICE`). The names "Runink" and "Runink BARN"
are trademarks of their owner; the licence does not grant trademark rights.
