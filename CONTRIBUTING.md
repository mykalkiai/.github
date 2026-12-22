# Contributing

Thank you for your interest in contributing to Kalki repositories.

## Development Workflow

1. **Issue-First**: Open or reference an existing issue describing the bug or focused enhancement before starting implementation.
2. **Isolated Branch / Worktree**: Create a branch from `main` using a clear prefix:
   - `feat/<issue>-<slug>` for new capabilities
   - `fix/<issue>-<slug>` for defect fixes
3. **Conventional Commits**: Format commit messages as `<type>(<scope>): <summary>` (for example, `feat(vault): add key rotation command` or `fix(cli): handle empty config file`).
4. **Local Verification**: Run the repository's local test suite and linters before opening a pull request.
5. **Pull Request Review**: Open a pull request against `main`, link the issue (`Closes #<id>`), include local verification results, and complete review before merging.
