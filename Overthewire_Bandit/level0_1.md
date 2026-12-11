# OverTheWire Bandit – Level 0 → Level 1

## Objective
Log into the OverTheWire Bandit server using SSH, locate the `readme` file in the home directory, and retrieve the password for the next level.

## Connection Details

- Host: `bandit.labs.overthewire.org`
- Port: `2220`
- Username: `bandit0`
- Initial Password: `bandit0`

## Enumeration

Connected to the remote server using SSH:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Listed the contents of the home directory:

```bash
ls
```

Output:

```text
readme
```

## Solution

Read the contents of the file:

```bash
cat readme
```

The file contained the password for `bandit1`.

## Login to the Next Level

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

Entered the password obtained from the `readme` file.

## Concepts Learned

- SSH (Secure Shell)
- Remote authentication
- Linux directory listing using `ls`
- Reading files using `cat`
- Navigating a remote Linux environment

## Key Takeaways

- SSH provides secure remote access to servers.
- The `-p` option specifies a non-default SSH port.
- `ls` helps identify files in a directory.
- `cat` displays the contents of a file.

## Learning Outcome

Successfully connected to the Bandit server, located the `readme` file, retrieved the next level's password, and logged in as `bandit1`.

**Status:** Completed