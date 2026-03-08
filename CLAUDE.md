# CLAUDE.md — sima-insurance

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Project Overview

**sima-insurance** is a new, currently empty repository. This CLAUDE.md will evolve as the codebase grows. Update this file whenever significant architectural decisions are made, new conventions are established, or the tech stack is finalized.

---

## Repository Status

- **State**: Freshly initialized — no source files yet.
- **Branch convention**: Feature branches follow `claude/<description>-<session-id>` for AI-assisted work.

---

## Development Setup

> Fill in once the project is bootstrapped.

```bash
# Expected setup steps (update as the project takes shape)
# git clone <repo-url>
# cd sima-insurance
# <install dependencies>
# <run dev server>
```

---

## Tech Stack

> To be documented once decided.

| Layer       | Technology |
|-------------|------------|
| Language    | TBD        |
| Framework   | TBD        |
| Database    | TBD        |
| Testing     | TBD        |
| CI/CD       | TBD        |

---

## Directory Structure

> To be documented once the project is scaffolded.

```
sima-insurance/
├── CLAUDE.md          # This file
└── ...                # Source directories TBD
```

---

## Git Conventions

### Branch Naming
- `main` — production-ready code
- `feature/<short-description>` — new features
- `fix/<short-description>` — bug fixes
- `claude/<description>-<session-id>` — AI-assisted branches

### Commit Messages
Use the imperative mood and keep the subject line under 72 characters:
```
Add premium calculation module
Fix null check in policy validator
Refactor claim submission flow
```

### Pull Requests
- Keep PRs focused on a single concern
- Include a clear description of what changed and why
- Ensure CI passes before requesting review

---

## Code Conventions

> To be documented once the codebase is established. Common areas to document:
> - Naming conventions (files, functions, variables)
> - Error handling patterns
> - Logging standards
> - API design (REST/GraphQL conventions, versioning)
> - Testing conventions (unit vs integration, naming, coverage targets)

---

## Environment Variables

> Document all required environment variables here as they are added.

```
# Example format:
# DATABASE_URL=         # PostgreSQL connection string
# API_KEY=              # External service API key
```

Never commit secrets or `.env` files. Use a `.env.example` file with placeholder values.

---

## Testing

> To be documented once the test framework is chosen.

```bash
# Run tests (update once decided)
# npm test / pytest / go test ./...
```

---

## Key Architectural Decisions

> Record significant decisions here as they are made. Include context and rationale.

| Date       | Decision | Rationale |
|------------|----------|-----------|
| 2026-03-08 | Repo initialized | Starting sima-insurance project |

---

## Working with AI Assistants

When working in this repository as an AI assistant:

1. **Read this file first** before making changes to understand current conventions.
2. **Update this file** when you establish new conventions, add significant features, or change the architecture.
3. **Prefer editing existing files** over creating new ones unless a new file is clearly necessary.
4. **Keep changes minimal and focused** — avoid refactoring beyond the scope of the task.
5. **Never commit secrets**, credentials, or environment-specific configuration.
6. **Run tests** before committing if a test suite exists.
7. **Use the designated feature branch** for all changes; never push directly to `main`.
