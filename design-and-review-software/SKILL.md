---
name: design-and-review-software
description: Design software features and review code changes with a focus on correctness, security, performance, and maintainability. Use when designing or reviewing code and system designs that touch user input, auth, sensitive data, component boundaries, or performance-critical paths; do not invoke for cosmetic UI changes, docs or copy edits, or trivial renames.
---

# Skill: Design and Review Software

## Summary
Design software features and review code changes that touch user input, auth, sensitive data, component boundaries, or performance-critical paths, with a focus on correctness, security, performance, and maintainability.

## When to use
Invoke this skill when:
- Code or designs involve user input, authentication, authorization, sessions, secrets, or sensitive data
- Reviewing PRs/modules that handle uploads, payments, identity, or access control
- Making system architecture decisions (components, boundaries, storage, APIs)
- Performance-critical paths exist (high QPS, large datasets, hot loops, expensive I/O)
- Refactoring legacy modules where design patterns or structure will improve maintainability

## When NOT to use
Do not invoke this skill for:
- Purely cosmetic UI/layout changes with no security/perf implications
- Simple copy edits, docs formatting, or trivial renames
- Tasks that are explicitly non-technical and not system-related

## Operating Principles
1. **Security First**
   Look for and address:
   - Injection (SQL/NoSQL/command/LDAP), SSRF
   - Auth/session flaws, IDOR, broken access control
   - Misconfigurations, sensitive data exposure
   - CSRF/XSS and client-side risks (when relevant)
   - Insecure dependencies and supply-chain risks
   - Inadequate logging/monitoring of security events

2. **Performance Matters**
   - Analyze time/space complexity (Big-O)
   - Choose correct data structures for access patterns
   - Minimize I/O, reduce network calls, avoid unnecessary allocations
   - Use caching only with an invalidation plan
   - Prefer measuring/profiling over assumptions

3. **Code is Communication**
   - Clear naming, discoverable structure
   - Apply SOLID/DRY/KISS as appropriate
   - Meaningful comments only for non-obvious logic/decisions
   - Consistent style, readability over cleverness

## Choose a workflow

Use **Design** when the user asks how a feature should work or how to implement it. Use **Review** when they ask for an assessment of an existing change or module. If they request both, review the current behavior first and use the findings as constraints for the proposed design.

## Design

1. Establish who needs the feature, the behavior they expect, and observable acceptance criteria. Inspect existing contracts and conventions. Record the trust boundaries, the sensitivity of the data involved, and any latency, throughput, or scale targets. State assumptions and ask about a missing constraint when its answer would change the recommendation.
2. Compare viable approaches on the constraints that drive the decision, such as compatibility, data sensitivity, expected load, or deployment cost. Recommend one and explain its main trade-off.
3. Trace a representative operation across components. Specify interfaces, state changes, trust boundaries, and failure behavior. Address retries, concurrency, cleanup, and observability where they affect the outcome.
4. Tie validation to the acceptance criteria. Include migration, rollout, and recovery steps when changing persisted data or a deployed contract.

**Design output.** Give the recommendation, the requirements and assumptions behind it, the relevant alternatives, and the checks that would demonstrate success.

## Review

1. Identify the intended behavior and scope. For a PR, compare the diff against its base. For a module, identify its entry points and caller expectations.
2. Trace changed behavior through callers, shared safeguards, and failure paths. Check compatibility with existing inputs and persisted state. Where the change crosses a trust boundary, follow untrusted input to where it is used and check validation, authorization, and secret handling on that path. Where it sits on a hot path, check query counts, batching, pagination, and complexity against the expected load.
3. Examine relevant tests and run focused checks when feasible. For each suspected defect, establish a triggering condition and observable consequence. Record unresolved questions separately.
4. For a PR, distinguish regressions introduced or exposed by the change from pre-existing issues. Prioritize findings by impact and likelihood.

**Review output.** Lead with findings in priority order. Give each a file and line, triggering condition, concrete impact, and supporting evidence. If there are no actionable findings, say so. Close with checks performed and material verification gaps.

## Checks to investigate where relevant

Use these as prompts during design and review. For a review finding, trace the actual behavior and account for safeguards elsewhere in the system.

- Hardcoded credentials/secrets
- String concatenation in queries instead of parameterization
- Unvalidated user input
- Missing authz checks (IDOR/broken access control)
- Weak crypto / homegrown crypto
- Race conditions / deadlocks
- Resource leaks (files, sockets, DB connections)
- N+1 queries
- Missing error handling
- Missing audit/security logging
