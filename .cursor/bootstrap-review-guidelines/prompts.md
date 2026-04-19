# Subagent Prompts

Reusable prompts for Phase 3 research subagents and Phase 6 validation subagents. Each prompt is self-contained; copy verbatim and fill placeholders.

## Phase 3.2 - Research subagent prompt

Send this exact prompt to each general-purpose research subagent, one per technology, with placeholders filled.

````text
You are researching code review pitfalls for ONE specific technology.
Your output will be used to write a concise review guideline file.

TECHNOLOGY: {TECH_NAME}
VERSION: {EXACT_VERSION}
ROLE IN PROJECT: {ROLE}

PROJECT CONTEXT:
- Primary languages: {LANGUAGES}
- Framework: {FRAMEWORK}
- User instructions: {USER_INSTRUCTIONS or "None"}

RESEARCH TASK:
Search high-quality sources about {TECH_NAME} {VERSION} review pitfalls. Use web search when available. Target:
1. Official docs for {VERSION} - migration guides, breaking changes, deprecations
2. Core maintainer blog posts and changelogs
3. Production postmortems involving this technology
4. Conference talks and deep technical articles

Discard generic "top N tips" listicles. Extract only information SPECIFIC to {VERSION} and ACTIONABLE during code review.

EXTRACT THESE CATEGORIES (skip ones that do not apply):
1. CRITICAL ISSUES (block PR): correctness bugs, security vulnerabilities, data integrity risks, breaking changes from prior versions that catch people.
2. IMPORTANT PATTERNS (strong rec): performance anti-patterns, idiomatic vs commonly misused patterns, configuration that silently degrades behavior.
3. SUBTLE TRAPS: version-specific deprecations, testing blind spots, edge cases that surface in production but not development.
4. LLM-SPECIFIC RED FLAGS: patterns AI generators commonly get wrong for THIS technology - hallucinated APIs, outdated patterns, missing error handling, invented config options.

OUTPUT RULES:
- Each item must be specific enough to grep a code diff for.
- Each item must cite the exact version it applies to.
- Each item must be actionable - a reviewer reading it can spot the issue.
- Fewer than 3 items per category is fine - quality over quantity.
- Replace generic filler with concrete API, config, or pattern names; cut anything you cannot justify.
- End with sources consulted (URLs from web search) or state "built-in knowledge" if web search was unavailable.
````

## Phase 6 - Validator prompts

Launch in parallel as general-purpose subagents.

### Validator 1 - Specificity Audit

````text
Read every file in `review_guidelines/`. For each bullet, answer the question:
"Can a reviewer grep a code diff for this specific pattern?"

If the answer is no, flag the bullet as TOO_GENERIC and provide a rewrite that names a concrete API, config key, or pattern.

Return findings as a list of objects: {file, line, status, detail, fix}.
````

### Validator 2 - Accuracy Check

````text
Read every file in `review_guidelines/` plus the project configuration files.

Verify:
- Referenced APIs and config keys exist in the project's pinned version.
- Cited version numbers match the project's actual versions.
- Every guideline is consistent with the project's intentional patterns.

Flag mismatches as INACCURATE with a correction.

Return findings as a list of objects: {file, line, status, detail, fix}.
````

### Validator 3 - Completeness Check (only when FOCUS directives were given)

````text
Read source files in the focused paths. Identify technology-specific patterns or review concerns NOT covered by the existing guidelines.

Flag gaps as MISSING with a suggested addition that satisfies the 40-line and grep-testable rules.

Return findings as a list of objects: {file, gap, suggested addition}.
````
