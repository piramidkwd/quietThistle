# quietThistle

![CI](https://img.shields.io/github/actions/workflow/status/piramidkwd/quietThistle/ci.yml?branch=main&label=CI) ![Rust](https://img.shields.io/badge/rust-1.70+-DEA584) ![License](https://img.shields.io/github/license/piramidkwd/quietThistle?color=blue) ![Version](https://img.shields.io/badge/version-2.11.5-green)

quietThistle is a blazing-fast CLI tool written in safe Rust. It reads text files, processes each line with configurable transformations (trim whitespace, add line numbers), and writes results to a file or stdout. Uses Clap for argument parsing, Rayon for parallel processing, and Serde for configuration deserialization. Ships with integration tests via assert_cmd.

## Features

- Clap derive macros for ergonomic CLI arguments (--input, --output, --verbose)
- Single static binary with no runtime dependencies
- Stdin support: `cat file.txt | quietThistle --output -`
- Rayon-powered parallel line processing for large files
- 100% safe Rust -- no unsafe blocks
- Integration tests with assert_cmd and predicates
- Serde Serialize/Deserialize for structured configuration (Config struct)

## Prerequisites

- Rust 1.70 or higher (stable toolchain)
- Cargo (included with Rust)

## Installation

```bash
cargo install quietThistle
# or from source
git clone https://github.com/piramidkwd/quietThistle.git
cd quietThistle && cargo build --release
```

## Usage

```bash
# Process a file with default settings
quietThistle --input file.txt --output result.txt

# With verbose output and line numbering
quietThistle -v --input file.txt
# => Processed 42 lines
# => Done in 1.23ms

# Process from stdin
cat file.txt | quietThistle --output -
```

## Project Structure

```
quietThistle/
├── src/main.rs
├── tests/integration_test.rs
├── Cargo.toml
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
cargo test
# with output
cargo test -- --nocapture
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

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maria silva.
