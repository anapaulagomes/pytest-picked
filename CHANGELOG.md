# Changelog

## [Unreleased]
### Fixed
- Match changed Python files using pytest's `python_files` globs, so a test-like directory name does not select unrelated modules.
- Return exit code 5 (`NO_TESTS_COLLECTED`) instead of 1 when `--picked=only` matches no tests (#145)

### Modified
- No longer warns when using branch mode
- Drop support to Python 3.8, 3.9 and 3.10; add support to 3.13 and 3.14-rc
- Replace black, flake8 and isort with ruff for linting and formatting
- Replace `requirements.txt` and `requirements_test.txt` with uv for dependency management

## [0.5.1] - 2024-11-05
### Added
- Add support to Python 3.12 and 3.13dev

### Modified
- Prevent branch mode warnings in unstaged mode (#183)
- Replace setup.py by pyproject.toml

## [0.5.0] - 2023-07-27
### Added
- Make `main` the default parent branch (#148)
- Drop support to Python 3.5 and 3.6, and add support to 3.9, 3.10, and 3.11

## [0.4.6] - 2020-12-17
### Added
- Add optional parameter, `--parent-branch`, to point to different parent branch (#113)

### Modified
- Add fixture for git user configuration
- Skip "Publish to Test PyPi" workflow when there is no change on setup.py

## [0.4.4] - 2020-03-21
### Fixed
- Fix branch mode for renaming cases (#77)

## [0.4.3] - 2020-03-20
### Fixed
- Fix delete indicator for unstagged mode (#75)
- Use `git diff name-status` for branch mode (#72)

## [0.4.1] - 2019-03-07
### Modified
- Support relative paths

## [0.4.0] - 2018-12-07
### Added
- Added --picked=first mode, which will run all tests, but with any changed tests queued first

## [0.3.2] - 2018-11-25
### Added
- Add pyup support

## [0.3.0] - 2018-08-09
### Added
- Option to run tests modified in the current branch

## [0.2.0] - 2018-07-13
### Added
- Filter tests according with pytest file convention
- Only collects the tests from `git status`
- LambdaLint with Pylint and Bandit and Black in Tox

## [0.1.0] - 2018-05-24
### Added
- Run the tests according with changed files

[Unreleased]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.6...HEAD
[0.5.1]: https://github.com/anapaulagomes/pytest-picked/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.6...v0.5.0
[0.4.6]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.4...v0.4.6
[0.4.4]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.1...v0.4.3
[0.4.1]: https://github.com/anapaulagomes/pytest-picked/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/anapaulagomes/pytest-picked/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/anapaulagomes/pytest-picked/compare/v0.3.0...v0.3.2
[0.3.0]: https://github.com/anapaulagomes/pytest-picked/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/anapaulagomes/pytest-picked/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/anapaulagomes/pytest-picked/compare/a5d86647c511ea56d0d4c42b416b2d7bac8111f6...v0.1.0
