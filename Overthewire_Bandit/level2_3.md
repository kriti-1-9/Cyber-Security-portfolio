# OverTheWire Bandit – Level 2 → Level 3

## Objective
Retrieve the password for the next level from a file named `--spaces in this filename--` located in the home directory.

## Enumeration

Listed the contents of the home directory:

```bash
ls
```

Output:

```text
--spaces in this filename--
```

## Initial Attempt

Tried accessing the file directly:

```bash
cat --spaces in this filename--
```

This failed because:
- Spaces separate command-line arguments.
- The filename begins with `--`, which can be interpreted as command-line options.

## Solution

Used double quotes to treat the entire filename as a single argument:

```bash
cat "./--spaces in this filename--"
```

Alternative method using escaped spaces:

```bash
cat ./--spaces\ in\ this\ filename--
```

The command displays the password for `bandit3`.

## Login to the Next Level

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

Enter the password retrieved from the file.

## Concepts Learned

- Linux filenames containing spaces
- Command-line argument parsing
- Double quotes in Bash
- Escaping special characters using backslashes
- Relative paths using `./`
- Handling filenames beginning with hyphens

## Key Takeaways

- Spaces separate arguments in shell commands.
- Double quotes preserve a filename as one argument.
- Backslashes escape special characters.
- Prefixing a filename with `./` prevents it from being interpreted as a command-line option.

## Learning Outcome

Learned how to access files containing spaces and filenames beginning with hyphens using Linux command-line techniques.

**Status:** Pending verification