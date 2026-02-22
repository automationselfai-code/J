# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Status

This repository is currently empty and has no committed code. This CLAUDE.md was generated to establish conventions before development begins.

## Getting Started

When code is added to this repository, update this file with:
- Project purpose and description
- Language and framework details
- Build and run instructions
- Test commands
- Linting and formatting setup

## General Development Conventions

### Git Workflow

- Work on feature branches; never commit directly to `main` or `master`
- Use clear, imperative commit messages (e.g., "Add user authentication", "Fix null pointer in parser")
- Keep commits focused and atomic — one logical change per commit
- Push branches with `git push -u origin <branch-name>`

### Branch Naming

- Feature branches: `feat/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted sessions: `claude/<task-description>-<session-id>`

### Code Quality

- Prefer simple, readable code over clever one-liners
- Avoid over-engineering — do not add abstractions, helpers, or configurability beyond what the current task requires
- Delete unused code rather than commenting it out
- Keep functions small and focused on a single responsibility
- Do not add comments unless the logic is non-obvious

### Security

- Never commit secrets, API keys, tokens, or credentials
- Do not hardcode environment-specific values — use environment variables
- Validate all inputs at system boundaries (user input, external APIs)
- Follow OWASP Top 10 guidelines when writing web-facing code

### Testing

- Write tests for non-trivial logic before or alongside implementation
- Tests should be deterministic and not depend on external services unless mocked
- Run the full test suite before pushing

## AI Assistant Instructions

When working in this repository as an AI assistant:

1. **Read before editing** — always read a file before modifying it; never propose changes to code you have not seen
2. **Minimal changes** — only make changes directly requested or clearly necessary; do not refactor surrounding code
3. **No speculative features** — do not add functionality not explicitly asked for
4. **Verify commands** — before running shell commands, confirm they are safe and appropriate
5. **Update this file** — if you add a new language, framework, or toolchain, update this CLAUDE.md to reflect it
6. **Track tasks** — use the TodoWrite tool to plan and track multi-step work

## Project Structure (to be filled in)

Once code exists, document the structure here. Example format:

```
src/           # Source code
tests/         # Test files
docs/          # Documentation
scripts/       # Build and utility scripts
```

## Build & Run (to be filled in)

Document commands here once the project is initialized. Example:

```bash
# Install dependencies
<command>

# Run the project
<command>

# Run tests
<command>

# Lint and format
<command>
```

## Environment Setup (to be filled in)

List required environment variables and tools here. Example:

```
REQUIRED_ENV_VAR=description
OPTIONAL_ENV_VAR=description (default: value)
```
