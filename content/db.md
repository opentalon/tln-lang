---
title: "Tln DB"
description: "tln-db — the Go-native embedded fact store behind Tln's FactStore interface — plus tln-datalevin and tln-pg (your Postgres, your tables as sources)."
---

[`tln-db`](https://github.com/opentalon/tln-db) is the **Go-native embedded fact store and query
engine** for Tln. It sits behind the `FactStore` interface (see [Plugins](/plugins/)), so the
language core stays storage-agnostic while `tln-db` provides a fast, durable, self-contained backend.

Facts are the entity–attribute records Tln reasons over — loaded from your systems, never written
in `.tln`. `tln-db` stores, indexes, and queries them.

## Two ways to run it

- **Embedded** — a Go library, in-process (`bboltstore.Open()`).
- **Sidecar** — a standalone `tlndb-server` over gRPC (Unix socket or TCP) with an HTTP/JSON debug
  endpoint, so several processes can share one store (Postgres-style local socket).

## Select it as your store

With the [bundle system](/plugins/#bundling--modtln), tln-db is a **store plugin** you declare in
`mod.tln` and point at the sidecar in `config/store.tln` — Active-Record style, no Go host:

```tln
# mod.tln
plugin "db" "v0.1.0" store
```

```tln
# config/store.tln
store db { target env "TLNDB_ADDR" }   # e.g. unix:///tmp/tlndb.sock
```

`tln bundle` wires it in through the store factory; the bundled `tlnstore` client is **thin** — it
just dials `tlndb-server` (no bbolt / HNSW / roaring pulled in), so a bundle stays light while the
heavy engine lives in the sidecar.

Choosing a store is **opt-in and code-free**. With no `config/store.tln`, Tln uses the built-in
**in-memory** store — delete those two lines and you're back to memory, same `rules.tln`. A project
has **at most one** store, resolved by precedence: a host's `WithFactStore` wins → else the manifest
store plus `config/store.tln` → else in-memory. Config values resolve from the environment at run
time (`env "TLNDB_ADDR"`), so no address or secret lives in the source.

## What's inside

Built on proven Go building blocks, tuned for rule evaluation:

- **Document store** — snappy-compressed JSON in **per-tenant buckets** (strict isolation), ACID,
  SIGKILL-durable, on **bbolt** (B+ tree).
- **Inverted index** — **roaring-bitmap**-backed lookups: equality, numeric ranges, temporal
  windows, group-by, closure tables, running stats (Welford), and absence queries.
- **Vector search** — per-(entity, scope) **HNSW** index with cosine / Euclidean distance, for the
  language's `find similar` / retrieval needs.
- **Composite queries** — `Query` (pattern / predicate / or / not / full-text + aggregates +
  group-by), `SequenceJoin`, `ClusterQuery`, and a streamed `Subscribe` for reactive consumers.

Queries run in two phases: **narrow** (intersect docID bitmaps from the inverted index) then
**evaluate** (decode candidates and check the remaining clauses) — index-fast where it can be,
exact where it must be.

## Swappable and tested

`tln-db` ships a **conformance suite** that any `FactStore` backend runs against, so alternatives
drop in without language-level changes. Core itself ships only the built-in **in-memory** store
(tests / REPL); every other backend is a store plugin. One option is
**[`tln-datalevin`](https://github.com/opentalon/tln-datalevin)** — the HTTP client for the JVM
[`datalevin-server`](https://github.com/opentalon/datalevin-server) (Clojure Datalog), a sidecar like tln-db but a different transport. It's selected
the same Active-Record way:

```tln
# mod.tln
plugin "datalevin" "v0.1.0" store
# config/store.tln
store datalevin { url env "DATALEVIN_URL" }   # e.g. http://localhost:8898
```

## Already on Postgres? `tln-pg`

**[`tln-pg`](https://github.com/opentalon/tln-pg)** keeps facts in the Postgres you already run, so
there's no new database to operate:

```tln
# mod.tln
plugin "pg" "v0.2.0" store
# config/store.tln
store pg {
  dsn         env "TLN_PG_DSN"
  tenant_from "athlete_id"       # each run's tenant comes from context.athlete_id
  migrate     "true"             # creates tln.facts / tln.decisions
  view.day    "public.tln_days"  # your table or view, read in place
}
```

One store serves every user. The app passes `athlete_id` when it starts a run, and every read and
write in that run is scoped to that athlete. A run without it is refused, never widened to all
tenants. A fixed `tenant "acme"` still works for single-customer deployments.

- **Your tables as sources, read-only.** Map a table or view to a record type. `id` is the record,
  `tenant` scopes it, and every other column is an attribute. Rules read it in place, with
  conditions running against the real columns, and nothing is copied.
- **An append-only fact log.** Everything Tln writes lands in `tln.facts` as a new timestamped row,
  so `enrich` staleness and `was … ago` run against the full history.
- **A decision log.** `tln.decisions` records every verdict and action, so "why did my plan change?"
  is a SQL query.
- **Tenants and erasure.** Every query is tenant-scoped, which also makes `learned_threshold`
  personal. Erasing a tenant is one purge. A view without a `tenant` column is refused unless it is
  marked `shared`.
- **Tested against real Postgres.** Thousands of seeded random queries must return exactly what the
  in-memory store returns, and CI runs them on Postgres 15–18.

Timestamps are clock-injectable for **deterministic** tests, and a mutation event stream
(assert / change / retract) makes changes auditable — the same determinism-and-explainability story
as the language itself.

Source: [github.com/opentalon/tln-db](https://github.com/opentalon/tln-db).
