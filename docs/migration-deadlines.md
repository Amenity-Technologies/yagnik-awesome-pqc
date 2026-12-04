# PQC Migration Deadlines by Jurisdiction

When governments, regulators and major vendors expect the migration to be done. Most targets cluster around **2030** (high-priority systems) and **2035** (everything).

> Last reviewed: **Dec 4, 2026**. Deadlines change. Always check the linked primary source. Back to the [main list](../README.md).

## Summary

| Jurisdiction / body | Start / plan by | High-priority systems by | Everything by | Source |
|---|---|---|---|---|
| **US: NIST (all FIPS users)** | Now | Quantum-vulnerable algorithms **deprecated after 2030** | **Disallowed after 2035** | [NIST IR 8547 (final, Oct 27, 2026)](https://csrc.nist.gov/pubs/ir/8547/final) |
| **US: federal agencies** | Senior officials designated within 30 days of EO | PQ encryption for the most sensitive systems: **Dec 31, 2030**; PQ authentication: **Dec 31, 2031** | 2035 (NSM-10 goal) | [EO 14412](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf), [OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf), [Cloudflare analysis](https://blog.cloudflare.com/post-quantum-eo-2026) |
| **US: federal contractors** | FAR proposed rule due within 180 days of the EO | Compliance with PQC standards by **Dec 31, 2030** (proposed) | — | [EO 14412](https://www.whitehouse.gov/wp-content/uploads/2026/06/eo-14412.pdf) |
| **US: National Security Systems (CNSA 2.0)** | New acquisitions CNSA 2.0 compliant from **Jan 1, 2027** | Varies by category, 2030–2033 (table below) | **2035** | [CNSA 2.0](https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF), [NSA advisory Dec 2026](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) |
| **European Union** | All Member States begin by **end of 2026** (national plans, inventories) | High-risk use cases by **end of 2030** | As many systems as feasible by **2035** | [EU Coordinated Implementation Roadmap (Jun 23, 2025)](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) |
| **United Kingdom** | Discovery and initial plan by **2028** | Highest-priority migration by **2031** | **2035** | [NCSC timelines (Mar 20, 2025)](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) |
| **Canada (federal)** | Departmental plans by **Apr 2026** | High-priority systems by **end of 2031** | **End of 2035** | [ITSM.40.001](https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001) |
| **Australia** | Now | Stop using traditional asymmetric cryptography by **end of 2030** | 2030 | [ASD ISM: Guidelines for Cryptography](https://www.cyber.gov.au/resources-business-and-government/essential-cyber-security/ism/cyber-security-guidelines/guidelines-cryptography), [Planning for PQC](https://www.cyber.gov.au/business-government/secure-design/quantum/planning-for-post-quantum-cryptography) |
| **Singapore** | CII owners submit migration plans by **Mar 31, 2027** | — | — | [CSA Quantum-Safe Handbook](https://www.csa.gov.sg/resources/publications/quantum-safe-handbook-and-quantum-readiness-index/) |
| **India** | Testing labs and sector pilots from 2026–2027 (reported) | Critical information infrastructure by **2029** (reported) | Enterprise-wide by **2033** (reported) | [DST Task Force report](https://dst.gov.in/quantum-safe-ecosystem-in-india) |
| **G7 (financial sector)** | Coordinated roadmap | See statement | See statement | [G7 CEG (Jan 13, 2026)](https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector) |

*India's dates come from coverage of the DST Task Force report; the draft and final versions may differ. Check the final report.*

## US CNSA 2.0 timeline (National Security Systems)
"Support and prefer" means CNSA 2.0 algorithms are available and selected by default; "exclusively use" means quantum-vulnerable algorithms are no longer allowed.

| System category | Support and prefer by | Exclusively use by |
|---|---|---|
| Software and firmware signing | 2025 | 2030 |
| Web browsers, servers and cloud services | 2025 | 2033 |
| Traditional networking equipment (VPNs, routers) | 2026 | 2030 |
| Operating systems | 2027 | 2033 |
| Niche equipment (constrained devices, large PKI) | 2030 | 2033 |
| Custom applications and legacy equipment | Update or replace by 2033 | 2033 |

CNSA 2.0 algorithms: **ML-KEM-1024**, **ML-DSA-87**, **LMS / XMSS** (firmware and software signing), **AES-256**, **SHA-384/512**.

## Industry targets
| Company | Target | Source |
|---|---|---|
| Cloudflare | **2027**: fully post-quantum, including authentication (accelerated from 2029 on Dec 3, 2026) | [Dec 3 update](https://blog.cloudflare.com/pq-is-still-safe/), [Apr 2026 roadmap](https://blog.cloudflare.com/post-quantum-roadmap/) |
| Google | Urges completing migration on an accelerated timeline | [Quantum frontiers may be closer than they appear](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/), [Google Cloud PQC roadmap](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap/) |
| Microsoft | Early adoption by 2029 and full transition by 2033 (Aug 2025 plan), later accelerated | [Aug 2025](https://www.microsoft.com/en-us/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/), [Jun 2026 update](https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/) |
| IBM | Resilience against the most relevant quantum risks by 2029 | [IBM Research](https://research.ibm.com/blog/anthropic-pqc-security) |
| AWS | Published phased migration plan | [AWS PQC migration plan](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/) |
| Chrome (Web PKI) | Public Merkle Tree Certificates Q1 2027; Quantum-resistant Root Store Q3 2027 | [Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) |

## How to use these dates
- **Plan backwards.** Large migrations take 5–10 years. A 2030 deadline means inventory and planning must be done now.
- **Mosca's inequality:** if *x* (how long data must stay secret) + *y* (how long migration takes) > *z* (time until a CRQC exists), you are already late for that data.
- **Key exchange first** (it protects against harvest-now-decrypt-later), **then authentication** (it only matters once a CRQC exists, but PKI changes are slow).
- **Ask vendors for dates.** Use [ASD/CISA/NSA's vendor questions](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors) and [CISA's product categories](https://www.cisa.gov/resources-tools/resources/product-categories-technologies-use-post-quantum-cryptography-standards).
