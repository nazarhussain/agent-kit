# Background reading and provenance

These references provide background, not a rigid checklist. Prefer current official documentation for language-specific APIs. No source is embedded or reproduced verbatim here.

## Foundations

- **Andrew Kelley, “A Practical Guide to Applying Data-Oriented Design” (Handmade Seattle, 2021)** — practical memory and representation changes, demonstrated with Zig/compiler-oriented examples. https://andrewkelley.me/ and https://vimeo.com/649009599
- **Mike Acton, “Data-Oriented Design and C++” (CppCon 2014)** — model the real workload and machine rather than starting with a domain object hierarchy. https://www.youtube.com/watch?v=rX0ItVEVjHc and https://cppcon.org/third-keynote-2014/
- **Richard Fabian, _Data-Oriented Design_** — extended treatment of data access, transformations, lookup, and layout. https://www.dataorienteddesign.com/dodbook/
- **Mike Acton, DOD agent operating rules (nagent)** — an example of translating data-first thinking into operational instructions for an agent. Read for perspective, not as a drop-in dependency. https://github.com/macton/nagent/blob/main/context/data-oriented-design.md
- **Floooh, “Handles Are the Better Pointers”** — motivations and tradeoffs for handles instead of pointer-based references. https://floooh.github.io/2018/06/17/handles-vs-pointers.html
- **Lucian Radu Teodorescu, “Revisiting Data-Oriented Design” (2022)** — includes how DOD can coexist with existing design approaches. https://accu.org/journals/overload/30/167/teodorescu/

## Skill packaging

- Open Agent Skills specification: https://agentskills.io/specification
- OpenAI Codex skills documentation: https://learn.chatgpt.com/docs/build-skills
- Google Gemini CLI skills documentation: https://geminicli.com/docs/cli/skills/
- Claude Code custom skills overview: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

## Reading route

1. Begin with Kelley's 2021 practical talk for transformations.
2. Read Acton and Fabian for problem framing, hardware, and workload modeling.
3. Study handle/index and layout tradeoffs for the specific subsystem.
4. Check the compiler/runtime version and actual project code before using an API or benchmarking.
