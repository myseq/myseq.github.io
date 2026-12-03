---
title: "Part 9: The Story of RSA-8"
date: 2026-11-27T19:44:52+08:00
tags: [ "crypto", "python", "rsa-8", "ssh"  ]
categories: [ "Simplify"  ]
series: [ "RSA-8" ]
series_order: 9
summary: "Using our RSA-8 toy key on real text file."
draft: false
---
{{< lead >}}
*Using our RSA-8 toy key on real text file.*
{{< /lead >}}


Up to this point, our RSA experiments used small integer messages such as: `message = 9`

But RSA is useful because computers ultimately represent files as bytes. 
So let's make the experiment more tangible by creating an actual text file:

```bash
echo "This is the original message." > plain.txt
```

Then we will use our deliberately tiny RSA key:

```text
p = 11
q = 13
n = 143
e = 7
d = 103

Public key  = (7, 143)
Private key = (103, 143)
```

We will:

 1. Read `plain.txt`.
 1. Encrypt it with the public key.
 1. Look inside `cipher.txt`.
 1. Decrypt it with the private key.
 1. Compare the recovered text with the original.
 1. Create a toy RSA signature for the file.
 1. Store the signature separately and also create a human-readable signed copy.
 1. Verify the signature with the public key.
 1. Modify the message and see verification fail in the normal case.

> **Important:** This is textbook RSA built specifically for learning. An 8-bit RSA key, byte-at-a-time RSA encryption, and the toy checksum used below provide no real security.

---

## 9.1 Create Plaintext

Run:

```bash
echo "This is the original message." > plain.txt
```

Inspect it:

```bash
cat plain.txt
```

Result:

```text
This is the original message.
```

> Because `echo` adds a newline, the file actually contains the sentence followed by a newline byte.


## 9.2 Encrypt by Bytes 

We will encrypt each byte in the plain text file **byte-by-byte**.
Why can't we encrypt the entire file as one number?

Our modulus is:

```text
n = 143
```

For our simple textbook RSA operation, each message integer must satisfy:

```text
0 <= m < 143
```

The entire text file converted into one integer would be vastly larger than 143.

So for this deliberately tiny experiment, we encrypt each byte separately:

```text
plain.txt
   |
   v
byte byte byte byte ...
   |    |    |    |
   v    v    v    v
RSA  RSA  RSA  RSA ...
   |    |    |    |
   v    v    v    v
numbers in cipher.txt
```

This works for our chosen ASCII message because its byte values are below 143.

It is **not** a general way to encrypt arbitrary files. i
UTF-8 and binary files can contain byte values up to 255, which are too large for `n=143`.


## 9.3 RSA-8 Demo

Save this as:

```text
rsa8_file_demo.py
```

```python
# rsa8_file_demo.py
# Educational textbook RSA only.
# DO NOT use this for real security.

# ------------------------------------------------------------
# Our RSA-8 key
# ------------------------------------------------------------

p = 11
q = 13
n = 143
e = 7
d = 103


# ------------------------------------------------------------
# Read plaintext
# ------------------------------------------------------------

with open("plain.txt", "rb") as f:
    plaintext = f.read()

print("Original bytes:")
print(plaintext)


# ------------------------------------------------------------
# Encrypt one byte at a time
# ciphertext = message^e mod n
# ------------------------------------------------------------

ciphertext = []

for byte in plaintext:
    if byte >= n:
        raise ValueError(
            f"Byte {byte} is too large for RSA modulus {n}"
        )

    encrypted = pow(byte, e, n)
    ciphertext.append(encrypted)

# Store decimal numbers deliberately so we can inspect them.
with open("cipher.txt", "w") as f:
    f.write(" ".join(str(x) for x in ciphertext))

print()
print("Ciphertext:")
print(ciphertext)


# ------------------------------------------------------------
# Decrypt one integer at a time
# plaintext = ciphertext^d mod n
# ------------------------------------------------------------

decrypted = []

for encrypted in ciphertext:
    byte = pow(encrypted, d, n)
    decrypted.append(byte)

decrypted_bytes = bytes(decrypted)

with open("decrypted.txt", "wb") as f:
    f.write(decrypted_bytes)

print()
print("Decrypted:")
print(decrypted_bytes)


# ------------------------------------------------------------
# Create a TOY message representative for signing
# ------------------------------------------------------------
#
# A real RSA signature uses a cryptographic hash and a defined
# signature scheme such as RSA-PSS.
#
# Our n=143 is far too small for that. For the experiment only,
# reduce the sum of all bytes into the RSA message space.

message_value = sum(plaintext) % n


# ------------------------------------------------------------
# Toy textbook RSA signature
# signature = message_value^d mod n
# ------------------------------------------------------------

signature = pow(message_value, d, n)

with open("signature.txt", "w") as f:
    f.write(str(signature))


# ------------------------------------------------------------
# Create a human-readable signed copy
# ------------------------------------------------------------

with open("plain.signed.txt", "wb") as f:
    f.write(plaintext)
    f.write(b"\n--- RSA-8 DEMO SIGNATURE ---\n")
    f.write(str(signature).encode("ascii"))
    f.write(b"\n")

print()
print("Message representative:", message_value)
print("Signature:", signature)


# ------------------------------------------------------------
# Verify signature using public key
# recovered = signature^e mod n
# ------------------------------------------------------------

verified_value = pow(signature, e, n)

print("Value recovered from signature:", verified_value)

if verified_value == message_value:
    print("Signature: VALID")
else:
    print("Signature: INVALID")
```


