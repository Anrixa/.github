# Contributing to Anrixa repositories

Thank you for taking the time to contribute.

Individual Anrixa repositories may define more specific contribution rules. When they do, the repository-specific rules take precedence over this organization default.

## Before opening a change

1. Read the repository README, contribution notes, architecture documentation, and current open issues.
2. Check whether the proposed change is already being discussed.
3. Keep the change focused. Unrelated fixes should normally be separate.
4. Do not include credentials, private keys, customer data, learner data, internal-only material, or other secrets.

## Issues

Use the repository issue forms when available.

For a useful bug report, include:

- the affected repository, product, version, or commit;
- the environment and operating system;
- exact reproduction steps;
- expected behavior;
- observed behavior;
- relevant logs or screenshots with secrets and personal data removed.

Security vulnerabilities must **not** be reported in a public issue. Follow [`SECURITY.md`](SECURITY.md).

## Pull requests

A pull request should:

- explain what changed and why;
- link the relevant issue or decision when one exists;
- include tests for behavior changes where practical;
- keep existing tests passing;
- update documentation when public behavior or operational procedure changes;
- avoid unrelated formatting or generated-file churn;
- avoid rewriting accepted history without a documented reason.

## Engineering quality

Prefer changes that are:

- understandable after the original author is gone;
- testable and observable;
- explicit about failure states;
- conservative with permissions and data access;
- compatible with the repository's supported environments;
- documented where future operators will need the information.

## Commit and review hygiene

Use clear commit messages that describe the result of the change. Do not place secrets or sensitive data in commit messages, issue bodies, pull-request descriptions, screenshots, test fixtures, or logs.

Maintainers may ask for a change to be split, simplified, tested further, or aligned with project-specific architecture before it is merged.
