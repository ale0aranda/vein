# Contributing

Contributions to Vein are welcome.

Vein is a small process execution library for Blood. Its goal is to provide a simple, predictable, and reliable interface for executing external commands.

We appreciate bug reports, feature suggestions, documentation improvements, and code contributions.

## Getting Started

### Requirements

- [Blood](https://github.com/anomalyco/blood)
- Git
- Clang (for native process tests)

Use the Blood toolchain version specified in `package.blood`.

### Setup

Clone the repository and enter the project directory:

```sh
git clone <repository-url>
cd vein
```

### Validation

Run the following commands before submitting changes:

```sh
blood check
blood test --engine native
blood lint
```

All checks should pass before a pull request is submitted.

## Contribution Guidelines

- Keep changes focused and minimal.
- Follow the existing code style and conventions.
- Add tests for new functionality and bug fixes.
- Update documentation when public APIs change.
- Avoid unnecessary dependencies and abstractions.
- Preserve backwards compatibility whenever possible.
- Prefer simple solutions over unnecessary complexity.

## Pull Requests

When submitting a pull request:

1. Provide a clear description of the problem or motivation.
2. Explain the proposed changes.
3. Include tests for new functionality or bug fixes.
4. Update relevant documentation.
5. Ensure all validation commands pass.

Keep pull requests small and focused whenever possible.

## Reporting Issues

Use GitHub Issues to report bugs, request features, or discuss improvements.

Include enough information to understand the problem, such as:

- Expected behavior.
- Actual behavior.
- Steps to reproduce.
- Relevant error messages or examples.

## Code of Conduct

Participation in the project is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

Thank you for contributing to Vein.
