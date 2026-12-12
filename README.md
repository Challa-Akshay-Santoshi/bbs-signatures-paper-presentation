# Revisiting BBS Signatures

An academic presentation and study of the research paper *Revisiting BBS Signatures* by Stefano Tessaro and Chenzhi Zhu, published at EUROCRYPT 2023.

## Overview

This repository contains my presentation on the paper **Revisiting BBS Signatures**, which revisits the security and efficiency of Boneh-Boyen-Shacham (BBS) digital signatures.

The paper establishes the security of the original BBS signature scheme under the q-Strong Diffie-Hellman (q-SDH) assumption, addressing gaps in previous security proofs. It also provides a tighter security analysis in the Algebraic Group Model (AGM) and introduces more efficient zero-knowledge proofs of knowledge for BBS message-signature pairs.

The presentation focuses on understanding the underlying cryptographic assumptions, signature constructions, security arguments, and efficiency improvements proposed in the paper.

## Research Paper

**Title:** Revisiting BBS Signatures  
**Authors:** Stefano Tessaro and Chenzhi Zhu  
**Conference:** Advances in Cryptology – EUROCRYPT 2023  
**Pages:** 691–721  
**DOI:** [10.1007/978-3-031-30589-4_24](https://doi.org/10.1007/978-3-031-30589-4_24)  
**Full Paper:** [Cryptology ePrint Archive, Paper 2023/275](https://eprint.iacr.org/2023/275)

## Topics Covered

### 1. Cryptographic Foundations
- Bilinear groups and pairings.
- The q-Strong Diffie-Hellman (q-SDH) assumption.
- Its role in establishing the security of pairing-based signatures.

### 2. BBS+ Signature Construction
- Structure and operation of BBS+ signatures.
- Security under the q-SDH assumption.
- Comparison between BBS+ and the original BBS construction.

### 3. BBS Signatures
- Setup, key generation, signing, and verification algorithms.
- Removing the additional randomization component present in BBS+.
- Understanding the security implications of shorter signatures.

### 4. Security Analysis
- Strong unforgeability of BBS signatures.
- Standard-model security reduction under the q-SDH assumption.
- Use of the polynomial remainder theorem in the security argument.

### 5. Tight Security Bounds in the Algebraic Group Model
- Motivation for the Algebraic Group Model.
- Algebraic adversaries and their representations.
- Understanding the tighter security analysis and its proof intuition.

### 6. Efficient Zero-Knowledge Proofs
- Proofs of knowledge of BBS message-signature pairs.
- Partial disclosure of message attributes.
- Improvements in proof size and computational efficiency.

## Presentation

The presentation is organized around the construction and security analysis of BBS signatures, highlighting the mathematical foundations and the main proof techniques.

**Presentation slides:** [`bbs-signatures-presentation.pdf`](./bbs-signatures-presentation.pdf)

## Key Takeaways

- Under the q-SDH assumption, the original BBS signature scheme achieves strong unforgeability guarantees comparable to BBS+.
- BBS signatures eliminate an additional signature component while retaining provable security.
- The Algebraic Group Model provides a tighter security analysis and motivates further efficiency improvements.
- More efficient zero-knowledge proofs can reduce communication and computational costs while supporting selective disclosure.

## Scope of This Work

This repository documents my academic study and presentation of the published research. It contains the presentation slides and the corresponding research reference. It is not an independent implementation or a claim of original research results.

## References

Tessaro, S., & Zhu, C. (2023). *Revisiting BBS Signatures*. Advances in Cryptology – EUROCRYPT 2023, Lecture Notes in Computer Science, Volume 14008, pp. 691–721.

[DOI](https://doi.org/10.1007/978-3-031-30589-4_24) | [IACR ePrint](https://eprint.iacr.org/2023/275)
