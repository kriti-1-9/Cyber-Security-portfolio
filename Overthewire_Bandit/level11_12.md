# OverTheWire Bandit – Level 11 → Level 12

## Objective

The password for the next level is stored in `data.txt`.

All uppercase and lowercase letters have been rotated by 13 positions using the ROT13 substitution technique.

## 1. Understanding the Challenge

ROT13 stands for **Rotate by 13 positions**.

It is a substitution cipher in which each alphabetic character is replaced by the character 13 positions ahead in the alphabet.

Examples:

| Original | ROT13 |
|---|---|
| A | N |
| B | O |
| C | P |
| a | n |
| b | o |
| c | p |

ROT13 works in both directions because rotating the alphabet by 13 positions twice returns the original character.

## 2. Solution

Run:

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Output:**

```text
The password is [REDACTED]
```

The decoded message contains the password for the next level.

## 3. Command Breakdown

### `cat data.txt`

Displays the contents of `data.txt`.

### `|` — Pipe operator

Passes the output of `cat` to the next command.

### `tr`

Stands for **translate**. It replaces characters from one set with corresponding characters from another set.

General syntax:

```bash
tr 'SET1' 'SET2'
```

### Understanding the character sets

```bash
'A-Za-z'
```

Represents all uppercase and lowercase English letters.

```bash
'N-ZA-Mn-za-m'
```

Represents the ROT13-transformed alphabet:

- `N-Z` followed by `A-M` for uppercase letters.
- `n-z` followed by `a-m` for lowercase letters.

The two character sets have corresponding positions, allowing `tr` to perform the ROT13 transformation.

## 4. Why Does ROT13 Work in Both Directions?

ROT13 shifts every letter by 13 positions.

Since the English alphabet contains 26 letters, applying ROT13 twice shifts a character by 26 positions.

Therefore, the character returns to its original position.

Example:

```text
Original:  HELLO
ROT13:     URYYB
ROT13:     HELLO
```

## 5. Security Perspective

ROT13 is not secure encryption.

- It does not use a secret key.
- Anyone familiar with ROT13 can reverse it.
- It provides no confidentiality or integrity protection.

It is primarily used for simple text obfuscation.

## 6. Key Takeaways

- ROT13 is a substitution cipher.
- `tr` translates characters between two character sets.
- Character ranges can be represented using `A-Z` and `a-z`.
- The pipe operator connects multiple commands.
- ROT13 is reversible and should not be used to protect sensitive information.

## 7. Skills Practiced

- Linux text transformation
- Character substitution
- ROT13 decoding
- Command chaining
- Basic cryptographic concepts

**Commands practiced:** `cat`, `tr`, `|`

