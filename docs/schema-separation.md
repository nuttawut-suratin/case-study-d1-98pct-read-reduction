# Hot vs Cold Schema Separation (Conceptual Notes)

> *Generic design note using illustrative schema names (`items_hot`, `items_payload`). Not production schema.*

## Why Mixed-Temperature Tables Hurt Read Costs

On serverless SQLite engines like Cloudflare D1, billing and latency scale heavily with **`rows_read`** and query scan width. When a single table mixes:

- **Hot fields:** identifiers, lookup slugs, ownership flags, visibility status, timestamps
- **Cold fields:** large JSON configs, optional rich text notes, sync snapshots, historical metadata

every lookup or list query pays extra I/O and serialization overhead for data it never returns.

## Design Principle

Split data strictly by **access frequency and query shape**:

| Layer | Access Pattern | Typical Columns | Index Strategy |
| :--- | :--- | :--- | :--- |
| **`items_hot`** | High-QPS lookups, list views, access checks | ID, slug, owner ID, status flag, `updated_at` | Exact composite indexes matching `WHERE` + `ORDER BY` |
| **`items_payload`** | Opened only on edit/detail views | Serialized config blobs, long notes, sync payloads | Primary key lookup only (`item_id`) |

## Index Selectivity Checklist

- Always check `EXPLAIN QUERY PLAN` for `SCAN` vs `SEARCH ... USING INDEX`.
- Match composite index column order to **equality filters first, sort/range column last** (for example: `(owner_id, updated_at DESC)`).
- Prefer **projection queries** (explicitly selecting needed columns) instead of `SELECT *`.
- Avoid unindexed `LIKE '%term%'` or non-deterministic filters on public hot routes.

## Safe Migration Rule (Additive Only)

When introducing a split on a live database:

1. Create the new tables/indexes side-by-side (`CREATE TABLE IF NOT EXISTS`).
2. Dual-write mutations to old and new shapes.
3. Backfill historical records in bounded, idempotent batches.
4. Verify parity (`afterCount >= beforeCount`) before flipping hot reads.
5. Never execute destructive `DROP`, `TRUNCATE`, or `INSERT OR REPLACE` against active customer tables.
