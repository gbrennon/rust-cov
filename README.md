# rust-coverage

A workspace-aware Rust test coverage script using nightly LLVM coverage tools.

## Requirements

- Rust nightly toolchain
- `llvm-tools-preview` for nightly
- `jq`
- `rustfilt`

Install the Rust components/tools with:

```bash
rustup component add llvm-tools-preview --toolchain nightly
cargo install rustfilt
```

## Usage

Run from a Cargo workspace root:

```bash
./rust-coverage
```

The script runs workspace tests and prints a line/function coverage report. Generated coverage artifacts are temporary by default.

To retain `coverage-report.txt`, `coverage.html`, and `test-coverage.profdata`:

```bash
./rust-coverage --keep-artifacts
```

`--persist` is an alias for `--keep-artifacts`.
