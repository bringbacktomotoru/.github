# Contributing

Contributions to the Tomotoru Revival Project are welcome. Work in the repository that owns the relevant code or documentation; for changes spanning repositories, coordinate and test the affected components together.

## Issues and pull requests

- Search existing issues and discussions before opening a new issue. Include the repository, relevant version or commit, steps to reproduce, and expected versus actual behavior for bugs.
- For a change that is ready for review, open a pull request against the appropriate repository's `main` branch. Explain the motivation, summarize the change, and link related issues.
- Keep pull requests focused. Do not include generated build outputs or unrelated changes.

## Branches and commits

Use short, descriptive branch names such as `fix/save-loading` or `docs/build-guide`.

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages. Use a lowercase type and concise lowercase description, for example `fix: handle missing save data` or `docs: clarify build steps`. Add a scope when useful, such as `docs(server): explain local setup`. Use `!` and/or a `BREAKING CHANGE:` footer for breaking changes.

Use a project-associated GitHub noreply address for commits; do not include a personal email address in commit metadata.

## What not to commit

- Secrets, credentials, access tokens, private keys, or personal data.
- Unlicensed third-party material or assets whose redistribution rights are unclear.
- Build artifacts, temporary files, or generated files unless the repository explicitly tracks them.
- Changes to a different repository's code copied into this repository.

Follow the target repository's own setup, testing, and contribution instructions where they are more specific.
