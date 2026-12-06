---
title: "Asymmetric Crypto's Risk Profile"
date: 2026-12-07T07:30:56+08:00
tags: [ "auth", "crypto", "passkeys", "webauthn", "yubikey" ]
categories: [ "Posts"  ]
summary: "Asymmetric crypto used for authentication have different risk profile than using for encryption."
draft: false
---
{{< lead >}}
*Encryption protects confidentiality over time,*
*whereas authentication proves identity at a specific moment.*
{{< /lead >}}

There is different **risk profile** for how asymmetric crypto been used for **authentication, encryption and digital signature**.

Because **encryption protects confidentiality** over time, whereas **authentication proves identity** at a specific moment.
And **digital signature ensure integrity** to support non-repudiation. 

When advisories warn about weaknesses in **RSA** or **elliptic curves**, the urgency depends heavily on **what role asymmetric cryptography plays** and **how long the protected asset must stay safe**.

## Risk Profiles

 1. **Authentication** risk profile

    * Authentication proves identity or origin at a moment in time.
    * Interactive authentication verifies control of a private key against a fresh challenge or short-lived token.
    * Recording a past login exchange generally cannot be replayed later.

 1. **Encryption** risk profile

    * Encryption protects confidentiality over time.
    * Encrypted data only stays secret for as long as the cipher resists attack. 
    * If an adversary records encrypted traffic or backups today (**harvest now, decrypt later / HNDL**), a future cryptographic break can expose past secrets.

 1. **Digital Signature** risk profile

    * Signature add a long-tail wrinkle. 
    * Digital signatures create two lingering risks if a signing algorithm is broken:
  
        1. **Future forgery & impersonation:** An attacker who can derive a private signing key from its public key could forge tokens, certificates, or signed assertions going forward until keys and trust anchors are rotated.
        1. **Retroactive trust / non-repudiation:** Historical signed artifacts (such as old releases, commits, or signed records) can face questions of authenticity or non-repudiation if the signing primitive is later broken and not backed by trusted timestamps or re-signing.


| Risk Dimension | Authentication | Digital</br>Signature | Encryption</br>(Key Exchange) |
| :------------- | :------------- | :-------------------- | :---------------------------- | 
| **Core Purpose** | Prove identity & origin | Prove integrity | Confidential |
| **Harvest-Now, Decrypt-Later (HNDL)** | **Low** for single-use challenge | **Relevant** for long-lived signed records | **High** for long-lived secrets |
| **Impact of Future Break** | None | Future forgery possible; historical signature trust weakens | Past encrypted data becomes readable |
| **Primary Remediation** | Not needed | Rotate keys/certificates, revoke trust, re-sign critical items | Re-encrypt data / rotate key-exchange algorithms |


## Authentication with Asymmetric Crypto

Beyond passkeys, hardware keys, and SSH logins, asymmetric keys authenticate identities across many layers of modern infrastructure:

 1. **TLS Server & Client Certificates (mTLS):** Websites prove domain identity via CA-signed certificates, while mutual TLS (mTLS) authenticates client devices, workloads, or APIs using client private keys.

 1.  **JWT / OAuth / OIDC Tokens (`RS256`, `ES256`, `EdDSA`):** Identity providers sign ID or access tokens with a private key so APIs and services can verify them using public keys (JWKS) without sharing a symmetric secret.
 
 1. **Smart Cards, PIV, and National eIDs:** Tamper-resistant chips hold private keys to authenticate users to portals, workstations, or signing services.

 1. **DNSSEC (`ECDSAP256SHA256`, `ED25519`):** Domain registries cryptographically sign DNS records so resolvers can verify record authenticity and prevent spoofing.

 1. **SAML Assertions & Enterprise SSO:** Identity providers sign authentication assertions so service providers can trust the login claim.

 1. **Device & IoT Attestation / Provisioning:** Hardware devices use factory-provisioned keys or certificates to prove identity and integrity during onboarding or remote attestation.


## Beyond Encryption, Key-Exchange, and Authentication

Asymmetric cryptography is also used whenever systems need **verifiable authorship, integrity, or public auditability** rather than secrecy:

 1. **Software & Package Signing:** OS repositories, container registries, app stores, and browser extensions sign packages or metadata so clients can verify integrity and publisher origin.
 
 1. **Git Commit & Tag Signing:** Developers sign commits or release tags (via SSH or GPG) to establish code provenance.
 
 1. **Blockchain & Crypto Transactions:** Wallets use asymmetric key pairs (such as `secp256k1` or Ed25519) to sign transactions authorizing fund transfers.

 1. **Document & Legal E-Signatures:** Signing documents or emails binds content integrity to a signer's identity to support **non-repudiation**.
 
 1. **Verifiable Credentials, Attestations & Transparency Logs:** Authorities sign claims, build provenance attestations, or log entries so anyone with the public key can verify authenticity independently.
* **Secure Boot & Firmware Verification:** Bootloaders verify signatures on kernels and firmware images before execution to block unauthorized code.


## Passkeys / Yubikeys

How does asymmetric crypto applied to Passkeys and Yubikeys?

***Current Setup***
: Most WebAuthn/FIDO2 passkeys today use **ES256** (ECDSA over **P-256**) or **Ed25519**.
: Current YubiKeys (the YubiKey 5 series) support classical ECC and RSA across FIDO2, PIV, and OpenPGP. 

> Existing YubiKey firmware **cannot be updated in the field** to add post-quantum algorithms.

***FIDO2 login != data encryption***
: FIDO2 login is different from data encryption. 
: A standard passkey sign-in signs a fresh challenge—there is no captured ciphertext waiting to be decrypted later. 
: If a classical curve were broken in the future, the real mitigation would be rotating credentials and migrating relying parties and authenticators to post-quantum signatures (such as **ML-DSA**).

***PIV / OpenPGP encryption boundary***
: If you use a hardware token's PIV or OpenPGP capabilities to **encrypt** files or emails (rather than just authenticating logins), that encrypted payload *does* face long-term HNDL risk if wrapped with classical RSA or ECC.

***PQC support*** 
: Standards work is advancing—including **RFC 9964** (May 2026) registering **ML-DSA** for JOSE/COSE, early post-quantum passkey support.
: **Yubico's PQC YubiKey beta** (opened November 2026) testing a new secure element with **ML-DSA** and **ML-KEM**. 

For day-to-day security, existing passkeys and YubiKeys remain vastly stronger against phishing and credential theft than passwords or SMS/TOTP codes.



