# FAQ

## General

### What is UnQuantum?

UnQuantum is a modern, native decompressor for the Quantum archive format (.Q). It allows you to extract files from .Q archives created by PAQ.EXE without needing DOS or DOSBox.

### What is the Quantum format?

Quantum was a compression format created by David Stafford of Cinematronics in 1993-1995 for MS-DOS. It used arithmetic coding with LZ77, which was unusually advanced for its time. The format was later integrated into Microsoft's CAB (Cabinet) archive format.

### Why was this project created?

There was no native standalone Quantum decompressor for modern operating systems. To decompress .Q archives, you previously needed to run the original UNPAQ.EXE under DOS or DOSBox. This project enables digital preservation by making historical .Q archives accessible on modern systems.

### Who created this?

UnQuantum was created by [David Carrero Fernandez-Baillo](https://carrero.es).

## Technical

### Does it handle multi-file archives?

Yes. UnQuantum correctly handles both single-file and multi-file .Q archives. This was one of the most challenging aspects of the implementation, requiring the discovery of an undocumented 16-bit inter-file checksum in the compressed stream.

### What platforms are supported?

- Linux (x86_64, ARM64)
- macOS (Intel, Apple Silicon)
- Windows (x86_64)

### Are there any dependencies?

No. UnQuantum has **zero external dependencies**. The entire implementation is self-contained in a single Rust source file (~1,020 lines).

### How is this different from libmspack?

[libmspack](https://www.cabextract.org.uk/libmspack/) handles Quantum compression only as embedded within CAB archives. The standalone .Q format has differences, most notably:

- The 16-bit inter-file checksum between files (not present in CAB)
- Different header structure
- Different file entry encoding

UnQuantum handles the standalone .Q format specifically.

### Can it compress files (create .Q archives)?

No. UnQuantum is a decompressor only. To create .Q archives, you would need the original PAQ.EXE tool running under DOS/DOSBox.

### What window sizes are supported?

The Quantum format supports window sizes from 1 KB (2^10) to 2 MB (2^21). UnQuantum handles all valid window sizes.

## Troubleshooting

### "Not a Quantum archive" error

The file doesn't have the Quantum signature bytes (`0x44 0x53`) at the start. Verify the file is actually a .Q archive and not corrupted.

### Extraction produces incorrect data

Run `unquantum -t archive.q` to test the archive integrity. If the test fails, the archive may be corrupted or truncated.

### How do I verify a successful extraction?

Use the `-t` (test) flag to verify decompression without writing files:

```bash
unquantum -t archive.q
```

This decompresses all files in memory and reports any errors.
