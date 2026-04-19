# Deepwiki Examples

Reference tone, density, and formatting. Match this style when generating real pages. Concise prose, tables/diagrams over bullets-of-bullets, every page ends with `## Source References`.

---

## overview-example.md

````markdown
# Overview

## Purpose
- Generate and update deepwiki docs for a repository.
- Provide a predictable `/deepwiki` CLI workflow.

## Repo Layout
- `src/cli/` handles command parsing and execution.
- `src/generator/` builds markdown pages.

## Entry Points
- `src/cli/main.ts` wires `/deepwiki` commands.

## Where to Start
- Read `README.md` for install and usage.
- Run `/deepwiki:index` to build the initial index.

## How to Navigate
- Start with `deepwiki/INDEX.md`, then follow module links grouped by theme.

## Index Structure
- Build & Development
  - Package Structure and Dependencies
  - Build Tasks and Scripts
  - Release and Packaging Pipeline
- Application Lifecycle
  - Entry Points and Execution Modes
  - Startup and Bootstrap Sequence
- Architecture
  - Multi-Process Architecture
  - Service Initialization and Dependency Injection
- Modules
  - CLI Command Runner
  - Generator Pipeline

## Diagrams
```mermaid
flowchart LR
  Repo[Repository] --> Index[Dynamic INDEX]
  Index --> Pages[Deepwiki Pages]
```

## Missing Image Reporting
- Missing image: `docs/architecture.md` → `assets/mermaid3.jpg` (blocked: path escapes repo root)

## Source References
- README.md
- src/cli/main.ts
````

---

## architecture-example.md

````markdown
# Architecture

## System Context
- Local CLI reads repo files and writes deepwiki pages.

## Components
- CLI command runner: parses `/deepwiki` actions.
- Generator: produces markdown from scanned sources.

## Key Flows
- Index build: scan repo → write `INDEX.md` and `TOC.md`.

## Diagrams
```mermaid
flowchart LR
  Repo[Repository] --> Scan[Scan Sources]
  Scan --> Pages[Generate Pages]
```

## Interfaces and Contracts
- Markdown output in `deepwiki/` with fixed filenames.

## Runtime and Deployment
- Runs locally as a Cursor rule.

## Source References
- src/cli/main.ts
- src/generator/index.ts
````

---

## dependencies-example.md

````markdown
# Dependencies

## Build and Runtime
- Node.js 20, TypeScript via `tsc`.

## External Services
- None by default; local filesystem only.

## Development Tools
- `eslint`, `prettier`, `vitest`.

## Versioning Notes
- Lockfile required for reproducible builds.

## Source References
- package.json
- package-lock.json
````

---

## data-flow-example.md

````markdown
# Data Flow

## Primary Flows
- Index generation: scan repo → build `INDEX.md` and `TOC.md`.

## Step-by-Step
1. Read `README.md` and build config files.
2. Identify modules and entry points.
3. Write `deepwiki/INDEX.md` and `deepwiki/TOC.md`.

## Inputs and Outputs

| Type | Name | Location | Description |
| --- | --- | --- | --- |
| Input | Repo files | working tree | Source for scan |
| Input | Config | `deepwiki.config.json` | Build options |
| Output | Pages | `deepwiki/*.md` | Generated wiki |

## Diagrams
```mermaid
sequenceDiagram
  participant Repo
  participant Generator
  Repo->>Generator: Read sources
  Generator->>Repo: Write deepwiki pages
```

## State and Storage
- Output files only; no database.

## Source References
- src/generator/index.ts
````

---

## modules/generator-example.md (deep-dive)

````markdown
# Module: Generator

## Purpose & Responsibility
- Build markdown pages from scanned sources. Owns page templating, mermaid preservation, and INDEX assembly.

## Public Interface
- `generateIndex(repo: RepoScan): IndexPage`
- `generatePages(scan: RepoScan, opts?: GenOpts): Page[]`
- CLI: `/deepwiki:index`, `/deepwiki:update`.

## Internal Architecture
- Pipeline: Scanner → Templater → Writer. Chosen over a single-pass renderer because each stage needs independent re-runs (e.g. INDEX rebuild without page rewrite).

## Data Flow
- `RepoScan` → templating → `Page[]` → filesystem writes under `deepwiki/`.

## State Management
- Stateless; per-run scan held in memory. No global cache.

## External Dependencies
- `gray-matter` (frontmatter parsing), `mermaid-cli` (optional render fallback).

## Inputs and Outputs

| Type | Name | Location | Description |
| --- | --- | --- | --- |
| Input | Repo scan | in-memory | Modules, configs, entry points |
| Output | Pages | `deepwiki/*.md` | Rendered wiki pages |
| Output | Assets | `deepwiki/assets/` | Local images, rendered diagrams |

## Configuration
- `deepwiki.config.json`: section ordering, ignored paths, language.

## Error Handling & Edge Cases
- Missing image source → emit inline `TODO` with source page + referenced path; never silent skip.
- Mermaid block parse failure → preserve raw block + surface warning in `GENERATION.md`.

## Coding Conventions
- Pure functions per stage; side effects only in Writer.

## Non-Obvious Design Decisions
- Frontmatter never injected into output pages (Cursor mdc-only). Why: pages are linked via `mdc:` from rules, not loaded as rules themselves.

## Inter-Module Relationships
- CLI command runner invokes `generatePages`; Writer module persists results. Contract: `Page` shape (path, body, frontmatter?). Breaking the shape breaks the Writer.

## Diagrams
```mermaid
flowchart TB
  CLI[CLI] --> Generator
  Generator --> Pages[Pages]
  Generator --> Assets[Assets]
```

## Tests
- `tests/generator/`.

## Source References
- src/generator/index.ts
- src/generator/templater.ts
- src/generator/writer.ts
````

---

## glossary-example.md

````markdown
# Glossary

## Terms

- **Index**: The landing page listing all deepwiki sections.
- **TOC**: Hierarchical navigation for deepwiki pages.
- **Chunk**: A single cohesive concern extracted in Phase 1; one-to-one with a `modules/<name>.md` page.

## Source References
- deepwiki/INDEX.md
- deepwiki/TOC.md
````

---

## validation-summary-example

````markdown
## Validation Summary

| Check Type | Section | Status | Detail |
| --- | --- | --- | --- |
| Accuracy | Domain Model | PASS | All claims verified |
| Completeness | src/api/ | FIXED | Added missing `POST /jobs` endpoint |
| Data flow | Index generation | PASS | Walked Scanner → Templater → Writer |
| Contract | CLI ↔ Generator | FIXED | Documented `GenOpts.assetMode` |
| Terminology | full document | PASS | "chunk" used consistently |

Validated: 2026-04-19 | Checks: 5 | Pass rate: 5/5
````
