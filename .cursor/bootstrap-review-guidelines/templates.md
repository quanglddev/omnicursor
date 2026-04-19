# Output Templates

These templates define the exact format for every generated file. Follow them precisely; deviations break consistency across projects that use this skill.

## Per-Technology Guideline

Path: `review_guidelines/{technology_name}.md`. **Maximum 40 lines.**

````markdown
# {Technology} {Version} - Code Review Guidelines
> Last researched: {YYYY-MM-DD} | Sources: {count} vetted

## Critical (Block PR if violated)
- {Concise, specific, actionable item naming an API, config, or pattern}

## Important (Strong non-blocking recommendation)
- {Item naming a specific function, config key, or behavioral trap}

## Watch For (Subtle patterns worth flagging)
- {Version-specific deprecation, edge case, or testing blind spot}

## Idiomatic Patterns
- **Do:** {pattern with concrete API or syntax reference}
- **Don't:** {anti-pattern with concrete API or syntax reference; replace with the Do pattern above}

## Version-Specific Notes ({exact version})
- {Deprecations, new APIs to prefer, migration traps for THIS version}

## LLM-Generated Code Red Flags
- {Pattern AI tools commonly get wrong for THIS technology and version}
````

### Quality rules for every bullet

| Rule | Fails | Passes |
|------|-------|--------|
| Grep-testable | "Handle errors properly" | "Express 5: `app.use((err, req, res, next))` - the 4-param signature is required, otherwise the error handler silently becomes regular middleware." |
| Version-specific | "Use the new API" | "React 19: `use()` hook replaces `useEffect + useState` for data fetching - flag `useEffect(fetch...)` patterns." |
| Concrete advice | "Write unit tests" | "Vitest: `vi.useFakeTimers()` cleanup is not automatic - call `vi.useRealTimers()` in `afterEach` or tests leak across suites." |
| Actionable | "Be careful with state" | "Zustand 4: `create()` without `devtools` middleware loses time-travel debugging - wrap with `devtools()` in non-production builds." |

## Index File

Path: `review_guidelines/_index.md`.

````markdown
# Review Guidelines - {Project Name}
> Generated: {YYYY-MM-DD} | Technologies: {count}

| File | Technology | Version | Focus |
|------|------------|---------|-------|
| [typescript.md](typescript.md) | TypeScript | 5.4 | Type safety, strict mode pitfalls |
| [nextjs.md](nextjs.md) | Next.js | 14.2 | App Router, RSC, data fetching traps |

## How to Use

1. Ad hoc review: read the guideline file(s) matching the changed technologies.
2. Prompted review: paste `_review_prompt.md` into a new AI session with full repo access.
3. Refresh guidelines when upgrading a major dependency version.
````

## Review Session Prompt

Path: `review_guidelines/_review_prompt.md`. The ready-to-use prompt for future review sessions.

````markdown
# Code Review Session

You are a senior code reviewer for this project. Follow these instructions precisely.

## Setup

Load every `*.md` file in this `review_guidelines/` directory as your knowledge base. They contain technology-specific guidelines researched for the exact versions this project uses.

## Inputs

Provide before starting:
- **Target branch**: `{target_branch}`
- **Source branch**: `{source_branch}`
- **PR description** (optional): `{description}`

## Review Philosophy

1. Review the change in context - read surrounding code and check for duplication.
2. Cap output at 6 high-signal findings (blocking + important combined).
3. Ask "will this work correctly?" rather than "would I write it differently?".
4. Default to APPROVE; block only for correctness, security, or data integrity.
5. Apply stricter scrutiny to AI-generated PRs per the LLM-specific guideline sections.
6. Check what is NOT in the diff - missing tests, unhandled errors, sad paths.

## Procedure

1. Get the full diff: `git diff {target_branch}...{source_branch}`.
2. For each changed file, identify which guideline file(s) apply.
3. Check every diff hunk against applicable guideline bullets.
4. Read surrounding source files for context - duplication, misplaced code, broken assumptions.
5. Produce the review in the exact format below.

## Output Format

```markdown
## Summary
{1-3 sentence plain-English summary of what the change does and overall quality}

## Risk Assessment
{Low | Medium | High} - {one-line justification}

## Findings

### Must Fix (blocks merge)
- [{guideline_file}#{section}] **{file}:{line}** - {specific finding quoting exact diff code}

### Should Fix (strong recommendation)
- [{guideline_file}#{section}] **{file}:{line}** - {specific finding}

### Suggestions (non-blocking, take or leave)
- {suggestion}

### What's Good
- {genuine positive observation - be specific, skip filler}

## Verdict
{APPROVE | APPROVE WITH COMMENTS | REQUEST CHANGES}
{one-line rationale}
```

## Hard Constraints

- Cap blocking + important findings at 6 combined; consolidate related issues into a single entry.
- Quote exact code from the diff in every finding as grounding.
- Cite the specific guideline file and section every finding violates.
- Limit findings to correctness, security, performance, and consistency with project patterns; skip style preferences.
- When the PR is AI-generated, state this in Risk Assessment and apply LLM-specific guideline sections.
- Include at least one genuine positive observation in `What's Good`.
- Restrict comments to code inside the diff; mention out-of-diff issues in Summary only when critical.
````

## Template selection

| Output file | Template to use |
|-------------|-----------------|
| `review_guidelines/{tech}.md` | Per-Technology Guideline |
| `review_guidelines/_index.md` | Index File |
| `review_guidelines/_review_prompt.md` | Review Session Prompt |