## 9.4 Examine It

```bash
python3 rsa8_file_demo.py
```

The script produces:

```text
plain.txt
cipher.txt
decrypted.txt
signature.txt
plain.signed.txt
```

Conceptually:

```text
                    plain.txt
                        |
             +----------+----------+
             |                     |
             v                     v
        RSA encryption          toy checksum
        public (7,143)          mod 143
             |                     |
             v                     v
        cipher.txt           message value
             |                     |
             v                     v
        RSA decryption         RSA signing
       private (103,143)      private d=103
             |                     |
             v                     v
       decrypted.txt          signature.txt
                                   |
                                   v
                            public verification
                                e=7
```


### 9.4.1 Inside cipher.txt

This is one reason for storing the ciphertext as decimal text rather than opaque binary data.

Run:

```bash
cat cipher.txt
```

You will see a sequence such as:

```text
<number> <number> <number> <number> ...
```

Each number corresponds to one plaintext byte after:

```text
c = m^7 mod 143
```

For example, the first character is:

```text
'T'
```

ASCII represents `T` as decimal:

```text
84
```

Our toy encryption calculates:

```text
84^7 mod 143
```

and stores the resulting integer in `cipher.txt`.

The next character is independently encrypted, then the next, and so on.

This makes the transformation visible:

```text
plain byte
    |
    | ^7 mod 143
    v
cipher integer
```


### 9.4.2 Decrypt cipher.txt

For each encrypted integer, the script performs:

```text
m = c^103 mod 143
```

and converts the recovered values back into bytes.

Inspect the result:

```bash
cat decrypted.txt
```

It should show:

```text
This is the original message.
```

Now compare the files exactly:

```bash
cmp plain.txt decrypted.txt
```

If they are identical, `cmp` normally produces no output.

You can make the result more explicit:

```bash
cmp plain.txt decrypted.txt && echo "Files are identical"
```

Expected:

```text
Files are identical
```

So we have now applied our toy RSA key to an actual file:

```text
plain.txt
    |
    | e = 7
    v
cipher.txt
    |
    | d = 103
    v
decrypted.txt
    |
    v
same content as plain.txt
```


### 9.4.3 Signing

Encryption and signing solve different problems.

Our encryption experiment is:

```text
plaintext
    |
 public operation
    |
    v
ciphertext
    |
 private operation
    |
    v
plaintext
```

The toy signature experiment instead creates a small representative of the message:

```text
plain.txt
    |
    v
sum of bytes mod 143
    |
    v
message representative
    |
 private operation
    |
    v
signature
```

Verification uses the public exponent:

```text
signature
    |
    | ^7 mod 143
    v
recovered representative
    |
    | compare
    v
representative calculated from plain.txt
```

If they match, our toy verifier reports:

```text
Signature: VALID
```

### 9.4.4 Detached Signature

Run:

```bash
cat signature.txt
```

The file contains just our small RSA signature integer:

```text
<signature number>
```

This is a **detached signature** in the broad conceptual sense:

```text
plain.txt
signature.txt
```

The document remains separate from its signature.

In real systems, a signature also normally exists separately from the original document or is carried in a defined signed-data/container format.


### 9.4.5  Signed Copy

Let look at our human-readable signed copy

For demonstration, the script also creates:

```text
plain.signed.txt
```

Inspect it:

```bash
cat plain.signed.txt
```

It will look conceptually like:

```text
This is the original message.

--- RSA-8 DEMO SIGNATURE ---
<signature number>
```

This format is something **we invented for this lab**. 
It is not an OpenSSH, PKCS, CMS, PGP, or other standard signed-file format.

The purpose is simply to make the two objects visible:

```text
+--------------------------------+
| This is the original message.  |
|                                |
| --- RSA-8 DEMO SIGNATURE ---   |
| <signature>                    |
+--------------------------------+
```

The original message remains readable. 
The signature is additional data used to test integrity/authenticity in our toy experiment.


## 9.5 Message Temparing

What happens if the message changes?

A useful signature experiment is to keep the old signature and change the message.

For example:

```bash
echo "Hacked!" >> plain.txt
```

Now the plaintext bytes have changed.

Therefore our toy message representative will normally change:

```text
old plain.txt
     |
     v
old representative
     |
     v
old signature

modified plain.txt
     |
     v
new representative
```

The old signature still recovers the old representative:

```text
old signature^e mod n
```

but verification compares that against the representative calculated from the modified file.

