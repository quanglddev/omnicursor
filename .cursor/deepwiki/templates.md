# Deepwiki Templates

Structural reference loaded by the deepwiki rule. Covers directives, workflow, validation, guardrails, and per-page templates. Keep `## Source References` last on every page.

---

## Directives

Parse the user request for:

| Directive | Effect |
| --- | --- |
| `FOCUS: <paths>` | Deep coverage on listed paths; brief paragraph elsewhere. |
| `IGNORE: <paths>` | Exclude listed paths entirely. |
| (none) | Full coverage. |

Ask once if ambiguous.

---

## Workflow

### Phase 1 — Chunk the repo

Glob source files. Always skip:

```
node_modules/  vendor/  dist/  build/  bin/  obj/  .git/
__pycache__/  .next/  venv/  *.min.{js,css}  *.map
*.lock  *.sum  *.generated.*
```

Plus user `IGNORE` paths. Identify primary languages and frameworks from config files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `*.csproj`, `Makefile`, etc.).

Split into chunks by priority:

1. **Module/package boundary** — each app, package, or independently deployable unit.
2. **Domain layer** — within a module: API surface, business logic, data access, infra/config, shared utilities.
3. **Size threshold** — split when a chunk exceeds ~500–800 LOC or covers two distinct responsibilities.
4. **Leaf criterion** — stop when each chunk is one cohesive concern.

Target 5–20 chunks. Small repos (<2K LOC) fit ~5; monorepos may need 30+. Track each chunk: id, paths, one-line purpose, adjacent chunk ids.

### Phase 2 — Extract per chunk

For every chunk, read every listed file in full before writing. Produce the ten-section breakdown that becomes the body of `modules/<name>.md` (see template below). Ground every claim in code; state uncertainty rather than guess; mark `N/A — <reason>` only when a section genuinely doesn't apply.

### Phase 3 — Merge into navigable wiki

Group chunks into domain-oriented pages (not file-path-oriented). Resolve:

| Issue | Resolution |
| --- | --- |
| Terminology conflicts | Pick one term; note when the codebase itself is inconsistent. |
| Contradictions between chunks | Re-read source; if genuinely ambiguous, document both interpretations. |
| Redundancy | Merge duplicates; cross-reference instead of repeating. |
| Formatting drift | Consistent header levels, table syntax, code-block languages. |

Add a Cross-Reference Index (table: component/class/service → wiki section) when there are 10+ named entities.

### Phase 4 — Validate (mandatory; ≥5 checks)

Distribute checks across all five types; every type at least once.

| Check | What to verify |
| --- | --- |
| Accuracy | Class names, signatures, parameter types, config values, behavior match code. |
| Completeness | Every significant public API, edge case, and design choice in source files appears in the wiki. |
| Data flow | Walk the actual code path entry → exit; wiki matches reality at each stage. |
| Contract | Inter-chunk boundary: what caller invokes vs. what callee expects; error contracts. |
| Terminology | Same concept named consistently; defined terms; consistent capitalization of identifiers. |

Apply fixes; re-read source when in doubt. Append a Validation Summary block to `INDEX.md`:

```markdown
## Validation Summary

| Check Type | Section | Status | Detail |
| --- | --- | --- | --- |
| Accuracy | Domain Model | PASS | All claims verified |
| Completeness | src/api/ | FIXED | Added missing endpoint docs |

Validated: YYYY-MM-DD | Checks: N | Pass rate: P/N
```

---

## Guardrails

- **Never fabricate.** Every claim traces to code read.
- **Always validate.** Phase 4 is mandatory; ≥5 checks covering all five types.
- **Respect FOCUS/IGNORE.** Focused paths get full deep-dive; non-focused paths get a brief paragraph; ignored paths produce no pages.
- **Size discipline.** 50+ chunks: prioritize architecturally significant areas; summarize utilities and generated code; ask if scope unclear.
- **Idempotent.** Overwrite existing files; never numbered or date-suffixed variants.
- **Redact secrets.** Replace credentials, tokens, connection strings, API keys with `<REDACTED>`.
- **Report progress.** Announce per-phase counts (chunks found/analyzed, pages written, checks passed).

---

## Per-page templates

### overview.md

```markdown
# Overview

## Purpose
- [What this repo is for]
- [Primary users or consumers]

## Repo Layout
- [Top-level directories and roles]

## Entry Points
- [Main binaries, services, scripts; primary CLI/API entry]

## Key Artifacts
- [Important config files, artifacts, schemas]

## Key Workflows
- [Common commands or flows]

## Example Snippets
- [Short example: command, config, or output]

## Where to Start
- [Recommended first file or doc]
- [Recommended first command]

## How to Navigate
- [Module organization; how INDEX groups sections for this repo]

## Common Pitfalls
- [Known gotchas or constraints]

## Source References
- [path/to/source]
```

