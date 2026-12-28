# Cutting Cloudflare D1 Rows Read by 98% Under 685K Requests/Day

**An architectural case study on eliminating runaway SQLite-at-the-edge read amplification using tiered caching and hot/cold schema separation — with zero downtime and zero data loss.**

---

## Context & Scale

**StudioFlow Cloud** operates a multi-product photography SaaS suite across **16 Cloudflare Workers** serving **464+ studios**, **1,700+ PRO albums**, **150K+ views**, and **312K+ downloads**, reaching a real peak of **685K requests/day** with **0 Worker errors**.

As read traffic scaled rapidly, D1 `rows_read` became the dominant bottleneck and cost risk — even though the underlying dataset was modest and mostly read-heavy.

---

## Before vs After Results

| Metric | Before | After | Change |
| :--- | :---: | :---: | :---: |
| **D1 Rows Read / Day** | `2,292.4M` | `46.5M` | **-98.0%** |
| **Average Rows Read / Query** | `1,278` | `42` | **-96.7%** |
| **Peak Daily Traffic** | — | `685K req/day` | Sustained |
| **Cloudflare Worker Errors** | — | `0 / 16 Workers` | Clean |

---

## Root Cause Analysis

1. **Read Amplification on Hot Paths:** High-frequency public read requests repeatedly hit D1 directly for metadata and status checks that rarely changed within short windows.
2. **Wide / Mixed-Temperature Tables:** Lightweight lookup fields (IDs, visibility flags, slugs, timestamps) lived alongside larger, rarely-needed payload columns in the same table, inflating rows scanned and cache serialization overhead.
3. **Missing Read-Through Shield:** Repeated bursts (event guests refreshing galleries, crawlers, and polling clients) bypassed edge/KV caching and multiplied identical queries.

---

## Architecture Comparison (Before vs After)

```mermaid
flowchart LR
    subgraph BEFORE["Before: Direct Hot-Path Scanning (2,292.4M rows/day)"]
        C1["Clients (Peak 685K req/day)"] --> W1["Cloudflare Workers"]
        W1 -->|"Every read hits DB"| D1_OLD["Wide Mixed Table (1,278 rows/query)"]
    end

    subgraph AFTER["After: Tiered Cache + Hot/Cold Separation (46.5M rows/day)"]
        C2["Clients (Peak 685K req/day)"] --> W2["Cloudflare Workers"]
        W2 -->|"1. Fast hit"| EC["Edge Cache (Short TTL)"]
        EC -->|"Miss"| KV["KV Read-Through Cache"]
        KV -->|"Miss (2. Narrow lookup)"| D1_HOT["Hot Index Table (42 rows/query)"]
        W2 -.->|"3. Only on detail/edit"| D1_COLD["Cold Payload / Archive Store"]
    end
```

---

## Sanitized Conceptual Patterns

> *Illustrative pseudocode and generic SQL concepts only — not production source code or real schema definitions.*

### Pattern 1: Hot Metadata vs Cold Payload Separation

Keep the high-frequency lookup table narrow, indexed on the exact access key, and free of large JSON blobs or historical logs. See [docs/schema-separation.md](./docs/schema-separation.md) for more detail.

```sql
-- Illustrative concept: Narrow hot lookup table (fast scans, minimal rows_read)
CREATE TABLE items_hot (
  item_id      TEXT PRIMARY KEY,
  public_slug  TEXT NOT NULL UNIQUE,
  owner_id     TEXT NOT NULL,
  visibility   TEXT NOT NULL DEFAULT 'public',
  updated_at   INTEGER NOT NULL
);

CREATE INDEX idx_items_hot_owner_updated
  ON items_hot (owner_id, updated_at DESC);

-- Illustrative concept: Cold detail payload fetched only when explicitly opened
CREATE TABLE items_payload (
  item_id      TEXT PRIMARY KEY,
  config_json  TEXT NOT NULL,
  notes_text   TEXT,
  synced_at    INTEGER NOT NULL
);
```

### Pattern 2: Bounded Read-Through Caching Flow

See [docs/cache-invalidation.md](./docs/cache-invalidation.md) for TTL layering, targeted invalidation, and burst handling notes.

```text
function getPublicItem(slug):
  1. Check Edge Cache (bounded short TTL)        -> return immediately on hit
  2. Check KV Read-Through Cache (by slug)       -> warm Edge Cache & return on hit
  3. Query indexed hot lookup table ONLY         -> verify active visibility
  4. Populate KV (bounded TTL) + Edge Cache
  5. Return lightweight projection (load cold payload only on dedicated detail route)

onItemMutation(item_id, slug):
  1. Commit additive write to D1
  2. Purge/refresh KV key for slug (edge converges within bounded TTL)
```

---

## Zero-Data-Loss Rollout Checklist

To migrate live traffic without risking existing customer records or active URLs:

1. **Additive Schema Changes Only:** Add new narrow tables/indexes alongside existing tables (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN ... DEFAULT`). Never run destructive `DROP` / `TRUNCATE` / `INSERT OR REPLACE` on live customer tables.
2. **Dual-Write & Backfill:** Write new mutations to both structures while idempotently backfilling historical rows in small batches.
3. **Verify Parity:** Compare pre- and post-migration row counts (`afterCount >= beforeCount`) and validate key read endpoints return identical payloads and HTTP 200.
4. **Gradual Read Cutover:** Enable read-through caching and switch hot reads to the narrow table while keeping fallback capability.
5. **Observe Metrics:** Track `rows_read` per query, Worker error rates, and cache hit ratio over real peak traffic before retiring redundant read paths.

---

## Key Lessons Learned

- **Measure before tuning:** A single hot endpoint's `rows_read` multiplier often dominates total database billing far more than table size.
- **Schema shape drives cost on serverless SQLite:** Separating hot index fields from cold blobs makes both queries and cache entries dramatically cheaper.
- **Short TTL beats complex invalidation:** Combining bounded short TTLs with targeted key invalidation on writes gave predictable freshness with minimal operational complexity.

---

## Deep Dives

- [Hot vs Cold Schema Separation](./docs/schema-separation.md)
- [Tiered Caching & Invalidation Strategy](./docs/cache-invalidation.md)

---

## Security & IP Notice

This repository contains sanitized architectural notes, illustrative conceptual patterns, and public aggregate metrics only. Proprietary production source code, real schemas, internal endpoints, credentials, and customer data remain strictly private.

---

**Author:** Nuttawut Suratin (Boom) — [StudioFlow Cloud](https://studioflowcloud.com) · [GitHub Profile](https://github.com/nuttawut-suratin)
