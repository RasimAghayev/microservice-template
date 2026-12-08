# Contributing

Thank you for considering contributing to this template!

## Report a Bug

Open an issue describing the expected vs. actual behavior, steps to reproduce,
and the environment.

## Request a Feature

Open an issue with the use case and why it belongs in this template.

## Pull Request Workflow

1. Create a branch named `phase-<n>/<topic>` (for example `phase-1/docs-api`).
2. Make your change. Keep commits scoped to a single concern.
3. Commit with conventional commits (e.g. `docs: ...`, `feat: ...`, `fix: ...`).
4. Rebase onto `main` before merging (rebase-merge; avoid merge commits).
5. Delete the feature branch after it is merged.

## Coding Standards

- Follow the project's existing code style and patterns.
- Run static analysis/linting tools before pushing (if configured).
- Keep changes focused; avoid committing commented-out code or dead weight.
- Update documentation when changing user-facing behavior.

## Testing

- Run the test suite locally before submitting a PR (if applicable).
- Add tests for new functionality.
- Ensure all existing tests pass.

## Commit Authorship

No AI attribution in commits. Do not add `Co-Authored-By` or `Claude-Session`
trailers.

## Template Customization

When customizing this template for a new microservice:

1. Update all placeholder content
2. Add stack-specific tooling and configuration
3. Modify CI/CD workflows for your technology stack
4. Update documentation with stack-specific instructions