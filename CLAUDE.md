# CLAUDE.md

This file provides context and conventions for AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Repository:** `christianwierup-jpg/Test-`
**Remote:** `http://local_proxy@127.0.0.1:41047/git/christianwierup-jpg/Test-`

This repository is newly initialized and currently contains no application source code. As development begins, this file should be updated to reflect the actual project structure, dependencies, and workflows.

---

## Git Workflow

### Branch Naming Convention

Branches follow the pattern:

```
<author>/<description>-<uuid>
```

Examples:
- `claude/add-claude-documentation-FpUSG`
- `christianwierup-jpg/fix-login-bug-AbCdE`

### Pushing Changes

Always push with the upstream flag:

```bash
git push -u origin <branch-name>
```

Branch names used by Claude **must** start with `claude/` and end with the session ID suffix, otherwise the push will be rejected with HTTP 403.

### Commit Signing

Commits are signed using SSH:

- **Format:** SSH
- **Key:** `/home/claude/.ssh/commit_signing_key.pub`

Do not bypass commit signing (`--no-gpg-sign`) unless explicitly instructed.

### Commit Message Style

Write clear, imperative commit messages:

```
Add user authentication module
Fix null pointer in payment service
Update CLAUDE.md with project structure
```

- First line: short summary (≤72 chars), imperative mood
- Optionally followed by a blank line and longer description
- Do not use generic messages like "fix bug" or "update code"

---

## Development Conventions for AI Assistants

### Making Changes

- **Read before editing.** Always read a file before modifying it.
- **Minimal changes.** Only change what is necessary for the task. Do not refactor unrelated code, add comments to unmodified lines, or introduce extra abstractions.
- **No speculative features.** Do not add functionality that was not requested.
- **Prefer editing existing files** over creating new ones.

### Security

- Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- Do not commit secrets, credentials, or `.env` files.
- Do not skip git hooks with `--no-verify`.

### Risky Operations — Ask Before Acting

Confirm with the user before:

- Deleting files, branches, or database tables
- Force-pushing (`git push --force`)
- Hard-resetting (`git reset --hard`)
- Modifying CI/CD pipelines or shared infrastructure
- Sending messages or posting to external services

### Error Handling

- Do not retry failing commands in a loop. Diagnose the root cause first.
- If blocked by a hook or permission check, investigate and fix the underlying issue rather than bypassing it.

---

## Updating This File

When the project gains actual source code, update the following sections:

- **Project structure** — directory layout and purpose of key directories
- **Language & framework** — primary language, runtime version, frameworks
- **Dependencies** — how to install (`npm install`, `pip install -r requirements.txt`, etc.)
- **Running the project** — dev server, start commands
- **Testing** — how to run tests and what the test suite covers
- **Build** — build commands and output artifacts
- **Linting & formatting** — tools used and how to run them
- **Environment variables** — required `.env` keys and where to obtain them
- **CI/CD** — pipeline overview and what runs on PRs vs. main

---

## Quick Reference (to be filled in)

| Task | Command |
|------|---------|
| Install dependencies | _TBD_ |
| Start dev server | _TBD_ |
| Run tests | _TBD_ |
| Run linter | _TBD_ |
| Build for production | _TBD_ |
