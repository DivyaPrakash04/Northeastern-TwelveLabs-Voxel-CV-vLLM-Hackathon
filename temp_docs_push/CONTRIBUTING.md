# Contributing

Thank you for contributing! Please follow these steps when opening a PR:

1. Fork the repository and create a feature branch.
2. Run lint and unit tests locally.
3. Run `gitleaks` locally to ensure no secrets are included.
4. Ensure README and docs are updated for any user-facing changes.
5. Push your branch and open a PR with a clear description and test plan.

Secrets policy
---------------
- Never commit secrets or API keys to the repository. Use a local `.env` file for development only and add it to `.gitignore`.
- Store production/test keys in GitHub Actions Secrets or a secure secret manager.
- If a secret is accidentally committed, rotate the secret immediately and open an issue describing remediation steps.

Review checklist (maintainers)
-----------------------------
- Verify `gitleaks` report is clean on the branch.
- Confirm no credentials or PII are present.
- Ensure CI passes (lint, tests, basic smoke test).
