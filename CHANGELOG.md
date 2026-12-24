# Changelog

All notable changes to Vein are documented in this file.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [0.2.0](https://github.com/ale0aranda/vein/compare/vein-v0.1.0...vein-v0.2.0) (2026-12-24)


### Added

* add configurable process execution ([246aa71](https://github.com/ale0aranda/vein/commit/246aa71f2b132413ca93e5aead7569116978f062))
* add configurable stdout helper ([0770d5d](https://github.com/ale0aranda/vein/commit/0770d5df4a5d0acd93f3cdf377fd57706620db47))
* add output helper ([79a55eb](https://github.com/ale0aranda/vein/commit/79a55ebf280fb63727aa345df152121111efc7a7))
* add process exit code helper ([5c18158](https://github.com/ale0aranda/vein/commit/5c18158e28cc9ce45797515f1c32a21fd183bec1))
* add process success helper ([bb04508](https://github.com/ale0aranda/vein/commit/bb045085389217332e4ad80d894d5d4ffb4f5274))
* add usage examples and reuse exit_code ([42cfb7c](https://github.com/ale0aranda/vein/commit/42cfb7c7c91568226cbfda1a595cd7f47be81629))
* **vein:** add process execution helpers ([c7b024a](https://github.com/ale0aranda/vein/commit/c7b024a93b58ba24a04cb22957c027313c3696fb))


### Changed

* split process execution modules ([e02718f](https://github.com/ale0aranda/vein/commit/e02718f7d20a61fbfa847978e607d905019db8c2))


### Documentation

* add configurable execution example ([4b1db07](https://github.com/ale0aranda/vein/commit/4b1db07e530ba20e21df85d6e63c1396db0e39f6))
* add project README and Blood logo ([91871db](https://github.com/ale0aranda/vein/commit/91871dbcf172dc771d0382ee9c018c47f199ee1e))
* add project README and Blood logo ([fdf4be8](https://github.com/ale0aranda/vein/commit/fdf4be81cc82cb228c4461d16019f4c0ae003195))
* create CODE_OF_CONDUCT.md ([417bed9](https://github.com/ale0aranda/vein/commit/417bed9e9979f8a844f5e5cff9f2b2fa7be5eb2e))
* document configurable process execution ([f9640a0](https://github.com/ale0aranda/vein/commit/f9640a0ac17193ddd47559651a43ddb06db0a5e4))
* document usage examples ([a0dacc2](https://github.com/ale0aranda/vein/commit/a0dacc2454e26d3d18a79a098cd5629cc0be2479))
* improve project documentation ([f57c347](https://github.com/ale0aranda/vein/commit/f57c34721b409c0f3582eec09b3fa587b67acc59))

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
