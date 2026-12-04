# Awesome PQC: Latest Advancements in Post-Quantum Cryptography

A curated, up-to-date collection of **post-quantum cryptography (PQC)** standards, deadlines, deployments, research and tools, with a focus on **what changed recently**. Maintained by [Amenity Technologies](https://github.com/Amenity-Technologies).

> **Last reviewed: Dec 4, 2026.** Builds on and extends [bro256/Awesome-PQC-Resources](https://github.com/bro256/Awesome-PQC-Resources) (MIT). See [Acknowledgements](#acknowledgements).

## Introduction
A cryptographically relevant quantum computer (CRQC) could break the public-key cryptography in use today: RSA, Diffie-Hellman (DH) and elliptic-curve cryptography (ECC). Data encrypted now can be recorded and decrypted later ("harvest now, decrypt later"). **Post-quantum cryptography** replaces those algorithms with ones believed to resist quantum attack, and it runs on the computers we already have.

This repository gives you:
- **[Latest advancements](#latest-advancements)**: the most important recent developments, newest first, with a [full 2024–2026 timeline](docs/latest-advancements.md).
- **Quick-reference guides**: [algorithm cheat sheet](docs/algorithms-cheatsheet.md), [migration deadlines by country](docs/migration-deadlines.md), [quantum threat estimates](docs/quantum-threat-estimates.md), [deployment status](docs/deployment-status.md) and a [migration checklist for engineering teams](docs/migration-checklist.md).
- **Standards and drafts** from NIST, IETF and others.
- **Migration guidance** from governments, regulators and industry.
- **Implementations, libraries and tools**, including discovery and cryptographic bill of materials (CBOM) tooling, test vectors and benchmarks.
- **Research, events, communities and learning resources.**

### Conventions
- Dated lists are sorted **newest first**; other lists are alphabetical.
- Dates use the form `Mon DD, YYYY` (or `Mon YYYY` when the day is unknown).
- Status words follow the source: *Final*, *Proposed Standard*, *Informational*, *Draft*.
- Entries marked **[NEW]** were added or changed in the last 90 days.

---

## Latest Advancements
The most important developments of the past months. The full, month-by-month record is in [docs/latest-advancements.md](docs/latest-advancements.md).

### December 2026
- **[NEW] Cloudflare moves its "fully post-quantum" target from 2029 to 2027**, citing its own risk analysis and the NSA's joint statement. ([Update note](https://blog.cloudflare.com/pq-is-still-safe/)). Cloudflare. Dec 3, 2026.
- **[NEW] NSA urges an immediate push to PQC for National Security Systems.** The NSA's Cybersecurity Advisory *Immediate Actions to Push Toward Post-Quantum* tells owners, operators and vendors of National Security Systems to speed up the move to CNSA 2.0: put TLS and certificates first, inventory quantum-vulnerable dependencies, triage systems that can't be upgraded, and detect remaining weak cryptography. ([Press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [advisory PDF](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)). NSA. Dec 2, 2026.
- **[NEW] Joint statement from ONCD, NSA and CISA on recent cryptographic advances.** It accompanies the advisory; news reports say it finds the recent advances are not an immediate, widespread threat to the cryptography in question. ([Statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)). Dec 2026.
- **[NEW] "Post-quantum cryptography is still safe."** Cloudflare's analysis of the Anthropic lattice papers: the attack doesn't affect deployed ML-KEM or ML-DSA, and nobody already on ML-KEM needs to change anything. About 73% of human traffic to Cloudflare is now post-quantum encrypted. ([Post](https://blog.cloudflare.com/pq-is-still-safe/)). Cloudflare. Dec 1, 2026.
- **[NEW] What Anthropic's research means for PQC security.** Even 2¹⁰⁰⁰ quantum operations would fall well short of attacking the lowest ML-KEM and ML-DSA security levels; pick the highest security level you can, and stay crypto-agile. ([IBM Research](https://research.ibm.com/blog/anthropic-pqc-security)). Vadim Lyubashevsky, IBM. Dec 1, 2026.

### November 2026
- **[NEW] AI-discovered quantum algorithm for structured lattices.** Anthropic published four lattice papers with a Lean 4 formalization. The results were found by an internal research Claude model. Paper 1, *Galactic quasi-polynomial quantum algorithms for integral and module lattices*, gives a quantum algorithm for search Module-LWE (the problem behind ML-KEM and ML-DSA) that is quasi-polynomial **asymptotically** but "not practical for the parameter sets of ML-KEM and ML-DSA". The other three papers *strengthen* confidence in unstructured lattices. The independent Cryptography Incident Review Group (CIRG) found no practical break and recommends continuing the migration with hybrids and crypto-agility. ([Papers and Lean formalization](https://github.com/anthropics/formal-math/tree/main/lattices), [MIT Technology Review](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/)). Anthropic. Nov 30, 2026.
- **[NEW] Composite ML-DSA RFCs published.** [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html) (X.509) and [RFC 10082](https://www.rfc-editor.org/rfc/rfc10082.html) (CMS) standardize ML-DSA combined with a traditional signature. IETF. Nov 2026.
- **[NEW] 5G Telecommunication PQC Migration Playbook.** ([ATIS](https://atis.org/resources/5g-telecommunication-pqc-migration-playbook/)). ATIS. Nov 18, 2026.
- **[NEW] Azure App Service and Azure Functions TLS prepared for PQC.** ([Post](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html)). Microsoft. Nov 9, 2026.
- **[NEW] The post-quantum future of web privacy (Privacy Pass).** ([Post](https://blog.cloudflare.com/vole-mole/)). Cloudflare. Nov 6, 2026.

### October 2026
- **[NEW] NIST IR 8547 is final.** Quantum-vulnerable public-key algorithms are **deprecated after 2030 and disallowed after 2035**. ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)). NIST. Oct 27, 2026.
- **[NEW] RSA-2048 with 22,593 cat qubits (resource estimate).** Alice & Bob estimates 22,593 physical cat qubits and about 3.1 days on fault-tolerant hardware. This is a projection, not a demonstration. ([Report](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/)). Oct 29, 2026.
- **[NEW] AWS KMS supports ML-KEM.** ([Announcement](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/)). AWS. Oct 26, 2026.
- **[NEW] NCSC publishes post-quantum TLS configurations.** ([Guidance](https://www.ncsc.gov.uk/guidance/using-tls-to-protect-data)). NCSC (UK). Oct 15, 2026.
- **[NEW] GAO: Federal actions needed to prepare for the quantum threat.** ([GAO-27-108740](https://www.gao.gov/products/gao-27-108740)). GAO. Oct 6, 2026.

### Earlier in 2026: the highlights
- **US Executive Order 14412** (Jun 22, 2026) and **OMB M-26-15** (Jun 24, 2026) set federal PQC deadlines: Dec 31, 2030 for PQ encryption of the most sensitive systems and Dec 31, 2031 for PQ authentication. ([EO 14412](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf), [M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf), [Cloudflare analysis](https://blog.cloudflare.com/post-quantum-eo-2026)).
- **NIST Additional Signatures Round 3** (May 14, 2026): FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign and UOV advance. **HAWK was withdrawn** on Jul 29, 2026 after [a flaw reported by Anthropic](https://www.anthropic.com/research/discovering-cryptographic-weaknesses). ([NIST IR 8610](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc)).
- **A wave of IETF RFCs**: hybrid TLS 1.3 key agreement ([RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)), ML-KEM hybrid for SSH ([RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html)), PQC in OpenPGP ([RFC 9980](https://www.rfc-editor.org/rfc/rfc9980.html)), ML-DSA for JOSE/COSE ([RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html)), ML-KEM in X.509 and CMS ([RFC 9935](https://www.rfc-editor.org/rfc/rfc9935.html), [RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html)) and *PQC for Engineers* ([RFC 9958](https://www.rfc-editor.org/rfc/rfc9958.html)).
- **Post-quantum certificates for the Web**: Chrome's [Merkle Tree Certificates program and planned Quantum-resistant Root Store](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) (Feb 27, 2026; public MTCs targeted for Q1 2027, the new root store for Q3 2027), [Cloudflare building an MTC CA](https://blog.cloudflare.com/pq-ca-with-mtcs/) and [Let's Encrypt's path to PQ certificates](https://letsencrypt.org/2026/06/03/pq-certs.html) (Jun 3, 2026).
- **Quantum resource estimates kept falling**: under 100,000 physical qubits for RSA-2048 with quantum LDPC codes ([Pinnacle Architecture, arXiv:2602.11457](https://arxiv.org/abs/2602.11457), Feb 2026), [Shor's algorithm with ~10,000 reconfigurable atomic qubits](https://arxiv.org/abs/2603.28627) (Mar 2026) and [Google Quantum AI's ECC resource estimates for cryptocurrencies](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) (Mar 2026). See [docs/quantum-threat-estimates.md](docs/quantum-threat-estimates.md).
- **Industry pulled its deadlines forward**: [Cloudflare targeted 2029](https://blog.cloudflare.com/post-quantum-roadmap/) for full PQ security including authentication (then [moved it to 2027](https://blog.cloudflare.com/pq-is-still-safe/) on Dec 3), [Google warns that quantum frontiers may be closer than they appear](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/), and [Microsoft accelerated its quantum-safe timeline](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/).
- **Platforms shipped PQC by default**: [OpenSSL 4.0](https://openssl-library.org/post/2026-04-14-openssl-40-final-release/) (Apr 14, 2026), [JDK 27 hybrid TLS 1.3 key exchange (JEP 527)](https://openjdk.org/jeps/527), Go's [`crypto/mldsa`](https://pkg.go.dev/crypto/mldsa), [Windows PQC features](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370), [RHEL 10.1](https://www.redhat.com/en/blog/whats-new-post-quantum-cryptography-rhel-101) and [post-quantum DNSSEC in 1.1.1.1](https://blog.cloudflare.com/post-quantum-dnssec-1111/).

### State of PQC at a glance (Dec 2026)

| Area | Status |
|---|---|
| **Final NIST standards** | ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)), ML-DSA ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)), SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)), all Aug 13, 2024. LMS/XMSS ([SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final)). |
| **Coming next** | FN-DSA / Falcon (FIPS 206): no public draft yet. HQC-KEM (FIPS 207): no draft yet; final targeted for 2027. Additional signatures: Round 3 (8 active candidates). |
| **Deprecation** | NIST IR 8547 (final): quantum-vulnerable algorithms deprecated after **2030**, disallowed after **2035**. |
| **Key exchange on the Web** | Hybrid `X25519MLKEM768` is the default in major browsers, CDNs, OpenSSL 3.5+, Go, Java 27, Apple OS 26 and OpenSSH 10. About 73% of human traffic to Cloudflare is PQ (Dec 2026). |
| **Authentication / certificates** | Still mostly classical. ML-DSA and composite X.509 are standardized; Web PKI is heading toward Merkle Tree Certificates (Chrome targets 2027). |
| **Biggest open questions** | Signature size and performance, PKI and HSM readiness, legacy and embedded devices, and confidence in structured lattices over the long term (hence hybrids and crypto-agility). |

---

## Table of Contents
1. [Latest Advancements](#latest-advancements)
2. [Quick Reference Guides](#quick-reference-guides)
3. [NIST](#nist)
4. [IETF](#ietf)
5. [Migration Guides and Strategies](#migration-guides-and-strategies)
6. [Quantum Threat and Cryptanalysis](#quantum-threat-and-cryptanalysis)
7. [Implementations and Deployments](#implementations-and-deployments)
8. [Software, Tools, Libraries](#software-tools-libraries)
9. [Research and Publications](#research-and-publications)
10. [Books and Handbooks](#books-and-handbooks)
11. [Conferences and Events](#conferences-and-events)
12. [Communities and Research Resources](#communities-and-research-resources)
13. [Learning Resources](#learning-resources)
14. [Talks and Videos](#talks-and-videos)
15. [Contributing](#contributing)
16. [Acknowledgements](#acknowledgements)

---

## Quick Reference Guides
Written for this repository; every claim links to its source.

| Guide | What's in it |
|---|---|
| [Latest advancements timeline](docs/latest-advancements.md) | Month-by-month record of standards, policy, deployments and research, 2024–2026 |
| [Algorithm cheat sheet](docs/algorithms-cheatsheet.md) | Every NIST PQC algorithm: security levels, key, ciphertext and signature sizes, compared with RSA and ECC |
| [Migration deadlines](docs/migration-deadlines.md) | Deadlines by jurisdiction (US, EU, UK, Canada, Australia, Singapore and others) and industry targets |
| [Quantum threat estimates](docs/quantum-threat-estimates.md) | How the estimated cost of breaking RSA and ECC has fallen, and hardware milestones |
| [Deployment status](docs/deployment-status.md) | Which browsers, OSes, libraries, protocols and clouds support PQC today |
| [Migration checklist](docs/migration-checklist.md) | A practical, phased playbook for engineering teams |

---

## NIST
### Main Pages
- [Post-Quantum Cryptography](https://www.nist.gov/pqcrypto) - NIST overview.
- [Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography) - authoritative status page for the whole programme.
- [Additional Digital Signature Schemes](https://csrc.nist.gov/projects/pqc-dig-sig) - the signature "on-ramp" for schemes beyond lattices. Round 3 (nine candidates) announced May 14, 2026.
- [PQC Forum](https://groups.google.com/a/list.nist.gov/g/pqc-forum) - NIST's public discussion list.

### Finalized PQC Standards
- [ML-KEM - FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) - Module-Lattice-Based Key-Encapsulation Mechanism Standard (derived from [CRYSTALS-Kyber](https://pq-crystals.org/kyber/)). Aug 13, 2024. ([NIST page](https://csrc.nist.gov/pubs/fips/203/final))
- [ML-DSA - FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) - Module-Lattice-Based Digital Signature Standard (derived from [CRYSTALS-Dilithium](https://pq-crystals.org/dilithium/)). Aug 13, 2024. ([NIST page](https://csrc.nist.gov/pubs/fips/204/final))
- [SLH-DSA - FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) - Stateless Hash-Based Digital Signature Standard (derived from [SPHINCS+](https://sphincs.org/)). Aug 13, 2024. ([NIST page](https://csrc.nist.gov/pubs/fips/205/final))

### Selected for Standardization (in development)
- [FN-DSA (future FIPS 206)](https://csrc.nist.gov/presentations/2025/fips-206-fn-dsa-falcon) - Falcon-based signatures with compact keys and signatures. Selected 2022. Presented at NIST's Sixth PQC Standardization Conference (Sep 25, 2025). **No Initial Public Draft as of Dec 2026**; until then the [Falcon submission](https://falcon-sign.info) is the reference.
- [HQC-KEM (future FIPS 207)](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) - [Hamming Quasi-Cyclic](https://pqc-hqc.org/), a code-based backup for ML-KEM that relies on different hardness assumptions. Selected Mar 11, 2025. [Presented as FIPS 207](https://csrc.nist.gov/Presentations/2025/fips-207-hqc-kem) (Sep 25, 2025). No draft yet; NIST targets a final standard in 2027.

### Special Publications and Reports
- **[NEW]** [NIST IR 8547, Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final). **Final** Oct 27, 2026 (Initial Public Draft Nov 12, 2024). Quantum-vulnerable algorithms deprecated after 2030 and disallowed after 2035; aligned with EO 14412 and OMB M-26-15. ([NIST news](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography))
- [NIST IR 8610, Status Report on the Second Round of the Additional Digital Signature Schemes](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc). Nine candidates advance to Round 3: FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign, UOV. HAWK withdrawn Jul 29, 2026. May 14, 2026.
- [NIST SP 800-230 (Initial Public Draft)](https://csrc.nist.gov/pubs/sp/800/230/ipd), Additional SLH-DSA Parameter Sets for Limited Signature Use Cases. Apr 13, 2026.
- [NIST CSWP 39, Considerations for Achieving Crypto Agility: Strategies and Practices](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final). Final Dec 19, 2025; updated Jun 29, 2026.
- [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final), Recommendations for Key-Encapsulation Mechanisms. Sep 2025.
- [NIST SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final), Recommendation for Stateful Hash-Based Signature Schemes ([LMS](https://www.rfc-editor.org/rfc/rfc8554.html), [XMSS](https://www.rfc-editor.org/rfc/rfc8391.html)). Reusing a one-time key is catastrophic. Oct 2020.

### Validation
- [Cryptographic Module Validation Program (CMVP)](https://csrc.nist.gov/projects/cryptographic-module-validation-program) - FIPS 140-3 validations; search for modules that include ML-KEM, ML-DSA or SLH-DSA.
- [Automated Cryptographic Validation Testing (ACVP)](https://pages.nist.gov/ACVP/) - algorithm test specifications and vectors, including ML-KEM, ML-DSA and SLH-DSA.

### NCCoE Migration Project
- [Migration to Post-Quantum Cryptography project page](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) - NCCoE project home, with all volumes and updates.
- [NIST CSWP 48 (Initial Public Draft), Mappings of Migration to PQC Project Capabilities to Risk Framework Documents](https://csrc.nist.gov/pubs/cswp/48/mapping-migration-to-pqc-project-capabilities-to-r/ipd). Sep 18, 2025.
- [NIST SP 1800-38C](https://www.nccoe.nist.gov/sites/default/files/2023-12/pqc-migration-nist-sp-1800-38c-preliminary-draft.pdf) - Quantum Readiness: Testing Draft Standards. Preliminary draft. Dec 2023.
- [NIST SP 1800-38B](https://www.nccoe.nist.gov/sites/default/files/2023-12/pqc-migration-nist-sp-1800-38b-preliminary-draft.pdf) - Quantum Readiness: Cryptographic Discovery. Preliminary draft. Dec 2023.
- [NIST SP 1800-38A](https://www.nccoe.nist.gov/sites/default/files/2023-04/pqc-migration-nist-sp-1800-38a-preliminary-draft.pdf) - Preparation for Considering the Implementation and Adoption of Quantum Safe Cryptography. Preliminary draft. May 2, 2023.

---

## IETF

### Working Groups
- [LAMPS](https://datatracker.ietf.org/wg/lamps/about/) - X.509, CMS and S/MIME algorithm work.
- [PLANTS](https://datatracker.ietf.org/wg/plants/about/) - Merkle Tree Certificates.
- [PQUIP](https://datatracker.ietf.org/wg/pquip/about/) - Post-Quantum Use In Protocols.
- [TLS](https://datatracker.ietf.org/wg/tls/about/) - hybrid and PQ key exchange and authentication in TLS.

### RFCs

#### Overview and Terminology
- [RFC 9955. Hybrid Signature Spectrums](https://www.rfc-editor.org/rfc/rfc9955.html). Informational. Jul 2026.
- [RFC 9958. Post-Quantum Cryptography for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html). Informational. Jun 2026. **Start here if you are new to PQC.**
- [RFC 9794. Terminology for Post-Quantum Traditional Hybrid Schemes](https://www.rfc-editor.org/rfc/rfc9794.html). Informational. Jun 2025.

#### Key Exchange: TLS, SSH, IKEv2
- [RFC 10042. Post-Quantum/Traditional Hybrid Key Exchange with ML-KEM for Use in SSH](https://www.rfc-editor.org/rfc/rfc10042.html). Informational. Aug 2026.
- [RFC 10024. Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html). Proposed Standard. Aug 2026. Defines `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`.
- [RFC 9954. Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/rfc/rfc9954.html). Informational. Jul 2026.
- [RFC 9941. SSH Key Exchange Using Hybrid Streamlined NTRU Prime sntrup761 and X25519 with SHA-512](https://www.rfc-editor.org/rfc/rfc9941.html). Informational. Apr 2026.
- [RFC 9867. Mixing Preshared Keys in the IKE_INTERMEDIATE and CREATE_CHILD_SA Exchanges of IKEv2 for Post-Quantum Security](https://www.rfc-editor.org/rfc/rfc9867.html). Proposed Standard. Nov 2025.
- [RFC 9370. Multiple Key Exchanges in IKEv2](https://www.rfc-editor.org/rfc/rfc9370.html). Proposed Standard. May 2023.
- [RFC 8784. Mixing Preshared Keys in IKEv2 for Post-quantum Security](https://www.rfc-editor.org/rfc/rfc8784.html). Proposed Standard. Jun 2020.

#### Certificates, Signatures and Message Formats (X.509, CMS, JOSE/COSE, OpenPGP)
- **[NEW]** [RFC 10082. Composite ML-DSA for Use in the Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/rfc/rfc10082.html). Proposed Standard. Nov 2026.
- **[NEW]** [RFC 10073. Composite ML-DSA for Use in X.509 Public Key Infrastructure](https://www.rfc-editor.org/rfc/rfc10073.html). Proposed Standard. Nov 2026.
- [RFC 9980. Post-Quantum Cryptography in OpenPGP](https://www.rfc-editor.org/rfc/rfc9980.html). Proposed Standard. Jun 2026.
- [RFC 9964. ML-DSA for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE)](https://www.rfc-editor.org/rfc/rfc9964.html). Proposed Standard. May 2026.
- [RFC 9936. Use of ML-KEM in the Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/rfc/rfc9936.html). Proposed Standard. Mar 2026.
- [RFC 9935. X.509 Algorithm Identifiers for ML-KEM](https://www.rfc-editor.org/rfc/rfc9935.html). Proposed Standard. Mar 2026.
- [RFC 9909. X.509 Algorithm Identifiers for SLH-DSA](https://www.rfc-editor.org/rfc/rfc9909.html). Proposed Standard. Dec 2025.
- [RFC 9882. Use of the ML-DSA Signature Algorithm in CMS](https://www.rfc-editor.org/rfc/rfc9882.html). Proposed Standard. Oct 2025.
- [RFC 9881. X.509 Algorithm Identifiers for ML-DSA](https://www.rfc-editor.org/rfc/rfc9881.html). Proposed Standard. Oct 2025.
- [RFC 9814. Use of the SLH-DSA Signature Algorithm in CMS](https://www.rfc-editor.org/rfc/rfc9814.html). Proposed Standard. Jul 2025.
- [RFC 9810. X.509 Certificate Management Protocol (CMP)](https://www.rfc-editor.org/rfc/rfc9810.html) - adds KEM-based proof of possession. Proposed Standard. Jul 2025.

#### Hash-Based Signatures (LMS, HSS, XMSS)
- [RFC 10033. Hash-Based Signatures: State and Backup Management](https://www.rfc-editor.org/rfc/rfc10033.html). Informational. Sep 2026. Read before deploying any stateful scheme.
- [RFC 9858. Additional Parameter Sets for HSS/LMS Hash-Based Signatures](https://www.rfc-editor.org/rfc/rfc9858.html). Informational. Oct 2025.
- [RFC 9802. Use of the HSS and XMSS Hash-Based Signature Algorithms in X.509](https://www.rfc-editor.org/rfc/rfc9802.html). Proposed Standard. Jun 2025.
- [RFC 9708. Use of the HSS/LMS Hash-Based Signature Algorithm in CMS](https://www.rfc-editor.org/rfc/rfc9708.html). Proposed Standard. Jan 2025.
- [RFC 8554. Leighton-Micali Hash-Based Signatures (LMS)](https://www.rfc-editor.org/rfc/rfc8554.html). Informational. Apr 2019.
- [RFC 8391. XMSS: eXtended Merkle Signature Scheme](https://www.rfc-editor.org/rfc/rfc8391.html). Informational. May 2018.

### Drafts
Drafts change quickly; check the datatracker for current status. Drafts that became RFCs are listed above. Status notes as of Dec 2026.

#### PKI and Certificates
- [Composite ML-KEM for use in X.509 PKI](https://datatracker.ietf.org/doc/draft-ietf-lamps-pq-composite-kem) (approved; in the RFC Editor queue)
- [X.509 Algorithm Identifiers for FN-DSA](https://datatracker.ietf.org/doc/draft-ietf-lamps-fn-dsa-certificates/)
- [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)
- [Use of the FN-DSA Signature Algorithm in CMS](https://datatracker.ietf.org/doc/draft-ietf-lamps-cms-fn-dsa/)

#### TLS
- [ML-KEM Post-Quantum Key Agreement for TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem) (pure ML-KEM; approved, in the RFC Editor queue)
- [Use of ML-DSA in TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/) (approved; in the RFC Editor queue)
- [Use of Composite ML-DSA in TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/) (adopted by the TLS WG)
- [TLS Key Share Prediction](https://datatracker.ietf.org/doc/draft-ietf-tls-key-share-prediction)
- [HQC-KEM Key Agreement for TLS 1.3](https://datatracker.ietf.org/doc/draft-preussmattsson-tls-hqckem/) (individual draft)

#### IPsec, SSH, HPKE and Other Protocols
- [Post-quantum Key Exchange with ML-KEM in IKEv2](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/) (approved; in the RFC Editor queue)
- [KEM-based Authentication for IKEv2 with Post-quantum Security](https://datatracker.ietf.org/doc/draft-wang-ipsecme-kem-auth-ikev2/)
- [Post-Quantum and PQ/T Hybrid Algorithms for HPKE](https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/)
- [FN-DSA for JOSE and COSE](https://datatracker.ietf.org/doc/draft-ietf-cose-falcon/)
- [ML-DSA for Web Authentication](https://datatracker.ietf.org/doc/draft-vitap-ml-dsa-webauthn)
- [Quantum-Resistant Cipher Suites for EDHOC](https://datatracker.ietf.org/doc/draft-spm-lake-pqsuites/)
- [PQ/T Composite Schemes for OpenPGP using NIST and Brainpool Curves](https://datatracker.ietf.org/doc/draft-ietf-openpgp-nist-bp-comp)
- [CNSA Suite Profile for SSH](https://datatracker.ietf.org/doc/draft-becker-cnsa2-ssh-profile)
- [Adapting Constrained Devices for Post-Quantum Cryptography](https://datatracker.ietf.org/doc/draft-ietf-pquip-pqc-hsm-constrained) (in IESG evaluation)

---

## Migration Guides and Strategies
For a one-page view of deadlines, see [docs/migration-deadlines.md](docs/migration-deadlines.md).

### Industry Roadmaps and Practitioner Guides
- **[NEW]** [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/) - why the Anthropic lattice results don't change migration plans. Cloudflare. Dec 1, 2026.
- [Post-quantum authentication: Why organizations should start testing certificate ecosystems now](https://www.microsoft.com/en-us/security/blog/2026/10/08/post-quantum-authentication-why-organizations-should-start-testing-certificate-ecosystems-now/). Microsoft. Oct 8, 2026.
- [Using AI to chart a course for our post-quantum migration](https://blog.cloudflare.com/ai-driven-cryptography-discovery/). Cloudflare. Sep 29, 2026.
- [PQC in Plaintext: Google Cloud's post-quantum cryptography roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap/). Google. Aug 12, 2026.
- [Accelerating the quantum-safe timeline](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/). Microsoft. Jun 30, 2026.
- [The White House's post-quantum executive order is an important milestone. It's time to get to work](https://blog.cloudflare.com/post-quantum-eo-2026). Cloudflare. Jun 2026.
- [Where to Go Next with Quantum-Safe Certificates](https://bughunters.google.com/blog/next-with-quantum-safe-certificates). Google. Jun 1, 2026.
- [Post-Quantum Cryptography Migration at Meta: Framework, Lessons, and Takeaways](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/). Meta. Apr 16, 2026.
- [AWS post-quantum cryptography migration plan](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/). AWS. Dec 5, 2024; updated Apr 23, 2026.
- [Cloudflare targets 2029 for full post-quantum security](https://blog.cloudflare.com/post-quantum-roadmap/). Cloudflare. Apr 2026. Accelerated to 2027 on Dec 3, 2026.
- [Quantum frontiers may be closer than they appear](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/). Google. Mar 25, 2026.
- [NIS2, DORA, and the EU Post-Quantum Roadmap](https://postquantum.com/quantum-policies/nis2-dora-pqc-quantum/). postquantum.com. Jan 6, 2026.
- [A Practitioner's Guide to Post-Quantum Cryptography](https://cloudsecurityalliance.org/artifacts/a-practitioners-guide-to-post-quantum-cryptography). Cloud Security Alliance. Oct 11, 2025.
- [Post-Quantum Cryptography Migration Roadmap](https://pqcc.org/wp-content/uploads/2025/05/PQC-Migration-Roadmap-PQCC-2.pdf). Post-Quantum Cryptography Coalition. May 2025.
- [Google's Threat Model for Post-Quantum Cryptography](https://bughunters.google.com/blog/5108747984306176/google-s-threat-model-for-post-quantum-cryptography). Google. Mar 11, 2024.

### Government and Agency Guidance
Grouped by region, newest first. NIST publications are under [NIST](#nist).

**International**
- [Preparing for the Post-Quantum Era: A Call to Action](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/preparing-for-the-post-quantum-era-a-call-to-action/). G7 Cybersecurity Working Group. Sep 3, 2026.
- [G7 Cybersecurity Working Group Statement on preparing for a post-quantum cryptography migration](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/g7-cybersecurity-working-group-statement-on-preparing-for-a-post-quantum-cryptography-migration/). Jun 1, 2026.
- [Summary of NATO's Quantum Technologies Strategy](https://www.nato.int/cps/en/natohq/official_texts_221777.htm). NATO. Jan 17, 2024.
- [Post Quantum Government Initiatives by Country and Region](https://www.gsma.com/newsroom/post-quantum-government-initiatives-by-country-and-region). GSMA.

**United States**
- **[NEW]** [Joint statement from ONCD, NSA and CISA on recent advances in cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/). ONCD, NSA and CISA. Dec 2026.
- **[NEW]** [Immediate Actions to Push Toward Post-Quantum (Cybersecurity Advisory)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) ([press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)). NSA. Dec 2, 2026.
- [Quantum Computing: Federal Actions Needed to Prepare for Emerging Cyber Threat (GAO-27-108740)](https://www.gao.gov/products/gao-27-108740). GAO. Oct 6, 2026; reissued with revisions Oct 14, 2026.
- [Quantum Cryptographic Solutions are Limited Compared to Post-Quantum Algorithms](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/). NSA. Oct 1, 2026.
- [OMB M-26-15: Execution of the Migration to Post-Quantum Cryptography](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf). OMB. Jun 24, 2026.
- [Executive Order 14412: Securing the Nation Against Advanced Cryptographic Attacks](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) ([PDF](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf)). The White House. Jun 22, 2026.
- [CISA: Product Categories for Technologies That Use Post-Quantum Cryptography Standards](https://www.cisa.gov/resources-tools/resources/product-categories-technologies-use-post-quantum-cryptography-standards). Jan 23, 2026; updated periodically.
- [Announcing the Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF). NSA. Updated May 30, 2025.
- [CISA: Strategy for Migrating to Automated PQC Discovery and Inventory Tools](https://www.cisa.gov/sites/default/files/2024-09/Strategy-for-Migrating-to-Automated-PQC-Discovery-and-Inventory-Tools.pdf). Sep 2024.
- [CISA: Quantum-Readiness: Migration to Post-Quantum Cryptography](https://www.cisa.gov/sites/default/files/2023-08/Quantum%20Readiness_Final_CLEAR_508c%20%283%29.pdf). Aug 2023.
- [NSA Post-Quantum Cryptography Resource Hub](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/). NSA.

**European Union**
- [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography). European Commission and NIS Cooperation Group. Jun 23, 2025.
- [Recommendation on a Coordinated Implementation Roadmap for the transition to PQC](https://digital-strategy.ec.europa.eu/en/library/recommendation-coordinated-implementation-roadmap-transition-post-quantum-cryptography). European Commission. Apr 11, 2024.
- [ENISA: Cryptography topic page](https://www.enisa.europa.eu/topics/cryptography).
- [ETSI Quantum-Safe Cryptography](https://www.etsi.org/technologies/quantum-safe-cryptography).

**United Kingdom**
- [Using TLS to protect data](https://www.ncsc.gov.uk/guidance/using-tls-to-protect-data) - updated with recommended post-quantum TLS configurations ([announcement](https://www.ncsc.gov.uk/sites/default/files/2026-10/Post-quantum-updates-to-our-TLS-guidance.pdf)). NCSC. Oct 15, 2026.
- [Post-quantum cryptography (PQC) migration workshop report](https://www.ncsc.gov.uk/blogs/post-quantum-cryptography-pqc-migration-workshop-report). NCSC. Jul 22, 2026.
- [Perspectives on the plan for PQC transition](https://www.gov.uk/government/publications/perspectives-on-the-plan-for-pqc-transition). GOV.UK. Nov 27, 2025.
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines). NCSC. Mar 20, 2025.
- [Next steps in preparing for post-quantum cryptography](https://www.ncsc.gov.uk/whitepaper/next-steps-preparing-for-post-quantum-cryptography). NCSC. Nov 3, 2023.

**Germany**
- [Securing Tomorrow, Today: Transitioning to Post-Quantum Cryptography (joint statement)](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Crypto/PQC-joint-statement.pdf?__blob=publicationFile&v=3). BSI and 17 other European agencies. Nov 27, 2024.
- [Quantum-safe cryptography: fundamentals, current developments and recommendations](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/Brochure/quantum-safe-cryptography.pdf?__blob=publicationFile&v=6). BSI. May 18, 2022.
- [BSI TR-02102 Cryptographic Mechanisms](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html) - recommended algorithms and key lengths.

**France**
- [Follow-up position paper on Post-Quantum Cryptography](https://cyber.gouv.fr/en/publications/follow-position-paper-post-quantum-cryptography). ANSSI. Oct 11, 2023.
- [ANSSI views on the Post-Quantum Cryptography transition](https://cyber.gouv.fr/en/publications/anssi-views-post-quantum-cryptography-transition). ANSSI. Jan 4, 2022.
- [ANSSI: Post-quantum cryptography topic page](https://cyber.gouv.fr/en/technological-and-cybersecurity-challenges/post-quantum-cryptography/).

**Australia**
- [Post-quantum questions to ask your vendors](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors). ASD, with CISA and NSA. Updated Nov 4, 2026 (first published Jul 2026).
- [Planning for post-quantum cryptography](https://www.cyber.gov.au/business-government/secure-design/quantum/planning-for-post-quantum-cryptography) - ASD's LATICE transition framework.
- [Guidelines for Cryptography (ISM)](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/ism/cyber-security-guidelines/guidelines-cryptography). ASD. Dec 12, 2024.

**Canada**
- [Roadmap for the migration to post-quantum cryptography for the Government of Canada (ITSM.40.001)](https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001). Canadian Centre for Cyber Security.
- [Guidance on securely configuring network protocols (ITSP.40.062)](https://www.cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062). Canadian Centre for Cyber Security. Jan 2025.

**Other national initiatives**
- [CSA Quantum-Safe Handbook and Quantum Readiness Index](https://www.csa.gov.sg/resources/publications/quantum-safe-handbook-and-quantum-readiness-index/). Singapore. Migration Handbook v1.0 published Jul 16, 2026; critical information infrastructure owners must submit migration plans by Mar 31, 2027.
- [CCN Recommendations for a safe post-quantum transition](https://www.ccn.cni.es/index.php/es/docman/documentos-publicos/boletines-pytec/499-ccn-tec-009-recomendaciones-transicion-postcuantica-segura-english/file). Spain.

### Sector Guidance (Finance, Telecom)
- **[NEW]** [5G Telecommunication PQC Migration Playbook](https://atis.org/resources/5g-telecommunication-pqc-migration-playbook/). ATIS. Nov 18, 2026.
- [Prioritising post-quantum cryptography migration activities in financial services](https://www.europol.europa.eu/publications-events/publications/prioritising-post-quantum-cryptography-migration-activities-in-financial-services). Europol. Sep 3, 2026.
- [G7 Cyber Expert Group Statement on Advancing a Coordinated Roadmap for the Transition to PQC in the Financial Sector](https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector). G7 CEG. Jan 13, 2026.
- [Migration to post-quantum cryptography white paper](https://www.mastercard.com/content/dam/mccom/shared/news-and-trends/stories/2025/quantum-explainer-and-white-paper/Migration-to-post-quantum-cryptography-WhitePaper_2025.pdf). Mastercard. Oct 20, 2025.
- [Quantum Safe Financial Forum: A call to action](https://www.europol.europa.eu/cms/sites/default/files/documents/Quantum-safe-financial-forum-2025.pdf). Europol. 2025.
- [MAS Advisory on Addressing the Cybersecurity Risks Associated with Quantum](https://www.mas.gov.sg/-/media/mas-media-library/regulation/circulars/trpd/mas-quantum-advisory/mas-quantum-advisory.pdf). Monetary Authority of Singapore. Feb 20, 2024.
- [Post Quantum Cryptography: Guidelines for Telecom Use Cases](https://www.gsma.com/newsroom/wp-content/uploads//PQ.03-Post-Quantum-Cryptography-Guidelines-for-Telecom-Use-v1.0.pdf). GSMA. Feb 22, 2024.

---

## Quantum Threat and Cryptanalysis
How close is a CRQC, and how safe are the new algorithms? See [docs/quantum-threat-estimates.md](docs/quantum-threat-estimates.md) for the full table.

### Resource Estimates for Breaking RSA and ECC
- **[NEW]** [Alice & Bob: 22,593 cat qubits to break RSA-2048](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/) - LDPC-cat codes; about 3.1 days. Oct 29, 2026.
- [The Pinnacle Architecture with fixed connectivity of degree eight](https://arxiv.org/abs/2609.21249) - adapts Pinnacle to superconducting hardware: about 120,000 qubits, one month. Iceberg Quantum. Sep 2026.
- [Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits](https://arxiv.org/abs/2603.28627). Mar 31, 2026.
- [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf). Google Quantum AI. Mar 30, 2026.
- [The Pinnacle Architecture: Reducing the cost of breaking RSA-2048 to 100 000 physical qubits using quantum LDPC codes](https://arxiv.org/abs/2602.11457). Iceberg Quantum. Feb 12, 2026.
- [How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917). Craig Gidney (Google Quantum AI). May 2025.
- [How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits](https://arxiv.org/abs/1905.09749). Gidney and Ekerå. May 2019. The previous baseline.
- [Quantum Threat Timeline Report 2024](https://globalriskinstitute.org/publication/2024-quantum-threat-timeline-report/). Global Risk Institute. Dec 6, 2024.

### Cryptanalysis of PQC Algorithms
- **[NEW]** [Four papers on lattices: a Lean 4 formalization](https://github.com/anthropics/formal-math/tree/main/lattices) - includes *Galactic quasi-polynomial quantum algorithms for integral and module lattices*. Asymptotic; not practical for ML-KEM or ML-DSA parameters. Anthropic. Nov 30, 2026.
- **[NEW]** [Anthropic's "bombshell" cryptography breakthrough is kind of fine, actually](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/). MIT Technology Review. Dec 1, 2026.
- **[NEW]** [What Anthropic's new research means for the security of post-quantum cryptography](https://research.ibm.com/blog/anthropic-pqc-security). Vadim Lyubashevsky, IBM Research. Dec 1, 2026.
- [Discovering cryptographic weaknesses with Claude](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) - key-recovery attack on HAWK, which led to its withdrawal from NIST Round 3. Anthropic. Jul 28, 2026.
- [Exploiting ML-DSA bugs](https://cr.yp.to/papers/mldsa-20260601.pdf) - implementation pitfalls. Daniel J. Bernstein. Jun 22, 2026.
- [Breaking Rainbow Takes a Weekend on a Laptop](https://eprint.iacr.org/2022/214). Ward Beullens. 2022. Why NIST wants signature diversity.
- [An efficient key recovery attack on SIDH](https://eprint.iacr.org/2022/975). Castryck and Decru. 2022. Why hybrids matter.

---

## Implementations and Deployments
What is shipping in products and protocols. For a support matrix, see [docs/deployment-status.md](docs/deployment-status.md). Libraries are under [Software, Tools, Libraries](#software-tools-libraries).

### Platforms, Services and Applications
- **[NEW]** [Preparing Azure App Service and Azure Functions TLS for post-quantum cryptography](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html). Microsoft. Nov 9, 2026.
- **[NEW]** [AWS Key Management Service now supports ML-KEM](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/). AWS. Oct 26, 2026.
- **[NEW]** [Bringing post-quantum cryptography to geographically fenced key management](https://blog.cloudflare.com/post-quantum-geo-key-manager/). Cloudflare. Oct 23, 2026.
- [Support for modern cryptographic algorithms in Workers](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/) - ML-KEM and ML-DSA in Workers. Cloudflare. Oct 1, 2026.
- [1.1.1.1 now supports post-quantum DNSSEC, all 2,420 bytes of it](https://blog.cloudflare.com/post-quantum-dnssec-1111/). Cloudflare. Sep 10, 2026.
- [Automatic Key Exchange: faster, post-quantum secure origin handshakes](https://blog.cloudflare.com/automatic-key-exchange-for-origins/). Cloudflare. Sep 8, 2026.
- [Post-quantum authentication to origins is now supported](https://blog.cloudflare.com/post-quantum-authentication-to-origins/). Cloudflare. Jul 29, 2026.
- [New Windows Features to Secure Today's Data in a Post-Quantum World](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370). Microsoft. Jun 2, 2026; updated Jul 14, 2026.
- [OpenSSL 4.0 Final Release](https://openssl-library.org/post/2026-04-14-openssl-40-final-release/) - adds `curveSM2MLKEM768`, ML-DSA-mu and cSHAKE; ECH support. OpenSSL. Apr 14, 2026.
- [Post-Quantum Hybrid Key Exchange for TLS 1.3 (JEP 527)](https://openjdk.org/jeps/527) - `X25519MLKEM768` preferred by default in JDK 27 ([Inside Java](https://inside.java/2026/02/17/tls-post-quantum-hybrid-key-exchange/)). OpenJDK. 2026.
- [What's new in post-quantum cryptography in RHEL 10.1](https://www.redhat.com/en/blog/whats-new-post-quantum-cryptography-rhel-101). Red Hat. Feb 4, 2026.
- [Post-quantum encryption for Cloudflare IPsec is generally available](https://blog.cloudflare.com/post-quantum-ipsec/). Cloudflare. Feb 2026.
- [Cloudflare One: post-quantum encryption across the full SASE platform](https://blog.cloudflare.com/post-quantum-sase). Cloudflare. Feb 2026.
- [Post-Quantum Cryptography APIs Now Generally Available on Microsoft Platforms](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-apis-now-generally-available-on-microsoft-platforms/4469093). Microsoft. Nov 18, 2025.
- [A deeper look at PQC support in the Red Hat OpenShift 4.20 control plane](https://www.redhat.com/en/blog/deeper-look-post-quantum-cryptography-support-red-hat-openshift-420-control-plane). Red Hat. Nov 11, 2025.
- [Signal Protocol and Post-Quantum Ratchets (SPQR)](https://signal.org/blog/spqr/). Signal. Oct 2, 2025.
- [Quantum-secure cryptography in Apple devices](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) - hybrid PQ TLS on by default in URLSession and Network.framework from iOS 26 and macOS 26. Apple Platform Security.
- [State of the post-quantum Internet in 2025](https://blog.cloudflare.com/pq-2025/). Cloudflare. 2025.
- [Post-Quantum Cryptography in Kubernetes](https://kubernetes.io/blog/2025/07/18/pqc-in-k8s/). Kubernetes. Jul 18, 2025.
- [Prepare your network for quantum-secure encryption in TLS](https://support.apple.com/en-us/122756). Apple. Jun 9, 2025.
- [Post-Quantum Cryptography Comes to Windows Insiders and Linux](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-comes-to-windows-insiders-and-linux/4413803). Microsoft. May 19, 2025.
- [Introducing PQC Algorithms in SymCrypt](https://techcommunity.microsoft.com/t5/security-compliance-and-identity/microsoft-s-quantum-resistant-cryptography-is-here/ba-p/4238780). Microsoft. Sep 9, 2024.
- [Post-quantum cryptography in Chrome](https://security.googleblog.com/2024/08/post-quantum-cryptography-standards.html) - switch from Kyber to ML-KEM. Google. Aug 2024.
- [Post-quantum readiness for TLS at Meta](https://engineering.fb.com/2024/05/22/security/post-quantum-readiness-tls-pqr-meta/). Meta. May 22, 2024.
- [iMessage with PQ3: The new state of the art in quantum-secure messaging at scale](https://security.apple.com/blog/imessage-pq3/). Apple. Feb 21, 2024.
- [The PQXDH Key Agreement Protocol](https://signal.org/docs/specifications/pqxdh/). Signal. 2023.

### Certificates and Web PKI
- [Building a post-quantum certificate authority with Merkle Tree Certificates](https://blog.cloudflare.com/pq-ca-with-mtcs/). Cloudflare. 2026.
- [Let's Encrypt: the path to post-quantum certificates](https://letsencrypt.org/2026/06/03/pq-certs.html). Let's Encrypt. Jun 3, 2026.
- [Cultivating a robust and efficient quantum-safe HTTPS](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) - Chrome's Merkle Tree Certificates program and planned Quantum-resistant Root Store. Google. Feb 27, 2026.
- [Chrome: Post-Quantum HTTPS Authentication Roadmap](https://www.chromium.org/Home/chromium-security/post-quantum-auth-roadmap/). Chromium.
- [Keeping the Internet fast and secure: introducing Merkle Tree Certificates](https://blog.cloudflare.com/bootstrap-mtc/). Cloudflare.
- [Ballot SMC013: Enable PQC Algorithms for S/MIME](https://cabforum.org/2025/07/02/ballot-smc-013/). CA/Browser Forum. Jul 2, 2025.

### SSH
- [OpenSSH: post-quantum cryptography](https://www.openssh.org/pq.html) - `mlkem768x25519-sha256` is the default from OpenSSH 10.0, and 10.1+ warns when a connection uses a non-PQ key exchange. OpenSSH.

---

## Software, Tools, Libraries
Open-source projects only. Check each project's documentation for which algorithms are production-ready or FIPS-validated.

### General-Purpose Libraries
- [AWS-LC](https://github.com/aws/aws-lc) - AWS's BoringSSL/OpenSSL-derived library; ML-KEM and ML-DSA, FIPS 140-3 validated modules.
- [BoringSSL](https://boringssl.googlesource.com/boringssl/) - Google's fork of OpenSSL used by Chrome and Android; ML-KEM, ML-DSA, SLH-DSA.
- [Botan](https://botan.randombit.net/) - C++; ML-KEM, ML-DSA, SLH-DSA, FrodoKEM, Classic McEliece, LMS, XMSS.
- [Bouncy Castle](https://www.bouncycastle.org/) - Java and C#; broad PQC coverage including composite signatures.
- [CIRCL](https://github.com/cloudflare/circl) - Cloudflare's Go library; ML-KEM, ML-DSA, hybrid KEMs.
- [libcrux](https://github.com/cryspen/libcrux) - formally verified Rust and C implementations of ML-KEM and ML-DSA.
- [liboqs](https://github.com/open-quantum-safe/liboqs) - Open Quantum Safe C library with many KEMs and signatures; for prototyping and research. Latest release 0.16.0 (Jul 2026).
- [OpenSSL](https://openssl-library.org/) - ML-KEM, ML-DSA and SLH-DSA built in since 3.5 LTS (Apr 2025); hybrid `X25519MLKEM768` in the default TLS key shares.
- [wolfSSL / wolfCrypt](https://www.wolfssl.com/) - embedded-friendly TLS and crypto with ML-KEM, ML-DSA, LMS and XMSS.

### Language Standard Libraries and Ecosystems
- [.NET](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries#post-quantum-cryptography-pqc) - `MLKem`, `MLDsa`, `SlhDsa` and `CompositeMLDsa` types from .NET 10.
- [Go `crypto/mlkem`](https://pkg.go.dev/crypto/mlkem) and [`crypto/mldsa`](https://pkg.go.dev/crypto/mldsa) - in the standard library; `crypto/tls` uses `X25519MLKEM768` by default.
- [Java (OpenJDK)](https://openjdk.org/jeps/496) - ML-KEM ([JEP 496](https://openjdk.org/jeps/496)) and ML-DSA ([JEP 497](https://openjdk.org/jeps/497)) since JDK 24; hybrid TLS ([JEP 527](https://openjdk.org/jeps/527)) in JDK 27.
- [noble-post-quantum](https://github.com/paulmillr/noble-post-quantum) - audited JavaScript/TypeScript ML-KEM, ML-DSA and SLH-DSA.
- [RustCrypto](https://github.com/RustCrypto/KEMs) - pure-Rust `ml-kem` ([KEMs](https://github.com/RustCrypto/KEMs)) and `ml-dsa` / `slh-dsa` ([signatures](https://github.com/RustCrypto/signatures)) crates.
- [rustls](https://github.com/rustls/rustls) - Rust TLS; offers `X25519MLKEM768` by default with the `aws-lc-rs` provider.

### Reference, Portable and Embedded Implementations
- [mlkem-native](https://github.com/pq-code-package/mlkem-native) and [mldsa-native](https://github.com/pq-code-package/mldsa-native) - fast, verified C and assembly implementations from the PQ Code Package (Linux Foundation PQCA).
- [pqm4](https://github.com/mupq/pqm4) - PQC on ARM Cortex-M4: benchmarks and implementations.
- [PQClean](https://github.com/PQClean/PQClean/) - clean, portable C implementations (largely archived; see PQ Code Package for maintained code).
- [pq-crystals](https://github.com/pq-crystals) - Kyber and Dilithium reference implementations by the design teams.

### Protocol Integrations
- [OQS Provider for OpenSSL 3](https://github.com/open-quantum-safe/oqs-provider) - adds liboqs algorithms to OpenSSL 3.
- [Open Quantum Safe demos](https://github.com/open-quantum-safe/oqs-demos) - PQ-enabled nginx, curl, Chromium, OpenVPN and more.
- [Rosenpass](https://rosenpass.eu/) - post-quantum key exchange layered on WireGuard.
- [strongSwan](https://www.strongswan.org/) - IPsec/IKEv2 with ML-KEM support.

### Discovery, Inventory and CBOM
- [CBOMkit](https://github.com/PQCA/cbomkit) - generate and view cryptographic bills of materials (PQCA).
- [CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom/) - the CBOM standard within CycloneDX.
- [Sonar Cryptography Plugin](https://github.com/PQCA/sonar-cryptography) - static analysis that finds cryptographic assets and emits a CBOM (PQCA).
- [testssl.sh](https://github.com/testssl/testssl.sh) - check a server's TLS configuration, including PQ hybrid groups in recent versions.
- [TLSView](https://addons.mozilla.org/firefox/addon/tlsview/) - Firefox extension that shows whether a site's TLS key exchange is classical, hybrid or pure PQ.

### Test Vectors and Benchmarks
- [C2SP CCTV (Community Cryptography Test Vectors)](https://github.com/C2SP/CCTV) - ML-KEM and ML-DSA vectors, including "accumulated" and edge-case tests.
- [eBACS / SUPERCOP](https://bench.cr.yp.to/) - benchmarks of cryptographic systems.
- [NIST ACVP Server](https://github.com/usnistgov/ACVP-Server) - official algorithm-validation test vectors in JSON.
- [Project Wycheproof](https://github.com/C2SP/wycheproof) - test vectors for known attacks and edge cases, now with ML-KEM and ML-DSA.

---

## Research and Publications
Government documents are under [Migration Guides and Strategies](#migration-guides-and-strategies); NIST documents under [NIST](#nist); cryptanalysis and quantum estimates under [Quantum Threat and Cryptanalysis](#quantum-threat-and-cryptanalysis).

- **[NEW]** [Post-Quantum Authentication: Lessons from Prague](https://www.ietf.org/blog/iab-pq-workshop-impressions/) - co-chairs' first impressions from the IAB workshop on post-quantum authentication. IAB. Nov 12, 2026.
- **[NEW]** [The post-quantum future of web privacy](https://blog.cloudflare.com/vole-mole/). Cloudflare. Nov 6, 2026.
- [Why we cannot wait for better post-quantum signature algorithms](https://blog.cloudflare.com/ml-dsa-will-have-to-do/). Cloudflare. Jul 7, 2026.
- [Future-proofing authentication: A look at the future of post-quantum cryptography](https://www.yubico.com/blog/future-proofing-authentication-a-look-at-the-future-of-post-quantum-cryptography/). Yubico. Oct 21, 2025.
- [A Survey of Post-Quantum Cryptography Support in Cryptographic Libraries](https://arxiv.org/abs/2508.16078). Aug 2025.
- [Performance and Storage Analysis of CRYSTALS Kyber as a Post Quantum Replacement for RSA and ECC](https://arxiv.org/abs/2508.01694). Aug 2025.
- [Quantum-safe security: Progress towards next-generation cryptography](https://www.microsoft.com/en-us/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/). Microsoft. Aug 20, 2025.
- [Prepping for post-quantum: a beginner's guide to lattice cryptography](https://blog.cloudflare.com/lattice-crypto-primer/). Cloudflare. Mar 21, 2025.
- [Post Quantum Computing Security](https://www.5gamericas.org/wp-content/uploads/2025/02/WP_PQCS-.pdf). 5G Americas. Feb 2025.
- [A look at the latest post-quantum signature standardization candidates](https://blog.cloudflare.com/another-look-at-pq-signatures/). Cloudflare. Nov 7, 2024.
- [A new path for Kyber on the web](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html). Google. Sep 13, 2024.
- [Developing with quantum-safe OpenSSL](https://developer.ibm.com/tutorials/awb-quantum-safe-openssl/). IBM. Aug 21, 2024.
- [The Cornerstone of Cybersecurity: Cryptographic Standards and a 50-Year Evolution](https://www.nist.gov/blogs/cybersecurity-insights/cornerstone-cybersecurity-cryptographic-standards-and-50-year-evolution). NIST. May 26, 2022.

---

## Books and Handbooks
- [The PQC Migration Handbook](https://english.aivd.nl/documents/2024/12/3/the-pqc-migration-handbook). AIVD, CWI and TNO. Dec 2024.
- [Post-Quantum Cryptography](https://link.springer.com/book/10.1007/978-3-540-88702-7). Bernstein, Buchmann and Dahmen (eds.). Springer, 2009. The classic textbook.
- [Real-World Cryptography](https://www.manning.com/books/real-world-cryptography). David Wong. Manning, 2021. Includes a chapter on post-quantum cryptography.

---

## Conferences and Events
- **[NEW]** [Post-Quantum Cryptography Conference, Amsterdam](https://pkic.org/events/2026/pqc-conference-amsterdam-nl/). PKI Consortium. Dec 1–3, 2026. Hybrid, free to attend; recordings usually appear on the [PKI Consortium YouTube channel](https://youtube.com/@PKIConsortium/).
- [Post-Quantum Cryptography Conference, Kuala Lumpur](https://pkic.org/events/2025/pqc-conference-kuala-lumpur-my/). PKI Consortium. Oct 28–30, 2025.
- [OpenSSL Conference, Prague](https://www.youtube.com/@OpenSSLConference). OpenSSL. Oct 7–9, 2025.
- [Post-Quantum Cryptography Conference, Austin](https://pkic.org/events/2025/pqc-conference-austin-us/). PKI Consortium. Jan 15–16, 2025.
- [PQCrypto conference series](https://pqcrypto.org/conferences.html) - the academic conference on post-quantum cryptography.
- [Real World Crypto](https://rwc.iacr.org/) - IACR's annual applied-cryptography symposium; many PQ deployment talks.

---

## Communities and Research Resources
- [IACR ePrint Archive](https://eprint.iacr.org/)
- [IETF PQUIP working group](https://datatracker.ietf.org/wg/pquip/about/)
- [Open Quantum Safe](https://openquantumsafe.org/)
- [PKI Consortium](https://pkic.org/)
- [Post-Quantum Cryptography Alliance (PQCA)](https://pqca.org/)
- [Post-Quantum Cryptography Coalition](https://pqcc.org/)
- [PQ Code Package](https://github.com/pq-code-package)
- [PQC Forum (NIST)](https://groups.google.com/a/list.nist.gov/g/pqc-forum)

---

## Learning Resources
**Start here**
- [RFC 9958: Post-Quantum Cryptography for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html) - the IETF's engineer-oriented introduction.
- [Prepping for post-quantum: a beginner's guide to lattice cryptography](https://blog.cloudflare.com/lattice-crypto-primer/) - Cloudflare.
- [Our quick-reference guides](#quick-reference-guides) - cheat sheet, deadlines and checklist.

**Algorithms: Prof Bill Buchanan / ASecuritySite**
- [ML-KEM (Kyber)](https://asecuritysite.com/kyber/)
- [ML-DSA (Dilithium)](https://asecuritysite.com/dilithium/)
- [SLH-DSA (SPHINCS+)](https://asecuritysite.com/slh_dsa/)

**Library and toolkit demos: Prof Bill Buchanan / ASecuritySite**
- [Botan 3](https://asecuritysite.com/botan3/)
- [CIRCL](https://asecuritysite.com/circl/)
- [liboqs](https://asecuritysite.com/liboqs/)
- [OpenSSL](https://asecuritysite.com/c_code/)
- [wolfCrypt](https://asecuritysite.com/wolfcrypt/)

---

## Talks and Videos
- [OpenSSL Conference](https://www.youtube.com/@OpenSSLConference)
- [PKI Consortium YouTube Channel](https://youtube.com/@PKIConsortium/)

---

## Contributing
Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). In short:
1. **Check for duplicates.**
2. **Use credible, primary sources**: standards bodies, government agencies, papers, established projects or trusted engineering blogs.
3. **No commercial product marketing.**
4. **Use this format**: `- [Title](URL) - Short description. Organization/Author. Mon DD, YYYY.`
5. **Put new items in the right section, newest first**, and add the most significant ones to [Latest Advancements](#latest-advancements) and [docs/latest-advancements.md](docs/latest-advancements.md).

## Acknowledgements
This list builds on [**bro256/Awesome-PQC-Resources**](https://github.com/bro256/Awesome-PQC-Resources) by Bronius G. (MIT License). We reorganized it, added the latest-advancements timeline and quick-reference guides, and added new sections on quantum threat estimates, cryptanalysis, libraries, CBOM tooling and test vectors. Thanks to all upstream contributors.

## License
[MIT](LICENSE).
