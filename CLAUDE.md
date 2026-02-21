# CLAUDE.md

This file provides guidance to AI assistants (including Claude Code) working in this repository.

## Repository Overview

**Repository:** Rawreelmedia/Claude
**Purpose:** This repository is part of the Rawreelmedia organization. It serves as a project workspace managed and developed with the assistance of Claude Code.

## Project Structure

This is a newly initialized repository. As the project grows, this section should be updated to reflect the directory layout and key files.

```
/
├── CLAUDE.md          # AI assistant guidance (this file)
└── ...                # Project files (to be added)
```

## Development Workflow

### Branch Strategy

- **Main branch:** `main` — protected, stable code only
- **Feature branches:** Use the pattern `claude/<description>-<session-id>` for AI-assisted development
- Always create pull requests for merging into `main`
- Never force-push to `main`

### Commit Conventions

- Write clear, descriptive commit messages
- Use imperative mood in commit subjects (e.g., "Add feature" not "Added feature")
- Keep the subject line under 72 characters
- Add a blank line between subject and body when a body is needed
- Reference related issues or PRs when applicable

### Code Quality

- Prefer simple, readable code over clever abstractions
- Don't over-engineer — solve the problem at hand without speculative generality
- Add comments only where the intent isn't obvious from the code itself
- Follow the conventions already established in existing files

## Commands

As the project evolves, document build, test, lint, and other commands here:

```bash
# Example placeholders — update as tooling is added
# npm install        # Install dependencies
# npm run build      # Build the project
# npm test           # Run tests
# npm run lint       # Run linter
```

## Key Conventions for AI Assistants

### Before Making Changes

1. **Read before editing** — Always read a file before modifying it
2. **Understand context** — Explore related files to understand how components interact
3. **Check existing patterns** — Follow the conventions already present in the codebase

### When Writing Code

1. **Minimal changes** — Only change what's necessary to complete the task
2. **No unnecessary refactoring** — Don't clean up surrounding code unless asked
3. **Security first** — Avoid introducing vulnerabilities (injection, XSS, etc.)
4. **No speculative features** — Don't add error handling, validation, or abstractions for hypothetical scenarios

### When Committing

1. **Atomic commits** — Each commit should represent one logical change
2. **Meaningful messages** — Describe *why*, not just *what*
3. **Don't commit secrets** — Never commit `.env` files, API keys, credentials, or tokens

### File Conventions

- Do not create documentation files unless explicitly requested
- Prefer editing existing files over creating new ones
- Remove unused code completely — no commented-out blocks or `_unused` variables

## Environment

- **Platform:** Linux
- **Shell:** Bash-compatible

## Dependencies and Tools

Document project-specific dependencies and tools here as they are added to the project.

## Testing

Document testing strategy, frameworks, and how to run tests here as they are established.

## Additional Notes

- Keep this file updated as the project evolves
- When adding new conventions or workflows, document them here
- This file is the single source of truth for AI assistant behavior in this repository
