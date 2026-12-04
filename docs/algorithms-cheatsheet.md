# PQC Algorithm Cheat Sheet

Sizes, security levels and when to use each algorithm. Sizes are in **bytes**, taken from the FIPS documents unless noted otherwise.

> Last reviewed: **Dec 4, 2026**. Back to the [main list](../README.md).

## NIST security categories
NIST rates PQC parameter sets by comparison with attacks on symmetric primitives:

| Category | At least as hard to break as |
|---|---|
| 1 | Key search on AES-128 |
| 2 | Collision search on SHA-256 |
| 3 | Key search on AES-192 |
| 4 | Collision search on SHA-384 |
| 5 | Key search on AES-256 |

Symmetric cryptography is only modestly affected by quantum computers (Grover's algorithm). AES-128 remains acceptable for most uses; CNSA 2.0 requires AES-256 and SHA-384/512.

---

## Key encapsulation (KEMs): replacements for RSA key transport and (EC)DH

### ML-KEM (FIPS 203): the default choice
Module-lattice based (from CRYSTALS-Kyber). Fast, with small keys and ciphertexts for a PQ scheme. The 32-byte shared secret works with any KDF.

| Parameter set | Category | Encapsulation key (public) | Decapsulation key (private) | Ciphertext | Shared secret |
|---|---|---|---|---|---|
| ML-KEM-512 | 1 | 800 | 1,632 | 768 | 32 |
| **ML-KEM-768** | 3 | 1,184 | 2,400 | 1,088 | 32 |
| ML-KEM-1024 | 5 | 1,568 | 3,168 | 1,568 | 32 |

- **General use:** ML-KEM-768, usually in a hybrid with X25519.
- **CNSA 2.0 / national security:** ML-KEM-1024.
- The private key can also be stored as its 64-byte seed `(d, z)`, which RFC 9935 recommends.

### HQC-KEM (future FIPS 207): the backup KEM
Code-based (Hamming Quasi-Cyclic), so it relies on a different hardness assumption from ML-KEM. Selected Mar 11, 2025; no draft standard yet, and NIST targets a final standard in 2027. Its keys and ciphertexts are several times larger than ML-KEM's.

| Parameter set | Category | Public key (approx.) | Ciphertext (approx.) |
|---|---|---|---|
| HQC-1 (HQC-128) | 1 | ~2.2 KB | ~4.4 KB |
| HQC-3 (HQC-192) | 3 | ~4.5 KB | ~9.0 KB |
| HQC-5 (HQC-256) | 5 | ~7.2 KB | ~14.4 KB |

*Approximate, from the HQC submission. Exact values depend on the specification version, and FIPS 207 may differ.*

### Other KEMs you will see
| Algorithm | Family | Status | Notes |
|---|---|---|---|
| Classic McEliece | Code-based | Not selected by NIST; in ISO standardization; recommended by BSI | Very conservative; public keys of 261 KB to 1.3 MB, ciphertexts of only ~100–200 bytes |
| FrodoKEM | Unstructured lattice (LWE) | Not selected by NIST; in ISO standardization; recommended by BSI and ANSSI | Conservative (no ring/module structure); keys and ciphertexts of ~10–21 KB |
| sntrup761 | NTRU Prime | Used by OpenSSH (`sntrup761x25519-sha512`, RFC 9941) | Being replaced by ML-KEM hybrids |

---

## Digital signatures: replacements for RSA, ECDSA and EdDSA

### ML-DSA (FIPS 204): the default choice
Module-lattice based (from CRYSTALS-Dilithium). Fast signing and verification; signatures are large compared with ECDSA.

| Parameter set | Category | Public key | Private key | Signature |
|---|---|---|---|---|
| ML-DSA-44 | 2 | 1,312 | 2,560 | 2,420 |
| **ML-DSA-65** | 3 | 1,952 | 4,032 | 3,309 |
| ML-DSA-87 | 5 | 2,592 | 4,896 | 4,627 |

- **General use:** ML-DSA-65 (or ML-DSA-44 where size matters, as in DNSSEC).
- **CNSA 2.0:** ML-DSA-87.
- Keys can be stored as a 32-byte seed (RFC 9881). Supports a context string of up to 255 bytes and a pre-hash variant (HashML-DSA). For external-mu signing, see ML-DSA-mu in OpenSSL 4.0.

### SLH-DSA (FIPS 205): conservative, hash-based
Stateless hash-based (from SPHINCS+). Security relies only on hash functions. Public keys are tiny; signatures are large and signing is slow. Twelve parameter sets: {SHA2, SHAKE} × {128, 192, 256} × {s = small, f = fast}.

| Parameter set | Category | Public key | Private key | Signature |
|---|---|---|---|---|
| SLH-DSA-*-128s | 1 | 32 | 64 | 7,856 |
| SLH-DSA-*-128f | 1 | 32 | 64 | 17,088 |
| SLH-DSA-*-192s | 3 | 48 | 96 | 16,224 |
| SLH-DSA-*-192f | 3 | 48 | 96 | 35,664 |
| SLH-DSA-*-256s | 5 | 64 | 128 | 29,792 |
| SLH-DSA-*-256f | 5 | 64 | 128 | 49,856 |

- **Good for:** long-lived roots of trust, firmware and code signing where signatures are verified rarely and size is acceptable.
- NIST SP 800-230 (IPD, Apr 2026) proposes extra parameter sets with smaller signatures for applications that sign only a limited number of messages.

### FN-DSA (future FIPS 206): compact lattice signatures
Based on Falcon (NTRU lattices). The smallest signature-plus-public-key of the lattice schemes, but signing needs careful constant-time floating-point arithmetic. **No public draft yet.**

| Parameter set | Category | Public key | Signature (max) |
|---|---|---|---|
| FN-DSA-512 | 1 | 897 | 666 |
| FN-DSA-1024 | 5 | 1,793 | 1,280 |

*From the Falcon specification; FIPS 206 may differ.*

### Stateful hash-based signatures: LMS, HSS, XMSS (NIST SP 800-208)
Small, fast and very conservative, but **stateful**: each one-time key may be used only once, so state must never be reused or rolled back (see [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033.html)). CNSA 2.0 approves LMS and XMSS for **software and firmware signing**. Best suited to HSM-backed signing with a known, limited number of signatures.

### Additional signatures under evaluation (NIST Round 3)
Eight active candidates as of Dec 2026, chosen for diversity and smaller signatures: **FAEST**, **MAYO**, **MQOM**, **QR-UOV**, **SDitH**, **SNOVA**, **SQIsign**, **UOV**. HAWK was withdrawn on Jul 29, 2026. None is standardized; don't deploy them in production.

---

## Compared with classical algorithms

| Algorithm | Public key | Signature / ciphertext | Quantum-safe? |
|---|---|---|---|
| X25519 (ECDH) | 32 | 32 (key share) | No |
| ECDSA P-256 | 64 (raw) | 64 (raw), ~72 (DER) | No |
| Ed25519 | 32 | 64 | No |
| RSA-2048 | 256 (modulus) | 256 | No |
| RSA-3072 | 384 (modulus) | 384 | No |
| ML-KEM-768 | 1,184 | 1,088 | Yes |
| ML-DSA-65 | 1,952 | 3,309 | Yes |
| FN-DSA-512 | 897 | 666 | Yes |
| SLH-DSA-128s | 32 | 7,856 | Yes |

**Rule of thumb:** PQ key exchange adds about 2 KB per TLS handshake, which is cheap. PQ authentication is harder: a typical TLS handshake carries several signatures and public keys (the leaf certificate, intermediates and SCTs), so replacing them all with ML-DSA adds **10–20 KB or more**. That is why the Web is moving toward Merkle Tree Certificates.

---

## Hybrids
A **hybrid** combines a traditional algorithm with a PQ one, so the result stays secure if either holds. Most deployments today are hybrid, and agencies differ on whether hybrids are required (BSI, ANSSI) or a transitional option (NSA, NCSC).

### TLS 1.3 hybrid key-exchange groups ([RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html))
| Group name | Code point | Client key share | Server key share | Typical use |
|---|---|---|---|---|
| **X25519MLKEM768** | `0x11EC` | 1,216 | 1,120 | Default in browsers, OpenSSL 3.5+, Go, Java 27, Apple OS 26 |
| SecP256r1MLKEM768 | `0x11EB` | 1,249 | 1,153 | Environments that require NIST curves (FIPS) |
| SecP384r1MLKEM1024 | `0x11ED` | 1,665 | 1,665 | CNSA 2.0 / higher assurance |

Note: in `X25519MLKEM768` the ML-KEM part comes **first** in the key share, unlike the other two groups.

### SSH
- `mlkem768x25519-sha256`: default in OpenSSH 10.0+ ([RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html)).
- `sntrup761x25519-sha512`: the earlier default from OpenSSH 9.0 ([RFC 9941](https://www.rfc-editor.org/rfc/rfc9941.html)).

### Certificates and signatures
- **Composite ML-DSA** ([RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html), [RFC 10082](https://www.rfc-editor.org/rfc/rfc10082.html)): one key and one signature that combine ML-DSA with RSA, ECDSA or EdDSA.
- **Composite ML-KEM** for X.509: in the RFC Editor queue.

---

## Which algorithm should I use?

| Use case | Recommended (general) | CNSA 2.0 / high assurance |
|---|---|---|
| TLS / QUIC key exchange | `X25519MLKEM768` | `SecP384r1MLKEM1024` or ML-KEM-1024 |
| SSH key exchange | `mlkem768x25519-sha256` | CNSA SSH profile (draft) |
| VPN / IKEv2 | ML-KEM-768 via RFC 9370 additional key exchange | ML-KEM-1024 |
| Encrypting data at rest / envelopes (HPKE, CMS, KMS) | ML-KEM-768 (+ X25519 hybrid) | ML-KEM-1024 |
| TLS server certificates (private PKI) | ML-DSA-65 or composite ML-DSA | ML-DSA-87 |
| Web PKI (public) | Wait for Merkle Tree Certificates; Chrome targets 2027 | — |
| Code and firmware signing | ML-DSA-65, SLH-DSA, or LMS/XMSS with HSM-managed state | LMS/XMSS or ML-DSA-87 |
| Long-lived roots of trust | SLH-DSA or ML-DSA-87 | ML-DSA-87 |
| Symmetric | AES-128/256-GCM, SHA-256 | AES-256, SHA-384/512 |

## Sources
- [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final), [SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final)
- [Falcon specification](https://falcon-sign.info), [HQC](https://pqc-hqc.org/)
- [CNSA 2.0 advisory](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF)
- [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html), [RFC 9958: PQC for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html)
- [Go `crypto/mldsa` constants](https://pkg.go.dev/crypto/mldsa)
