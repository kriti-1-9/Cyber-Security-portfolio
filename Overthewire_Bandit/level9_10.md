# OverTheWire Bandit – Level 9 → Level 10

## Objective

The password for the next level is stored in `data.txt`, among a few human-readable strings. The correct string is preceded by several `=` characters.

## 1. Understanding the Challenge

The file contains data that is not entirely human-readable.

Using `cat` may display unreadable characters because the file contains binary data.

We need to:
1. Extract readable strings from the file.
2. Identify the strings containing several `=` characters.
3. Locate the password among the filtered results.

## 2. Solution

Run:

```bash
strings data.txt | grep "===="
```

**Output:**

```text
}7;========== the
========== password
========== is
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
```

The last line contains the password for the next level.

## 3. Command Breakdown

### `strings data.txt`

The `strings` command extracts sequences of printable characters from a file.

It is particularly useful when examining binary files that contain some readable text.

### `|` — Pipe operator

The pipe passes the output of one command as input to another command.

Here, the readable strings extracted by `strings` are passed to `grep`.

### `grep "===="`

The `grep` command searches for lines containing the specified pattern.

In this case, it filters the extracted strings to show lines containing four or more consecutive `=` characters.

## 4. Why Not Use `cat`?

`cat` displays file contents directly. When a file contains binary data, the output may include unreadable characters.

`strings` is more appropriate here because it extracts printable character sequences.

## 5. Key Takeaways

- Binary files can contain human-readable text.
- `strings` helps extract printable character sequences.
- `grep` filters output based on a pattern.
- Pipes allow multiple Linux commands to work together.
- Combining commands makes file analysis more efficient.

## 6. Skills Practiced

- Basic binary-file inspection
- Printable string extraction
- Pattern matching
- Linux command chaining

**Commands practiced:** `strings`, `grep`, `|`