# Contributing to AgentForge

Thank you for contributing. Contributions may include code, documentation,
tests, examples, issue reports, and review feedback.

## Contribution agreement

AgentForge is licensed under the Apache License 2.0. By contributing, you
agree that your contribution is licensed under Apache-2.0.

To confirm that you have the right to contribute your work, sign off each
commit using the Developer Certificate of Origin 1.1:

    git commit -s -m "Describe the change"

Read [DCO.md](DCO.md) for the full certificate and sign-off instructions.
Pull requests with unsigned commits may be returned for sign-off.

## Development workflow

1. Fork the repository and create a focused branch.
2. Install dependencies with npm install.
3. Make the smallest complete change that addresses the issue.
4. Run npm run typecheck and npm run build.
5. Review the diff and add or update tests or documentation when relevant.
6. Open a pull request against main.

## Pull request guidance

- Explain the problem and summarize the implementation.
- Link related issues, using Closes #issue-number when appropriate.
- Keep the scope focused and avoid unrelated formatting changes.
- Include verification steps and any known limitations.
- Do not commit secrets, credentials, private keys, or local configuration.
