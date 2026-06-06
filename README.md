# reduce-code-bloat

Detects code duplication after Claude Code generates or modifies files. Extracts repeated components to shared locations before they become tech debt.

## Install

```bash
cp -r reduce-code-bloat ~/.claude/skills/
```

## Triggers

Activates automatically when:
- A modified file exceeds 300 lines
- Two or more files are modified (cross-file scan)
- User mentions duplication, extraction, or code bloat

## Three-Tier Response

| Lines | Action |
|-------|--------|
| 300—500 | List suspected duplication |
| 500—800 | Produce extraction plan + timed TODO |
| 800+ | Mandatory extraction before declaring done |

## Detection

- **L1** — Copy-paste (identical ≥5-line blocks)
- **L2** — Structural duplicate (same skeleton, different props)
- **L3** — Semantic duplicate (different code, same input→output)

Skips: config files, `*.d.ts`, test files, SQL migrations, `@no-extract` blocks.

## Rules This Skill Follows Itself

- Body is pure instructions — no philosophy, no background
- Every rule has a wrong/right pair
- "Do Not" list is composed of specific negations
- Common Mistakes are detectable errors
- Troubleshooting table covers 5 failure modes
