# Team DoD Organization Contribution Guidelines

These shared rules apply across **Team-DoD-Devcraft** repositories (individual repositories may include additional service-specific commands in their local `CONTRIBUTING.md`).

1. **Branching:** Never commit feature work straight to `main`. Branch using `feature/<jira-id>-<slug>`, `fix/<jira-id>-<slug>`, `refactor/<slug>`, `docs/<slug>`, or `chore/<slug>`.
2. **Commits:** Follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`, `ci:`).
3. **Quality Gate:** Run linting, formatting, and tests locally before opening a Pull Request.
4. **Security:** Never commit `.env` files, MongoDB URIs with passwords, or private keys.
5. **Reviews:** Link the Jira ticket in the PR description and get at least one peer approval before merging.
