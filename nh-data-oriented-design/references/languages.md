# Language and runtime notes

Read this when implementing a language-specific change. Verify the repository's actual compiler/runtime version and API documentation; examples here are directional, not a promise of a particular API signature or speedup.

## Zig

- Examine `std.MultiArrayList` where field-oriented iteration could benefit from SoA; check the version-specific API and compare against an ordinary contiguous list for real work.
- Use explicit allocators to reason about allocation ownership and lifetime; choose arena, fixed-buffer, or general-purpose allocation based on lifecycle, not fashion.
- Distinguish indexes/handles from raw pointers; document relocation and invalidation when containers grow, shrink, or compact.
- Consider tagged unions, enums, separate optional/sparse tables, and exact-width integers only when semantics and ranges support the representation.
- Check alignment, padding, release build mode, bounds behavior, and target architecture. Keep safety checks and tests appropriate to the codebase.
- Profile the full Zig application; compile-time simplification and inlining are not substitutes for workload evidence.

## Rust

- `Vec<T>` gives contiguous AoS; separate `Vec<Field>` columns or hybrid storage can help field scans but raise synchronization/borrow complexity.
- Use indexes or generation-aware handle implementations when entity identity must survive mutation; do not silently substitute array positions for stable IDs.
- Compare enum representation, niche optimizations, and layout changes using actual size and performance tests. `repr(C)` and packed layouts have interoperability/alignment implications; packed references may be unsafe or unaligned.
- Inspect allocation sites, lifetime/borrow constraints, cache behavior, and relevant target release settings; check that optimization does not introduce `unsafe` without a justified invariant.

## Go

- Compare `[]T`, separate typed slices, and map/index-based storage on the representative workload. Preserve slice lifetime/aliasing semantics.
- Examine heap allocations and escape analysis; profile using the project's supported `go test -bench`, `-benchmem`, `pprof`, tracing, or service observability.
- Avoid pointer-heavy graphs and interface dispatch in measured hot paths when simpler representations fit, but do not assume all pointers or interfaces are problematic.
- Evaluate GC pressure and retained backing arrays. Consider concurrency, false sharing, races, and API/wire compatibility.

## TypeScript / JavaScript (Node, Bun, Deno, browser)

- Prefer algorithmic and allocation reductions first. Modern JITs can optimize ordinary arrays of consistently shaped objects; SoA is **not** automatically faster.
- Typed arrays or `ArrayBuffer`-backed representations can help large numeric workloads and binary protocols, but carry conversion, bounds, endianness, and interop costs.
- Avoid accidental megabyte-scale intermediate arrays and repeated object/string materialization in hot pipelines; consider views, chunking, and streaming with proper backpressure.
- Avoid unnecessary cross-runtime native assumptions. Benchmark separately on each runtime the project supports, with same test data, runtime version, and warm-up strategy.
- Monitor heap allocation, GC pauses, event-loop latency, and end-to-end throughput rather than only a synthetic loop.

## Cross-language boundary warning

If an optimization changes a persistence schema, network protocol, FFI/ABI layout, or exported type, include a compatibility/migration analysis. Compact representations are often best kept internal behind stable interfaces.
