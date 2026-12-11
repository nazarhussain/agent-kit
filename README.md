# my-ai-skills

Agent skills I use for software design and code review. Each skill is a directory under `skills/` with a `SKILL.md` that an agent loads when the task matches its description.

## Skills

| Skill | Use it to |
| --- | --- |
| [nh-design-software](skills/nh-design-software/SKILL.md) | Design a feature or system before writing code: define success, test the premise, choose an approach, and plan the release. |
| [nh-review-code-changes](skills/nh-review-code-changes/SKILL.md) | Review a pull request, diff, or module for correctness, security, performance, and maintainability. |
| [nh-find-ai-slop](skills/nh-find-ai-slop/SKILL.md) | Find code that works but should not exist in this form: handrolled versions of existing APIs, checks nothing requires, and comments that restate or contradict the code. |
| [nh-data-oriented-design](skills/nh-data-oriented-design/SKILL.md) | Apply data-oriented design when auditing or optimizing performance-sensitive code. |

## Install

Install all skills with the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add nazarhussain/my-ai-skills
```

Install one skill:

```sh
npx skills add nazarhussain/my-ai-skills --skill nh-find-ai-slop
```

To install by hand, copy a skill directory into your agent's skills folder, for example `~/.claude/skills/`.
