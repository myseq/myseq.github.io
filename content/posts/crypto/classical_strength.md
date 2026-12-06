---
title: "Classical Strength in Cryptography"
date: 2026-12-08T16:18:34+08:00
tags: [ "classical-strength", "crypto", "nist", "pqc"  ]
categories: [ "Posts"  ]
summary: "Understanding Classical Security Strength and NIST PQC Categories."
draft: false
---
{{< lead >}}
*Security strength (often called bits of security) measures how hard it is for an attacker to break a cryptographic algorithm—not how many bits long the key itself is.*
{{< /lead >}}

Here, we provide aguide to *classical security bits*, 112-bit vs 128-bit strength, and how NIST Post-Quantum Security Categories 1–5 compare.

## What Is It?

What is **Classical Security Strength**?

In cryptography, **security strength measures how hard it is to break a cipher**. 
It is not the same as key length.

Under NIST guidance (such as SP 800-57), a strength of **N-bits** means breaking the scheme takes roughly 2<sup>N</sup> operations on a conventional computer.


## Why "Equivalent" Matters?

Different cryptographic families have mathematical shortcuts that make breaking them much faster than ibrute-forcing it.

**Symmetric Algorithm** 
: Symmetric ciphers (like AES) have no major lack structural shortcuts on classical computers. 
: An AES-128 key takes roughly 2<sup>128</sup> steps to brute-force. 
: This means its key size matches its security strength.

**Asymmetric Algorithm** 
: Asymmetric algorithms (like RSA and ECC) have math structure that attackers can exploit (by using specialized algorithm like General Number Field Sieve for factoring). 
: A shortcut can factoring large integers or solving elliptic curve discrete logs is faster than blind guessing.
: Because of those shortcuts, asymmetric keys need bigger sizes to match a symmetric target. 
: That is why we talk about **112-bit** or **128-bit equivalent** strength.


## Comparing 112-Bit and 128-Bit

Let's compare the classical strength for 112-bit and 128-bit.

| Classical Strength | Work Factor (2<sup>N</sup> ops) | Symmetric Benchmark | Equivalent RSA Size | Equivalent ECC Size | NIST Notes |
| :----------------- | :-----------------------------: | :------------------ | :------------------ | :------------------ | :--------- |
| **112-bit** | 2<sup>112</sup> | 3-key 3DES (legacy) | **2048-bit** | **224-bit** (P-224) | Legacy tier; retiring around **2030** |
| **128-bit** | 2<sup>128</sup> | **AES-128** | **3072-bit** | **256-bit** (P-256, Curve25519) | Standard classical baseline |
| **192-bit** | 2<sup>192</sup> | **AES-192** | **7680-bit** | **384-bit** (P-384) | Higher-assurance tier |
| **256-bit** | 2<sup>256</sup> | **AES-256** | **15360-bit** | **521-bit** (P-521) | Top classical tier |

A key takeaway is simple: 
 - **RSA-2048 gives ~112-bit classical strength**
 - **P-256 and RSA-3072 give ~128-bit classical strength**.

## Why "Classical" Is Crucial?

"**Classical**" means conventional computers only.

A large fault-tolerant quantum computer running *Shor's algorithm* breaks both RSA and elliptic curves. 
Both 112-bit and 128-bit classical keys *fail against that threat*.

That is why post-quantum cryptography uses **NIST Security Categories (1 through 5)** instead of classical bit counts.


## NIST PQC Security Categories (1–5)

NIST's **Post-Quantum Cryptography (PQC) Security Categories** (1 through 5) are comparative security floors rather than exact bit counts. 

Post-quantum math --— like structured lattices (ML-KEM, ML-DSA) and hash trees (SLH-DSA) --- is newer. 
Exact bit estimates for new math can shift as research evolves.

Instead of guessing exact bits, NIST sets **minimum floors**. 

Thus, anchoring a PQC (in category **X**) to symmetric ciphers (AES) and hash functions (SHA-256 / SHA-384) solves this problem:

 - Symmetric ciphers and cryptographic hashes do not have the exponential quantum speedups (via Shor's algorithm) that break RSA and ECC.
 - By benchmarking PQC against AES key search or hash collision search, NIST gives algorithm designers and security architects a stable yardstick across classical, quantum, and hybrid classical-quantum attack costs.

| Category | Reference Target | Classical Work Factor | Common PQC Examples |
| :--- | :--- | :--- | :--- |
| **Cat 1** | Breaking **AES-128** | ~128-bit | **ML-KEM-512**, SLH-DSA-128s / 128f |
| **Cat 2** | **SHA-256** collision | ~128-bit | **ML-DSA-44** |
| **Cat 3** | Breaking **AES-192** | ~192-bit | **ML-KEM-768**, **ML-DSA-65**, SLH-DSA-192s / 192f |
| **Cat 4** | **SHA-384** collision | ~192-bit | Selected SLH-DSA sets |
| **Cat 5** | Breaking **AES-256** | ~256-bit | **ML-KEM-1024**, **ML-DSA-87**, SLH-DSA-256s / 256f |

* **Categories 1, 3, and 5** map to **AES-128, AES-192, and AES-256** key search.
* **Categories 2 and 4** map to **SHA-256 and SHA-384** collision resistance.


## PQC Categories Vs Classical Levels

**Classical baseline** 
: Category 1 and Category 2 align roughly with the **128-bit** classical tier (like P-256 or RSA-3072). 
: Category 3 aligns with **192-bit** (like P-384). 
: Category 5 aligns with **256-bit** (like P-521).

**Quantum resistance** 
: PQC schemes avoid Shor's exponential speedup. 
: Even with Grover's search on symmetric reference targets, practical quantum circuit depth limits keep security margins higher than a naive halving of bits.

**Practical defaults** 
: **Category 3** (`ML-KEM-768`, `ML-DSA-65`) is a common general default. It is because it provides a comfortable margin above today's 128-bit classical baseline without the larger keys and signatures of Category 5.
: **Category 5** (`ML-KEM-1024`, `ML-DSA-87`) fits high-assurance systems and long-lived secrets. This is for regulated high-security profiles (CNSA 2.0) where maximum margin is prioritized over extra bandwidth/byte size.


