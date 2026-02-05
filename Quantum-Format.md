# Quantum Archive Format (.Q)

This page documents the binary format of standalone Quantum archives as created by PAQ.EXE v0.97.

## Overview

The Quantum format was created by David Stafford of Cinematronics in 1993-1995. It uses LZ77 compression with arithmetic coding and adaptive frequency models. The format was also embedded into Microsoft's CAB (Cabinet) archives, but the standalone .Q format has differences not documented elsewhere.

## Archive Structure

A Quantum archive consists of:

1. **Archive Header** (8 bytes)
2. **File Entries** (variable length, one per file)
3. **Compressed Data Stream** (remainder of the file)

## Archive Header

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 2 | Signature | Always `0x44 0x53` ("DS") |
| 2 | 1 | Major Version | Format major version |
| 3 | 1 | Minor Version | Format minor version |
| 4 | 2 | File Count | Number of files (little-endian) |
| 6 | 1 | Table Size | Window size exponent (10-21, window = 2^N bytes) |
| 7 | 1 | Flags | Compression flags |

### Window Sizes

| Table Size | Window Size |
|-----------|-------------|
| 10 | 1 KB |
| 11 | 2 KB |
| 12 | 4 KB |
| ... | ... |
| 20 | 1 MB |
| 21 | 2 MB |

## File Entries

Each file entry contains:

| Field | Encoding | Description |
|-------|----------|-------------|
| Filename Length | Variable (1-2 bytes) | Length prefix |
| Filename | UTF-8 string | File name |
| Comment Length | Variable (1-2 bytes) | Length prefix |
| Comment | UTF-8 string | Optional comment |
| File Size | 4 bytes (LE) | Original uncompressed size |
| File Time | 2 bytes (LE) | DOS time format |
| File Date | 2 bytes (LE) | DOS date format |

### Variable-Length Encoding

String lengths use a 1-2 byte encoding:
- If the first byte is < 128: the length is that byte value
- If the first byte is >= 128: length = ((first & 0x7F) << 8) | second byte

## Compressed Data Stream

All files are compressed as a single continuous bit stream. The compressed data uses:

- **MSB-first bit ordering** (big-endian, reading 2 bytes at a time)
- **Arithmetic coding** with adaptive frequency models
- **LZ77 sliding window** for match references

### Inter-File Checksum

**Critical detail not documented in the original QUANTUM.DOC**: Between each file in the compressed stream (except after the last file), a **16-bit checksum** is embedded. This checksum must be consumed (read and discarded) before continuing decompression of the next file.

This checksum does NOT exist in CAB-embedded Quantum streams (as handled by libmspack). Its discovery required reverse engineering the original UNPAQ.EXE binary.

## DOS Date/Time Format

### Time (16-bit)
| Bits | Field |
|------|-------|
| 15-11 | Hours (0-23) |
| 10-5 | Minutes (0-59) |
| 4-0 | Seconds/2 (0-29) |

### Date (16-bit)
| Bits | Field |
|------|-------|
| 15-9 | Year - 1980 |
| 8-5 | Month (1-12) |
| 4-0 | Day (1-31) |