### architecture.md

```markdown
# Architecture

## System Context
- [External actors, integrations, boundaries]

## Components
- [Major services, packages, modules + responsibilities]

## Key Flows
- [Critical request or job paths]

## Diagrams
- ≥1 mermaid; preserve verbatim. Local images only if already present.

## Interfaces and Contracts
- [APIs, RPCs, message contracts, schemas]

## Key Parameters
- [Tables for critical config, env vars, runtime params]

## Error Handling and Reliability
- [Retries, timeouts, failure modes]

## Example Snippets
- [Short excerpt from config or entry file]

## Runtime and Deployment
- [Processes, containers, runtime topology]

## Scaling Notes
- [Throughput, concurrency, performance]

## Source References
- [path/to/source]
```

### dependencies.md

```markdown
# Dependencies

## Build and Runtime
- [Languages, build tools, core runtime libs]

## Dependency Details
- [Tables for versions, constraints, pinning]

## External Services
- [Databases, queues, APIs]

## Development Tools
- [Lint, test, tooling deps]

## Example Snippets
- [Lockfile, requirements, or config excerpt]

## Compatibility Notes
- [Platform constraints or known conflicts]

## Versioning Notes
- [Constraints or pinning rules]

## Source References
- [path/to/source]
```

### data-flow.md

```markdown
# Data Flow

## Primary Flows
- [Flow name]: [one-sentence summary]

## Step-by-Step
1. [Input/event]
2. [Processing step]
3. [Output/result]

## Inputs and Outputs

| Type | Name | Location | Description |
| --- | --- | --- | --- |
| Input | [name] | [file/CLI/env] | [purpose] |
| Output | [name] | [file/dir/API] | [purpose] |

## Data Structures
- [Key payloads or artifacts, with fields]

## Diagrams
- ≥1 mermaid; preserve verbatim.

## State and Storage
- [Datastores, caches, files]

## Example Snippets
- [Command, payload, or artifact example]

## Failure Modes
- [What can go wrong; how it's handled]

## Source References
- [path/to/source]
```

### modules/<module>.md (deep-dive)

Body equals the ten-section Phase-2 breakdown. Use `N/A — <reason>` when a section genuinely doesn't apply.

```markdown
# Module: [Module Name]

## Purpose & Responsibility
- [What this module owns; max 4 sentences]

## Public Interface
- [Exports, CLI commands, endpoints; signature + one-line semantics; table for endpoints]

## Internal Architecture
- [Patterns; why each over the obvious alternative; hierarchy if non-trivial]

## Data Flow
- [Enter → transform → exit; concrete types per stage]

## State Management
- [What state, where (mem/DB/cache/file/static), lifecycle, mutation rules, thread safety]

## External Dependencies
- [Libs, services, DBs, APIs; name, version, role, why chosen]

## Inputs and Outputs

| Type | Name | Location | Description |
| --- | --- | --- | --- |
| Input | [name] | [file/CLI/env] | [purpose] |
| Output | [name] | [file/dir/API] | [purpose] |

## Configuration
- [Env vars, config files, defaults]

## Error Handling & Edge Cases
- [Strategy (exceptions/result types/codes), retries, fallbacks, validation, known failure modes]

## Coding Conventions
- [Naming, patterns, formatting, testing approach observed in/near this module]

## Non-Obvious Design Decisions
- [Workarounds + root causes; intentional debt + rationale; "why not the obvious"; implicit contracts]

## Inter-Module Relationships
- [Integration points with adjacent modules; types/protocols; what breaks if contract changes; table when 3+]

## Diagrams
- ≥1 mermaid; preserve verbatim.

## Tests
- [Relevant test paths]

## Source References
- [path/to/source]
```

### glossary.md

```markdown
# Glossary

## Terms

- **[Term]**: [Short, repo-specific definition]

## Source References
- [path/to/source]
```

### INDEX.md skeleton

Sections derived dynamically from detected repo structure. Omit empty sections. Deterministic ordering across runs. Every generated page must appear.

```markdown
# Deepwiki Index

## Summary
- Purpose:
- Tech stack:
- Entry points:
- Where to start:
- How to navigate:

## Start Here
- [Overview](overview.md)
- [Architecture](architecture.md)

## Guides
- [Dependencies](dependencies.md)
- [Data Flow](data-flow.md)

## Modules
- [Module A](modules/module-a.md)

## Cross-Cutting Concerns
- [Configuration](configuration.md)
- [Security](security.md)

## Cross-Reference Index
- [Component/class/service → wiki section table here when 10+ entities]

## Glossary
- [Glossary](glossary.md)

## Generation Metadata
- [GENERATION.md](GENERATION.md)

## Validation Summary
- (Validation table appended after Phase 4.)
```
