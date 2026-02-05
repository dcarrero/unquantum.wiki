# Quantum Compression Algorithm

This page describes how the Quantum compression algorithm works internally.

## High-Level Architecture

Quantum combines two compression techniques:

1. **LZ77 Sliding Window** - Finds repeated sequences and encodes them as back-references
2. **Arithmetic Coding** - Encodes symbols using adaptive probability models for near-optimal entropy coding

## Adaptive Frequency Models

The decompressor maintains **9 independent adaptive frequency models**:

| Model | Purpose | Symbols |
|-------|---------|---------|
| Model 0 | Literals 0-63 | 64 |
| Model 1 | Literals 64-127 | 64 |
| Model 2 | Literals 128-191 | 64 |
| Model 3 | Literals 192-255 | 64 |
| Model 4 | Match positions (3-byte matches) | 42 |
| Model 5 | Match positions (4-byte matches) | 42 |
| Model 6 | Match positions (variable matches) | 42 |
| Model 7 | Match lengths | 27 |
| Model 8 | Selector | 7 (values 0-6) |

### Model Adaptation

- Each model tracks symbol frequencies independently
- When cumulative frequency exceeds **3800**, all frequencies are rescaled (halved, with minimum 1)
- After each symbol decode, the model updates frequencies and performs an in-place selection sort to maintain ordering

## Selector Model

The selector model (Model 8) determines the type of each token in the compressed stream:

| Selector | Type | Description |
|----------|------|-------------|
| 0 | Literal | Byte value 0-63 (from Model 0) |
| 1 | Literal | Byte value 64-127 (from Model 1) |
| 2 | Literal | Byte value 128-191 (from Model 2) |
| 3 | Literal | Byte value 192-255 (from Model 3) |
| 4 | Match | 3-byte match (fixed length) |
| 5 | Match | 4-byte match (fixed length) |
| 6 | Match | Variable-length match (5-262 bytes) |

## Match Encoding

### Position Encoding

Match positions use a two-part encoding:

1. **Position slot** (0-41) - decoded from the appropriate position model
2. **Extra bits** (0-19 additional bits) - read directly from the bit stream

The final match offset is: `POSITION_BASE[slot] + extra_bits_value`

Position slots map to increasingly large offset ranges, allowing efficient encoding of both near and distant matches.

### Length Encoding (Variable Matches Only)

For selector 6 (variable-length matches):

1. **Length slot** (0-26) - decoded from Model 7
2. **Extra bits** (0-5 additional bits) - read from the bit stream

The final match length is: `LENGTH_BASE[slot] + extra_bits_value`

This encodes match lengths from 5 to 262 bytes.

## Arithmetic Coding

The arithmetic coder maintains an interval `[low, high)` that narrows with each decoded symbol:

1. Calculate range = high - low + 1
2. Find the symbol whose cumulative frequency range contains: `(value - low) * total_freq / range`
3. Narrow the interval based on the symbol's frequency range
4. Renormalize when the interval becomes too small, handling potential underflow

### Bit Reading

Bits are read in **MSB-first order**, two bytes at a time (big-endian). This differs from many other compression formats that use LSB-first ordering.

## Decompression Flow

```
For each file in the archive:
    While output_bytes < file_size:
        1. Decode selector (Model 8)
        2. If selector 0-3:
             Decode literal byte from Model[selector]
             Output byte to window and file
        3. If selector 4-6:
             Decode position from Model[selector+1]
             Read extra position bits
             If selector 6: decode length from Model 7, read extra length bits
             Copy match from sliding window
        4. Update all used models

    If not last file:
        Read and discard 16-bit inter-file checksum
```

## Key Implementation Details

- The sliding window persists across file boundaries
- All 9 adaptive models persist across file boundaries (no reset between files)
- The arithmetic coder state persists across file boundaries
- Only the 16-bit checksum separates files in the compressed stream
- The selector model uses exactly 7 symbols (0-6), not 8

## Historical Context

The Quantum algorithm is notably different from the Huffman-based compression used in most contemporary DOS formats. Arithmetic coding provides better compression ratios but was less common due to patent concerns (IBM held arithmetic coding patents until they expired). David Stafford's implementation was remarkably sophisticated for its era.
