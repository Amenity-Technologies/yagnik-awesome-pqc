# PQC Migration Checklist for Engineering Teams

A practical, phased playbook for moving systems to post-quantum cryptography. It distils the guidance from NIST, NCSC, CISA/NSA, the EU roadmap, the [PQC Migration Handbook](https://english.aivd.nl/documents/2024/12/3/the-pqc-migration-handbook) and the published experience of [Meta](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/), [Cloudflare](https://blog.cloudflare.com/post-quantum-roadmap/), [Google](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap/) and [AWS](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/).

> Last reviewed: **Dec 4, 2026**. Back to the [main list](../README.md).

---

## Phase 0: Governance (weeks)
- [ ] Name an **owner** for the PQC migration and a cross-team working group (security, platform, PKI, procurement, product).
- [ ] Choose your **target deadlines** from the [jurisdictions you operate in](migration-deadlines.md). The common baseline: high-priority systems by **2030**, everything by **2035**.
- [ ] Get budget and executive support. Cite [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (deprecated after 2030, disallowed after 2035) and the [NSA Dec 2026 advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF).
- [ ] Add PQC requirements to **procurement**. Use [ASD/CISA/NSA's vendor questions](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors).

## Phase 1: Discover and inventory (1–6 months)
- [ ] Build a **cryptographic inventory**: where you use RSA, ECDH, ECDSA, EdDSA and DH, in which protocols, libraries, keys and certificates, and in which products.
- [ ] Generate a **CBOM** (cryptographic bill of materials) in [CycloneDX](https://cyclonedx.org/capabilities/cbom/) format with [CBOMkit](https://github.com/PQCA/cbomkit) or [Sonar Cryptography](https://github.com/PQCA/sonar-cryptography).
- [ ] Scan **network traffic and endpoints**: TLS versions and groups, SSH key exchange, VPN configs. Include internal service-to-service traffic.
- [ ] List **certificates and PKIs** (public and private CAs, mTLS, code signing, document signing) and **HSMs and KMS keys**.
- [ ] List **third-party and embedded dependencies**: SaaS, firmware, IoT, hardware with long lifetimes.
- [ ] Follow [CISA's strategy for automated discovery](https://www.cisa.gov/sites/default/files/2024-09/Strategy-for-Migrating-to-Automated-PQC-Discovery-and-Inventory-Tools.pdf) and [NIST SP 1800-38B](https://www.nccoe.nist.gov/sites/default/files/2023-12/pqc-migration-nist-sp-1800-38b-preliminary-draft.pdf).

## Phase 2: Prioritize
- [ ] For each data flow, estimate **x** (how long the data must stay secret) and **y** (how long migration will take). If x + y exceeds your estimate of time to a CRQC, the flow is urgent (Mosca's inequality).
- [ ] Rank **confidentiality first** (harvest-now-decrypt-later): key exchange in TLS, VPN, SSH and messaging, and encryption of long-lived data.
- [ ] Rank **authentication second**, but start early: PKI, firmware signing and identity systems take years.
- [ ] Flag systems that **can't be upgraded** and plan isolation, compensating controls or replacement. The [NSA advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) covers triage.

## Phase 3: Quick wins: turn on hybrid key exchange (now)
- [ ] Upgrade to **OpenSSL 3.5+**, BoringSSL or AWS-LC, **Go 1.24+**, **JDK 27**, **.NET 10**, or Apple OS 26+ networking APIs.
- [ ] Enable **`X25519MLKEM768`** on public endpoints, load balancers, API gateways and CDNs.
  ```nginx
  # nginx built with OpenSSL 3.5+
  ssl_protocols TLSv1.3 TLSv1.2;
  ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
  ```
  ```bash
  # Java 27: X25519MLKEM768 is preferred by default; to set it explicitly:
  java -Djdk.tls.namedGroups=X25519MLKEM768,x25519,secp256r1 -jar app.jar
  ```
- [ ] Enable PQ key exchange for **internal traffic** too (service mesh, mTLS, databases, message queues).
- [ ] Upgrade **OpenSSH to 10.x** (`mlkem768x25519-sha256` by default) on servers and bastions.
- [ ] Enable PQ for **VPNs and IPsec** (RFC 9370 additional key exchange with ML-KEM) where your vendor supports it.
- [ ] Use **ML-KEM in KMS and envelope encryption** where available (for example AWS KMS).

## Phase 4: Test for breakage
- [ ] **Large ClientHello:** a hybrid key share pushes the ClientHello past one packet (~1.2 KB for the share alone). Test middleboxes, firewalls, IDS/IPS and old servers. See [tldr.fail](https://tldr.fail/).
- [ ] **HelloRetryRequest:** clients that predict the wrong group pay an extra round trip. Consider [key share prediction](https://datatracker.ietf.org/doc/draft-ietf-tls-key-share-prediction).
- [ ] **Performance:** ML-KEM is fast; measure handshake latency and bandwidth on mobile and constrained links.
- [ ] **Compliance:** for FIPS environments, use FIPS 140-3 validated modules and FIPS-approved groups (`SecP256r1MLKEM768`, `SecP384r1MLKEM1024`, or `X25519MLKEM768` where policy allows).

## Phase 5: Build crypto-agility
- [ ] Put cryptography behind **central libraries and configuration**, not hard-coded algorithms. See [NIST CSWP 39](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final).
- [ ] Make algorithm choices **negotiable and versioned** in your protocols and data formats; leave room for larger keys and signatures in schemas, databases, headers and packets.
- [ ] Be ready to **swap algorithms quickly**. The Nov 2026 Anthropic lattice results are a reminder that confidence in an algorithm can change; keep hybrid and higher-security options ready.

## Phase 6: Post-quantum authentication and PKI (2026–2030)
- [ ] **Private PKI pilot:** issue ML-DSA or composite ML-DSA certificates ([RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html), [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073.html)) for internal mTLS. Measure handshake sizes and client compatibility. See [Microsoft's guidance](https://www.microsoft.com/en-us/security/blog/2026/10/08/post-quantum-authentication-why-organizations-should-start-testing-certificate-ecosystems-now/).
- [ ] **HSM readiness:** confirm your HSMs and KMS support ML-DSA, ML-KEM and SLH-DSA (and LMS/XMSS with state management for firmware).
- [ ] **Code and firmware signing:** plan ML-DSA, SLH-DSA or LMS/XMSS signing for boot chains. CNSA 2.0 expects *exclusive* use by **2030**.
- [ ] **Public Web PKI:** follow [Merkle Tree Certificates](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) and Chrome's 2027 plan; nothing to deploy publicly yet.
- [ ] **Tokens and identity:** plan for ML-DSA in JOSE/COSE ([RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html)), SAML/OIDC signing and WebAuthn.

## Phase 7: Monitor and retire
- [ ] Add **continuous monitoring** of negotiated algorithms, and alert on new quantum-vulnerable usage.
- [ ] Turn off quantum-vulnerable-only modes on the timelines in [migration-deadlines.md](migration-deadlines.md).
- [ ] Re-check this list and the [latest advancements](latest-advancements.md) at least quarterly.

---

## Common pitfalls
- **Rolling your own implementation.** Use well-reviewed libraries ([libcrux](https://github.com/cryspen/libcrux), [mlkem-native](https://github.com/pq-code-package/mlkem-native), AWS-LC, BoringSSL, OpenSSL, Go stdlib). Implementation bugs are a real risk; see [*Exploiting ML-DSA bugs*](https://cr.yp.to/papers/mldsa-20260601.pdf).
- **Using liboqs in production.** It is meant for prototyping and research; prefer standardized algorithms from production libraries.
- **Deploying non-standard candidates.** Round 3 signature candidates are not standards; HAWK was broken and withdrawn in 2026.
- **Reusing state in LMS/XMSS.** Reusing one-time-key state is catastrophic; read [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033.html).
- **Forgetting symmetric crypto and hashes.** Use AES-256 and SHA-384+ where CNSA 2.0 applies.
- **Treating QKD as a substitute.** NSA and most agencies [recommend PQC over QKD](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616320/quantum-cryptographic-solutions-are-limited-compared-to-post-quantum-algorithms/).
