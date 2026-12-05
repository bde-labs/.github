# Contributing to BDE Labs

Thanks for your interest in contributing. Every repository in `bde-labs` is a
small, focused, offline developer tool. We welcome bug reports, real-world
sanitized test fixtures, documentation improvements, and new check ideas.

## Design principles

- **Offline and read-only by default.** Tools inspect saved files or `stdin`
  and never make network calls or mutate user files unless explicitly documented.
- **Zero external runtime dependencies.** Python tools target Python 3.9+ using
  only the standard library so anyone can run them anywhere.
- **Honest scope.** Each tool clearly documents what it checks and what it does
  not check. Avoid overstating a static check as proof of safety or compliance.
- **Self-contained tests.** Every repository includes an executable `check`
  script at the root (`bash check`) that runs offline and exits `0` on pass.

## How to contribute

1. **Open an issue or start a discussion** before a large change so we can align
   on scope and edge cases.
2. **Fork the repository** and create a topic branch from `main`.
3. **Add tests** for every bug fix, edge case, or new rule. Use synthetic or
   fully sanitized sample data only (never real credentials, PII, or customer data).
4. **Run the check suite** from the repository root:
   ```sh
   bash check
   ```
5. **Open a pull request** describing the problem, your change, and how you
   tested it.

## Great first contributions

- Real-world false positives or false negatives (with a minimal synthetic reproducer)
- Clearer CLI output, JSON schema polish, or README examples
- Edge-case fixtures for parsers and static rules
- Packaging and CI integration guides (pre-commit, GitHub Actions, etc.)
