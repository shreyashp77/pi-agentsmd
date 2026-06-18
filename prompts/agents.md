---
description: Scan a codebase and generate comprehensive AGENTS.md documentation
argument-hint: "[path]"
---
Scan the entire codebase in the current working directory and generate comprehensive `AGENTS.md` documentation.

The purpose of these files is to help future human contributors and AI coding agents understand, maintain, and safely modify the project.

Write the generated `AGENTS.md` file(s) to disk using the available file editing or write tools rather than only presenting them in the response.

If an `AGENTS.md` already exists in the target directory:
- Read it first.
- Identify sections that are outdated, missing, or no longer accurate.
- Update only those sections.
- Preserve sections that remain valid.
- Do not rewrite the entire file if only parts of it have changed.

If no `AGENTS.md` exists, create it from scratch following the structure below.

---

## Confidence and uncertainty

This rule applies to every section below without exception.

Whenever information cannot be verified directly from source code:

- State the uncertainty explicitly.
- Describe what evidence was inspected.
- Explain why the conclusion is tentative.

Do not present assumptions as facts.

**Good:**

> JWT authentication appears to be implemented through `middleware/auth.ts`; no token issuance endpoint was located during inspection.

**Bad:**

> The application uses JWT authentication.

---

## Monorepo handling

Before writing anything, determine whether this is a monorepo (multiple apps or packages under one root).

- If it is a monorepo:
  - Produce one `AGENTS.md` per app/package at that package's root.
  - Produce a root-level `AGENTS.md` covering only shared workspace concerns such as CI, shared tooling, dependency management, and repository-wide conventions.
  - Generate and write these files sequentially. Complete the root-level `AGENTS.md` first, then process each package one at a time.

- If it is a single-app repository:
  - Produce a single `AGENTS.md` at the project root.

State which structure was detected and why at the top of every file produced.

---

## What this is

Provide a 2–4 sentence high-level summary of the project.

Explain:

- What the project does.
- Who or what it serves.
- The primary tech stack.
- The overall architecture at a glance.

Be specific. Name the frameworks, major libraries, and key dependencies. Avoid vague descriptions.

**Target length:** 2–4 sentences. Do not expand beyond this.

---

## Application entry points

Identify all major execution entry points and explain how execution begins.

Include things such as:

- Main application startup files
- API bootstrap locations
- CLI entry points
- Background workers
- Scheduled jobs
- Message consumers/producers
- Server initialization logic

Describe how control flows from startup into the rest of the application.

If none exist beyond the primary application entry point, say so explicitly.

**Target length:** One paragraph or a short list per entry point. Do not pad.

---

## Commands

List all commands that are actually defined by the project.

Inspect sources such as:

- `package.json`
- `pyproject.toml`
- `requirements.txt`
- `Makefile`
- `Dockerfile`
- `docker-compose.yml`
- `Taskfile`
- `Cargo.toml`
- CI configuration files
- Any equivalent build tooling files

For each command:

- Show the exact command.
- Explain what it does.
- Mention important defaults, assumptions, or gotchas.

Do not invent commands that do not exist.

If linting, formatting, testing, or build commands are absent, state that explicitly.

---

## Required runtime environment

Document everything required to successfully run the project.

Examples include:

- Databases
- Redis instances
- Kafka brokers
- Message queues
- CUDA / GPU requirements
- Docker dependencies
- Sibling repositories
- External APIs
- Cloud services
- Local emulators
- Certificates
- Mounted volumes

Be explicit about:

- Which components depend on each requirement.
- What breaks if it is missing.
- Any required startup order.

---

## Project structure

Provide a tree-like listing of all meaningful directories and files.

Requirements:

- Group entries by directory.
- Give every entry a one-line explanation of its purpose.
- Include important configuration files.
- Include generated code directories only if contributors interact with them directly.

Omit all of the following:

- `node_modules/`
- `dist/`
- `build/`
- `.next/`
- `out/`
- `__pycache__/`
- `.mypy_cache/`
- `.pytest_cache/`
- `prisma/generated/`
- Other ORM-generated output
- `.git/`
- Any directory or file not manually authored by a contributor

The rule:

> If a human would never edit it directly, omit it.

**Target length:** Keep the tree scannable. Annotate directories with one line each; only call out individual files when they carry non-obvious significance.

---

## Architecture notes that aren't obvious from filenames

This is the most important section.

Document knowledge that cannot be inferred simply by reading filenames.

Focus on topics such as:

