# Usage

## Basic Syntax

```
unquantum [OPTIONS] <archive.q>
```

## Operations

### Extract Files (default)

```bash
# Extract to current directory
unquantum archive.q

# Extract to a specific directory
unquantum -o output_dir archive.q

# Extract preserving directory structure
unquantum -d archive.q

# Extract with verbose output
unquantum -v archive.q
```

### List Archive Contents

```bash
unquantum -l archive.q
```

Output example:
```
Archive: archive.q
  Length    Date     Time    Name
--------  ------   ------  ----
    1234  03-15-94  14:30   README.TXT
    5678  03-15-94  14:30   PROGRAM.EXE
--------                    -------
    6912                    2 files
```

### Test Archive Integrity

```bash
unquantum -t archive.q
```

Tests decompression without writing files to disk. Reports success or failure for each file.

### Show Archive Information

```bash
unquantum -i archive.q
```

Displays detailed metadata including version, compression settings, window size, and per-file information.

## Command-Line Options

| Option | Long Form | Description |
|--------|-----------|-------------|
| `-x` | `--extract` | Extract files (default action) |
| `-l` | `--list` | List archive contents |
| `-t` | `--test` | Test archive integrity |
| `-i` | `--info` | Show detailed archive information |
| `-d` | `--dirs` | Restore directory structure |
| `-o DIR` | `--output DIR` | Set output directory |
| `-v` | `--verbose` | Enable verbose output |
| `-h` | `--help` | Show help message |

## Examples

```bash
# Extract all files from a Quantum archive
unquantum game_data.q

# List what's inside without extracting
unquantum -l old_backup.q

# Extract to a specific folder with verbose output
unquantum -v -o ~/restored/ legacy_archive.q

# Verify an archive is not corrupted
unquantum -t important_data.q

# Get technical details about the archive
unquantum -i mystery_file.q
```

## File Recognition

UnQuantum identifies Quantum archives by the signature bytes `0x44 0x53` ("DS" - David Stafford's initials) at the start of the file. The typical file extension is `.Q`, though some archives may use other extensions.
