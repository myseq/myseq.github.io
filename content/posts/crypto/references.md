---
title: "Quick Reference to Asymmetric Cryptography"
date: 2026-12-01T15:24:04+08:00
tags: [ "auth", "crypto", "ecc", "pqc", "rsa" ]
categories: [ "Posts"  ]
summary: "A Practical Reference to Asymmetric Cryptography: From RSA to Post-Quantum Standards"
draft: false
---
{{< lead >}}
*A chronological overview of asymmetric key encryption, 
key exchange, and digital signature algorithms—including bit sizes, naming conventions, and modern post-quantum standards.*
{{< /lead >}}


> **Scope Note:** All algorithms, curves, and standards covered in this reference belong exclusively to **asymmetric (public-key) cryptography**. 


## Introduction

The naming conventions in asymmetric cryptography can quickly become confusing.

This is because different mathematical families use different metrics—ranging,
from **key bit lengths** in classical algorithms to **parameter sets and byte sizes** in modern post-quantum standards. 

{{< alert >}}
Unlike symmetric ciphers (such as AES) that use a single shared secret key to encrypt bulk data, 
*asymmetric cryptography relies on mathematically linked public and private key pairs to handle* **key exchange/encapsulation**, **digital signatures**, and **small-payload encryption**.
{{< /alert >}}

Below is a chronological reference from classic RSA to the latest NIST post-quantum standards, followed by a quick cheat sheet for decoding algorithm names.

## TL;DR

Decoding Asymmetric Naming Conventions:

* **Starts with `ECDH`, `ECDSA`, or `EdDSA`:** Indicates the elliptic curve **operation** (key exchange vs. digital signatures).
* **Includes `P-256`, `P-384`, `25519`, or `secp...`:** Identifies the specific **elliptic curve** being used (typically **256 to 521 bits**).
* **Starts with `ML-KEM`, `ML-DSA`, or `SLH-DSA`:** Identifies NIST **Post-Quantum Cryptography (PQC)** standards, where trailing numbers (such as `768` or `65`) represent **security parameter sets**, not classical key bit lengths.
* **Combines classical + PQC names (e.g., `X25519MLKEM768`):** Indicates a **hybrid scheme** running both classical and post-quantum algorithms together during transition periods.

## Asymmetric Cryptography

In general, I break it down to 3 generations.

### Gen 1 

> I call this ***generation 1: the classic integer-factirozation and modular math (1970s-1990s)***

These algorithms rely on the mathematical hardness of factoring large integers or solving discrete logarithms over large prime moduli. 
Because their security scales slowly relative to key size, they require **thousands of bits**.

 1. **RSA (Rivest–Shamir–Adleman):** Supports encryption, key transport, and digital signatures.

    * **1024-bit:** Deprecated / insecure in practice.
    * **2048-bit:** ~112-bit classical security (legacy baseline).
    * **3072-bit:** ~128-bit classical security.
    * **4096-bit:** ~128–140-bit classical security range (higher computational overhead).
    * **7680 / 15360-bit:** Theoretical equivalents for 192-bit and 256-bit classical security (rarely practical).

 1. **Diffie–Hellman (DH / FFDH — Finite-Field Diffie–Hellman):** Dedicated **key-agreement** protocol (not used for direct encryption or signing on its own).
  
    * **1024-bit:** Obsolete / vulnerable to precomputation attacks (e.g., Logjam).
    * **2048-bit / 3072-bit / 4096-bit+:** Standard finite-field MODP groups (e.g., MODP Group 14 = 2048-bit).

 1. **ElGamal:** Supports public-key encryption and digital signatures based on discrete logarithms.
   
    * **1024-bit to 4096-bit:** Scales similarly to Diffie–Hellman and RSA.

 1. **DSA (Digital Signature Algorithm):** **Digital signatures only** (older standard largely superseded by ECDSA and EdDSA).
  
    * **1024-bit:** Deprecated.
    * **2048-bit / 3072-bit:** Updated legacy sizes.


### Gen 2

> The generation 2 refer to ***Elliptic Curve Cryptography — ECC (Mid-1980s onward; Mainstream ~2000s–2020s)***.

ECC performs algebraic operations over elliptic curves rather than large prime integers, delivering equivalent classical security with **dramatically smaller bit sizes** and faster performance.

In practice, an **algorithm** (**ECDH** for key exchange, **ECDSA** for signatures, or **EdDSA** for Edwards-curve signatures) is paired with a specific **curve**:

 1. **NIST Curves (`P-xxx` / `secpXXXr1` / `primeXXXv1`):** Used with **ECDH** and **ECDSA**.
  
    * **P-224 (`secp224r1`):** **224-bit** (~112-bit classical security; legacy/niche).
    * **P-256 (`secp256r1` / `prime256v1`):** **256-bit** (~128-bit classical security; widely deployed in TLS/PKI, though facing heightened scrutiny regarding long-term margins).
    * **P-384 (`secp384r1`):** **384-bit** (~192-bit classical security; standard for higher-assurance and government profiles).
    * **P-521 (`secp521r1`):** **521-bit** (~256-bit classical security; derived from the Mersenne prime $2^{521} - 1$).

 1. **Curve25519 & Curve448 Families:** Modern non-NIST curves engineered for speed and resistance to side-channel or implementation flaws.
 
    - **X25519** (key exchange) & **Ed25519** (signatures): **255 / 256-bit** class (~128-bit classical security; standard in SSH, WireGuard, and TLS 1.3).
    - **X448** (key exchange) & **Ed448** (signatures): **448-bit** class (~224-bit classical security).

 1. **`secp256k1`:** **256-bit** Koblitz curve (~128-bit classical security; primarily used in blockchain ecosystems like Bitcoin and Ethereum rather than web PKI).

