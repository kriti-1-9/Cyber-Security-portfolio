# OverTheWire Bandit – Level 12 → Level 13

## Objective

The password for the next level is stored in `data.txt`.

The file contains a hexdump of a file that has been repeatedly compressed.

The task is to:
1. Reconstruct the original binary file from the hexdump.
2. Identify its file format.
3. Decompress or extract each layer.
4. Repeat until readable text containing the password is found.

## 1. Understanding the Challenge

### What is a Hexdump?

A hexdump represents the contents of a file using hexadecimal values.

For example:

```text
48656c6c6f
```

This hexadecimal sequence represents:

```text
Hello
```

The `xxd` utility can convert binary data into hexadecimal representation and reverse the process.

### What is Nested Compression?

Nested compression occurs when a file is compressed or archived multiple times.

For example:

```text
Original file
    ↓
gzip compression
    ↓
bzip2 compression
    ↓
tar archive
    ↓
Another compression layer
```

We must identify and remove each layer until we reach the original readable content.

---

## 2. Create a Temporary Working Directory

Instead of modifying the original file, we created a temporary directory.

```bash
mktemp -d
```

Example output:

```text
/tmp/tmp.BX62xHOv3s
```

Navigate into the directory:

```bash
cd /tmp/tmp.BX62xHOv3s
```

### Why use `mktemp -d`?

- `mktemp` creates a temporary file or directory.
- `-d` specifies that we want a directory.
- It generates a unique directory name.

This helps avoid filename conflicts and keeps our work separate.

## 3. Copy and Rename the Original File

Copy the original file:

```bash
cp ~/data.txt .
```

Rename it:

```bash
mv data.txt data.hex
```

### Command explanation

- `cp` copies files.
- `mv` moves or renames files.
- `.` represents the current working directory.

We kept the original file untouched.

## 4. Reconstruct the Binary File

Convert the hexdump back into binary:

```bash
xxd -r data.hex data
```

### Command breakdown

| Component | Purpose |
|---|---|
| `xxd` | Hexadecimal dump utility |
| `-r` | Reverse hexadecimal representation |
| `data.hex` | Input hexdump |
| `data` | Reconstructed binary file |

Identify the file type:

```bash
file data
```

Output indicated:

```text
gzip compressed data
```

The reconstructed file was gzip-compressed.

---

## 5. Identify and Remove Each Compression Layer

The most important part of this challenge was repeatedly identifying the file format before selecting the appropriate extraction command.

### Layer 1: gzip

Rename the file:

```bash
mv data data.gz
```

Decompress:

```bash
gzip -d data.gz
```

Identify the resulting file:

```bash
file data
```

Result: bzip2-compressed data.

### Layer 2: bzip2

Rename:

```bash
mv data data.bz2
```

Decompress:

```bash
bzip2 -d data.bz2
```

Identify:

```bash
file data
```

Result: gzip-compressed data.

### Layer 3: gzip

Rename:

```bash
mv data data.gz
```

Decompress:

```bash
gzip -d data.gz
```

Identify:

```bash
file data
```

Result: POSIX tar archive (GNU).

### Layer 4: First tar archive

Extract:

```bash
tar -xf data
```

The archive produced:

```text
data5.bin
```

Identify it:

```bash
file data5.bin
```

Result: POSIX tar archive (GNU).

### Layer 5: Second tar archive

Extract:

```bash
tar -xf data5.bin
```

The archive produced:

```text
data6.bin
```

Identify:

```bash
file data6.bin
```

Result: bzip2-compressed data.

### Layer 6: bzip2

Rename:

```bash
mv data6.bin data6.bz2
```

Decompress:

```bash
bzip2 -d data6.bz2
```

Identify:

```bash
file data6
```

Result: POSIX tar archive (GNU).

### Layer 7: Third tar archive

Extract:

```bash
tar -xf data6
```

The archive produced:

```text
data8.bin
```

Identify:

```bash
file data8.bin
```

Result: gzip-compressed data.

### Layer 8: Final gzip layer

Rename:

```bash
mv data8.bin data8.gz
```

Decompress:

```bash
gzip -d data8.gz
```

Identify:

```bash
file data8
```

Final result:

```text
data8: ASCII text
```

We finally reached readable text!

## 6. Retrieve the Final Password

Run:

```bash
cat data8
```

The output contains the password for Bandit Level 13.

The actual password is intentionally omitted from these notes.

---

## 7. Important Commands Reference

| Command | Purpose |
|---|---|
| `mktemp -d` | Creates a unique temporary directory |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `xxd -r` | Reconstructs binary data from a hexdump |
| `file` | Identifies file formats |
| `gzip -d` | Decompresses gzip files |
| `bzip2 -d` | Decompresses bzip2 files |
| `tar -xf` | Extracts tar archives |
| `ls -l` | Lists files with details |
| `cat` | Displays file contents |

## 8. Compression vs Archiving

These concepts are important.

**Compression:**
- Reduces the size of data.
- Examples: gzip and bzip2.

**Archiving:**
- Groups files and directories into one archive.
- Example: tar.

A tar archive is not necessarily compressed. It can also contain multiple files.

## 9. Important Troubleshooting Lessons

### Issue 1: gzip reported unknown suffix

When running:

```bash
gzip -d data
```

The utility complained because the filename did not have the expected `.gz` suffix.

Solution:

```bash
mv data data.gz
gzip -d data.gz
```

### Issue 2: File extension versus actual format

A file named `data.bin` is not necessarily a particular binary format.

Always inspect the contents:

```bash
file filename
```

### Issue 3: Original filename metadata

The `file` command sometimes displayed original filenames such as `data2.bin` or `data4.bin`.

However, decompression using our renamed files produced output names based on the current filename.

Do not confuse embedded filename metadata with the actual filename created during decompression.

---

## 10. Key Takeaways

- Hexadecimal representations can be converted back into binary files.
- `file` helps identify unknown file formats.
- Different compression formats require different utilities.
- Tar archives must be extracted rather than decompressed.
- Nested compression requires repeated identification and extraction.
- Working in a temporary directory protects original files.
- File extensions do not guarantee the actual file format.

## 11. Cybersecurity Relevance

These skills are useful in:
- Digital forensics
- Malware analysis
- File-format identification
- Incident response
- Binary file inspection
- Extracting suspicious or archived files

**Skills practised:** Linux file handling, binary reconstruction, compression analysis, archive extraction, and troubleshooting.

