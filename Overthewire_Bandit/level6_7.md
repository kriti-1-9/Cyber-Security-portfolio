# OverTheWire Bandit — Level 6 → Level 7

## Objective

Find a file somewhere on the server that satisfies all three conditions:

- Owned by user `bandit7`.
- Owned by group `bandit6`.
- Exactly 33 bytes in size.

## 1. Approach

Since the file could be located anywhere on the server, searching only the home directory would be insufficient.

We used the Linux `find` command starting from the root directory.

## 2. Command Used

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

### Command Breakdown

| Option | Explanation |
|---|---|
| `/` | Search from the filesystem root |
| `-type f` | Match regular files only |
| `-user bandit7` | Match files owned by bandit7 |
| `-group bandit6` | Match files belonging to group bandit6 |
| `-size 33c` | Match files exactly 33 bytes |
| `2>/dev/null` | Suppress error messages |

## 3. Search Result

The command returned:

```text
/var/lib/dpkg/info/bandit7.password
```

We read the file using:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

Its contents provided the password for the next level.

## 4. Key Takeaways

- Searching the entire Linux filesystem using `find /`.
- Filtering files by owner using `-user`.
- Filtering files by group using `-group`.
- Searching by exact file size using `-size`.
- Understanding standard error redirection using `2>/dev/null`.
- Recognizing the purpose of the Debian package-management directory `/var/lib/dpkg/info/`.

## Status

Completed — Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3