# Installation

UnQuantum is written in Rust and has zero external dependencies. You only need a working Rust toolchain to build it.

## Prerequisites

Install Rust via [rustup](https://rustup.rs/):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Building from Source

```bash
git clone https://github.com/dcarrero/unquantum.git
cd unquantum/unquantum
cargo build --release
```

The binary will be at `target/release/unquantum`.

## Platform-Specific Notes

### Linux (x86_64)

```bash
cargo build --release
```

### macOS (Apple Silicon / Intel)

Works natively on both ARM64 (M1/M2/M3/M4) and x86_64:

```bash
cargo build --release
```

### Windows

```bash
cargo build --release
```

The binary will be at `target\release\unquantum.exe`.

### Cross-Compilation

To build for a different target platform:

```bash
# Add the target
rustup target add x86_64-unknown-linux-gnu

# Build for that target
cargo build --release --target x86_64-unknown-linux-gnu
```

Common cross-compilation targets:

| Target | Platform |
|--------|----------|
| `x86_64-unknown-linux-gnu` | Linux x86_64 |
| `aarch64-unknown-linux-gnu` | Linux ARM64 |
| `x86_64-apple-darwin` | macOS Intel |
| `aarch64-apple-darwin` | macOS Apple Silicon |
| `x86_64-pc-windows-msvc` | Windows x86_64 |

## Build Optimizations

The release profile is configured with maximum optimizations:

- **opt-level = 3** - Full optimization
- **LTO enabled** - Link Time Optimization for smaller, faster binaries

## Verifying the Build

After building, verify everything works correctly:

```bash
# Test with included test archives
./target/release/unquantum -t tests/test_single.q
./target/release/unquantum -t tests/test_multi.q

# Show version and help
./target/release/unquantum --help
```
