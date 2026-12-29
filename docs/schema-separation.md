# Hot vs Cold Schema Separation (Conceptual Notes)

> *Generic design note using synthetic schema names (`items_hot`, `items_payload`). Not production schema.*

## Separating Rows Scanned vs Byte Size per Row

On Cloudflare D1, billed **`rows_read`** counts **rows scanned**, not bytes returned:

- **Reducing billed `rows_read`** requires **fewer queries** (via Edge/KV caching) and/or **fewer rows scanned per query** (via selective indexes matching `WHERE` and `ORDER BY`).
- **Separating hot metadata from cold payloads** does **not** directly lower billed `rows_read` on its own — instead, it reduces **byte I/O per row, SQLite page pressure, latency on large JSON blobs, and cache serialization/storage overhead**.

Combining both practices (selective indexing + hot/cold separation) yields lower query cost **and** leaner I/O.

## Design Principle

Split data by **access frequency and query shape**:

| Layer | Access Pattern | Typical Columns | Primary Benefit |
| :--- | :--- | :--- | :--- |
| **`items_hot`** | High-QPS lookups, list views, access checks | ID, slug, owner ID, status flag, `updated_at` | Compact indexable rows; fast list & lookup queries |
| **`items_payload`** | Opened only on edit/detail views | Serialized config blobs, long notes, sync payloads | Avoids hauling large blobs during list scans & caching |

## Index Selectivity Checklist

- Always check `EXPLAIN QUERY PLAN` for `SCAN` vs `SEARCH ... USING INDEX` (using synthetic data locally first).
- Match composite index column order to **equality filters first, sort/range column last** (for example: `(owner_id, updated_at DESC)`).
- Prefer explicit column projections instead of `SELECT *`.
- Avoid unindexed `LIKE '%term%'` or non-deterministic filters on public hot routes.

## Safe Migration Rule (Additive Only)

When introducing a split on a live database:

1. Create the new tables/indexes side-by-side (`CREATE TABLE IF NOT EXISTS`).
2. Dual-write mutations to old and new shapes.
3. Backfill historical records in bounded, idempotent batches.
4. Verify row counts (`afterCount >= beforeCount`) **and** sampled row-identity/content invariants before flipping hot reads.
5. Never execute destructive `DROP`, `TRUNCATE`, or `INSERT OR REPLACE` against active customer tables.

## Further Reading

- [Cloudflare D1 Pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [Cloudflare D1 Index Best Practices](https://developers.cloudflare.com/d1/best-practices/use-indexes/)
