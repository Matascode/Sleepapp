# CLAUDE.md — Sleepapp

This file provides guidance for AI assistants (Claude and others) working in this repository. Keep it updated as the project evolves.

---

## Project Overview

**Sleepapp** is a sleep-tracking and improvement application. This document should be updated with specifics as the codebase grows.

- **Repository**: `Matascode/Sleepapp`
- **Current state**: Initial setup — no source files yet committed.

---

## Repository Structure

> Update this section as directories and modules are added.

```
Sleepapp/
├── CLAUDE.md          # This file
├── README.md          # Human-facing project docs (add when ready)
├── src/               # Application source code
├── tests/             # Test suites
├── docs/              # Additional documentation
└── ...
```

---

## Technology Stack

> Populate this section once the stack is decided and dependencies are added.

| Layer       | Technology         | Notes                        |
|-------------|--------------------|------------------------------|
| Language    | TBD                |                              |
| Framework   | TBD                |                              |
| Database    | TBD                |                              |
| Testing     | TBD                |                              |
| CI/CD       | TBD                |                              |

---

## Development Setup

> Add exact setup steps once the project is initialized.

### Prerequisites

- List required tools and versions here (Node.js, Python, Docker, etc.)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd Sleepapp

# Install dependencies (update command for your stack)
# npm install  /  pip install -r requirements.txt  /  etc.
```

### Environment Variables

Copy `.env.example` to `.env` and fill in the required values (add `.env.example` when secrets are needed).

```bash
cp .env.example .env
```

---

## Running the Application

```bash
# Development server (update for your stack)
# npm run dev  /  python manage.py runserver  /  etc.
```

---

## Testing

### Running Tests

```bash
# Run all tests (update for your stack)
# npm test  /  pytest  /  go test ./...  /  etc.
```

### Test Conventions

- Place unit tests alongside source files or in `tests/`
- Name test files `*.test.<ext>` or `*_test.<ext>` (decide and enforce consistently)
- Aim for high coverage on core business logic (sleep data processing, user sessions, notifications)
- Use mocks/stubs for external services and hardware APIs

---

## Code Conventions

### General

- Prefer clarity over cleverness — this codebase will be read more than written
- Keep functions small and single-purpose
- Avoid deep nesting; use early returns
- Do not leave `TODO` comments without a linked issue

### Naming

- Variables and functions: `camelCase` (JS/TS) or `snake_case` (Python) — pick one and stay consistent
- Classes/types: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- File names: match the convention of the chosen language/framework

### Commits

- Use conventional commits format: `type(scope): short description`
  - `feat(sleep): add REM phase detection`
  - `fix(api): handle missing sensor data`
  - `docs: update setup instructions`
  - `test(auth): add edge cases for token expiry`
- Keep commits atomic — one logical change per commit
- Reference issue numbers when relevant: `fix(notifications): correct alarm timing (#42)`

### Branching

- `main` — production-ready code, protected
- `dev` / `develop` — integration branch (if used)
- Feature branches: `feat/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted branches: `claude/<description>-<session-id>`

---

## Architecture Decisions

> Document significant design decisions here as they are made. Use ADR (Architecture Decision Record) format when helpful.

### ADR Template

```
## ADR-001: <Title>
**Date**: YYYY-MM-DD
**Status**: Proposed | Accepted | Deprecated

### Context
Why this decision was needed.

### Decision
What was decided.

### Consequences
Trade-offs and impacts.
```

---

## Key Domain Concepts

> Fill in as the domain model is established.

- **Sleep session**: A recorded period of sleep with start/end timestamps
- **Sleep stage**: Classification of sleep depth (Awake, Light, Deep, REM)
- **Sleep score**: Computed quality metric for a session
- **User profile**: Preferences, goals, and historical data for an individual user

---

## API / Data Contracts

> Document API endpoints, request/response shapes, or database schemas here once defined.

---

## Common Pitfalls

> Add gotchas discovered during development so they aren't repeated.

- Time zone handling is critical for sleep data — always store timestamps in UTC, convert at display time
- Sleep-stage algorithms may need calibration per device type; don't hard-code thresholds

---

## CI/CD

> Update with actual pipeline details.

- All PRs should pass linting, type checks, and tests before merge
- Branch protection on `main`

---

## Updating This File

When making significant changes to the project (new technology, new conventions, architectural shifts), update the relevant section of this file in the same PR. Keeping CLAUDE.md accurate is part of the definition of done.
