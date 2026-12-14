# OverTheWire Bandit – Level 8 → Level 9

## Objective
The password for the next level is stored in `data.txt`. It is the only line of text that occurs exactly once.

## 1. Understanding the Challenge

We need to identify the line that appears only once in a file containing many repeated lines.

The useful commands are:
- `sort` – sorts lines of text.
- `uniq` – detects adjacent duplicate lines.
- `uniq -u` – displays only lines that occur exactly once.

## 2. Solution

Run:

```bash
sort data.txt | uniq -u
```

**Output:**

```text
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```

This is the password for Bandit Level 9.

## 3. Command Breakdown

### `sort data.txt`

Sorts the contents of `data.txt` alphabetically.

Sorting is important because `uniq` only detects consecutive (adjacent) duplicate lines.

### `|` — Pipe operator

Passes the output of the first command as input to the next command.

Here, the sorted contents are passed to `uniq`.

### `uniq -u`

Displays only lines that occur exactly once.

## 4. Why Do We Use `sort` Before `uniq`?

Consider this example:

```text
apple
banana
apple
orange
banana
```

Running `uniq` directly may not remove all duplicates because identical lines are not adjacent.

After sorting:

```text
apple
apple
banana
banana
orange
```

Now `uniq -u` correctly identifies:

```text
orange
```

## 5. Important `uniq` Options

| Command | Purpose |
|---|---|
| `uniq` | Removes adjacent duplicate lines |
| `uniq -u` | Displays lines occurring once |
| `uniq -d` | Displays repeated lines |
| `uniq -c` | Counts occurrences of adjacent lines |

## 6. Key Takeaways

- `sort` arranges lines in order.
- `uniq` works on adjacent duplicate lines.
- `uniq -u` finds lines occurring exactly once.
- The pipe operator (`|`) connects commands and enables command-line processing.

## 7. Skills Practiced

- Linux text processing
- Sorting and filtering data
- Command chaining
- Understanding pipes and standard input/output

**Commands practiced:** `sort`, `uniq`, `uniq -u`, `|`

