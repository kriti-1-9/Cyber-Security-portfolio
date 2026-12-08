# OverTheWire Bandit – Level 1 → Level 2

## Objective
Find the password for the next level stored in a file named `-` in the home directory.

## Enumeration

First, listed the contents of the home directory:

```bash
ls
```

Output:

```text
-
```

Used detailed listing to inspect the file:

```bash
ls -la
```

## Solution

```bash
cat ./-
```

Alternative:

```bash
cat /home/bandit1/-
```

## Key Concepts Learned

- Reading files using `cat`
- Understanding Linux command-line options
- Handling filenames beginning with special characters
- Relative paths versus absolute paths
- Using `./` to explicitly reference a filename

## Learning Outcome

Learned how to access files whose names conflict with command-line option syntax.

**Level Status:** Completed