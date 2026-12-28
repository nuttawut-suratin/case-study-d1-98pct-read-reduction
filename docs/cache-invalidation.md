# Tiered Caching & Invalidation Strategy (Conceptual Notes)

> *High-level architecture patterns only — production TTLs, key naming, and endpoints remain private.*

## Three-Tier Read Path

Instead of treating the relational database as the first stop for every public request, layer caches from cheapest/closest to authoritative:

1. **Tier 1 — Edge Cache (Lowest Latency, Zero DB Reads):**
   - Absorbs bursty identical requests from the same region (event guests refreshing, social link previews, crawlers).
   - Configured with a bounded short TTL so staleness stays tightly capped even without instant global purges.
2. **Tier 2 — Distributed KV Read-Through Cache:**
   - Catches regional edge misses globally without querying D1.
   - Stores only compact, pre-projected metadata — never bloated detail blobs or sensitive fields.
3. **Tier 3 — Narrow Hot D1 Index (Authoritative Fallback):**
   - Reached only on cache misses for lightweight indexed lookups.
   - Immediately warms KV and Edge Cache on read success.

## Write & Invalidation Philosophy

Distributed systems rarely need instant, complex global cache orchestration for mostly-read public metadata. A predictable hybrid model works well in practice:

- **Targeted Key Update/Delete on Mutation:** Whenever a record changes, update the database first, then purge or refresh its specific KV entry.
- **Short Bounded TTL as Safety Net:** Ensures any edge replica converges automatically if an invalidation call fails or lags.
- **Cache-Key Hygiene:** Normalize lookup keys and never cache responses containing per-user private tokens or authorization headers on shared public routes.

## Burst & Negative-Caching Considerations

- **Not-Found Protection:** Consider short-lived negative cache entries for invalid public slugs to reduce repeated DB hits from scanners or mistyped URLs.
- **Graceful Fallback:** If a cache read fails transiently, fall back cleanly to the indexed hot query rather than returning an error to users.
- **Observability First:** Track cache hit rates alongside D1 `rows_read` per query to confirm caching changes actually eliminate real read volume.
