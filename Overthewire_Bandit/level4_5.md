# OverTheWire Bandit – Level 4 → Level 5

## Objective
Find the only human-readable file among ten files in the `inhere` directory and retrieve the next level's password.

## Enumeration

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

Listed the available files:

```bash
ls
```

Found ten files, named `-file00` through `-file09`.

## Investigation

Initially attempted to read the files individually using `cat`.

Binary files produced unreadable output.

The readable file was identified as `-file07`.

## Solution

```bash
cat ./-file07
```

The command displayed the password for `bandit5`.

## Concepts Learned

- File identification
- Human-readable versus binary data
- Using `cat` to read files
- Handling filenames beginning with hyphens
- Relative file paths

## Learning Outcome

Successfully identified and read the only human-readable file among multiple files.

**Status:** Completed
