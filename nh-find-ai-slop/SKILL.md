---
name: nh-find-ai-slop
description: Find AI slop in a diff, pull request, or module, meaning code that works but should not exist in this form. Looks for handrolled versions of what the standard library, a dependency, or the project already provides (crypto, parsers, encoders, helpers), validation and error paths nothing requires, needless wrappers and copies, unexplained constants, and comments that restate, pad, or contradict the code. Use when asked to check for AI slop, simplify or clean up AI-generated code, audit code comments, or as a pass before reviewing a large AI-written change. Does not look for bugs. Use nh-review-code-changes for that.
---

# Find AI slop

Review the requested diff or module. Report concrete opportunities to delete, replace, or clarify code and comments. Authorship is irrelevant. Keep a review request read-only unless the user also asks for edits.

## Take inventory first

Working code is the starting point here. The question for each piece is whether it needs to exist in this form.

Read the repository's contributor guide, agent instructions, and style documents first. Run the checks the project already has, such as compiler warnings, the linter, and dead-code detection, and take their output as given. Spend review effort on what those tools cannot see.

Before judging anything, list what is in scope:

- every function that implements a named algorithm or a general-purpose operation
- every validation, assertion, error return, and fallback
- every wrapper, forwarding method, and piece of stored state
- every cast, type assertion, unchecked conversion, and lint or warning suppression
- every numeric literal, size, limit, and timeout
- every comment and doc block

Work through the whole list. For a change too large for one pass, split it by file or module, cover each part, and say which parts you did not read. For a large module, make two independent passes and report the union. Mark the findings both passes reached.

## Find the smaller implementation

- Establish the behavior callers rely on. Read the relevant contract, call sites, tests, and a nearby implementation solving a similar problem. A passing test may enshrine an incidental output or a particular sequence of internal calls.
- For custom algorithms, parsers, codecs, crypto, collection helpers, or framework plumbing, search by **operation** as well as by local symbol name. Check language constructs, the standard library, configured framework features, installed dependencies, and existing project helpers. Name the exact replacement and verify its signature and semantics in the **supported version and target**. A similarly named API is only a lead.
- Compare the differences that matter at the call site: accepted inputs, output representation, errors, ownership, side effects, resource bounds, and security guarantees as applicable. Keep the smallest adapter that supplies a required difference. Call out a new dependency or runtime upgrade if the replacement needs one.
- Trace pass-through wrappers, parallel state, redundant conversions or copies, repeated validation, speculative options, and unreachable fallbacks to their consumers. Identify what the extra layer buys before recommending deletion. Before calling code unused, search for uses a symbol search misses: reflection and lookup by string, framework or dependency-injection registration, serialization, configuration files, generated code, and callers outside the repository. Say when the only callers are tests. Check trust boundaries and differences between supported targets where relevant.
- For each validation, defensive branch, error return, and fallback, name the contract, specification rule, or caller that requires it, and an input that reaches it. Propose removal when no input can reach it, when an earlier step already guarantees the condition, or when the contract assigns that duty to another component. When a function cannot fail, propose a signature that says so. Give a check that does expensive work on a hot path the closest look. Keep a repeated check when you can name what it protects, such as data that changed in between or a second entry point.
- For each cast, type assertion, unchecked conversion, `unreachable`, uninitialized value, and suppression, look for the reason it is safe. Propose removing the escape where the type system can express the fact, such as a cast used only to silence an error or a runtime type test on a value whose type is known. Where the escape is needed, propose a one-line reason beside it. Flag changes that loosen lint, type-check, or test configuration to make a check pass.
- Compare naming, parameter order, error handling, and abstractions with precedent the change did not write: code that predates it, the repository guidance you read, and the language's standard library and style guide. When the whole module is new, its own files are not evidence of a convention. Look for habits carried over from another language: accessor or forwarding methods where direct access is the idiom, copies where a pointer, reference, or iterator is usual, and parameter names that are accurate for only some callers. Cite the precedent and explain the practical cost of the deviation. Skip personal preferences and formatter trivia.

## Read the comments against the code

Read every added or changed comment in scope, plus existing comments whose subject changed. Include docstrings, examples, TODOs, and claims embedded in test names.

