# Diffie-Hellman Secret Leak

## Challenge Information

| Field | Details |
|---|---|
| Category | Cryptography |
| Difficulty | Easy |
| Challenge Type | Diffie-Hellman Key Exchange |
| Vulnerability | Private Secret Exposure |
| Encryption | XOR |
| Language | Python |
| Status | Successfully Solved |

## 1. Executive Summary

This challenge demonstrates how exposing a private Diffie-Hellman exponent compromises the confidentiality of encrypted data.

The challenge provides:
- A Python encryption script.
- A message transcript containing public parameters.
- The client's private exponent `b`.
- An encrypted flag.

Although Diffie-Hellman is designed to establish a shared secret without transmitting it directly, the implementation accidentally exposes one party's private exponent.

By recovering the shared secret through modular exponentiation, we can derive the XOR encryption key and decrypt the original message.

## 2. Reconnaissance

Two files were provided:

- `encryption.py` – Source code implementing Diffie-Hellman and XOR encryption.
- `message.txt` – Challenge transcript containing cryptographic parameters and ciphertext.

The downloaded files were inspected in Kali Linux:

```bash
ls
```

Output:

```text
encryption.py  message.txt
```

Running the supplied encryption script initially produced a warning because `message.txt` already existed.

The script explicitly prevents overwriting the original challenge transcript.

To preserve the original file:

```bash
mv message.txt picoctf
```

The script was then executed separately, generating a new transcript that was not used for solving the original challenge.

The original challenge data was inspected using:

```bash
cat picoctf
```

## 3. Source Code Analysis

The important parts of the provided Python source were:

### Diffie-Hellman Parameters

```python
g = 2
p = getPrime(1048)
```

Here:
- `g` is the generator.
- `p` is a 1048-bit prime modulus.

### Server's Secret

```python
a = randint(2, p-2)
A = pow(g, a, p)
```

The server generates a private exponent `a` and calculates its public value `A`.

Mathematically:

\[
A=g^a\bmod p
\]

### Client's Secret

```python
b = randint(2, p-2)
B = pow(g, b, p)
```

The client generates its private exponent `b` and calculates:

\[
B=g^b\bmod p
\]

### Shared Secret

```python
shared = pow(A, b, p)
```

The client computes the shared secret:

\[
K=A^b\bmod p
\]

### Encryption

```python
enc = bytes([x ^ (shared % 256) for x in flag])
```

The encryption uses the last 8 bits of the shared secret as a one-byte XOR key.

## 4. Identifying the Vulnerability

The critical security mistake was exposing the client's private exponent `b` in the challenge transcript.

The source writes:

```python
f.write(f"b = {b}\n")
```

In a secure Diffie-Hellman exchange, private exponents must remain secret.

The transcript exposed:

- Generator `g`
- Prime modulus `p`
- Server public value `A`
- Client private exponent `b`
- Encrypted message `enc`

Since `A`, `b`, and `p` were available, recovering the shared secret became straightforward.

There was no need to solve the discrete logarithm problem or recover the server's private exponent `a`.

## 5. Exploitation and Secret Recovery

### Step 1: Understanding the Mathematical Relationship

In Diffie-Hellman, both parties independently calculate the same shared secret.

The server calculates:

\[
K=B^a\bmod p
\]

The client calculates:

\[
K=A^b\bmod p
\]

Substituting the public key equation:

\[
K=(g^a)^b\bmod p
\]

Therefore:

\[
K=g^{ab}\bmod p
\]

Because the challenge reveals `b`, we can directly calculate:

\[
\boxed{K=A^b\bmod p}
\]

### Step 2: Recovering the XOR Key

The encryption algorithm uses:

\[
k=K\bmod 256
\]

This extracts the lowest 8 bits of the shared secret.

### Step 3: Understanding XOR Decryption

The original encryption is:

\[
C_i=P_i\oplus k
\]

Where:
- \(C_i\) is a ciphertext byte.
- \(P_i\) is the original plaintext byte.
- \(k\) is the XOR key.

Since XOR is reversible:

\[
\boxed{P_i=C_i\oplus k}
\]

Applying XOR with the same key recovers the original plaintext.

