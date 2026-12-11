---
name: nh-review-code-changes
description: Review an implementation, pull request, diff, or existing module for correctness, regressions, and maintainability. Use for ordinary logic changes as well as changes involving APIs, sensitive data, trust boundaries, and hot paths.
---

# Review code changes

## Establish scope

Identify the intended behavior from the request, contract, or specification. Compare what the description and changed comments claim with what the code does. A comment that contradicts the code is a defect. For a PR, record the reviewed head commit and inspect the diff against its base. For local edits, include the requested working-tree or staged changes. For a module, identify its entry points and caller expectations.

Trace behavior through callers, shared safeguards, persisted data, and failure paths. Inspect unchanged consumers when a changed contract can affect them, including configuration, dashboards, and automation. Consult relevant project conventions and prior review lessons. On a follow-up, recheck earlier findings against the current code.

## Check necessity first

Before the checks below, ask whether the new code needs to exist in this form. Correctness review is wasted on code that should be deleted or replaced.

- For a small change, ask two questions as you read: does the language, standard library, a dependency, or the project already provide this helper, and what requires each new validation, error path, and fallback.
- For a larger change, ask the user before starting whether to run the `nh-find-ai-slop` skill on it first, and say that it adds a separate pass. Follow a preference already given in the request without asking. If no one can answer, or that skill is unavailable, apply the two questions to every new helper and check, and say in the report that the full check was not run.
- If the change is yours to edit, apply the findings you accept and review the result.
- If it is someone else's, carry the findings forward. Skip detailed review of code proposed for removal or replacement, and mark any other finding on that code as moot if the removal is accepted.
- A defect that is exploitable or loses data is reported regardless, even in code proposed for removal.

## Select checks from the change

Take each check the change calls for as its own pass, and keep each finding within the scope of the check that produced it.

- **Approach.** Ask whether the change is needed, whether an existing mechanism or a smaller change would meet the same requirement, and whether it fixes the cause or a symptom. Count new state, error paths, and test surface as costs. Raise at most three objections, ranked, each with a concrete alternative. Say so when the approach is sound.
- **Correctness.** Follow a reachable input or state through the affected operation. Compare the observed or inferred result with the required behavior. For retries and concurrency, check partial completion, duplicate effects, error propagation, and cleanup.
- **Security.** Where data crosses a trust boundary, follow it to its use. Verify validation, authorization, and secret handling, including protections supplied by middleware. For changed dependencies, installation steps, or build, release, and CI scripts, inspect the permissions and behavior they introduce. In outside contributions, question code with no clear purpose, obfuscation, and unexpected network calls.
- **Performance.** On a hot path, check query counts, batching, pagination, allocations, and complexity against the expected load. Check cache invalidation. Use measurements where available and identify estimates as such.
- **Architecture and maintainability.** For a boundary objection, identify the boundary, a consumer, and the concrete cost of the new dependency. For a convention objection, cite the repository rule or a comparable example and explain why the deviation matters.
- **Tests.** Trace an acceptance criterion from a supported entry point to an observable assertion. For a regression test, check whether the previous behavior would fail that assertion. For example, a retry test that asserts eventual success may still pass when the operation writes twice. Run focused checks where feasible.

## Red flags

Look for these in every review. Report one when you have traced it to a reachable path, accounting for safeguards elsewhere in the system.

- Hardcoded credentials or secrets
- Queries or commands built by string concatenation (SQL, NoSQL, shell, LDAP injection)
- Unvalidated user input, including server-side requests to user-supplied URLs (SSRF) and unescaped output (XSS)
- State-changing requests without CSRF protection
- Missing authorization checks (IDOR, broken access control)
- Weak or homegrown cryptography
- Race conditions and deadlocks
- Resource leaks (files, sockets, database connections)
- N+1 queries
- Missing error handling, or errors that expose sensitive detail
- Missing audit or security logging

## Independent passes for larger changes

Use independent reviewers when the change is large (roughly 300 changed lines or more), crosses a trust boundary or hot path, or the user asks for it. Review smaller changes in a single pass.

Run three reviewers in parallel, each with one group of checks:

1. Correctness, tests, and performance
2. Security, red flags, and changed dependencies or scripts
3. Approach, architecture, and maintainability

Run the necessity check before starting them. Give each reviewer the diff, the reviewed head commit, the list of changed files, the intended behavior, the code proposed for removal or replacement, the checks in its group, and the reporting requirements below. Tell it which groups belong to the other reviewers. Leave out your own suspicions so each reviewer reads the change fresh.

Treat what comes back as leads. Confirm the triggering condition of each one yourself before reporting it, and drop those you cannot confirm. Merge duplicates. When two reviewers reach the same defect independently, say so in the finding. Without a way to start parallel reviewers, make the same three passes one after another.

## Report findings

Lead with must-fix defects, then necessity findings, since accepting them can make later comments unnecessary, then the rest ordered by impact and likelihood. Label each as must fix, should fix, or nit. For each defect, give a file and line, the triggering condition, expected and actual behavior, and supporting evidence. Anchor PR regressions to the changed line that introduces or exposes them, even when the consequence occurs in an unchanged consumer. Distinguish pre-existing issues and unresolved questions from findings about the change.

If there are no actionable findings, say so. Give a verdict: approve, approve with comments, or request changes. Close with the checks performed and material verification gaps.
