---
name: reduce-code-bloat
description: Use when you have just generated or modified a source file, before committing or declaring work done. Use when a file exceeds 300 lines. Use when similar code patterns appear in multiple places. Use when the user mentions: code duplication, extract shared components, extract common components, refactor duplication, repeated code, code bloat, 重复代码, 公共组件, 行数超标, file too long, or when you catch yourself thinking "I'll clean this up later."
---

# Reduce Code Bloat

## After Generating Code

Check every modified source file:

```
if any file > 800 lines → MUST extract before claiming done. No exceptions.
if any file > 500 lines → MUST produce an extraction plan. Deferral allowed only with a concrete TODO (time + target).
if any file > 300 lines → MUST list suspected duplication patterns.
modified ≥2 files → MUST scan for cross-file duplication. If ≥3 patterns found, extract regardless of individual file sizes.
```

Skip only these file types: config files (webpack, vite, eslint, tailwind), `*.d.ts`, `*.test.*`, `*.spec.*`, SQL migrations, code blocks marked `@no-extract`.

## Detection Levels

| Level | Type | Rule | Signal |
|-------|------|------|--------|
| L1 | Copy-Paste | ≥2 identical blocks of ≥5 lines | Same code, different location |
| L2 | Structural Duplicate | Same skeleton, different parameters; appears ≥3 times | Same JSX shape, same function signature pattern, only props/data differ |
| L3 | Semantic Duplicate | Different implementation, same function | Two functions with same input→output (formatDate vs formatDateISO) |

## Where to Extract

| Duplication Scope | Target |
|-------------------|--------|
| Same file | Extract as internal function/component |
| Same directory (≥2 files share it) | `./shared.ts` or `./components/common/` |
| Cross-directory (≥3 files share it) | `src/common/` or `src/shared/` |

## Execution Steps

1. **Scan** — list modified files, count lines per file, flag files >300 lines and multi-file changes.
2. **Detect** — search for ≥5-line identical blocks (L1), ≥3 structurally similar patterns (L2), equivalent functions with different names (L3).
3. **Respond** — 300-500: report patterns found. 500-800: extraction plan + timed TODO. 800+: mandatory extraction.
4. **Extract** — move shared code to target location. Replace all call sites. Verify after EACH extraction, not just at the end.
5. **Verify** — check extracted component size and responsibility, original file line reduction, and that all tests still pass.

## Wrong vs. Right

```
Wrong:  "I scanned the files, nothing looked duplicated."
        → No evidence. Unverifiable. Not acceptable.

Right:  "Checked UserList.tsx vs UserDetail.tsx: same Modal pattern (28 lines),
        same table sort hook (32 lines), identical useDebounce (15 lines).
        Total 4 cross-file patterns. Extracting to src/common/."
        → Lists file pairs, pattern types, line counts, and target.
```

```
Wrong:  "Payment handler 950 lines — but manager said ship it today."
        → Authority does not override the 800-line rule.
        Either extract OR explain to manager WHY 30 min refactor is needed.

Right:  "Payment handler 950 lines. 3 duplication patterns found.
        Extracting validation (90 lines), error formatting (40 lines),
        query wrappers (75 lines). Will reduce file to ~745 lines.
        Starting extraction now — 30 min. THEN PR."
```

## Do Not

Each line is a specific rationalization that is explicitly forbidden:

- Do not commit an 800+ line file with unextracted duplication. Not even "for now."
- Do not claim extraction is done after doing only the easiest 1 of N patterns.
- Do not cite manager/client authority as reason to skip. The 800-line rule does not yield to authority.
- Do not dismiss cross-file duplication because "each file individually is under 500 lines." Cross-file is an independent check.
- Do not say "I scanned, didn't find anything" without listing which file pairs you checked and what pattern types you looked for.
- Do not skip verification. "Looks right" is not verification. Run the tests or confirm in browser.
- Do not claim a file is "clean enough" based on subjective judgment. Use detection results.
- Do not file a tech-debt ticket as substitute for extraction on 800+ line files.
- Do not treat small duplications (<10 lines) as ignorable. They accumulate.

## Common Mistakes

Each is a detectable error:

- Scanning only individual file sizes, missing cross-file patterns
- Detecting only L1 copy-paste, skipping L2 structural and L3 semantic duplicates
- Finding excuses for 800+ lines when the rule has zero exceptions
- Extracting one pattern then claiming complete
- Scanning without documenting file pairs and pattern types checked
- Extracting without verifying (missing test run or browser confirmation)

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Oversized file not caught | Did you scan line count BEFORE declaring done? |
| Cross-file duplication missed | List every file pair modified. Compare each pair. |
| Extraction broke something | Did you verify after EACH extraction, or only at the end? |
| "No duplication found" on 800+ file | Re-scan with L1+L2+L3. 800+ lines almost always has structural repeats. |
| TODO never gets done | TODO must include a concrete time. "Tomorrow 9am before review" not "sometime later." |
