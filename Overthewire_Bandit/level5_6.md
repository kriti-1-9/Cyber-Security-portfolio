# OverTheWire Bandit — Level 5 → Level 6

## Objective
Find the file containing the password for the next level.

## 1. Initial Exploration

Logged in as `bandit5` and navigated to:

```bash
cd /home/bandit5/inhere
```

The directory contained 20 subdirectories (`maybehere00` through `maybehere19`), each containing multiple files.

Manually inspecting every file would be inefficient.

## 2. Search Using `find`

Executed:

```bash
find . -type f -size 1033c ! -executable
```

### Command breakdown

| Component | Meaning |
|---|---|
| `find` | Search for files and directories |
| `.` | Start searching from the current directory |
| `-type f` | Match regular files |
| `-size 1033c` | Match files exactly 1033 bytes in size |
| `! -executable` | Exclude files executable by the current user |

The command returned:

```text
./maybehere07/.file2
```

## 3. Important Observation

The matching file is `.file2`, not `-file2`.

A leading dot indicates a hidden file in Linux. A leading hyphen is simply part of a different filename.

**Verification and password retrieval are pending.**

## 4. Key Takeaways

- Recursive file searching with `find`.
- Filtering files by exact size.
- Excluding executable files.
- Understanding hidden files in Linux.
- Paying attention to exact filenames.
- Using `cat` to read file contents.