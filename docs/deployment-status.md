# PQC Deployment Status

Who supports post-quantum cryptography today, and where. Focus: **key exchange** (protects against harvest-now-decrypt-later) and **authentication** (signatures and certificates).

> Last reviewed: **Dec 4, 2026**. Versions move fast, so check the linked sources. Back to the [main list](../README.md).

**Legend:** ✅ on by default · 🟡 available / opt-in / partial · 🔜 announced or in progress · ❌ not yet

## Big picture
- **Key exchange is largely solved on the modern Web.** Hybrid `X25519MLKEM768` is the default in all major browsers and many servers and CDNs. Cloudflare reports **~73% of human traffic** to its network is post-quantum encrypted ([Dec 1, 2026](https://blog.cloudflare.com/pq-is-still-safe/)).
- **Authentication is the hard part.** PQ signatures are large. ML-DSA certificates work in private PKIs, but the public Web PKI is moving to **Merkle Tree Certificates** (Chrome targets 2027).
- **The long tail:** servers behind old TLS libraries, middleboxes that choke on large ClientHellos, embedded and IoT devices, HSMs and legacy enterprise apps.

## Browsers and operating systems
| Product | PQ key exchange | PQ authentication | Notes / source |
|---|---|---|---|
| Chrome / Edge (Chromium) | ✅ `X25519MLKEM768` | 🔜 Merkle Tree Certificates (2027) | Kyber default from Chrome 124, ML-KEM from 131. [Chrome PQ](https://security.googleblog.com/2024/08/post-quantum-cryptography-standards.html), [MTC plan](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) |
| Firefox | ✅ `X25519MLKEM768` | ❌ | Check with [TLSView](https://addons.mozilla.org/firefox/addon/tlsview/) |
| Safari / Apple OS 26+ | ✅ Hybrid PQ TLS default in URLSession and Network.framework | 🟡 CryptoKit ML-DSA | iMessage PQ3. [Apple Platform Security](https://support.apple.com/guide/security/quantum-secure-cryptography-apple-devices-secc7c82e533/web) |
| Windows | ✅ / 🟡 ML-KEM and ML-DSA in CNG and SymCrypt (GA Nov 2025); TLS support rolling out | 🟡 | [Microsoft GA](https://techcommunity.microsoft.com/blog/microsoft-security-blog/post-quantum-cryptography-apis-now-generally-available-on-microsoft-platforms/4469093), [Windows features 2026](https://techcommunity.microsoft.com/blog/microsoft-security-blog/new-windows-features-to-secure-today%E2%80%99s-data-in-a-post-quantum-world/4523370) |
| Linux (RHEL 10.1+, recent distros) | ✅ via OpenSSL 3.5+ | 🟡 | [RHEL 10.1](https://www.redhat.com/en/blog/whats-new-post-quantum-cryptography-rhel-101) |

## TLS libraries and language runtimes
| Library / runtime | PQ key exchange (TLS) | ML-KEM API | ML-DSA API | Notes |
|---|---|---|---|---|
| OpenSSL 3.5 LTS+ / 4.0 | ✅ `X25519MLKEM768` in default key shares | ✅ | ✅ | SLH-DSA too; 4.0 adds ML-DSA-mu. [OpenSSL 4.0](https://openssl-library.org/post/2026-04-14-openssl-40-final-release/) |
| BoringSSL | ✅ | ✅ | ✅ | Powers Chrome and Android |
| AWS-LC / s2n-tls | ✅ | ✅ | ✅ | FIPS 140-3 validated modules with ML-KEM. [AWS-LC](https://github.com/aws/aws-lc) |
| Go (`crypto/tls`) | ✅ since 1.24 | ✅ `crypto/mlkem` | ✅ `crypto/mldsa` | [mlkem](https://pkg.go.dev/crypto/mlkem), [mldsa](https://pkg.go.dev/crypto/mldsa) |
| Java (OpenJDK) | ✅ JDK 27 ([JEP 527](https://openjdk.org/jeps/527)) | ✅ JDK 24 ([JEP 496](https://openjdk.org/jeps/496)) | ✅ JDK 24 ([JEP 497](https://openjdk.org/jeps/497)) | |
| .NET 10 | 🟡 via the OS TLS stack | ✅ `MLKem` | ✅ `MLDsa`, `CompositeMLDsa` | [Docs](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/libraries#post-quantum-cryptography-pqc) |
| rustls | ✅ (aws-lc-rs provider) | via providers | via providers | [rustls](https://github.com/rustls/rustls) |
| wolfSSL | 🟡 | ✅ | ✅ | Embedded focus; also LMS and XMSS |
| Bouncy Castle (Java / C#) | 🟡 | ✅ | ✅ | Composite signatures |
| Node.js / Python | 🟡 depends on the linked OpenSSL (3.5+) | 🟡 | 🟡 | Python: [liboqs-python](https://github.com/open-quantum-safe/liboqs-python); JS: [noble-post-quantum](https://github.com/paulmillr/noble-post-quantum) |

## Protocols
| Protocol | PQ status | Source |
|---|---|---|
| TLS 1.3 / QUIC | ✅ Hybrid key exchange standardized ([RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)); pure ML-KEM and ML-DSA drafts approved | [IETF TLS WG](https://datatracker.ietf.org/wg/tls/about/) |
| SSH | ✅ `mlkem768x25519-sha256` default in OpenSSH 10.0+; 10.1+ warns on non-PQ key exchange | [OpenSSH PQ](https://www.openssh.org/pq.html), [RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html) |
| IPsec / IKEv2 | 🟡 RFC 9370 multiple key exchanges plus ML-KEM (draft approved); strongSwan, Cloudflare IPsec | [Cloudflare IPsec](https://blog.cloudflare.com/post-quantum-ipsec/) |
| WireGuard | 🟡 Not native; [Rosenpass](https://rosenpass.eu/) adds PQ key exchange | |
| Signal | ✅ PQXDH (2023) and SPQR triple ratchet (2025) | [Signal SPQR](https://signal.org/blog/spqr/) |
| iMessage | ✅ PQ3 | [Apple](https://security.apple.com/blog/imessage-pq3/) |
| OpenPGP | 🟡 Standardized ([RFC 9980](https://www.rfc-editor.org/rfc/rfc9980.html)); implementations rolling out | |
| S/MIME / CMS | 🟡 ML-KEM, ML-DSA, SLH-DSA and composite in CMS standardized; CA/B Forum ballot SMC013 | [RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html), [RFC 9882](https://www.rfc-editor.org/rfc/rfc9882.html) |
| JOSE / COSE (JWT) | 🟡 ML-DSA standardized ([RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html)) | |
| DNSSEC | 🟡 Experimental; Cloudflare 1.1.1.1 validates ML-DSA-44 | [Cloudflare](https://blog.cloudflare.com/post-quantum-dnssec-1111/) |
| Web PKI (public certificates) | 🔜 Merkle Tree Certificates: public bootstrap Q1 2027, Chrome Quantum-resistant Root Store Q3 2027 | [Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/), [Let's Encrypt](https://letsencrypt.org/2026/06/03/pq-certs.html) |
| WebAuthn / passkeys | 🔜 ML-DSA for WebAuthn (draft) | [Draft](https://datatracker.ietf.org/doc/draft-vitap-ml-dsa-webauthn) |

## Cloud and CDN
| Provider | Highlights | Source |
|---|---|---|
| Cloudflare | PQ by default to visitors and origins; PQ authentication to origins; Zero Trust / SASE and IPsec; Workers ML-KEM and ML-DSA; PQ DNSSEC; Geo Key Manager; fully post-quantum target moved from 2029 to **2027** (Dec 3, 2026) | [Roadmap](https://blog.cloudflare.com/post-quantum-roadmap/), [Dec 3 update](https://blog.cloudflare.com/pq-is-still-safe/), [Workers](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/) |
| AWS | KMS supports ML-KEM (Oct 2026) and ML-DSA; hybrid PQ TLS on a growing set of service endpoints (s2n-tls); AWS-LC | [KMS ML-KEM](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/), [Migration plan](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/) |
| Google Cloud | PQC roadmap; quantum-safe signatures in Cloud KMS | [Roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap/) |
| Microsoft Azure | App Service and Functions TLS readiness for PQC; Windows and SymCrypt PQC | [App Service](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) |
| Kubernetes | Go-based components get PQ TLS by default with recent Go | [Kubernetes blog](https://kubernetes.io/blog/2025/07/18/pqc-in-k8s/) |

## Check it yourself
```bash
# Does a server negotiate hybrid PQ key exchange? (needs OpenSSL 3.5+)
openssl s_client -connect example.com:443 -groups X25519MLKEM768 </dev/null 2>/dev/null | grep -i "group"

# Which PQ key exchanges does your SSH client support?
ssh -Q kex | grep -Ei "mlkem|sntrup"

# curl built against OpenSSL 3.5+
curl -sv --curves X25519MLKEM768 https://example.com -o /dev/null 2>&1 | grep -i "SSL connection"
```
In Chrome, open DevTools → **Privacy and security** (Security) panel: the connection shows `X25519MLKEM768` when PQ key exchange is used.
