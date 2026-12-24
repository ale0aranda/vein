# Changelog

All notable changes to Vein are documented in this file.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-24

### Added

- Basic external process execution through `run()`.
- Checked execution through `run_checked()`.
- Standard output and standard error capture.
- Exit status inspection through `succeeded()` and `exit_code()`.
- Direct stdout capture through `output()`.
- Configurable execution through `Options`.
- Custom working directory and environment configuration.
- Process execution timeouts.
- Configurable execution functions: `run_with()`, `run_checked_with()` and `output_with()`.
- Basic usage examples.
- Automated checks through GitHub Actions.
