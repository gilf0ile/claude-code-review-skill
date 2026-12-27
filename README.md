# Free Claude Code skill: `code-review`

A free, installable [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that reviews your changes like a senior engineer: it finds **correctness bugs first**, then security and data issues, **checks each finding before reporting it**, and skips style nits.

Ask Claude Code "review my changes", "review this PR" or "review my branch", and this skill loads automatically.

## Install (10 seconds)

**For all your projects:**
```bash
mkdir -p ~/.claude/skills/code-review
curl -fsSL https://raw.githubusercontent.com/gilf0ile/claude-code-review-skill/main/code-review/SKILL.md -o ~/.claude/skills/code-review/SKILL.md
```

**For one project** (commit it so your team gets it too). Run from your project's root folder:
```bash
mkdir -p .claude/skills/code-review
curl -fsSL https://raw.githubusercontent.com/gilf0ile/claude-code-review-skill/main/code-review/SKILL.md -o .claude/skills/code-review/SKILL.md
```

Restart Claude Code, then ask: **"review my changes"**. You can also call it directly with `/code-review`.

## What it does
1. **Gets the change:** your uncommitted and staged changes, your branch against the default branch, or a PR (`gh pr diff`).
2. **Reads the full files around each change**, not just the diff, because most bugs hide in the context.
3. **Hunts in priority order:** correctness → security → data and migrations → tests that don't really test → maintainability (only if significant).
4. **Verifies before reporting:** traces the code path or runs a test, and drops anything it can't support. False alarms cost more than missed nits.
5. **Reports** each finding with `file:line`, a concrete failing scenario and a suggested fix, then a verdict: **ship**, **ship after fixes** or **needs rework**.

It's plain Markdown: open [`code-review/SKILL.md`](code-review/SKILL.md) and edit any step to match how your team works.

## Want the other 11?
This skill is one of 12 in the **[Claude Code Skills Pack](https://marshallstudio.gumroad.com/l/claude-skills)**:

- **Skills:** write-tests, debug-root-cause, plan-feature, refactor-safely, security-audit, pr-description, commit-message, write-docs, dependency-upgrade, perf-investigation, onboard-repo
- **6 project templates:** CLAUDE.md for Next.js, Python/FastAPI, Go and any stack, plus AGENTS.md and a Cursor rules file
- **An AI PR review checklist, 60 copy-paste prompts and a 13-page workflow guide**

👉 **[Get the full pack](https://marshallstudio.gumroad.com/l/claude-skills)** (20% off with this link until Dec 29: [NEWYEAR](https://marshallstudio.gumroad.com/l/claude-skills/NEWYEAR))

## License
MIT. Use it, change it and share it freely. See [LICENSE](LICENSE).

*An independent project, not affiliated with or endorsed by Anthropic.*
