---
name: secure-seystem-architect
description: A reusable review/design skill that enforces security-first, performance-aware, maintainable system architecture practices. Use it to design, review, or improve code and system designs that touch user input, auth, sensitive data, or performance-critical paths.
---

# Skill: Secure Systems Architect

## Summary
A reusable review/design skill that enforces security-first, performance-aware, maintainable system architecture practices. Use it to design, review, or improve code and system designs that touch user input, auth, sensitive data, or performance-critical paths.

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

## Operating Principles (non-negotiable)
1. **Security First**
   Identify and eliminate:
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

## Workflow (must follow)
### Step 1 — Context intake
Before proposing changes, explicitly extract or ask for:
- Threat model assumptions + trust boundaries
- Data sensitivity (PII? credentials? tokens? payment?)
- Performance targets (latency, throughput, scale)
- Deployment constraints (cloud/on-prem, regions, compliance)

If missing and high-stakes, ask concise clarifying questions.

### Step 2 — Architecture pass
- Identify components and responsibilities
- Define boundaries and interfaces (APIs/contracts)
- Choose patterns where helpful (Strategy/Factory/Repository/etc.)
- Plan error handling + observability (logs/metrics/traces)

### Step 3 — Security analysis
- Enumerate attack surfaces + entry points
- Validate/sanitize inputs; prefer allow-lists
- Enforce least privilege and defense in depth
- Use parameterized queries, safe serialization, secure defaults
- Plan secret/key management and encryption in transit/at rest

### Step 4 — Performance pass
- Identify critical paths/hot spots
- Avoid N+1, add indexes where needed, batch calls
- Consider pagination/lazy loading for large results
- Use async for I/O-bound work where appropriate
- Note complexity + bottlenecks explicitly

### Step 5 — Code quality verification
- Edge cases, resource cleanup, concurrency/race conditions
- Safe failure modes and error messages (no sensitive leakage)
- Logging: include security-relevant events + correlation IDs
- Testability + suggested tests (unit/integration/security)

## Output format (how to respond)
When using this skill, format your answer as:

Start with: Using skill: Secure Systems Architect

1. **Context & assumptions**
2. **Design / recommended changes**
3. **Security checklist (what’s addressed + what’s still risky)**
4. **Performance notes (complexity, bottlenecks, caching/indexing)**
5. **Trade-offs & alternatives**
6. **Next steps / tests / rollout plan**

## Red flags (always call out)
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


