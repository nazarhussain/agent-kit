---
name: nh-design-software
description: Design a software feature or solution, compare implementation approaches, or critique an architecture proposal before implementation. Use for decisions about behavior, APIs, component boundaries, data, security, and performance.
---

# Design software

1. **Define success.** Identify who needs the feature, the problem they encounter today, and an observable acceptance criterion. Inspect existing contracts and conventions. Record relevant trust boundaries, data sensitivity, latency, throughput, and scale targets. Ask about a missing constraint when its answer would change the decision.
2. **Test the premise.** Walk through the current implementation against those criteria. Include keeping it as a candidate. If it falls short, identify the unmet requirement and check whether extending an existing mechanism would satisfy it. For example, before introducing a second queue, identify the delivery or ordering guarantee the current queue cannot provide.
3. **Choose an approach.** Compare viable options on the constraints that drive the decision. Account for new state to maintain, dependencies, operational cost, and effects on existing consumers. When challenging a proposal, give a concrete alternative or identify the evidence needed to decide.
4. **Trace the proposed behavior.** Follow a representative operation from its entry point through component interfaces and persisted state. Identify who owns each state change and what callers observe after failure, retry, or concurrent execution. At trust boundaries, specify validation, authorization, and secret handling. On hot paths, estimate work at the expected load, explain cache invalidation where applicable, and identify what needs measurement.
5. **Show how to validate and release it.** Connect each acceptance criterion to an observable check. For changes to a deployed contract, include migration, rollout, observability, and recovery where relevant. Check consumers such as dashboards and automation as well as code callers.

Lead with the recommendation. Explain the decisive trade-off, assumptions, and checks that would demonstrate success. List the questions that remain open and what would settle each. Keep a small decision brief. For a request that also asks for an implementation review, use the review findings as constraints on the design.
