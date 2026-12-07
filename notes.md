# System Design Notes

## Caching
- **Cache-aside:** app checks cache, on miss reads DB and fills cache.
- **Write-through:** write to cache and DB together. Consistent, slower writes.
- **Write-back:** write to cache, flush to DB later. Fast, risk of data loss.
- **Eviction:** LRU, LFU, TTL.

## Consistent Hashing
Maps keys and nodes onto a ring so adding or removing a node only moves about 1/N of the keys. Virtual nodes smooth out the load.

## CAP Theorem
During a network partition you choose between **Consistency** and **Availability**.

| Type | Example |
|------|---------|
| CP | HBase, MongoDB (default) |
| AP | Cassandra, DynamoDB |
