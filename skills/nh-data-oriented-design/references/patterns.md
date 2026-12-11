# Data representation and transformation patterns

Use this only when choosing or evaluating a concrete representation. Every pattern is **conditional**: identify a supporting access pattern and a falsifiable experiment.

## A decision table

| Candidate | Good fit | Cost or contraindication | What to measure |
| --- | --- | --- | --- |
| Array of structs (AoS) | Iterate full records; small datasets; simple APIs | Cold fields fetched or retained when only a subset is used | Full-record throughput, allocations, working set |
| Struct of arrays (SoA) | Repeated field-specific scans, vectorizable numeric transforms | Per-record access requires multiple streams; coordinated inserts/deletes | Field scan vs whole-record workload, memory, mutation cost |
| Hot/cold split | Few fields accessed frequently; bulky fields rarely used | Extra indirection, two lifecycles and lookup overhead | Cache footprint, hot-path latency, cold-path cost |
| Dense arrays + IDs | Many items, indexed access, stable ordering or controlled moves | Deletion/compaction can invalidate IDs | Lookup, memory, update/delete cost |
| Generation-checked handles | Long-lived IDs with churn and reuse | Generation storage and validation; overflow/reuse policy | Memory, validation overhead, stale-ID tests |
| Bitset or packed flags | Large cardinality with boolean membership/flags | Updates and concurrency complexity; bit twiddling overhead | Memory, scan count, membership cost |
| Sparse map / sparse set | Low occupancy in a large possible key space | Hashing/indirection and worst-case behavior | Occupancy, lookup and iteration cost |
| Dictionary/interned values | Many repeated strings or labels | Table memory, lookup, lifetime, collisions/DoS constraints | Retained bytes and decode overhead |
| Batching, preallocation, pooling | Repeated fixed-size work, predictable lifetimes | Latency spikes, retained memory, pool synchronization | Allocation bytes, throughput, p95/p99 latency |
| Streaming and fused transforms | Large intermediate datasets or repeated passes | Harder debugging/replay; backpressure and error paths | Peak RSS, copies, I/O, end-to-end latency |

## AoS vs SoA example (conceptual pseudocode)

Suppose a compiler or indexing service stores millions of entries with `id`, `status`, `offset`, and a rarely inspected `diagnostic` string. Its frequent operation counts entries with a particular status.

```text
AoS: entries = [ { id, status, offset, diagnostic }, ... ]
SoA: ids = [...]; statuses = [...]; offsets = [...]; diagnostics = [...]
```

SoA lets a status-only scan read a compact stream. But it also creates synchronization requirements when records are inserted, sorted, or removed. A hybrid layout (`hot = {status, offset}` and `cold = {diagnostic}`) may be better. **Benchmark representative full operations**, including status scans, random diagnostics, insertions and serialization.

## Handles and indexing

- Use integer indexes as compact references when the valid maximum count is **proven** and backing storage has clear lifetime rules.
- When items can move or disappear, distinguish a position/index from an identity. For stable handles, consider `handle = {slot, generation}` plus a free-list and generation checks.
- Specify what happens on slot reuse, generation wrap, invalid/stale handles, compaction, concurrent mutation, and serialization.
- A raw index cannot safely replace a pointer just because it is smaller. Some data structures need actual pointer stability or stable identity across versions.

## Reduce redundant representations

- Avoid keeping multiple fully materialized copies when a view, stream, or narrow index answers actual queries.
- Quantify the cost of computing vs caching: compute-on-demand may avoid allocation and synchronization, but repeated expensive work may justify a cache.
- Separate immutable data from mutable data when lifecycle and concurrency patterns support it.
- Prefer direct transformation stages with clear input/output contracts over deeply nested per-record dispatch when hot-path overhead is material.

## Watch for false wins

- Microbenchmarks that exclude format conversion, allocations, cold-start, or cleanup can misrepresent system performance.
- A smaller `sizeof` is not necessarily a smaller live heap or a faster application; account for container overhead and allocator behavior.
- Cache lines, prefetch, and vectorization are architecture/compiler/workload dependent. Profile where possible.
- A complex compact encoding can be worse for small or rarely used collections.
- False sharing can worsen concurrent updates to adjacent packed fields. Data adjacency is not always beneficial.
- A layout optimized for reading may be expensive to mutate. Evaluate the full lifecycle.

## Audit questions

1. Which fields does the hottest loop actually touch?
2. Are we scanning dense items, jumping between allocations, or hashing keys?
3. Are many entries empty/default/duplicated? Can that state live out-of-band or be encoded?
4. Can the input be filtered earlier or processed as batches?
5. Can an intermediate allocation/copy/pass disappear?
6. Does storing derived data create invalidation work or stale-state risk?
7. Is a layout change compatible with persistence, wire formats, and existing API expectations?
