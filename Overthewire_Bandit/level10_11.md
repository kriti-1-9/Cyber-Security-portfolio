# OverTheWire Bandit – Level 10 → Level 11

## Objective

The password for the next level is stored in `data.txt`, which contains Base64-encoded data.

## 1. Understanding the Challenge

When we displayed the file using:

```bash
cat data.txt
```

We received a string that looked like this:

```text
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
```

This is Base64-encoded text.

We need to decode it to retrieve the original readable message.

## 2. Solution

Run:

```bash
base64 -d data.txt
```

**Output:**

```text
The password is [REDACTED]
```

The decoded message contains the password for the next level.

## 3. Command Breakdown

### `base64`

A Linux utility used to encode and decode data using Base64 encoding.

### `-d`

The `-d` option tells the command to decode the input rather than encode it.

### `data.txt`

The input file containing the encoded string.

## 4. Understanding Base64 Encoding

Base64 is an encoding scheme that represents binary data using printable characters.

It is commonly used when binary data needs to be represented in text-based systems.

For example:

```text
Original text: Hello
Base64:        SGVsbG8=
```

To decode it:

```bash
echo "SGVsbG8=" | base64 -d
```

Output:

```text
Hello
```

## 5. Encoding vs Encryption

| Encoding | Encryption |
|---|---|
| Changes data representation | Protects data confidentiality |
| Does not require a secret key | Requires cryptographic key material |
| Easily reversible | Requires the appropriate decryption key |
| Base64 is an example | AES is an example |

**Important:** Base64 is not encryption. Anyone can decode Base64 data without knowing a secret key.

## 6. Key Takeaways

- `cat` displays the contents of a file.
- `strings` extracts printable character sequences.
- `base64 -d` decodes Base64-encoded data.
- Encoding and encryption are fundamentally different.
- Encoded data should not be assumed to be secure.

## 7. Skills Practiced

- Linux command-line utilities
- Base64 decoding
- Data representation
- Understanding encoding versus encryption

**Commands practiced:** `cat`, `strings`, `base64 -d`

