# OverTheWire Bandit – Level 0

## Objective
Log into the Bandit game server using SSH.

## Server Details
- **Host:** `bandit.labs.overthewire.org`
- **Port:** `2220`
- **Username:** `bandit0`
- **Password:** `bandit0`

## Commands Used

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
whoami
pwd
```

## Approach

1. Opened the Kali Linux terminal.
2. Used SSH to connect to the OverTheWire Bandit server.
3. Specified port `2220` using the `-p` option.
4. Accepted the server's host key confirmation.
5. Entered the provided password.
6. Verified the login using `whoami`.

## Key Concepts Learned

- SSH (Secure Shell)
- Remote server authentication
- SSH connection using a non-standard port
- Basic Linux identity and directory commands

## Learning Outcome

Successfully established an SSH connection to the OverTheWire Bandit server as `bandit0`.

**Level Status:** Completed