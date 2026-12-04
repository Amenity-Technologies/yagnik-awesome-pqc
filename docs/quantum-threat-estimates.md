# Quantum Threat Estimates

How many qubits would it take to break today's public-key cryptography, and how has that number changed? These are **resource estimates**: projections of what a future fault-tolerant machine would need. No quantum computer today comes close.

> Last reviewed: **Dec 4, 2026**. Back to the [main list](../README.md).

## Breaking RSA-2048: estimates over time

| Year | Estimate | Physical qubits | Runtime | Key assumptions | Source |
|---|---|---|---|---|---|
| 2012 | Fowler et al. | ~1 billion | ~1 day | Surface code | [arXiv:1208.0928](https://arxiv.org/abs/1208.0928) |
| 2019 | Gidney & Ekerå | **20 million** | ~8 hours | Surface code, 0.1% error, 1 µs cycle | [arXiv:1905.09749](https://arxiv.org/abs/1905.09749) |
| May 2025 | Gidney | **< 1 million** | < 1 week | Surface code, 0.1% error, 1 µs cycle, nearest-neighbour grid | [arXiv:2505.15917](https://arxiv.org/abs/2505.15917) |
| Feb 2026 | Iceberg Quantum: *Pinnacle* | **< 100,000** | (see paper) | Quantum LDPC codes, 0.1% error, 1 µs cycle, 10 µs reaction time | [arXiv:2602.11457](https://arxiv.org/abs/2602.11457) |
| Mar 2026 | Reconfigurable atomic qubits | ~10,000 (Shor's algorithm) | (see paper) | Neutral-atom architecture | [arXiv:2603.28627](https://arxiv.org/abs/2603.28627) |
| Sep 2026 | Pinnacle, fixed degree-8 connectivity | ~120,000 | ~1 month | Superconducting hardware | [arXiv:2609.21249](https://arxiv.org/abs/2609.21249) |
| Oct 2026 | Alice & Bob | **22,593 cat qubits** | ~3.1 days | LDPC-cat codes, redesigned adder | [The Quantum Insider](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/) |

**Trend:** in seven years the estimate fell by roughly **three orders of magnitude**, from 20 million to tens of thousands of physical qubits. The gains come from better algorithms and error-correcting codes, not only better hardware. Expect further drops.

**Caveats:** the newest estimates assume hardware properties (error rates, connectivity, fast decoding at scale) that have not been shown together on large machines. Experts disagree on how realistic some of them are. Treat each number as a lower bound on what a future machine would need, not a forecast of when it will exist.

## Breaking elliptic-curve cryptography (ECC)
ECC (ECDH, ECDSA, EdDSA) is generally considered **easier** for a quantum computer to break than RSA at comparable classical security, because the keys are much smaller.

| Year | Work | Notes |
|---|---|---|
| 2020 | Häner, Jaques, Naehrig, Roetteler, Soeken: improved quantum circuits for elliptic-curve discrete logarithms | [arXiv:2001.09580](https://arxiv.org/abs/2001.09580) |
| 2023 | Litinski: how to compute a 256-bit elliptic-curve private key with only 50 million Toffoli gates | [arXiv:2306.08585](https://arxiv.org/abs/2306.08585) |
| Mar 2026 | Google Quantum AI: resource estimates and mitigations for elliptic-curve cryptocurrencies | [Whitepaper](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) |

## Hardware milestones
| Date | Milestone | Source |
|---|---|---|
| Dec 2024 | Google *Willow*: quantum error correction below threshold (logical error falls as the code grows) | [Google](https://blog.google/technology/research/google-willow-quantum-chip/) |
| Jun 2025 | IBM roadmap to *Starling*, a large-scale fault-tolerant computer (~200 logical qubits) by 2029 | [IBM](https://www.ibm.com/quantum/blog/large-scale-ftqc) |

## Expert surveys
- [Quantum Threat Timeline Report](https://globalriskinstitute.org/publication/2024-quantum-threat-timeline-report/) - Global Risk Institute's annual survey of experts on when a CRQC may arrive.

## Cryptanalysis of the new PQC algorithms
Quantum computers aren't the only risk. Classical and quantum cryptanalysis of the PQC algorithms keeps improving:

| Date | Result | Impact | Source |
|---|---|---|---|
| Nov 30, 2026 | **Anthropic: galactic quasi-polynomial quantum algorithms for integral and module lattices** (found by an internal research Claude model, formalized in Lean 4) | Asymptotic quantum speed-up for search Module-LWE; **not practical** for ML-KEM or ML-DSA parameters. Lowers long-term confidence in structured lattices; three companion papers raise confidence in unstructured lattices. CIRG: keep migrating, use hybrids and crypto-agility. | [Papers](https://github.com/anthropics/formal-math/tree/main/lattices), [Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/), [IBM](https://research.ibm.com/blog/anthropic-pqc-security) |
| Jul 28, 2026 | Key-recovery attack on HAWK (NIST Round 3 candidate) | HAWK withdrawn Jul 29, 2026; specific to HAWK | [Anthropic](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) |
| Jun 22, 2026 | *Exploiting ML-DSA bugs* | Implementation pitfalls, not a break of the scheme | [D. J. Bernstein](https://cr.yp.to/papers/mldsa-20260601.pdf) |
| 2022 | SIKE/SIDH broken (classical, single core, about an hour for the smallest parameters) | Isogeny KEM eliminated from NIST Round 4 | [Castryck & Decru](https://eprint.iacr.org/2022/975) |
| 2022 | Rainbow broken (classical, a weekend on a laptop) | Multivariate finalist eliminated | [Beullens](https://eprint.iacr.org/2022/214) |

**Lesson:** use **hybrids** during the transition, build **crypto-agility** in so you can swap algorithms, and prefer **higher security levels** where the cost is acceptable.
