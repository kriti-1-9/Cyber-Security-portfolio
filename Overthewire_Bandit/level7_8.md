# OverTheWire Bandit — Level 7 → Level 8

## Objective

The password for the next level was stored in `data.txt`, next to the word `millionth`.

## 1. Initial Reconnaissance

After logging in as `bandit7`, I inspected the home directory:

```bash
ls -l
```

Output:

```text
-rw-r----- 1 bandit8 bandit7 4184396 Oct 25 13:37 data.txt
```

The file was approximately 4 MB, making manual inspection inefficient.

## 2. Searching with grep

Instead of reading the entire file, I searched for the specific keyword:

```bash
grep "millionth" data.txt
```

### Command Breakdown

| Component | Explanation |
|---|---|
| `grep` | Searches text for a matching pattern |
| `"millionth"` | The keyword to search for |
| `data.txt` | The file being searched |

## 3. Result

The command returned a line containing the target keyword and its corresponding value.

This value was the password for the next Bandit level.

## 4. Key Concepts Learned

- Using `grep` for text searching.
- Searching large files without manually reading their contents.
- Understanding Linux file permissions and ownership through `ls -l`.
- Identifying useful information within structured text output.

## 5. Key Takeaways

`grep` is especially useful when working with large log files, configuration files, source code, and other text-based data.

For example:

```bash
grep "ERROR" application.log
grep "admin" users.txt
grep "failed" auth.log
```

## Status

Completed — successfully located the next level's password.