- **Check truth.** Trace claims about ordering, units, ownership, lifetime, defaults, errors, and guarantees through the actual branches. For a claim about what a caller does or guarantees, such as "the caller has verified the input", open at least one production caller and confirm it. For a reference to another symbol, check that the path exists as written. Check worked examples against real inputs and outputs. If the code and comment disagree, use the public contract, spec, or caller to decide which needs correcting. When intent is uncertain, surface the precise question. Rewriting the comment could hide a real defect.
- **Check purpose.** When the repository guidance sets a comment policy, that policy is the bar. Under a default of no comments, keep a comment only if it fits one of the reasons the guidance lists. An accurate comment that restates what a function does, takes, or returns does not qualify, however well written. In every case, mentally delete the comment. If the next reader loses only a paraphrase of a clear name, a line-by-line narration, a template heading, or a history of the edit, suggest deletion. Apply the same to a sentence that would read equally well above any other function in any other project: "handles errors gracefully" says nothing, "retries only on 5xx" does. `references/comment-tells.md` lists the common patterns. Keep non-obvious preconditions, reasons, protocol rules, and regression history that explain a current constraint. Preserve license notices, tool directives, and generated-file markers. A comment worth keeping can still be too long: when a paragraph surrounds a fact that fits in a line or two, propose the short version.
- **Check what is missing.** For each literal, size, limit, and non-obvious ordering from the inventory, ask whether a newcomer could tell where it comes from. When the value comes from a specification, a standard, or another implementation, propose a one-line comment that names the source, with a link or section. Propose a named constant for a literal that repeats. A module header should say what the module implements and point to its specification. Replace a vague reference, such as "the cases above", with the names. Leave alone values whose name already explains them.
- **Check fit.** Read the surrounding module as a newcomer would. Shorten repetitive helper docs, and consolidate duplicated contract text at its owner. Flag a term that appears nowhere in the code or the specification, and propose the name the code already uses. Where a sentence packs several facts into one clause, propose plainer wording or short steps. A complex module may warrant a design explanation or a worked example. Judge it on accuracy and what it teaches.

## What not to flag

- Code that differs from how you would write it but matches the project's established practice.
- Anything the formatter or linter already decides.
- Section separators and other comment conventions the file or project already uses consistently.
- A long comment in a complex module that teaches the design and is accurate.
- A repeated check whose purpose you can name.
- A wrapper that marks a public or trust boundary, or one that tests or other targets rely on.
- Regression notes and issue links that explain a constraint still in force.
- Code outside the requested scope, unless the change made it redundant.

## Worked examples

**A test keeps a custom signer alive.** A protocol supplies a signed-message vector. Its verifier must accept that vector, but several signatures are valid for the same message. A test that requires the signer to reproduce the vector byte for byte can lock in a custom nonce-generation routine. Check whether the standard library can sign the same prehashed digest and satisfy the required signature format and canonicalization rules. If it can, use the library signer, keep the known-vector verification test, and verify newly signed content against the expected key and digest. Keep byte-for-byte assertions wherever the specification requires reproducible output.

**A scratch buffer looks redundant.** A writer reserves three bytes for a list-length prefix, then shifts the payload back when the final prefix needs only one byte. During encoding it can need two bytes more than the final message occupies. Before deciding, test a short list with the destination sized exactly to its final encoding. If direct writing succeeds, or callers can size the destination for the temporary prefix, propose writing into the caller's buffer and deleting the scratch copy. If it fails on that valid input and callers cannot provide the room, retain the scratch space and propose a short comment explaining the reservation. The test decides, in either direction.

## Report

Label each finding and lead with the most severe:

- **Must fix.** A handrolled security-sensitive routine, such as cryptography, parsing of untrusted input, or authentication, that an existing API provides. A comment or doc that states something false.
- **Should fix.** Other handrolled or duplicated code with a verified replacement, checks and error paths nothing requires, redundant copies or state, misleading names, unexplained escapes from the type system, and departures from an established idiom.
- **Nit.** Missing explanations, narration, and comment wording. Group filler comments into one finding per file.

For each, identify the file and line, the specific code or claim, the smallest proposed edit, and the evidence that supports it. For replacements, name the API and any remaining adapter. For conflicting comments, identify the authoritative behavior. When a deletion rests on the repository's comment policy, say so and cite the file and rule, so the reader can tell a policy call from a claim that the comment is wrong. Suggest a focused check when equivalence depends on an edge case. Keep unverified candidates separate and say what evidence is missing. When the same mechanical finding recurs, recommend a lint rule or compiler setting that would catch it. If nothing actionable survives these checks, say so.
