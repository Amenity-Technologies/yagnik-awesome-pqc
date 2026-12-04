# Latest Advancements in PQC: Timeline 2024–2026

A month-by-month record of what changed in post-quantum cryptography: standards, policy, deployments and research. Newest first. Every entry links to a source.

> Last reviewed: **Dec 4, 2026**. Back to the [main list](../README.md).

**Legend:** STD = standards · POL = policy and regulation · DEP = deployment and products · RES = research and cryptanalysis · QC = quantum computing

---

## 2026

### December 2026
| Date | Type | What happened |
|---|---|---|
| Dec 3 | DEP | **Cloudflare moves its "fully post-quantum" target from 2029 to 2027**, based on its own risk analysis and the NSA's joint statement. [Update note](https://blog.cloudflare.com/pq-is-still-safe/) |
| Dec 2 | POL | Joint statement from ONCD, NSA and CISA on recent cryptographic advances. [Statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) |
| Dec 2 | POL | **NSA Cybersecurity Advisory: *Immediate Actions to Push Toward Post-Quantum*.** Owners, operators and vendors of National Security Systems should accelerate the CNSA 2.0 transition: prioritize TLS and certificates, inventory quantum-vulnerable dependencies, triage systems that can't be upgraded, and add live detection of remaining weak cryptography. Framed as part of the effort under EO 14412. [Press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) · [Advisory PDF](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) |
| Dec 1 | RES/DEP | **Cloudflare: "Post-quantum cryptography is still safe."** The Anthropic lattice result is "galactic" at deployed parameters, and ML-KEM deployments need no change. About 73% of human traffic to Cloudflare is post-quantum encrypted. [Post](https://blog.cloudflare.com/pq-is-still-safe/) |
| Dec 1 | RES | Independent analyses of the Anthropic papers. IBM Research (Vadim Lyubashevsky): even 2¹⁰⁰⁰ quantum operations fall well short of attacking the lowest ML-KEM and ML-DSA levels. Also MIT Technology Review. [IBM](https://research.ibm.com/blog/anthropic-pqc-security) · [MIT TR](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/) |
| Dec 1–3 | — | PKI Consortium PQC Conference, Amsterdam (hybrid). [Event](https://pkic.org/events/2026/pqc-conference-amsterdam-nl/) |

### November 2026
| Date | Type | What happened |
|---|---|---|
| Nov 30 | RES | **Anthropic publishes four lattice papers with a Lean 4 formalization**, all results found by an internal research Claude model. Paper 1 gives a quantum algorithm that solves search Module-LWE in quasi-polynomial time **asymptotically**; it is "not practical for the parameter sets of ML-KEM and ML-DSA". Papers 2–4 strengthen the theoretical case for unstructured lattices; no classical improvement on mainstream lattice schemes. The independent Cryptography Incident Review Group (CIRG, 21 cryptographers) published an initial assessment the same day: no practical break; keep migrating, prefer higher security levels, use hybrids and crypto-agility. [Papers + Lean](https://github.com/anthropics/formal-math/tree/main/lattices) |
| Nov 18 | POL | ATIS releases the *5G Telecommunication PQC Migration Playbook*. [ATIS](https://atis.org/resources/5g-telecommunication-pqc-migration-playbook/) |
| Nov 12 | STD | IAB workshop on post-quantum authentication (Prague): co-chairs' first impressions. [IETF blog](https://www.ietf.org/blog/iab-pq-workshop-impressions/) |
| Nov 9 | DEP | Azure App Service and Azure Functions prepare their TLS for PQC. [Post](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) |
| Nov 6 | RES | Cloudflare on the post-quantum future of Privacy Pass and web privacy (VOLE-in-the-Head and MAYO-based blind signatures). [Post](https://blog.cloudflare.com/vole-mole/) |
| Nov 4 | POL | ASD, CISA and NSA update *Post-quantum questions to ask your vendors*. [ASD](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors) |
| Nov | STD | **Composite ML-DSA RFCs** for X.509 ([RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html)) and CMS ([RFC 10082](https://www.rfc-editor.org/rfc/rfc10082.html)). |

### October 2026
| Date | Type | What happened |
|---|---|---|
| Oct 29 | QC | Alice & Bob estimate RSA-2048 could be broken with 22,593 physical cat qubits in about 3.1 days (projection). [Report](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/) |
| Oct 27 | STD/POL | **NIST IR 8547 final**: quantum-vulnerable algorithms deprecated after 2030 and disallowed after 2035. [NIST](https://csrc.nist.gov/pubs/ir/8547/final) |
| Oct 26 | DEP | AWS KMS supports ML-KEM. [AWS](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/) |
| Oct 23 | DEP | Cloudflare adds hybrid ML-KEM-768 + X25519 to Geo Key Manager (closed beta). [Post](https://blog.cloudflare.com/post-quantum-geo-key-manager/) |
| Oct 15 | POL | UK NCSC adds recommended post-quantum TLS configurations to its TLS guidance. [NCSC](https://www.ncsc.gov.uk/guidance/using-tls-to-protect-data) |
| Oct 8 | DEP | Microsoft: start testing post-quantum certificate ecosystems now. [Post](https://www.microsoft.com/en-us/security/blog/2026/10/08/post-quantum-authentication-why-organizations-should-start-testing-certificate-ecosystems-now/) |
| Oct 6 | POL | GAO-27-108740: federal actions needed to prepare for the quantum threat. [GAO](https://www.gao.gov/products/gao-27-108740) |
| Oct 1 | DEP | Cloudflare Workers support ML-KEM and ML-DSA. [Post](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/) |
| Oct 1 | POL | NSA: quantum cryptographic solutions (such as QKD) are limited compared to PQC. [NSA](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/) |

### September 2026
| Date | Type | What happened |
|---|---|---|
| Sep 29 | DEP | Cloudflare uses AI for cryptographic discovery in its own migration. [Post](https://blog.cloudflare.com/ai-driven-cryptography-discovery/) |
| Sep 10 | DEP | 1.1.1.1 validates post-quantum (ML-DSA-44) DNSSEC. [Post](https://blog.cloudflare.com/post-quantum-dnssec-1111/) |
| Sep 8 | DEP | Cloudflare Automatic Key Exchange: PQ handshakes to origins. [Post](https://blog.cloudflare.com/automatic-key-exchange-for-origins/) |
| Sep 3 | POL | G7 Cybersecurity Working Group: *Preparing for the Post-Quantum Era: A Call to Action*. [ANSSI](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/preparing-for-the-post-quantum-era-a-call-to-action/) |
| Sep 3 | POL | Europol: prioritising PQC migration in financial services. [Europol](https://www.europol.europa.eu/publications-events/publications/prioritising-post-quantum-cryptography-migration-activities-in-financial-services) |
| Sep | STD | [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033.html): hash-based signatures, state and backup management. |
| Sep | QC | Pinnacle Architecture adapted to fixed degree-8 connectivity: about 120,000 superconducting qubits, about one month for RSA-2048. [arXiv:2609.21249](https://arxiv.org/abs/2609.21249) |

### August 2026
| Date | Type | What happened |
|---|---|---|
| Aug 12 | DEP | Google Cloud publishes its PQC roadmap. [Post](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap/) |
| Aug | STD | **[RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)**: PQ/T hybrid key agreement for TLS 1.3 (`X25519MLKEM768` and others), Proposed Standard. |
| Aug | STD | [RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html): ML-KEM hybrid key exchange for SSH. |

### July 2026
| Date | Type | What happened |
|---|---|---|
| Jul 29 | STD | **HAWK withdrawn** from NIST's additional-signatures Round 3. [NIST](https://csrc.nist.gov/projects/pqc-dig-sig) |
| Jul 29 | DEP | Cloudflare supports post-quantum authentication to origins. [Post](https://blog.cloudflare.com/post-quantum-authentication-to-origins/) |
| Jul 28 | RES | Anthropic reports a key-recovery attack on HAWK found with Claude. [Anthropic](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) |
| Jul 22 | POL | NCSC PQC migration workshop report. [NCSC](https://www.ncsc.gov.uk/blogs/post-quantum-cryptography-pqc-migration-workshop-report) |
| Jul 16 | POL | Singapore CSA Quantum-Safe Migration Handbook v1.0; CII owners must submit plans by Mar 31, 2027. [CSA](https://www.csa.gov.sg/resources/publications/quantum-safe-handbook-and-quantum-readiness-index/) |
| Jul 9 | DEP | liboqs 0.16.0 (SPHINCS+ removed in favor of standardized algorithms; mlkem-native 1.2.0). [Releases](https://github.com/open-quantum-safe/liboqs/releases) |
| Jul 7 | RES | Cloudflare: why we cannot wait for better PQ signatures. [Post](https://blog.cloudflare.com/ml-dsa-will-have-to-do/) |
| Jul | STD | [RFC 9955](https://www.rfc-editor.org/rfc/rfc9955.html) (Hybrid Signature Spectrums) and [RFC 9954](https://www.rfc-editor.org/rfc/rfc9954.html) (Hybrid Key Exchange in TLS 1.3). |

### June 2026
| Date | Type | What happened |
|---|---|---|
| Jun 30 | DEP | Microsoft accelerates its quantum-safe timeline. [Post](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/) |
| Jun 29 | STD | NIST CSWP 39 (crypto agility) updated. [NIST](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) |
| Jun 24 | POL | **OMB M-26-15**: Execution of the Migration to PQC. [PDF](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf) |
| Jun 22 | POL | **Executive Order 14412**, *Securing the Nation Against Advanced Cryptographic Attacks*: federal deadlines of Dec 31, 2030 (PQ encryption of the most sensitive systems) and Dec 31, 2031 (PQ authentication), plus a FAR rule for contractors. [EO](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) · [Cloudflare analysis](https://blog.cloudflare.com/post-quantum-eo-2026) |
| Jun 22 | RES | D. J. Bernstein, *Exploiting ML-DSA bugs*. [PDF](https://cr.yp.to/papers/mldsa-20260601.pdf) |
| Jun 3 | DEP | Let's Encrypt: the path to post-quantum certificates. [Post](https://letsencrypt.org/2026/06/03/pq-certs.html) |
| Jun 2 | DEP | New Windows PQC features. [Post](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370) |
| Jun 1 | POL | G7 Cybersecurity Working Group statement on PQC migration. [ANSSI](https://cyber.gouv.fr/en/publications/jointly-led-international-publications/g7-cybersecurity-working-group-statement-on-preparing-for-a-post-quantum-cryptography-migration/) |
| Jun 1 | DEP | Google: where to go next with quantum-safe certificates. [Post](https://bughunters.google.com/blog/next-with-quantum-safe-certificates) |
| Jun | STD | [RFC 9958](https://www.rfc-editor.org/rfc/rfc9958.html) (PQC for Engineers) and [RFC 9980](https://www.rfc-editor.org/rfc/rfc9980.html) (PQC in OpenPGP). |

### May 2026
| Date | Type | What happened |
|---|---|---|
| May 14 | STD | **NIST Additional Signatures Round 3** (NIST IR 8610): FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign, UOV. [NIST](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc) |
| May | POL | India: final DST Task Force report on implementing a quantum-safe ecosystem (draft Feb 2026). [DST](https://dst.gov.in/quantum-safe-ecosystem-in-india) |
| May | STD | [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html): ML-DSA for JOSE and COSE. |

### April 2026
| Date | Type | What happened |
|---|---|---|
| Apr 23 | DEP | AWS updates its PQC migration plan. [Post](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/) |
| Apr 16 | DEP | Meta shares its PQC migration framework and lessons. [Post](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/) |
| Apr 14 | DEP | **OpenSSL 4.0** released (`curveSM2MLKEM768`, ML-DSA-mu, cSHAKE, ECH). [OpenSSL](https://openssl-library.org/post/2026-04-14-openssl-40-final-release/) |
| Apr 13 | STD | NIST SP 800-230 (IPD): additional SLH-DSA parameter sets for limited-use signatures. [NIST](https://csrc.nist.gov/pubs/sp/800/230/ipd) |
| Apr | DEP | **Cloudflare targets 2029** for full post-quantum security, including authentication. [Post](https://blog.cloudflare.com/post-quantum-roadmap/) |
| Apr | STD | [RFC 9941](https://www.rfc-editor.org/rfc/rfc9941.html): `sntrup761x25519-sha512` for SSH. |

### March 2026
| Date | Type | What happened |
|---|---|---|
| Mar 31 | QC | Shor's algorithm with as few as 10,000 reconfigurable atomic qubits. [arXiv:2603.28627](https://arxiv.org/abs/2603.28627) |
| Mar 30 | QC | Google Quantum AI: resource estimates and mitigations for elliptic-curve cryptocurrencies. [PDF](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) |
| Mar 25 | POL | Google: quantum frontiers may be closer than they appear. [Post](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) |
| Mar | STD | ML-KEM in X.509 ([RFC 9935](https://www.rfc-editor.org/rfc/rfc9935.html)) and CMS ([RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html)). |

### February 2026
| Date | Type | What happened |
|---|---|---|
| Feb 27 | DEP | **Chrome announces its Merkle Tree Certificates program** and a planned MTC-only Chrome Quantum-resistant Root Store (public MTC bootstrap targeted Q1 2027; root store Q3 2027). [Google](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) |
| Feb 17 | DEP | Inside Java: post-quantum hybrid key exchange for TLS 1.3 (JEP 527, JDK 27). [Post](https://inside.java/2026/02/17/tls-post-quantum-hybrid-key-exchange/) |
| Feb 12 | QC | **Pinnacle Architecture**: RSA-2048 with under 100,000 physical qubits using quantum LDPC codes. [arXiv:2602.11457](https://arxiv.org/abs/2602.11457) |
| Feb 4 | DEP | PQC in RHEL 10.1. [Red Hat](https://www.redhat.com/en/blog/whats-new-post-quantum-cryptography-rhel-101) |
| Feb | POL | India: DST Task Force draft report on PQ migration. [DST](https://dst.gov.in/quantum-safe-ecosystem-in-india) |
| Feb | DEP | Cloudflare: PQ IPsec generally available, and PQ across the Cloudflare One SASE platform. [IPsec](https://blog.cloudflare.com/post-quantum-ipsec/) · [SASE](https://blog.cloudflare.com/post-quantum-sase) |

### January 2026
| Date | Type | What happened |
|---|---|---|
| Jan 23 | POL | CISA: product categories for technologies that use PQC standards. [CISA](https://www.cisa.gov/resources-tools/resources/product-categories-technologies-use-post-quantum-cryptography-standards) |
| Jan 20 | DEP | JEP 527 (hybrid TLS 1.3 key exchange) integrated into JDK 27. [JEP 527](https://openjdk.org/jeps/527) |
| Jan 13 | POL | G7 Cyber Expert Group: coordinated PQC roadmap for the financial sector. [GOV.UK](https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector) |

---

## 2025

| Date | Type | What happened |
|---|---|---|
| Dec 19 | STD | NIST CSWP 39, *Considerations for Achieving Crypto Agility*, final. [NIST](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) |
| Dec | STD | [RFC 9909](https://www.rfc-editor.org/rfc/rfc9909.html): SLH-DSA in X.509. |
| Nov 27 | POL | UK: perspectives on the plan for PQC transition. [GOV.UK](https://www.gov.uk/government/publications/perspectives-on-the-plan-for-pqc-transition) |
| Nov 18 | DEP | **Microsoft PQC APIs generally available** (ML-KEM, ML-DSA in Windows and Linux SymCrypt). [Post](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-apis-now-generally-available-on-microsoft-platforms/4469093) |
| Nov 11 | DEP | .NET 10 ships `MLKem`, `MLDsa`, `SlhDsa` and composite ML-DSA APIs. [Docs](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries#post-quantum-cryptography-pqc) |
| Nov 11 | DEP | PQC in the Red Hat OpenShift 4.20 control plane. [Red Hat](https://www.redhat.com/en/blog/deeper-look-post-quantum-cryptography-support-red-hat-openshift-420-control-plane) |
| Nov | STD | [RFC 9867](https://www.rfc-editor.org/rfc/rfc9867.html): PQ preshared keys in IKEv2 intermediate exchanges. |
| Oct | STD | ML-DSA in X.509 ([RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html)) and CMS ([RFC 9882](https://www.rfc-editor.org/rfc/rfc9882.html)); [RFC 9858](https://www.rfc-editor.org/rfc/rfc9858.html) (more HSS/LMS parameter sets). |
| Oct | DEP | OpenSSH 10.1 warns users when a connection does not use a post-quantum key exchange. [OpenSSH PQ](https://www.openssh.org/pq.html) |
| Oct 2 | DEP | **Signal SPQR**: post-quantum ratchets (triple ratchet). [Signal](https://signal.org/blog/spqr/) |
| Sep 25 | STD | NIST's Sixth PQC Standardization Conference presents FIPS 206 (FN-DSA) and FIPS 207 (HQC-KEM). [FIPS 206](https://csrc.nist.gov/presentations/2025/fips-206-fn-dsa-falcon) · [FIPS 207](https://csrc.nist.gov/Presentations/2025/fips-207-hqc-kem) |
| Sep | DEP | **Apple iOS 26 / macOS 26**: hybrid PQ TLS on by default in URLSession and Network.framework; CryptoKit adds ML-KEM and ML-DSA. [Apple](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) |
| Sep | STD | NIST SP 800-227, *Recommendations for KEMs*, final. [NIST](https://csrc.nist.gov/pubs/sp/800/227/final) |
| Aug 20 | DEP | Microsoft Quantum Safe Program update. [Post](https://www.microsoft.com/en-us/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/) |
| Jul | STD | [RFC 9814](https://www.rfc-editor.org/rfc/rfc9814.html) (SLH-DSA in CMS); [RFC 9810](https://www.rfc-editor.org/rfc/rfc9810.html) (CMP with KEM support); CA/B Forum [Ballot SMC013](https://cabforum.org/2025/07/02/ballot-smc-013/) enables PQC for S/MIME. |
| Jun 23 | POL | **EU Coordinated Implementation Roadmap**: start by end of 2026, high-risk use cases by end of 2030, as much as feasible by 2035. [EC](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) |
| Jun | STD | [RFC 9794](https://www.rfc-editor.org/rfc/rfc9794.html) (hybrid terminology); [RFC 9802](https://www.rfc-editor.org/rfc/rfc9802.html) (HSS/XMSS in X.509). |
| May 30 | POL | NSA updates the CNSA 2.0 advisory. [PDF](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF) |
| May | QC | **Gidney: RSA-2048 with less than a million noisy qubits in under a week** (about 20 times fewer qubits than the 2019 estimate). [arXiv:2505.15917](https://arxiv.org/abs/2505.15917) |
| Apr 9 | DEP | **OpenSSH 10.0**: `mlkem768x25519-sha256` becomes the default key exchange. [OpenSSH PQ](https://www.openssh.org/pq.html) |
| Apr 8 | DEP | **OpenSSL 3.5 LTS**: ML-KEM, ML-DSA and SLH-DSA built in; hybrid `X25519MLKEM768` in default key shares. [OpenSSL](https://openssl-library.org/) |
| Mar 20 | POL | **UK NCSC migration timelines**: 2028 / 2031 / 2035. [NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) |
| Mar 18 | DEP | JDK 24: ML-KEM ([JEP 496](https://openjdk.org/jeps/496)) and ML-DSA ([JEP 497](https://openjdk.org/jeps/497)). |
| Mar 11 | STD | **NIST selects HQC** as the fifth algorithm (backup KEM). [NIST](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) |
| Feb 11 | DEP | Go 1.24: `crypto/mlkem`; `crypto/tls` enables `X25519MLKEM768` by default. [Package](https://pkg.go.dev/crypto/mlkem) |
| Jan | STD | [RFC 9708](https://www.rfc-editor.org/rfc/rfc9708.html): HSS/LMS in CMS. |

---

## 2024: The year the standards landed

| Date | Type | What happened |
|---|---|---|
| Dec | POL | AIVD, CWI and TNO publish *The PQC Migration Handbook*; Australia's ISM signals traditional asymmetric cryptography ends in 2030. [Handbook](https://english.aivd.nl/documents/2024/12/3/the-pqc-migration-handbook) · [ISM](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/ism/cyber-security-guidelines/guidelines-cryptography) |
| Nov 27 | POL | BSI and 17 other European agencies: joint statement on transitioning to PQC. [PDF](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Crypto/PQC-joint-statement.pdf?__blob=publicationFile&v=3) |
| Nov 12 | STD | NIST IR 8547 initial public draft (2030 / 2035 deprecation timeline proposed). [NIST](https://csrc.nist.gov/pubs/ir/8547/final) |
| Nov | DEP | Chrome 131 switches from Kyber to standardized ML-KEM (`X25519MLKEM768`). [Google](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) |
| **Aug 13** | **STD** | **FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) published.** [NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) |
| Apr–May | DEP | Chrome 124 enables hybrid Kyber (`X25519Kyber768`) by default on desktop. [Chromium blog, May 23](https://blog.chromium.org/2024/05/advancing-our-amazing-bet-on-asymmetric.html) |
| Feb 21 | DEP | Apple iMessage PQ3. [Apple](https://security.apple.com/blog/imessage-pq3/) |