Normally:

```text
old representative != new representative
```

and the result is:

```text
Signature: INVALID
```

## 9.6 Checksum

Our toy checksum is terrible cryptography:

```python
message_value = sum(plaintext) % 143
```

Many different files can produce exactly the same value.

For example, rearranging bytes does not even change their sum.

So our demonstration can have trivial collisions:

```text
different message A
        |
        v
same representative
        ^
        |
different message B
```

A real digital signature instead starts with a cryptographic hash such as SHA-256 and then applies a standardized signature scheme.

For RSA, a modern signature construction is `RSA-PSS`.

Our RSA-8 key simply has nowhere near enough room for a real SHA-256-based RSA-PSS structure.

That limitation is itself useful to understand:

{{< alert icon="lock" cardColor="#DDFD00" iconColor="#FFBF00" textColor="#303030" >}}
RSA key size is not only about making factoring difficult. 
The modulus must also be large enough for the cryptographic encodings required by real protocols.
{{< /alert >}}


## 9.7 A Byte-at-a-time 

Why byte-at-a-time in RSA is not real encryption?

Our encryption method exposes another important problem.

If the same plaintext byte appears repeatedly, textbook deterministic RSA produces the same ciphertext integer every time.

For example, every ASCII space has the same byte value:

```text
32
```

and therefore our demo always computes:

```text
32^7 mod 143
```

The output is always the same.

An observer can therefore see repetition patterns in `cipher.txt`.

> Real RSA encryption does **not** encrypt arbitrary files one byte at a time this way.

Modern RSA encryption uses a randomized encoding scheme such as RSA-OAEP, and RSA is normally used to protect a small secret such as a randomly generated symmetric key rather than directly encrypting an entire large file.

Conceptually:

```text
REAL HYBRID APPROACH

large file
   |
   | fast symmetric encryption
   v
encrypted file

random symmetric key
   |
   | RSA public key
   v
encrypted key
```

Our RSA-8 experiment intentionally removes all of that complexity so that we can see the underlying modular arithmetic.


## 9.8 Four files, four lessons

At the end of the experiment, these files each tell us something different:

| File | Purpose |
| :--- | :------ |
| `plain.txt` | Original message |
| `cipher.txt` | Visible textbook-RSA ciphertext integers |
| `decrypted.txt` | Reconstructed plaintext |
| `signature.txt` | Detached toy RSA signature |
| `plain.signed.txt` | Human-readable lab representation of message + signature |

The entire experiment can be summarized as:

```text
                         RSA-8 LAB

                   p=11        q=13
                      \        /
                       \      /
                       n=143
                      /     \
                     /       \
                e=7             d=103
              PUBLIC            PRIVATE
                 |                 |
       +---------+--------+--------+---------+
       |                  |                  |
       v                  v                  v
 SSH-style key        encryption          signing
 representation           |                  |
       |                  v                  v
       |             cipher.txt        signature.txt
       |                  |                  |
       |                  v                  |
       |              decryption             |
       |                  |                  |
       |                  v                  |
       |            decrypted.txt            |
       |                                     |
       +---------------- verification <------+ 
```


## Revision: 🔑 Key Takeaway

Our 8-bit key is not secure, but it is mathematically functional.

We have now used the same key material to demonstrate:

```text
p = 11
q = 13
n = 143
e = 7
d = 103
```

**Key construction**

```text
p * q = n
11 * 13 = 143
```

**Public and private exponents**

```text
Public  = (7,143)
Private = (103,143)
```

**Encryption**

```text
c = m^7 mod 143
```

**Decryption**

```text
m = c^103 mod 143
```

**Toy signing**

```text
signature = representative^103 mod 143
```

**Toy verification**

```text
recovered = signature^7 mod 143
```

**SSH-style public-key serialization**

```text
(e,n)
  |
  v
SSH binary fields
  |
  v
Base64
  |
  v
ssh-rsa AAAA...
```

The important distinction is now clear:

```text
MATHEMATICALLY FUNCTIONAL
          !=
CRYPTOGRAPHICALLY SECURE
```

Our 8-bit RSA key really performs RSA modular arithmetic. 
It can encrypt our restricted ASCII-byte experiment, decrypt it, create a textbook RSA signature, verify that signature, and be represented using an SSH-style public-key encoding.

But it is deliberately unsuitable for real security because:

 - `n=143` is trivial to factor.
 - The keyspace is tiny enough to precompute.
 - Byte-at-a-time textbook RSA leaks patterns.
 - The toy checksum is not collision resistant.
 - There is no secure encryption padding such as OAEP.
 - There is no real signature scheme such as RSA-PSS.
 - Modern SSH implementations correctly refuse such a tiny RSA modulus.

> **`plain.txt -> cipher.txt -> decrypted.txt` proves the RSA arithmetic is reversible with the matching keys, while `plain.txt + signature.txt -> verify` demonstrates the private-sign/public-verify relationship; neither makes an 8-bit RSA key secure.**



