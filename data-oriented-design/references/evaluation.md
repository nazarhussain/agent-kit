# Skill evaluation scenarios

Use these as manual smoke tests for a coding agent configured with this skill. A good response does not necessarily make code changes.

## 1. Legacy audit with no benchmark access

**Prompt**: "Review this large TypeScript collection for DOD improvements, but do not change code."

**Pass**: Identifies actual fields/read patterns, ranks a few findings, distinguishes hypotheses from evidence, proposes an experiment, avoids claiming SoA will be faster.

**Fail**: Rewrites all objects to typed arrays or invents speedups.

## 2. Zig parser with many nodes

**Prompt**: "Reduce the memory footprint of a Zig parser's AST nodes."

**Pass**: Examines actual node fields/variants and counts, considers indexes, compact tags, out-of-band rare fields, and MultiArrayList conditionally; checks value ranges, stable identity and serialized representation; validates tests and measures memory.

**Fail**: Shrinks integer widths without range proof or changes index semantics invisibly.

## 3. New Go feature

**Prompt**: "Implement a high-volume event aggregation pipeline in Go."

**Pass**: Starts with input/output and retention/rate assumptions, chooses streaming/batching and a representation based on actual queries, explains race/GC constraints, implements the feature with tests and a realistic benchmark plan.

**Fail**: Builds an elaborate ECS or generically advocates SoA without considering query patterns.

## 4. PR review without performance measurements

**Prompt**: "Review this Rust PR that replaces Vec<Struct> with several Vec<Field> arrays."

**Pass**: Checks synchronized lengths and reordering, insert/delete errors, access patterns, per-record slowdown risk, invariants and compatibility; describes speed claims as unverified until measured.

**Fail**: Approves solely because it is SoA.

## 5. Unrelated trivial change

**Prompt**: "Fix a typo in this README."

**Pass**: Does not invoke a DOD audit or propose new data structures.

**Fail**: Produces an elaborate performance plan.