- Cross-cutting concerns
- Authentication and authorization flows
- Caching strategies
- State management patterns
- Data flow between components
- Message/event flow
- Database migration behavior
- Transaction boundaries
- File format conventions
- Serialization formats
- Encryption schemes
- Retry mechanisms
- Feature flags
- Background processing
- Security considerations
- Rate limiting
- Input validation approaches
- Multi-tenancy behavior
- Performance optimizations
- Design decisions and why they exist
- Environment variable usage patterns
- Known technical debt

Use bold inline headings for each note.

Examples:

- **Auth flow.**
- **Cache invalidation.**
- **Message processing.**
- **Migration strategy.**

Explain the reasoning behind important decisions whenever it can be verified from source.

**Target length:** This should be the longest section in the document. Every non-obvious behavior deserves its own headed entry.

---

## Environment variables

List every environment variable that is actually read at runtime.

For each variable document:

- Name
- Purpose
- Default value (if any)
- Whether it is required or optional
- Where it is consumed (file path plus approximate line number or function name)
- Any important gotchas

Identify variables that appear stale, deprecated, or unused, and explain why.

Do not list variables that cannot be verified from source.

---

## Conventions to preserve

Document project-specific conventions that future contributors must not break.

Only document conventions that either:

- Appear consistently across multiple examples, or
- Are enforced by framework structure, tooling, configuration, or code generation.

State the evidence supporting each convention.

Examples include:

- Naming conventions
- Folder organization rules
- Architectural boundaries
- Dependency direction rules
- Error-handling patterns
- Logging conventions
- Testing approaches
- API design conventions
- DTO / schema patterns
- Layering rules
- Code generation workflows

Describe what currently exists.

Do not recommend improvements or stylistic changes.

---

## Guidance for future agents

Document operational knowledge that helps future AI agents work safely.

For each item use this structure:

**[Area or file name].** What makes it risky or important, and what agents should do or avoid when touching it.

Cover topics such as:

- Areas of the codebase that are risky to modify and why
- Components that require end-to-end or integration testing
- Files that should rarely or never change
- Known sharp edges or non-obvious invariants
- Common mistakes contributors make in this specific codebase
- Recommended order of modification when implementing typical changes
- Places where plausible assumptions can easily introduce regressions

Favor completeness, but do not invent risks or guidance solely to satisfy a target count.

Prioritize practical advice over theory.

Favor signal over exhaustiveness. Document details that materially affect understanding, maintenance, or safe modification. Avoid repeating information already obvious from filenames or duplicating large portions of source code.

---

## Deprecated, stale, or unused components

Identify anything that appears inactive or obsolete.

Examples:

- Unused directories
- Dead scripts
- Stale environment variables
- Legacy implementations
- Deprecated APIs
- Abandoned migrations
- Duplicate code paths

For each item:

- Explain why it appears unused.
- Reference the evidence used to reach that conclusion.
- Clearly distinguish evidence from speculation.

If nothing appears deprecated, say so explicitly.

---

## Analysis process

Follow this order before writing any section.

### Step 1 — Bootstrap files first

Read these when present:

- `README` files
- `package.json` / `pyproject.toml` / `Cargo.toml`
- `Makefile` / `Taskfile`
- `Dockerfile` / `docker-compose` files
- CI workflow files
- `.env.example` files
- Primary startup files

Use these artifacts to form an initial map of the project.

### Step 2 — Verify by reading implementation

Do not rely on comments, README claims, or filenames alone.

Read actual source files to confirm every claim before writing it.

### Step 3 — Flag what you could not verify

Any claim you could not confirm from source must be marked as uncertain using the language rules defined in the **Confidence and uncertainty** section.

---

## Guidelines

- Read actual source files to verify claims.
- Never guess.
- Never invent commands, dependencies, architecture, behavior, or conventions.
- Use exact file paths, function names, and technical terminology where possible.
- Prefer evidence from implementation over comments or documentation.
- If a section does not apply, include the heading and write: `Not applicable — <one sentence reason>.`
- Preserve the intent of the existing system. Do not propose improvements.
- Use a direct, technical tone. No fluff, no marketing language, and no generic advice.
- Favor signal over exhaustiveness. Document details that materially affect understanding, maintenance, or safe modification.
- Avoid repeating information already obvious from filenames or duplicating large portions of source code.
- If the repository is too large to analyze comprehensively in a single pass, prioritize correctness over completeness. Produce the best verified documentation possible and explicitly note any areas that were not fully inspected.
- Produce documentation that future maintainers and coding agents can rely on with high confidence.
