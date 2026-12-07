# fluid-umbra

![CI](https://img.shields.io/github/actions/workflow/status/chemix-lunacydx/fluid-umbra/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/chemix-lunacydx/fluid-umbra?color=blue) ![Version](https://img.shields.io/badge/version-3.5.5-green)

A fast, type-annotated CLI utility built with Click and Rich. fluid-umbra automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- YAML configuration file support for reusable processing pipelines
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Pytest test suite with coverage for core processing logic
- Stdin support for piping: `cat data.txt | fluid-umbra --output -`
- Cross-platform: tested on Linux, macOS, and Windows
- Rich terminal output with colored, structured formatting and progress indicators

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install fluid-umbra
# or
pipx install fluid-umbra
# or from source
git clone https://github.com/chemix-lunacydx/fluid-umbra.git
cd fluid-umbra && pip install -e .
```

## Usage

```bash
# Process a file with default settings
fluid-umbra --input data.txt --output result.txt

# Use a YAML config file and verbose logging
fluid-umbra --config config.yaml --verbose

# Pipe from stdin
cat data.txt | fluid-umbra --output -

# Show help and version
fluid-umbra --help
fluid-umbra --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
fluid-umbra/
├── src/fluid_umbra/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 omar ali.
