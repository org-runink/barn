<p align="center">
  <img src="https://raw.githubusercontent.com/org-runink/barn/main/assets/runink-barn-logo.png" width="150" alt="The BARN mascot: Arlo sitting on a stack of servers">
</p>

<h1 align="center">Runink BARN</h1>

<p align="center"><strong>Sealed, versioned tables on any object store. No database process.</strong></p>

<p align="center">
  <a href="https://docs.runink.org/barn/">Documentation</a> ·
  <a href="LICENSE">Apache-2.0</a>
</p>

---

BARN stores application data as immutable, versioned files on an S3-compatible
object store, with coordination kept to **one atomic create per commit**. A table
is a set of Avro data files plus a JSON commit log. There is no database process
to run, back up or fail over.

A row is a key and a payload, exposed as `key, op, ts, ver, ord, payload (jsonb),
payload_raw (bytea)` — so you query with JSON operators rather than columns
declared up front. Reading the table **as it was at any retained version** is a
query, not an archaeology project.

## Start here

A single-node install — the engine, a read-only SQL endpoint and a sample table,
on one Linux machine, touching nothing outside your home directory — is
described in the
[documentation](https://docs.runink.org/barn/), including how
to verify the release signature before you run anything.

> **Installer status, December 2026.** The published 0.1.0 installer fails to
> bring up the SQL gateway. The fix is merged-pending and ships as 0.1.1 with a
> signed checksum; until then the quickstart is the honest account of what
> works. Using the library crates directly is unaffected.

Already have data somewhere else? The
[migration guides](https://docs.runink.org/barn/user-guide/migrating-to-barn/)
have verified, runnable export recipes for the usual sources.

## What is in this repository

| | |
| --- | --- |
| `rust/crates/runink-runi-barn` | the table engine: commits, time travel, compaction |
| `rust/crates/runink-runi-seal` | envelope encryption for data at rest |
| `rust/crates/runink-runi-avro` | Avro encoding and object container files |
| `rust/crates/runink-runi-delta` | embedded Delta tables, every file sealed |
| `rust/crates/runink-runi-barn-opensearch` | keep a search index in step with a table |
| `rust/crates/runink-runi-barn-otel` | traces and metrics for the store and the table |
| …and the rest of the `runink-runi-*` libraries | statistics, forecasting, rate limiting, and friends |

The Go implementation of the same design lives in
[org-runink/runi](https://github.com/org-runink/runi).

## About the names

The crates here are named **`runink-runi-*`**. The shorter `runi-*` prefix is
shared with unrelated projects on crates.io, which made ours look like
components of someone else's library collection.

**They are not published to crates.io**, so `runink-runi-barn` is not a name you
can depend on today. This repository is the source: build from it, or vendor it.

```toml
runi-barn = { package = "runink-runi-barn", path = "rust/crates/runink-runi-barn" }
```

Each crate keeps its original library name, so every existing `use runi_barn::`
keeps working through that alias.

## What BARN is not

Worth saying plainly, so nobody designs around something that is not here:

- **The SQL endpoint is read-only.** `SELECT`, `EXPLAIN`, `SHOW` and session
  commands. Writes go through the application that owns the table.
- **No joins, no multi-table transactions, no secondary indexes.** A `Group`
  commits several tables atomically; that is a different thing from a join.
- **No vector search.** Embeddings round-trip as arrays, but there is no distance
  function and no vector index.

## Licence

Code is **Apache-2.0** — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

The artwork is **not**: the BARN mascot and the Runi mascot are all rights
reserved. They are referenced by URL and are never bundled into a published
crate.
