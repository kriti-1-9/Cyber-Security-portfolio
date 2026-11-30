# interencdec – Cryptography CTF Writeup

## Challenge Information

- **Challenge:** interencdec
- **Platform:** picoCTF 2024
- **Category:** Cryptography
- **Difficulty:** Easy
- **Author:** NGIRIMANA Schadrack
- **Tools:** Kali Linux, Base64, Python 3
- **Techniques:** Base64 decoding, Caesar cipher

## 1. Executive Summary

The objective of this challenge was to recover the original flag from a file containing multiple layers of encoding and encryption.

The challenge involved:
1. Decoding an outer Base64 layer.
2. Extracting and decoding another Base64-encoded string.
3. Identifying and reversing a Caesar cipher with a shift of 19.

By applying these transformations in reverse order, the original flag was successfully recovered.

## 2. Initial File Analysis

The downloaded file was named:

```text
enc_flag
```

Listed the file:

```bash
ls
```

Read its contents:

```bash
cat enc_flag
```

Output:

```text
YidhR3BvYTJ4MFpudHFhR3g2YUhsZmF6TnFlVGwzWVROclh6bHJiVEJxYld4b2ZRPT0nCg==
```

The output contained a Base64-looking string, suggesting that the first step was Base64 decoding.

## 3. First Layer – Base64 Decoding

Base64 is an encoding scheme that converts binary data into printable ASCII characters.

Decoded the file using:

```bash
base64 -d enc_flag
```

The decoded output was:

```text
b'aGpoa2x0ZntqaGx6aHlfazNqeTl3YTNrXzlrbTBqbWxofQ=='
```

An important observation was that the output contained another Base64-encoded string wrapped in a Python bytes representation.

The next step was to extract the encoded content.

## 4. Second Layer – Base64 Decoding

Extracted the Base64 string and decoded it:

```bash
echo -n 'aGpoa2x0ZntqaGx6aHlfazNqeTl3YTNrXzlrbTBqbWxofQ==' | base64 -d
```

Output:

```text
hjhkltf{jhlzhy_k3jy9wa3k_9km0jmlh}
```

The result resembled a flag, but the flag prefix was not readable.

This indicated that another transformation had been applied.

## 5. Identifying the Caesar Cipher

The decoded string was:

```text
hjhkltf{jhlzhy_k3jy9wa3k_9km0jmlh}
```

The expected flag format was:

```text
academy{...}
```

Comparing the prefixes suggested a Caesar cipher.

A Caesar cipher is a substitution cipher in which alphabetic characters are shifted by a fixed number of positions.

Since the correct shift was not immediately known, I used Python to test all 26 possible rotations.

### Python decryption script

Created a file:

```bash
nano solve.py
```

Script:

```python
ciphertext = "hjhkltf{jhlzhy_k3jy9wa3k_9km0jmlh}"

for shift in range(26):
    result = ""

    for char in ciphertext:
        if char.islower():
            result += chr(
                (ord(char) - ord('a') + shift) % 26 + ord('a')
            )
        elif char.isupper():
            result += chr(
                (ord(char) - ord('A') + shift) % 26 + ord('A')
            )
        else:
            result += char

    print(f"ROT-{shift}: {result}")
```

Executed:

```bash
python3 solve.py
```

The correct result appeared at ROT19.

## 6. Understanding ROT19

The cipher was reversed by shifting each alphabetic character forward by 19 positions.

Examples:

| Encrypted | Decrypted |
|---|---|
| h | a |
| j | c |
| y | r |
| k | d |
| w | p |

For example:

```text
hjhkltf → academy
```

The same rotation recovered the remaining flag content.

The decrypted result was:

```text
academy{caesar_d3cr9pt3d_9df0cfea}
```

## 7. Complete Decryption Script

The entire process can also be automated in a single Python script.

```python
import base64
import ast

# Read the original file
with open("enc_flag", "rb") as file:
    data = file.read()

# Decode the outer Base64 layer
outer_decoded = base64.b64decode(data).decode().strip()

# Extract the inner bytes representation
inner_encoded = ast.literal_eval(outer_decoded)

# Decode the second Base64 layer
ciphertext = base64.b64decode(inner_encoded).decode()

# Reverse Caesar cipher using ROT19
plaintext = ""

for char in ciphertext:
    if char.islower():
        plaintext += chr(
            (ord(char) - ord('a') + 19) % 26 + ord('a')
        )
    elif char.isupper():
        plaintext += chr(
            (ord(char) - ord('A') + 19) % 26 + ord('A')
        )
    else:
        plaintext += char

print("Recovered flag:", plaintext)
```

Run:

```bash
python3 solve.py
```

## 8. Final Flag

```text
academy{caesar_d3cr9pt3d_9df0cfea}
```

## 9. Security Concepts Learned

### Base64 Encoding

- Converts binary data into a printable representation.
- Is reversible without a secret key.
- Does not provide confidentiality.
- Multiple Base64 layers can be decoded sequentially.

### Caesar Cipher

- A classical substitution cipher.
- Each alphabetic character is shifted by a fixed amount.
- Has only 26 possible rotations.
- Can be broken easily using brute force.

### Cryptographic Analysis

This challenge demonstrated the importance of identifying the transformation applied to data before attempting to reverse it.

The presence of multiple encoding layers does not necessarily indicate strong encryption.

## 10. Security Takeaways

1. Encoding and encryption are different concepts.
2. Base64 should never be treated as a security mechanism.
3. Classical substitution ciphers are vulnerable to brute force.
4. Recognizing expected formats can provide useful clues during cryptanalysis.
5. Automating repetitive transformations with Python makes analysis more efficient.

## 11. Conclusion

The interencdec challenge provided practical experience in analyzing layered data transformations.

By decoding two Base64 layers and reversing a ROT19 Caesar cipher, I successfully recovered the original flag.

The challenge reinforced fundamental cryptography concepts and demonstrated how Python can automate simple cryptanalysis tasks.