> **Quantum Caveat:** Both classical integer-based algorithms (RSA/DH) and all classical elliptic curves (ECC) are vulnerable to a sufficiently powerful fault-tolerant quantum computer running Shor's algorithm.
> Sometimes, it is also referred as "harvest now, decrypt later" (HNDL) [^1].

[^1]: Harvest now, decrypt later (HNDL) puts long-lived encrypted secrets at risk today because adversaries can capture and store encrypted data now, then use a future quantum computer running Shor's algorithm to break the public-key encryption protecting it. You do not need a working quantum computer today to start harvesting data—only enough time for quantum hardware to mature before the secret's value expires.


### Gen 3

> The generatation 3 refers to ***Post-Quantum Cryptography — PQC (NIST Standardized 2024; Active Rollout 2025–2026)***.

Post-quantum algorithms rely on mathematical problems (such as structured lattices or cryptographic hash trees) believed to resist both classical and quantum attacks. 

Instead of traditional public-key encryption, key establishment uses a **KEM (Key Encapsulation Mechanism)** to securely agree on a symmetric session key.

 1. **ML-KEM (FIPS 203 — Module-Lattice-Based KEM, formerly CRYSTALS-Kyber):** **Key establishment** (replaces RSA key transport and ECDH).
  
    * **ML-KEM-512:** NIST Security Category 1 (~AES-128 equivalent).
    * **ML-KEM-768:** NIST Security Category 3 (~AES-192 equivalent; common general-purpose default).
    * **ML-KEM-1024:** NIST Security Category 5 (~AES-256 equivalent; high-security default).

 1. **ML-DSA (FIPS 204 — Module-Lattice-Based Digital Signature, formerly CRYSTALS-Dilithium):** **Digital signatures** (replaces RSA signatures and ECDSA).
  
    * **ML-DSA-44:** NIST Security Category 2.
    * **ML-DSA-65:** NIST Security Category 3 (common general-purpose signature default).
    * **ML-DSA-87:** NIST Security Category 5 (high-security signature default).

 1. **SLH-DSA (FIPS 205 — Stateless Hash-Based Digital Signature, formerly SPHINCS+):** **Conservative backup signatures** relying solely on hash function security rather than lattice assumptions.
  
    * Available in **12 parameter sets** (`128s`, `128f`, `192s`, `192f`, `256s`, `256f`, where `s` optimizes for smaller signature size and `f` optimizes for faster signing speed).

 1. **Hybrid Schemes (Transition Standard):** Real-world protocols such as TLS 1.3 and OpenSSH commonly pair a classical elliptic curve with ML-KEM—for example, **`X25519MLKEM768`**, **`SecP256r1MLKEM768`**, or **`SecP384r1MLKEM1024`**—so the connection remains secure as long as at least one of the two algorithms holds.


## Summary

| Family | Algorithm / Curve | Primary Role | Size / Parameter | Classical Security | Quantum-Safe? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Integer / Modular** | RSA | Encryption, Key Transport, Signatures | 2048 / 3072 / 4096-bit | ~112–140-bit | No |
| **Integer / Modular** | Diffie–Hellman (FFDH) | Key Exchange | 2048 / 3072 / 4096-bit | ~112–140-bit | No |
| **Elliptic Curve** | P-256 (`secp256r1`) | Key Exchange (ECDH), Signatures (ECDSA) | 256-bit | ~128-bit | No |
| **Elliptic Curve** | P-384 (`secp384r1`) | Key Exchange (ECDH), Signatures (ECDSA) | 384-bit | ~192-bit | No |
| **Elliptic Curve** | P-521 (`secp521r1`) | Key Exchange (ECDH), Signatures (ECDSA) | 521-bit | ~256-bit | No |
| **Elliptic Curve** | X25519 / Ed25519 | Key Exchange / Signatures | 255/256-bit | ~128-bit | No |
| **Post-Quantum (Lattice)** | ML-KEM (Kyber) | Key Encapsulation (KEM) | 512 / 768 / 1024 | Cat 1 / 3 / 5 | Yes |
| **Post-Quantum (Lattice)** | ML-DSA (Dilithium) | Digital Signatures | 44 / 65 / 87 | Cat 2 / 3 / 5 | Yes |
| **Post-Quantum (Hash)** | SLH-DSA (SPHINCS+) | Digital Signatures | 128 / 192 / 256 (`s`/`f`) | Cat 1 / 3 / 5 | Yes |

## Links

 - [ECC encryption vs RSA](https://upclass.ai/blog/ecc-encryption-vs-rsa/)




