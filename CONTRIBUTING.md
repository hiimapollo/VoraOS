# Contributing to Vora OS

Vora OS is in early development. Keep contributions small, reviewable, and grounded in the existing architecture.

## Workflow

1. Sync with the default branch before starting.
2. Create a branch for the change, such as `feat/launcher` or `fix/session-startup`.
3. Make focused commits with descriptive messages.
4. Test changes with the relevant build or test commands. Test system-level changes in a disposable VM rather than a daily-use installation.
5. Open a pull request describing the change, motivation, tests, and known limitations.
6. Coordinate review with the other maintainers before merging significant changes.

Do not force-push shared branches, commit credentials or private configuration, or add generated install images to Git. Keep dependencies reproducible and verify their licenses. If a feature is not yet implemented or tested, document it as planned rather than complete.

## Design

Use existing design tokens and interface conventions. Favor smooth, purposeful transitions; predictable input and focus behavior; and reduced-motion support. Test responsiveness before claiming performance gains.

## Reporting issues

Include the affected component, reproduction steps, expected and actual behavior, and environment details relevant to the problem. Remove secrets and personal information from logs. For vulnerabilities, follow [SECURITY.md](SECURITY.md).
