# Runink BARN (Rust)

BARN stores application data as immutable, versioned files on an
S3-compatible object store, with the coordination kept to one atomic create
per commit. There is no database process: a table is a set of Avro data files
plus a JSON commit log.

This repository is the home of the **Rust** side of BARN: connectors that link
it to the search and observability tools operators already run.

Licence: Apache-2.0. Status: pre-1.0; APIs may change in minor releases until
1.0.

## Where things live

| | Go | Rust |
|---|---|---|
| Engine | [`github.com/org-runink/runi/barn`](https://pkg.go.dev/github.com/org-runink/runi/barn) | [`runi-barn`](https://crates.io/crates/runi-barn) on crates.io |
| OpenSearch connector | `github.com/org-runink/runi/barn/opensearch` | [`runi-barn-opensearch`](rust/crates/runi-barn-opensearch) |
| OpenTelemetry connector | `github.com/org-runink/runi/barn/otel` | [`runi-barn-otel`](rust/crates/runi-barn-otel) |

The Go engine and both Go connectors are in the
[`runi`](https://github.com/org-runink/runi) repository. This repository holds
the Rust connectors.

## The Rust connectors

| Crate | What it does |
|---|---|
| `runi-barn-opensearch` | Indexes a table's change feed into OpenSearch through the `_bulk` API, with idempotent replays (external versions), partial-failure reports and retry with backoff. |
| `runi-barn-otel` | OpenTelemetry traces and metrics: a `Store` wrapper that counts and times every object-store call and every lost commit race, plus spans around table operations. |

```toml
[dependencies]
runi-barn-opensearch = "0.1"
runi-barn-otel = "0.1"
```

Details, build commands and what is and is not tested are in
[`rust/README.md`](rust/README.md).

## Contributing

Contributions are welcome; read [CONTRIBUTING.md](CONTRIBUTING.md). A connector
that needs a heavy dependency belongs in its own crate, so that people who do
not use it never build it.

## Licence and trademarks

Apache-2.0 (see `LICENSE` and `NOTICE`). The names "Runink" and "Runink BARN"
are trademarks of their owner; the licence does not grant trademark rights.
