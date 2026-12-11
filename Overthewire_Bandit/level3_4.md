# OverTheWire Bandit – Level 3 → Level 4

## Objective
Find the next level's password inside a hidden file located in the `inhere` directory.

## Enumeration

Listed the home directory:

```bash
ls
```

Output:

```text
inhere
```

Entered the directory:

```bash
cd inhere
```

Listed its contents:

```bash
ls
```

No files appeared.

## Investigation

Used the `-a` option to display hidden files:

```bash
ls -la
```

Output revealed:

```text
...Hiding-From-You
```

## Solution

Read the hidden file:

```bash
cat ...Hiding-From-You
```

The file contained the password for `bandit4`.

## Concepts Learned
- Hidden files in Linux
- `cd` – changing directories
- `ls -a` – displaying hidden entries
- `ls -la` – detailed directory listing including hidden entries
- Linux file permissions and ownership

## Learning Outcome
Learned how to discover hidden files using `ls -a` and retrieve their contents using `cat`.

**Status:** Completed