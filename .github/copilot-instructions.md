# GitHub Copilot Instructions

These instructions provide guidance for GitHub Copilot when working in this organization's repositories.

## General Principles

- Write clean, readable, and maintainable code.
- Follow the existing code style and conventions in each repository.
- Prefer clarity over cleverness; write code that is easy to understand.
- Add comments only when they add meaningful context not already conveyed by the code itself.

## Security

- Never hardcode secrets, credentials, API keys, or tokens in source code.
- Always validate and sanitize user inputs to prevent injection attacks.
- Follow the principle of least privilege when designing access controls.
- Prefer using established libraries for cryptography and authentication rather than implementing custom solutions.

## Testing

- Write tests alongside new functionality.
- Ensure tests are meaningful and cover edge cases.
- Keep tests isolated, deterministic, and fast.

## Documentation

- Keep documentation up to date with code changes.
- Write clear commit messages that describe what changed and why.
- Document public APIs and non-obvious behavior.

## Dependencies

- Prefer well-maintained dependencies with active communities.
- Check for known vulnerabilities before adding new dependencies.
- Keep dependencies up to date.