### Step 4: Developing the Solution Script

A Python script was created to recover the shared secret and decrypt the ciphertext.

**solve.py**

```python
def parse_message(filename):
    data = {}

    with open(filename, "r") as f:
        for line in f:
            key, value = line.strip().split(" = ", 1)
            data[key] = value

    return data


# Read original challenge transcript
data = parse_message("picoctf")

# Extract cryptographic parameters
g = int(data["g"])
p = int(data["p"])
A = int(data["A"])
b = int(data["b"])
enc = bytes.fromhex(data["enc"])

# Recover Diffie-Hellman shared secret
shared = pow(A, b, p)

# Derive one-byte XOR key
key = shared % 256

# Decrypt ciphertext
flag = bytes(byte ^ key for byte in enc)

print("[+] Shared secret recovered")
print("[+] XOR key:", key)
print("[+] Decrypted message:", flag.decode())
```

### Step 5: Executing the Script

```bash
python3 solve.py
```

The script:
1. Reads the original challenge transcript.
2. Extracts the leaked private exponent.
3. Computes the Diffie-Hellman shared secret.
4. Derives the XOR key.
5. Decrypts the ciphertext.

## 6. Flag Retrieval

```text
academy{dh_s3cr3t_441eb9ee}
```

## 7. Root Cause Analysis

The primary vulnerability was improper protection of cryptographic secrets.

The implementation exposed a private Diffie-Hellman exponent in a publicly accessible transcript.

This defeated the security assumptions of Diffie-Hellman key exchange.

A secondary weakness was the use of a single-byte XOR key to encrypt the entire flag.

Even without the private exponent disclosure, this encryption construction would be vulnerable to cryptanalysis because of its extremely small key space and repeated-key structure.

## 8. Secure SDLC: Remediation

### 1. Protect Private Exponents

Never transmit or log private Diffie-Hellman exponents.

Avoid:

```python
f.write(f"b = {b}\n")
```

Private key material should remain within the process or secure cryptographic storage.

### 2. Use Cryptographically Secure Randomness

The challenge uses:

```python
from random import randint
```

Python's standard `random` module is not designed for cryptographic security.

Use:

```python
import secrets

b = secrets.randbelow(p - 3) + 2
```

This generates a cryptographically stronger random exponent within the intended range.

### 3. Use a Proper Key Derivation Function

Do not directly reduce a Diffie-Hellman shared secret to one byte.

Instead, derive a cryptographic key using a KDF such as HKDF.

### 4. Use Authenticated Encryption

Replace the repeated one-byte XOR construction with authenticated encryption such as AES-256-GCM.

Authenticated encryption provides confidentiality and integrity protection.

## 9. Security Concepts and Standards Alignment

**Cryptographic concepts:**
- Diffie-Hellman Key Exchange
- Modular Exponentiation
- Shared Secret Derivation
- XOR Encryption
- Cryptographically Secure Random Number Generation
- Key Derivation Functions

**Relevant CWE classifications:**

- CWE-522: Insufficiently Protected Credentials.
- CWE-330: Use of Insufficiently Random Values.
- CWE-327: Use of a Broken or Risky Cryptographic Algorithm.

The most direct issue is private cryptographic material being exposed. CWE-522 is a related classification, although the exact classification depends on how the secret is treated in the application.

## 10. Key Takeaways

- Understood the mathematical foundation of Diffie-Hellman key exchange.
- Learned how public and private exponents are used to establish a shared secret.
- Identified the consequences of exposing private cryptographic parameters.
- Used modular exponentiation to recover a shared secret.
- Understood the reversibility of XOR encryption.
- Practiced Python-based cryptographic analysis.
- Learned why secure randomness, key derivation, and authenticated encryption matter.

## 11. Conclusion

This challenge demonstrated that the security of a cryptographic system depends not only on the strength of its mathematical algorithms but also on the security of their implementation.

Diffie-Hellman can provide a secure method for establishing shared secrets, but exposing a private exponent completely undermines that protection.

The key engineering lesson is that cryptographic secrets must never be exposed through logs, transcripts, debugging output, or other unintended channels.

**Challenge Status: Successfully Completed.**