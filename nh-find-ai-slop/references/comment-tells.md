# Comment tells

Patterns that mark a comment as filler. Each one fails the same test: delete it and the reader loses nothing. Report all the instances in a file as one grouped finding with their line numbers.

- **Banner or separator.** A section label wrapped in repeated characters, box drawing, or capitals. Leave these alone where the file or project already uses them consistently.
- **Restated code.** The comment repeats the name or statement beside it, such as `// User class` above a class named `User`.
- **Step narration.** `Step 1`, `First`, `Next`, `Finally` above statements whose order the code already shows.
- **Comment on every line.** When each statement has one, the one that matters is hidden among them.
- **Empty label.** `Main logic`, `Helper function`, `Error handling`, `Note: this is important`.
- **Vague TODO.** `TODO: improve this`, `Add more validation`. A TODO should name a task and say what triggers it.
- **Signature echo.** A doc block whose parameter and return lines repeat the signature without adding a rule, unit, or edge case.
- **End marker.** `} // end if`, `# end of function`.
- **Decorative emoji.**
- **Edit history.** What changed, what the code used to do, or a reply to a reviewer. That belongs in the commit message.
- **Stiff or loud wording.** A full formal sentence, or capitals, where a short plain note would do.
- **The same template on every function.** Identical headings or doc structure repeated regardless of what each function needs.

A comment is not filler when it carries a precondition, a reason, a protocol rule, a unit, a workaround, a security or concurrency note, or a license or tool directive. Those still have to be short: judge their length as well as their content.
