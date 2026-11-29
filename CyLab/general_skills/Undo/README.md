# Linux Text Transformations – CTF Writeup

## Challenge Information

- **Challenge:** Text Transformations
- **Category:** Linux / General Skills
- **Difficulty:** Easy
- **Tools:** Kali Linux, Netcat, Linux command-line utilities
- **Flag:** `academy{Revers1ng_t3xt_Tr4nsf0rm@t10ns_050753f6}`

## 1. Executive Summary

The challenge tested knowledge of Linux text-processing commands and their ability to reverse common string transformations.

The objective was to recover an original flag by identifying each transformation from its hint and entering the corresponding Linux command.

The challenge involved:
1. Base64 decoding
2. Reversing a string
3. Replacing dashes with underscores
4. Replacing parentheses with curly braces
5. Reversing ROT13

By applying the inverse operation at every stage, the original flag was recovered.

## 2. Connecting to the Challenge

Connected to the remote challenge using Netcat:

```bash
nc chatelaine.cylabacademy.net 18717
```

The challenge displayed a transformed flag and a hint at each step. It required the correct Linux command to reverse that transformation.

## 3. Step-by-Step Solution

### Step 1 – Base64 Decoding

**Hint:** Base64 encoded the string.

Base64 is an encoding scheme that represents binary data using printable ASCII characters.

The inverse operation is decoding.

Command:

```bash
base64 -d
```

The challenge accepted the command and decoded the string.

### Step 2 – Reverse the String

**Hint:** Reversed the text.

The Linux `rev` command reverses the order of characters in each line.

Command:

```bash
rev
```

This restored the original character order.

### Step 3 – Replace Dashes with Underscores

**Hint:** Replaced underscores with dashes.

The forward transformation was equivalent to:

```bash
tr '_' '-'
```

To reverse it, the character mapping must be swapped.

Command:

```bash
tr '-' '_'
```

**Concept:** The `tr` command translates or replaces characters. Its general syntax is:

```bash
tr 'SET1' 'SET2'
```

### Step 4 – Restore Curly Braces

**Hint:** Replaced curly braces with parentheses.

The forward transformation was:

```bash
tr '{}' '()'
```

To reverse it, swap the two character sets.

Command:

```bash
tr '()' '{}'
```

This restored the curly braces surrounding the flag.

### Step 5 – Reverse ROT13

**Hint:** Applied ROT13 to letters.

ROT13 is a substitution cipher that shifts each alphabetic character by 13 positions.

It is symmetric: applying ROT13 twice restores the original text.

Command:

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

This reversed the ROT13 transformation and recovered the original flag.

## 4. Final Flag

```text
academy{Revers1ng_t3xt_Tr4nsf0rm@t10ns_050753f6}
```

## 5. Concepts Learned

| Command / Concept | Purpose |
|---|---|
| `base64 -d` | Decode Base64 data |
| `rev` | Reverse characters in a line |
| `tr` | Translate or replace characters |
| ROT13 | Reverse alphabetic substitution |
| Netcat (`nc`) | Connect to remote TCP services |

## 6. Security and Technical Takeaways

- **Encoding is not encryption:** Base64 is a reversible encoding scheme, not a security mechanism.
- **Simple substitution is weak:** ROT13 provides no meaningful cryptographic security.
- **Linux text utilities are powerful:** Commands such as `rev`, `tr`, and `base64` are useful during CTFs, log analysis, and file inspection.
- **Understand inverse operations:** When solving transformation challenges, identify what was changed and apply the reverse operation.

## 7. Conclusion

This challenge strengthened practical familiarity with Linux command-line utilities and basic text transformations.

The key lesson was to understand the direction of each transformation rather than blindly repeat the command shown in the hint. Reversing the operation correctly at every stage led to successful flag recovery.

## 8. References

- Linux manual: `man base64`
- Linux manual: `man rev`
- Linux manual: `man tr`
- GNU Coreutils documentation: https://www.gnu.org/software/coreutils/manual/