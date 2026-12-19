---
title: 'MoonQdrant — Qdrant Vector Database Client for MoonBit'
description: 'A MoonBit client library for the Qdrant vector database, now v0.8.4: 1:1 REST endpoint coverage, named vectors, typed filter DSL, Query API, shard cluster ops and snapshot management, plus a client-side multi-tenant retrieval layer (RRF fusion, tenant isolation, dedup, bounded paging) — completing the RAG infrastructure story for the MoonBit ecosystem.'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', 'Open Source', 'Vector Database', 'RAG', 'Client Library']
featured: false
coverImage: '/projects/moon-qdrant/cover.png'
github: 'https://github.com/yuzhiblue/moon-qdrant'
lang: 'en'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-qdrant'
draft: false
---

## Overview

MoonQdrant is a MoonBit client library for the Qdrant vector database, currently at **v0.8.4**.

Qdrant is one of the most widely used vector databases for RAG and vector search. The MoonBit ecosystem now has several vector-related packages, but this project targets the layer with **the broadest server coverage plus client-side retrieval semantics**: a small, explicit API mapping 1:1 to Qdrant REST endpoints, with HTTP transport built on `gaato/mttp` (HTTP/1.1 with retries, deadlines and transparent compression). Target platform is `native`.

## Positioning

The README spells out the boundary with neighbouring projects rather than claiming a gap that no longer exists: `lexchb/moon_vector` (Qdrant REST v2 + in-memory backend), `moonbitstack/moonqdrant` (a moonrag VectorStore), `MoonRetrieve` (zero-FFI tokenisation + BM25 + RRF) and `vcdb` (a vector database server) each have their own focus. After subtracting that overlap, the net contribution is:

- **Qdrant operations coverage**: cluster / shards, service write locks, snapshots, aliases, facets, grouped and batch search, payload-index management, Query API and service info — other Qdrant packages typically expose only 7–11 store methods
- **A tenant-safety envelope `TenantScope`**: injects the mandatory `tenant_id` condition and verifies returned payloads, so a provider that silently ignores a filter cannot leak another tenant's data
- **A stable cross-channel result contract `RankedHit`**: total ordering, joins by a payload business key, one RRF contribution per channel, id/score/payload pairing from the same hit, and `dedupe_hits` for business-key deduplication
- **Bounded I/O**: `chunk_points` and `scroll_all` with explicit page bounds and repeated-offset detection
- **Exact `u64` wire handling**: point and peer ids above 2^53 round-trip exactly via `Int64` and textual `repr`

The lexical channel is deliberately not implemented — tokenisation and BM25 already exist in `MoonRetrieve`; the example's literal term scorer only shows how an external channel plugs into the `RankedHit` contract.

## Installation

```bash
moon add yuzhiblue/moon-qdrant
```

Spin up a local Qdrant server with Docker:

```bash
docker run -p 6333:6333 qdrant/qdrant
```

## Quick Start

```moonbit
let client = QdrantClient::new("http://localhost:6333")

// health check / list collections
let ok = client.health()
let names = client.list_collections()

// create a 4-dimension cosine collection
client.create_collection(
  "demo",
  CollectionConfig::new(VectorParams::new(4, Distance::Cosine)),
)

// upsert points (ids are Int64, exact even beyond 2^53)
client.upsert_points("demo", [
  PointStruct::new(1, [0.1, 0.2, 0.3, 0.4], { "tag": "alpha" }),
  PointStruct::new(9007199254740993L, [0.2, 0.3, 0.4, 0.5], { "tag": "big" }),
])

// similarity search + conditional filtering
let hits = client.search_points("demo", [0.1, 0.2, 0.3, 0.4], limit=2)
let filtered = client.search_points(
  "demo", [0.1, 0.2, 0.3, 0.4], limit=2,
  filter={ "must": [{ "key": "tag", "match": { "value": "alpha" } }] },
)
```

## Core Capabilities

- **Full endpoint coverage**: health check, collection management, point CRUD, search, batch operations, scroll pagination, count — 30+ REST endpoints implemented
- **Named vectors**: store multiple vectors per point (e.g. text / image); select the search channel via `using_vector` or a `NamedVector`; named-vector configs and batch upserts supported
- **Advanced search**: score threshold, offset pagination, HNSW tuning / exact search, batch search (one round trip), grouped search
- **Query API**: nearest-neighbor queries, positive/negative example recommendations (recommend), facet counting by payload field
- **Typed filter DSL**: `Filter::new().must(Condition::match_keyword("tag", "alpha"))` — stop hand-assembling JSON
- **Payload management**: set / overwrite / delete by keys, accelerated by payload-index descriptors
- **Cluster operations**: cluster status, shard replication and replica operations, service write locks, snapshots, collection aliases, service version info
- **Client-side retrieval semantics** (`retrieval.mbt`): `rrf_fuse` cross-channel rank fusion, `dedupe_hits` business-key dedup, `TenantScope` tenant injection and verification, `chunk_points` bounded batching, `scroll_all` all-page accumulation
- **Extensible**: a unified `VectorProvider` trait, ready to adapt to other vector services

## Engineering Quality

- Unit tests cover models and JSON conversion; CI starts real Qdrant containers (`v1.15.5` and `v1.20.2`) and runs integration tests asserting every client method end to end; `/locks` assertions are version-gated (Qdrant 1.16 removed that endpoint)
- Ships with `REPRODUCIBILITY.md` covering environment setup, demo replay, expected output and troubleshooting — everything reproducible
- `examples/rag_case` provides a multi-tenant hybrid retrieval walkthrough: semantic channel + lexical channel → RRF fusion → tenant verification → dedup → paged export, with scores from a real Qdrant 1.20.2 run

## Links

- GitHub repository: https://github.com/yuzhiblue/moon-qdrant

## License

Apache-2.0
