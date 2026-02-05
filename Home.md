# UnQuantum

**A modern, native decompressor for the Quantum archive format (.Q)**

UnQuantum is a complete reimplementation in Rust of the original UNPAQ.EXE tool created by David Stafford of Cinematronics (1993-1995). It enables decompression of .Q archives on modern operating systems without requiring DOS emulation.

## Why UnQuantum?

The Quantum compression format was used in MS-DOS during the early 1990s, but the original tools only run under DOS. UnQuantum is the **first and only native standalone Quantum decompressor** for modern systems, making it an essential tool for **digital preservation** of historical software collections.

## Key Features

- **Zero external dependencies** - completely self-contained
- **Cross-platform** - Linux, macOS, and Windows (x86_64 and ARM64)
- **Faithful reimplementation** - handles both single and multi-file archives
- **Multiple operation modes** - extract, list, test, and inspect archives
- **Open source** - MIT license

## Quick Start

```bash
# Build
cd unquantum
cargo build --release

# Extract an archive
./target/release/unquantum archive.q

# List contents
./target/release/unquantum -l archive.q

# Test integrity
./target/release/unquantum -t archive.q
```

## Wiki Contents

- [[Installation]] - Building from source for all platforms
- [[Usage]] - Command-line options and examples
- [[Quantum Format]] - Technical specification of the .Q archive format
- [[Algorithm]] - How the Quantum compression algorithm works
- [[FAQ]] - Frequently asked questions

## Links

- [GitHub Repository](https://github.com/dcarrero/unquantum)
- [Author: David Carrero Fernandez-Baillo](https://carrero.es)
- [License: MIT](https://github.com/dcarrero/unquantum/blob/main/LICENSE)
