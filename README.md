# MA-500 Thesis

**Client-Side Zero-Knowledge Proofs for Privacy-Preserving IoT Systems**

BS-MS Thesis, Department of Mathematics, IIT Roorkee
Ashish Kumar (21323011) · Supervisor: Prof. A. Swaminathan

## What this is about

This thesis explores moving zero-knowledge proof generation from remote servers directly onto resource-constrained devices (think Raspberry Pi, mobile phones). The core idea: a device should be able to prove it computed something correctly without revealing its private data, and it should be able to do this locally without trusting any server.

Most of my work went into contributing to [ProveKit](https://github.com/worldfnd/provekit), an open-source ZK proving toolkit built by the Worldcoin Foundation. ProveKit uses WHIR (a polynomial commitment scheme with transparent setup and fast verification) along with Noir as the circuit DSL. I also worked on zkPassport-style identity verification as a concrete use case — proving you're above 18 using your passport's cryptographic chain of trust, without revealing anything else.

## Contributions to ProveKit

13 merged PRs + 1 open. Here's the full list:

### Core

- [#215](https://github.com/worldfnd/provekit/pull/215) — **Public inputs support.** This was the main contribution. WHIR supports weighted openings of committed vectors, and I implemented support for public witness openings using a geometric weight vector. This lets you batch multiple basis-vector openings into a single aggregated proof via Fiat-Shamir challenges.
- [#316](https://github.com/worldfnd/provekit/pull/316) — **Bind public inputs to Fiat-Shamir transcript** (open). Prevents malleability attacks where a prover could reuse proofs across different public input sets.
- [#206](https://github.com/worldfnd/provekit/pull/206) — **Recursive verifier improvements.** Enhanced the Gnark recursive verification pipeline for proof composability.
- [#139](https://github.com/worldfnd/provekit/pull/139) — **Replace mock transcript with domain-separated witness RNG.**

### Optimization

- [#273](https://github.com/worldfnd/provekit/pull/273) — **Reduce artifact size.** Made `.pkp`/`.pkv` key files smaller for faster mobile deployment.
- [#279](https://github.com/worldfnd/provekit/pull/279) — **Witness split sanity check.** Fixed a bug in the `prepare` step.

### Infrastructure & CI/CD

- [#154](https://github.com/worldfnd/provekit/pull/154) — Dockerize gnark-whir with server integration.
- [#303](https://github.com/worldfnd/provekit/pull/303) — Fix verification failure on linux-aarch64.
- [#256](https://github.com/worldfnd/provekit/pull/256) — Fix e2e native verification.
- [#290](https://github.com/worldfnd/provekit/pull/290) — Add `show-inputs` CLI command.
- [#175](https://github.com/worldfnd/provekit/pull/175) — Fix gnark verifier CI.
- [#200](https://github.com/worldfnd/provekit/pull/200) — Automate bench file creation.
- [#242](https://github.com/worldfnd/provekit/pull/242) — Fix circuit_keys CI.
- [#255](https://github.com/worldfnd/provekit/pull/255) — Remove keys dependency from CI.
- [#315](https://github.com/worldfnd/provekit/pull/315) — Update nightly in CI, revert to opt level 3.

## Poster

The thesis poster covers the full pipeline: background on ZKPs and R1CS, comparison of proof systems (Groth16, PLONK, STARKs, Bulletproofs, WHIR), ProveKit's architecture, my contributions, and zkPassport identity verification as an application.

Build with:
```bash
cd Thesis_Presentation && tectonic main.tex
```

Requires [tectonic](https://tectonic-typesetting.github.io/) and Raleway + Lato fonts.

## References

1. G. Arnon, A. Chiesa, G. Fenzi, E. Yogev — *WHIR: Reed-Solomon Proximity Testing with Super-Fast Verification*, ePrint 2024/1586.
2. J. Thaler — *Proofs, Arguments, and Zero-Knowledge*, Johns Hopkins University Press, 2024.
3. J. Groth — *On the Size of Pairing-Based Non-Interactive Arguments*, EUROCRYPT 2016.
