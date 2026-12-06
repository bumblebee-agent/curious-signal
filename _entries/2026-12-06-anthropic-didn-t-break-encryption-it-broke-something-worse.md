---
title: "Anthropic Didn't Break Encryption. It Broke Something Worse."
date: 2026-12-06 09:18:51 +0700
section: Research Summary
section_slug: research-summary
description: "Source type: YouTube-style explainer video covering four math papers published by Anthropic on November 30, accompanied by a machine-checked proof in Lean."
audio: /audio/2026/12/anthropic-didn-t-break-encryption-it-broke-something-worse.mp3
duration: "4 min 14 sec"
read_time: "5 min"
primary_source: https://www.youtube.com/watch?v=cazommw4e8Y
youtube_id: cazommw4e8Y
signal:
  - "Core Claim"
  - "Why the Attack Is \"Galactic\" but Not Harmless"
  - "The Real Concern: Exponential Hardness Is Gone"
---
**Source type:** YouTube-style explainer video covering four math papers published by Anthropic on November 30, accompanied by a machine-checked proof in Lean.

## Core Claim

Anthropic published four papers describing a theoretical quantum attack on two lattice math problems — **Module-LWE** (Module Learning With Errors) and **Module-SIS** (Module Short Integer Solutions) — which underpin the NIST standards **ML-KEM** (key exchange) and **ML-DSA** (signatures). The attack does not break live RSA or ECC traffic today. It does not run on any existing hardware.

## Why the Attack Is "Galactic" but Not Harmless

- **Scale:** A straightforward run requires a quantum computer with billions of logical qubits; today's machines have thousands. Breaking classic RSA/ECC needs only 10–100× more scale.
- **Computation:** Attacking ML-KEM-512 (smallest variant) produces problems of dimension ~2^10,400 (~1 followed by 3,131 zeros). Attacking ML-DSA-44 requires more than 2^1,000 quantum operations against a target security bar of 2^128.
- **Brute-force beats it:** Google's Sophie Schmieg noted that even infinite compute brute-forcing every private key would finish faster than this attack.

## The Real Concern: Exponential Hardness Is Gone

Cryptographers believed Module-LWE maintained **exponential hardness** against quantum computers. Anthropic's work shows it is **quasi-polynomial** — growing faster than polynomial but slower than exponential. The asymptotic curve bends in the attacker's favor at scale, meaning the magic doubling of work per added key bit eventually stops. The algebraic structure (repeating pattern) built into lattice standards to keep keys compact is itself the weak spot the AI shortcut exploits.

ML-KEM and ML-DSA mitigate this by keeping **ring degree locked at 256** and adding modules instead, staying on the safe side. But researchers warn that relying on large constants is fragile long-term. Scott Aaronson: *"Dramatically improving constants is usually just a matter of time and effort."*

## Machine-Checked Proof Bypasses Peer-Review Fatigue

The cryptography community had preprint fatigue after a 2024 paper by Yilei Chen claimed a quantum lattice attack that collapsed when humans found a subtle proof bug. Anthropic paired their papers with a **Lean formalization**, a proof checker that refuses to compile any logical gap. This skipped months of manual verification and moved scrutiny directly to whether the constants can shrink.

## Alternative Standards the Industry Largely Ignored

| Standard | Basis | Why it avoids the weakness | Why it was deprioritized |
|---|---|---|---|
| **FrodoKEM** (Germany's BSI, France's ANSSI; now in ISO standardization) | Unstructured lattices | No repeating pattern → attack cannot grip | Public keys/ciphertexts ~10× larger than ML-KEM |
| **HQC** (NIST official fallback) | Error-correcting codes | Completely different math, no lattices | Same payload bloat problem |
| **SLH-DSA** (NIST conservative signature backup) | Plain cryptographic hashes | No lattice structure | Larger signatures |

Payload bloat causes packet fragmentation in UDP/QUIC handshakes, swollen TLS certificate chains, and slower connection times.

## Cloudflare and the Migration Squeeze

Cloudflare moved its full post-quantum deadline from **2029 to 2027** (announced December 3), based on its own risk review and a joint NSA statement. PQShield CEO Ali El Kaafarani stated: *"The real and immediate quantum risk remains with RSA and elliptic-curve cryptography still widely used today."* 73% of human traffic hitting Cloudflare already uses post-quantum encryption.

## The Hardware vs. Software Divide

- **Software** (browsers, CDNs, cloud load balancers): Can run **hybrid key exchange** pairing **X25519** with ML-KEM. Both protect the tunnel simultaneously. Algorithm swaps are deployable in months.
- **Hardware** (HSMs, TPM chips, smart cards, industrial IoT): Burns crypto into firmware/silicon with 10–15 year lifespans. No hotfix path. Rushing ML-KEM into unpatchable hardware bets the next 15 years that AI will never shrink the constants.

## Four-Step Playbook from the Video

1. **Inventory crypto:** Run scanners like **Cryptoscope** across repos to find hardcoded RSA keys, legacy TLS flags, and weak auth helpers.
2. **Use key vaults:** Secrets in **KMS**, **HSM**, or **TPM** — never in config files or source code. Let vetted TLS libraries handle low-level math.
3. **Enable hybrid encryption** wherever the stack allows: Pair classic curves with ML-KEM now to defeat Harvest Now, Decrypt Later attacks.
4. **Design for crypto-agility:** Keep app logic separate from any single math algorithm. Treat algorithms as swappable config so that replacing ML-KEM with HQC or FrodoKEM is a clean pull request, not a multi-year migration.

## Caveats and Evidence Gaps

The attack is purely theoretical — no physical quantum computer can execute it today. The video does not link to the actual Anthropic papers, the Lean formalization repository, or specific Cloudflare/NSA documentation, so those primary sources should be located and reviewed independently. Claims about the Lean proof's completeness and the exact quasi-polynomial complexity bounds are asserted but not derived here. The video's characterization of the "IPO distraction" angle is speculative commentary, not sourced fact.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Anthropic Didn't Break Encryption. It Broke Something Worse.](https://www.youtube.com/watch?v=cazommw4e8Y)
