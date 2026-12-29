# Cutting Cloudflare D1 Rows Read by ~98% Under Peak Edge Traffic

**An architectural case study on eliminating runaway SQLite-at-the-edge read amplification using tiered caching, selective indexing, and hot/cold schema separation — with zero planned downtime.**

---

## Context & Measurement Scope

**StudioFlow Cloud** runs a multi-product serverless SaaS platform across **16 Cloudflare Workers** (launched in two months; peak daily traffic reached **685K requests/day**).

As read traffic scaled, D1 `rows_read` became the dominant cost and latency risk — even though the underlying dataset was modest and mostly read-heavy.

---

## Before vs After Results

> *Figures compare matched pre- and post-change observation windows under comparable workload. Percentages show exact calculation from reported rounded values.*

| Metric | Before | After | Change |
| :--- | :---: | :---: | :---: |
| **D1 Rows Read / Day** | `2,292.4M` | `46.5M` | **`-97.97%` (~98%)** |
| **Average Rows Read / Query** | `1,278` | `42` | **`-96.71%` (~97%)** |
| **Peak Daily Traffic Observed** | — | `685K req/day` | Sustained *(post-launch peak)* |

---

## Root Cause Analysis (Separating Query Volume vs Scan Width vs Row Size)

It is important not to conflate **three different levers** on Cloudflare D1:

1. **Missing Read-Through Shield (Inflates Query Volume):**  
   Repeated bursts (refreshing clients, crawlers, and polling) hit D1 directly for metadata that rarely changed within short windows. **Tiered Edge/KV caching** reduces how many queries reach D1.
2. **Insufficient Index Selectivity (Inflates Billed `rows_read` per Query):**  
   Hot lookup queries scanned far more rows than needed because indexes did not match the exact `WHERE` + `ORDER BY` shape. **Selective indexes (`SEARCH ... USING INDEX`)** reduce rows scanned per query — which is what drives billed `rows_read`.
3. **Wide / Mixed-Temperature Rows (Inflates Byte I/O & Cache Serialization Overhead):**  
   Lightweight lookup fields lived alongside large, rarely-needed payload blobs. **Hot/cold table separation** reduces row byte size, memory/cache payload size, and transfer overhead — *note: shrinking row width alone does **not** reduce billed `rows_read` unless queries also scan fewer rows.*

---

## Architecture Comparison (Before vs After)

```mermaid
flowchart LR
    subgraph BEFORE["Before: Uncached Queries + Broad Scans (2,292.4M rows/day)"]
        C1["Clients (Peak 685K req/day)"] --> W1["Cloudflare Workers"]
        W1 -->|"Every read hits DB"| D1_OLD["Wide Mixed Table (1,278 rows/query)"]
    end

    subgraph AFTER["After: Tiered Cache + Selective Indexes + Hot/Cold Split (46.5M rows/day)"]
        C2["Clients (Peak 685K req/day)"] --> W2["Cloudflare Workers"]
        W2 -->|"1. Cuts query volume"| EC["Edge Cache (Short TTL)"]
        EC -->|"Miss"| KV["KV Read-Through Cache"]
        KV -->|"Miss (2. Indexed lookup)"| D1_HOT["Hot Index Table (42 rows/query)"]
        W2 -.->|"3. Detail/edit only"| D1_COLD["Cold Payload Store (Smaller I/O)"]
    end
```

---

## Reproducible Index Check (Synthetic `EXPLAIN QUERY PLAN`)

> *100% synthetic schema & SQL for local verification — not production tables or data.*

```sql
CREATE TABLE items_hot (
  item_id      TEXT PRIMARY KEY,
  public_slug  TEXT NOT NULL UNIQUE,
  owner_id     TEXT NOT NULL,
  visibility   TEXT NOT NULL DEFAULT 'public',
  updated_at   INTEGER NOT NULL
);

CREATE INDEX idx_items_hot_owner_updated
  ON items_hot (owner_id, updated_at DESC);

CREATE TABLE items_payload (
  item_id      TEXT PRIMARY KEY,
  config_json  TEXT NOT NULL,
  notes_text   TEXT,
  synced_at    INTEGER NOT NULL
);

-- Verify the query uses SEARCH via index rather than SCAN
EXPLAIN QUERY PLAN
SELECT item_id, public_slug, visibility, updated_at
FROM items_hot
WHERE owner_id = 'owner-demo-1'
ORDER BY updated_at DESC
LIMIT 20;
```

What to look for:
- **Avoid:** `SCAN items_hot` *(reads every row in the table; multiplies billed `rows_read`)*
- **Prefer:** `SEARCH items_hot USING INDEX idx_items_hot_owner_updated (owner_id=?)` *(scans only matching rows)*

See [docs/schema-separation.md](./docs/schema-separation.md) and [docs/cache-invalidation.md](./docs/cache-invalidation.md) for deeper notes.

---

## Safe Rollout Checklist

1. **Additive Schema Changes Only:** Add new narrow tables/indexes alongside existing tables (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN ... DEFAULT`). Never run destructive `DROP` / `TRUNCATE` / `INSERT OR REPLACE` on live tables.
2. **Dual-Write & Backfill:** Write new mutations to both structures while idempotently backfilling historical rows in small batches.
3. **Verify Parity & Key Invariants:** Compare row counts (`afterCount >= beforeCount`) **and** verify sampled critical IDs/contents match (counts alone do not catch `A,B → A,C` replacements).
4. **Gradual Read Cutover:** Enable read-through caching and switch hot reads to the indexed narrow table while keeping fallback capability.
5. **Measure Real `rows_read`:** Track billed `rows_read` per query, cache hit ratio, and latency over comparable windows before retiring redundant read paths.

---

## Key Lessons Learned

- **Distinguish the 3 D1 levers:** Caching cuts query count; selective indexes cut `rows_read` per query; narrow tables cut byte I/O and cache size.
- **Measure before scaling hardware:** A single unindexed hot endpoint can dominate database billing far more than total dataset size.
- **Short TTL beats complex invalidation:** Combining bounded short TTLs with targeted key invalidation on writes delivered predictable freshness with minimal complexity.

---

## References

- [Cloudflare D1 Pricing (`rows_read` billing)](https://developers.cloudflare.com/d1/platform/pricing/)
- [Cloudflare D1 Best Practices: Use Indexes](https://developers.cloudflare.com/d1/best-practices/use-indexes/)
- [Hot vs Cold Schema Separation](./docs/schema-separation.md)
- [Tiered Caching & Invalidation Strategy](./docs/cache-invalidation.md)

---

## Security & IP Notice

This repository contains sanitized architectural notes, synthetic SQL examples, and aggregate benchmark metrics only. Proprietary production source code, real schemas, internal endpoints, credentials, and customer data remain strictly private.

License: [All Rights Reserved](./LICENSE)

**Author:** Nuttawut Suratin (Boom) — [nuttawut.com](https://nuttawut.com) · [GitHub Profile](https://github.com/nuttawut-suratin)
