---
name: nh-data-oriented-design
description: Apply Data-Oriented Design (DOD) when auditing or optimizing existing code, reviewing performance-sensitive changes, or planning and implementing new features with significant data representation, access, memory, or throughput concerns. Examine real data and transformations, select layouts and algorithms using evidence, and verify correctness and performance. Use for cache locality, allocations, AoS vs SoA, hot/cold data, handles, batching, streaming, and memory footprint; do not invoke for unrelated trivial edits.
metadata:
  version: "1.0.0"
---

# Data-Oriented Design

Make the required **data transformations** explicit, then select the simplest representation and execution strategy that meet actual workload, platform, correctness, and maintenance constraints. DOD is a method of inquiry, not a mandate to use particular data structures or to reject object-oriented code.

## Choose the workflow

- **Audit**: User asks to inspect an existing codebase, find DOD opportunities, or suggest performance improvements. Analyze and rank findings before changing code unless implementation is requested.
- **Design/build**: User asks for a new feature or subsystem involving significant collections, storage, pipelines, or throughput. Make a short data plan before implementation; deliver the feature, not merely a performance essay.
- **Optimize**: User asks to improve an implementation. Establish a baseline, change one hypothesis at a time, and compare results.
- **Review**: User asks for PR/code review through a DOD lens. Report actionable regressions or opportunities with concrete data-access mechanisms; distinguish confirmed issues from hypotheses.

For simple edits or low-impact paths, apply the principles silently and avoid unnecessary analysis. Follow repository instructions and the task's explicit constraints. Do not broaden a scoped task into a codebase-wide rewrite.

## Non-negotiable principles

1. **Start with data**: Describe actual inputs, outputs, ranges, cardinality, lifetime, ownership, mutation rate, distribution, and access frequency. Inspect representative records and call sites where available; label unavailable facts as assumptions.
2. **Describe transformations**: Identify what is read and written, by whom, in what order, how often, and whether access is sequential, random, sparse, batched, or concurrent. Design the common path explicitly.
3. **Know the platform**: Consider language runtime, compiler/build mode, target architecture, memory hierarchy, allocator/GC behavior, workload size, and relevant I/O boundaries. Never assume a theoretical cache win translates to application speed.
4. **Remove unnecessary work first**: Consider skipping, computing once, incrementally updating, streaming, batching, or selecting a better algorithm before micro-optimizing representations.
5. **Representation follows use**: Evaluate AoS, SoA, hybrid hot/cold splits, dense/sparse storage, index/handle-based references, bitsets, compact encoding, and preallocated buffers only when the access pattern supports them.
6. **Make costs explicit**: Account for CPU, allocations, bytes retained, copying/conversion, GC pressure, indirection, serialization, build complexity, readability, API stability, and correctness risk.
7. **Measure or mark as hypothesis**: Never assert a speedup, cache behavior, memory reduction, or performance regression without evidence. A diagram or `sizeof` calculation supports a size claim, not an end-to-end speed claim.
8. **Preserve behavior**: Respect public contracts, order, overflow bounds, error handling, concurrency guarantees, memory safety, serialization format, and stable identifiers. Prefer local, reversible changes.

## Shared workflow

### 1. Scope and characterize

- Identify the target subsystem, request, success criteria, and non-negotiable constraints.
- Map the pipeline: **source -> representation -> transforms -> output/sink**. Record ownership and lifetime across boundaries.
- Establish realistic quantities: element count, sizes, value ranges, read/write ratios, hot/cold frequency, skew, burstiness, and growth limits.
- Inspect existing tests, benchmarks, profiles, data structures, allocation sites, and I/O boundaries. Do not invent measurements.
- For a new feature without production data, document estimates as **ASSUMPTION** and propose how to validate them when real traffic/data exists.

### 2. Locate the dominant cost

- For existing code, gather a trustworthy baseline where feasible: representative input; correct build mode; CPU/wall time, latency or throughput, allocations/peak RSS, GC/heap behavior when applicable.
- Profile before selecting an optimization target. Distinguish CPU-bound, memory-bandwidth, allocation/GC-bound, lock-contention, and I/O-bound paths.
- Ask whether the whole operation can be avoided, fused, incrementally maintained, streamed, or algorithmically improved.
- If tooling, samples, or execution access are missing, state this explicitly and provide a precise benchmark/profiling plan instead of fictional numbers.

### 3. Select the data model

For each candidate representation, write down:

- **Access**: fields used together; full scans vs keyed lookup; writes vs reads; batch size; threading.
- **Shape**: AoS/SoA/hybrid, dense/sparse, fixed/variable width, contiguous/chunked, indexes/handles, optional data placement.
- **Lifecycle**: creation, mutation, deletion, compaction, ownership, identity, and invalidation rules.
- **Cost**: expected bytes, number of passes, allocations, pointer chasing, conversion work, and migration/API overhead.
- **Tradeoff**: which realistic workloads improve, and which may worsen.

Read [representation patterns](references/patterns.md) when choosing between layouts, handles, sparse data, batching, or encodings. Read [language notes](references/languages.md) for runtime- or language-specific choices.

### 4. Implement minimally

- Preserve the external API unless change is approved or required.
- Introduce a narrow internal adapter if callers require a different data shape; include adapter cost in performance comparisons.
- Prefer one substantive optimization per benchmark comparison when practicable.
- Check integer range/overflow, zero/empty inputs, aliasing, invalid indices, reference stability, mutations during iteration, concurrency, and failure paths.
- If a packed format, generation handle, pointer replacement, or sparse lookup is introduced, document encoding, sentinel values, rollover, and invariants near the implementation.

### 5. Prove correctness and evaluate

- Run relevant tests and type/static checks. Add regression, boundary, and property-based tests where the representation changes semantics or invariants.
- For optimizations, compare before/after with the **same representative workload and environment**; control warm-up, build flags, runtime version, measurement noise, and caching effects.
- Report relevant metrics (e.g., throughput, p50/p95 latency, total allocations, allocation bytes, peak RSS). Use multiple measurements; do not fabricate precision.
- Evaluate the total path, including conversion and serialization, not only a hot inner loop.
- Keep an improvement only if its measured/justified benefit exceeds added complexity and migration cost. Otherwise revert or recommend no change.

## Mode-specific outputs

### Audit

Report a ranked, short list of opportunities. Each finding should include:

`location | workload/access pattern | observed evidence | proposed transformation | likely tradeoff | validation experiment | confidence`

Classify as **confirmed bottleneck**, **measured optimization**, **structural opportunity**, or **unverified hypothesis**. Avoid listing every instance of an OOP object, pointer, or loop as a problem. Offer the smallest high-value experiment first.

### Design/build

Before substantive implementation, produce a concise **data plan**:

1. Inputs and outputs, their quantities/ranges, and assumptions.
2. The dominant read/write operations and their frequencies.
3. Chosen storage/layout, indexing, ownership, and error/invalid-state model.
4. Rejected alternatives and the specific tradeoffs.
5. Invariants, tests, and an instrumentation/benchmark plan proportional to risk.

Implement, test, and report the outcome. Do not over-design an abstraction for hypothetical future uses.

### Optimize

Use a reproducible sequence: baseline -> hypothesis -> smallest code change -> correctness checks -> comparable measurements -> keep/revert decision. Report both improvements and regressions. If the baseline cannot be measured, explicitly mark results **not benchmarked**.

### Review

Prioritize correctness/data-contract regressions, then demonstrable allocation or access-pattern problems. Provide exact file locations and a suggested fix or experiment. Do not request intrusive refactors solely for stylistic DOD purity.

## Anti-patterns and stopping rules

- Do **not** mechanically convert AoS to SoA; it can slow down whole-record access and complicate mutation.
- Do **not** replace pointers with raw indices without handling growth, deletion, compaction, stale references, and lifetime. Use generation checks when stable identity requires them.
- Do **not** shrink field widths or pack structs without proving value ranges, alignment/ABI needs, compatibility, and overflow behavior.
- Do **not** trade away clear contracts, security, race safety, or maintainability for an unmeasured microbenchmark.
- Do **not** optimize an I/O-bound path by rearranging in-memory fields unless evidence points there.
- Stop when the change is outside scope, correctness cannot be maintained, benefit does not justify complexity, or the measurement environment is inadequate; summarize why.

## Response format

Scale detail to task size. End substantive work with:

- **Data/workload**: what was observed and assumed.
- **Decision or findings**: selected representation/transforms and why.
- **Evidence**: tests, measurements, source/profile, or **not measured**.
- **Tradeoffs/risks**: including memory and API impact.
- **Next experiment**: only if worthwhile.

For deeper background and primary sources, consult [references](references/sources.md). This skill uses principles associated with Mike Acton, Richard Fabian, and Andrew Kelley's practical Zig-oriented presentations; the text here is an independent operational synthesis, not a verbatim reproduction of their material.
