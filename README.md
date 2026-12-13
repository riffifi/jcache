# jcache 0.1.0

A source-only in-process cache for Ject 1.0. It bounds entry count, evicts the
least recently used entry, and optionally expires entries after a TTL.

```sh
ject add jcache --git https://github.com/riffifi/jcache --branch main
ject install --locked
```

```ject
import "jcache" as cache

let hot = cache.create(capacity=128, ttl=30)
cache.put(hot, "project:17", {name: "My project"})
let result = cache.lookup(hot, "project:17")
if result.hit then
    print result.value
end
```

| API | Behavior |
| --- | --- |
| `create(capacity=128, ttl=nil, clock=nil)` | New cache with 1–4,096 entries; TTL is in whole seconds, or nil to disable. |
| `put(cache, key, value, ttl="default")` | Insert or replace, updating recency. Omit TTL to take the cache default; explicit nil disables expiry for this entry. |
| `lookup(cache, key)` | Return `{hit, value}` and update recency on a hit. It distinguishes cached nil from absence. |
| `get(cache, key, fallback=nil)` | Like lookup, but returns the value or supplied fallback. |
| `remove(cache, key)` | Remove the entry and return whether it was still live. |
| `prune(cache)` | Remove all expired entries and return how many were removed. |
| `stats(cache)` | Prunes and returns size, capacity, hits, misses, evictions, and expirations. |
| `clear(cache)` | Remove entries without resetting counters. |

Keys are nonempty strings. A TTL is measured from the latest write; reads
update LRU order but do not reset expiry. A custom clock takes no arguments
and returns integer seconds. The default uses epoch seconds and clamps
backward clock jumps until wall time catches up. Expiration is lazy; no
background timer is running.

This cache is process-local, not thread-safe, and has a count limit rather
than a byte limit. Stored mutable values may remain shared with the caller.
Treat the cache's backing dictionary as private. Eviction and full pruning
scan entries; this is meant for small caches, not a Redis replacement.

Run `ject check`, `ject test`, and `ject examples/cache.ject` from the package.
