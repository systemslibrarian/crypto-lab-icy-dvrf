# crypto-lab-icy-dvrf

## What It Is

A browser-based educational demo of a **t-of-n distributed verifiable random function (DVRF)**
inspired by **Icy-DVRF** (Ağırtaş, Özer, Saygı, Yayla, [eprint 2026/969](https://eprint.iacr.org/2026/969)):
partial VRF evaluations proven with **Chaum–Pedersen DLEQ proofs** under one shared Fiat–Shamir
challenge, with **FROST-style preprocessed nonce commitments** so the online phase is two broadcast
rounds and the aggregated proof is **constant-size** — 128 bytes in this suite’s binary encoding for every supported committee size (2–7). The export reports the UTF-8 length of the complete JSON envelope separately.
This is the demo's *own instantiation* over ristretto255, not a conformant implementation of the
paper; equivalence has not been established, and every hashed byte, encoding, and deliberate
deviation is documented in [docs/CONSTRUCTION.md](docs/CONSTRUCTION.md) and pinned by frozen
transcript vectors in CI.

The security story it teaches, as four **separate** properties: *unpredictability* (an intended threshold property; the teaching dealer retains the secret and can compute β before evaluation), *fixed-input uniqueness* (for one group key and one message, no other β
can ever verify — so no t−1 coalition can steer the value), *public verifiability* (anyone checks
two DLEQ equations and the output hash using the group key, message, output and proof), and *liveness* — the one property cheaters can
attack: a coalition can learn β and then censor its publication (selective abort), which is why real
beacons must keep the message fixed on retry.

Everything cryptographic runs live in the page over **ristretto255** ([RFC 9496](https://www.rfc-editor.org/rfc/rfc9496)),
with the group arithmetic from [@noble/curves](https://github.com/paulmillr/noble-curves) pinned to the
RFC's known-answer vectors, and the protocol layer (Shamir, binding factors, DLEQ, aggregation,
envelope) hand-rolled in small, tested TypeScript modules. **Not production crypto** — a teaching
demo: one browser tab plays every party, a trusted dealer stands in for a DKG, and nothing is
constant-time.

## Exhibits

1. **Key ceremony** — deal a fresh secret into n Shamir shares with threshold t (n ≤ 7); see the group
   key PK and each party's verification share. The trusted dealer is labelled as the demo
   simplification it is, and changing the sliders afterwards flags the ceremony as stale instead of
   silently lying.
2. **Offline preprocessing** — each party publishes one-time nonce commitments (Dᵢ, Eᵢ) *before any
   message exists*, in numbered batches with a visible **queued → spent** lifecycle: a consumed batch
   stays on screen as evidence, so every binding factor and proof traces back to commitments you can
   still see.
3. **Two online rounds** — step the real evaluation: hash-to-curve, round 1 (partials Γᵢ = xᵢ·P plus
   input-base nonces), one shared challenge with Lagrange weights, round 2 (responses zᵢ), per-party
   DLEQ checks, aggregation to β = H(Γ). Upstream controls lock while a walk is on screen, so nothing
   visible can contradict the transcript. A **round ladder** alongside compares two one-round designs (DDH-DVRF checks the contributors’ proofs, while
   GLOW-DVRF verifies a compact result using pairings), interactive Chaum–Pedersen DVRFs (3 rounds),
   and the preprocessed 2-round path — the demo's central "aha".
4. **Public verification** — check the constant-size proof (Γ, R_B, R_P, z) with nothing but the group
   key: two DLEQ equations reported independently, plus β = H(Γ). A compute-both-sides table compares
   the threshold β byte-for-byte against the dealer's direct sk·P evaluation; a subset swap shows two
   committees producing the identical output; an **export** produces a canonical JSON proof envelope;
   and a **verifier workbench** — sharing no state with the other exhibits — strictly parses any
   pasted envelope (exact fields, canonical encodings, a group key other than the identity) before running the equations, so "anyone can
   check it" is demonstrated, not asserted.
5. **Break it yourself** — script a cast: corrupt a partial (fails the DLEQ *input* equation), swap a
   nonce after seeing the message (fails the *key* equation — the substitution can be attempted, it
   just can't verify against the precommitted slot), **withhold round 2** (learn β, then censor it —
   the selective-abort limit of "no bias"), or go absent (tolerated at ≥ t responders, refused below —
   fail closed, never "best effort"). Rerun with an honest threshold and watch the byte-identical β
   appear: cheating can delay or censor the beacon, never steer it.

## When to Use It

- To understand why "trust our random number" is fixable — how VRF proofs make randomness auditable.
- To see what FROST-style preprocessing actually buys: which round disappears, and why the pinned
  nonce commitment is also what defeats post-message nonce substitution.
- To learn the exact boundary of threshold "no bias": uniqueness (unbeatable) vs. liveness
  (attackable by selective abort) — and the retry rule that keeps beacons honest.
- **Do NOT use it** as a randomness beacon, as a reference implementation of eprint 2026/969, or as a
  source of key material — the dealer holds the whole secret and the code is optimized for
  inspectability, not side-channel resistance.

## Live Demo

**<https://systemslibrarian.github.io/crypto-lab-icy-dvrf/>**

Deal shares, publish a preprocessing batch, step the two online rounds for any message, export the
proof and verify it in the workbench (or another machine), then make parties cheat and watch the
math name them.

## What Can Go Wrong

- **Nonce reuse** — a preprocessed pair is one-time; the code hard-refuses a second spend (as FROST
  deployments must, or the key leaks).
- **Nonce substitution** — a party that picks a fresh nonce after seeing the message can still send
  it, but no substituted nonce can produce a proof that verifies against its published (Dᵢ, Eᵢ)
  commitment, and the key equation names the party.
- **Corrupt partials** — an invented Γᵢ breaks the input equation; the evaluation aborts with no
  output rather than emitting something unverifiable.
- **Selective abort** — after round 1, everyone (including a withholder) can compute β; refusing
  round 2 censors publication. No alternative β exists, but a surrounding beacon that changes the
  message or rolls a fresh candidate on retry converts censorship into bias — the retry rule matters.
  In a *mixed* cast, where someone also corrupts a partial, the round-1 aggregate contains a partial
  that verification rejects — so it is not an output at all. The exhibit scores that case against the
  partials that would actually have verified: if they still reach t it recomputes β over just those
  (Lagrange weights re-derived for that subset), and if they do not it says plainly that the cast
  determined nothing publishable, rather than presenting a poisoned aggregate as "the β the
  withholder knew".
- **Too few parties** — below t the protocol refuses outright. Cheaters plus absentees reaching
  n − t + 1 can *halt* the beacon (liveness), but can never bias a published output for a fixed
  message (safety).
- **Trusted dealer** — the demo's dealer momentarily knows everything; real systems must use a DKG so
  no one ever does.

## Real-World Usage

Distributed randomness beacons power validator and leader elections (Algorand-style sortition,
drand/League of Entropy), on-chain lotteries and gaming (Chainlink VRF is single-party VRF; DVRFs like
GLOW and DDH-DVRF decentralize the trust), and committee sampling in consensus protocols. Icy-DVRF's
stated contribution is FROST-style preprocessing that cuts DVRFwCP's added communication from O(n²t)
to O(t) while keeping proofs constant-size — at the cost, its abstract says, of one extra *off-chain*
round relative to DDH-DVRF and GLOW-DVRF. (Its on-chain verifier is not pairing-free: the paper
benchmarks 88,803 gas on Sepolia using the EIP-2537 BLS12-381 precompiles, 43% below the pairing-based
constructions it compares against.) The constant proof size and the low online round count are the
properties this demo makes visible; the gas and curve figures are the paper's, not this demo's.

## How to Run Locally

```bash
npm ci
npm run dev        # dev server
npm test           # Vitest suite, including RFC 9496 and frozen transcript vectors
npm run build      # typecheck + production build
npm run test:a11y  # Playwright: axe WCAG 2.1 A/AA gate (both themes) + UI regression suite (build first)
```

Requires Node ≥ 22 (declared in `engines`).

## Build & Verify

- **Unit tests** (Vitest, colocated in `src/`): Shamir round-trips and Lagrange identities, DLEQ
  accept/reject per equation, full-protocol tests (threshold output ≡ direct evaluation, subset
  independence, tamper rejection for every proof component, cheater blame, selective abort with
  learned-output equality, nonce single-use, zero-scalar rejection, below-threshold refusal, 2-of-2
  through 4-of-7 shapes), and strict envelope parsing (tamper/malformed/non-canonical rejection with
  the field named).
- **52 spec KATs** from RFC 9496 in `src/dvrf/rfc9496.test.ts`: 16 generator multiples, 29 invalid
  encodings rejected, 7 element-derivation vectors.
- **Frozen transcript vectors** (`src/dvrf/golden.test.ts`): a deterministic 3-of-5 evaluation's
  every value — dealer key, challenge, β, proof, byte-exact envelope — pinned so no hashed byte of
  the construction can change silently. Construction map: [docs/CONSTRUCTION.md](docs/CONSTRUCTION.md).
- **8 UI regression tests** (`e2e/ui.spec.ts`): control locking during walks, spent-batch
  traceability, stale-settings flagging, effective-cast honesty, fail-closed refusal, selective-abort
  equality, cross-context envelope verification with tamper rejection, and no horizontal overflow at
  390/320 px in the longest completed states.
- **Accessibility gate**: `e2e/a11y.spec.ts` drives every exhibit into its post-interaction state
  (including workbench, selective-abort, and abort/blame paths) and asserts **zero axe-core WCAG 2.1
  A/AA violations in both themes** against the production build; the Pages deploy is blocked if it
  fails.

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Icy-DVRF construction.** Ahmet Ramazan Agirtas, Arda Bugra Ozer, Zulfukar Saygi, Oguz Yayla. Icy-DVRF: A Distributed Verifiable Random Function Based on FROST Signatures. IEEE Access 14, 2026, pp. 105882-105909. [doi:10.1109/ACCESS.2026.3712805](https://doi.org/10.1109/ACCESS.2026.3712805). The published journal edition associated with report 2026/969. The lab documents its own ristretto255 instantiation separately.
- **Distributed VRFs, DDH-DVRF and GLOW-DVRF.** David Galindo, Jia Liu, Mihai Ordean, Jin-Mann Wong. Fully Distributed Verifiable Random Functions and their Application to Decentralised Random Beacons. 2021 IEEE European Symposium on Security and Privacy (EuroS&P), pp. 88–102, 2021. [doi:10.1109/eurosp51992.2021.00017](https://doi.org/10.1109/eurosp51992.2021.00017). Defines distributed VRFs and decentralised random beacons with their robustness and pseudorandomness properties, and introduces DDH-DVRF and GLOW-DVRF, the two one-round designs on the round ladder of Exhibit 3.
- **Ristretto255 group and encoding.** H. de Valence, J. Grigg, M. Hamburg, I. Lovecruft, G. Tankersley, F. Valsorda. The ristretto255 and decaf448 Groups. RFC 9496, RFC Editor, 2023. [doi:10.17487/RFC9496](https://doi.org/10.17487/RFC9496). Defining specification for the concrete prime-order group used by the lab.
- **The original FROST construction.** Chelsea Komlo, Ian Goldberg. FROST: Flexible Round-Optimized Schnorr Threshold Signatures. Selected Areas in Cryptography — SAC 2020, LNCS 12804, pp. 34–65, 2021. [doi:10.1007/978-3-030-81652-0_2](https://doi.org/10.1007/978-3-030-81652-0_2). Original FROST source for the preprocessed nonce-commitment and two-round threshold protocol lineage. Icy-DVRF is a distinct VRF construction; the lab documents its own ristretto255 instantiation and does not claim FROST signing conformance.
- **Attacks on two-round Schnorr multi-signatures.** Manu Drijvers, Kasra Edalatnejad, Bryan Ford, Eike Kiltz, Julian Loss, Gregory Neven, Igors Stepanovs. On the Security of Two-Round Multi-Signatures. 2019 IEEE Symposium on Security and Privacy (SP), pp. 1084–1101, 2019. [doi:10.1109/sp.2019.00050](https://doi.org/10.1109/sp.2019.00050). Gives practical sub-exponential attacks on the two-round Schnorr-based multi-signature schemes then proposed (BCJ, MWLD, CoSi, MuSig) and points out flaws in their published security proofs. Read it beside the two online rounds of Exhibit 3, where each binding factor ties a party's preprocessed nonces to this message, this roster and every published commitment.
- **Nonce reuse in multi-party Schnorr signing.** Jonas Nick, Tim Ruffing, Yannick Seurin, Pieter Wuille. MuSig-DN: Schnorr Multi-Signatures with Verifiably Deterministic Nonces. ACM CCS 2020, pp. 1717–1731, 2020. [doi:10.1145/3372297.3417236](https://doi.org/10.1145/3372297.3417236). Explains why a signer tricked into producing two different partial signatures with the same nonce reveals its secret key, which rules out RFC 6979-style deterministic nonces in multi-party Schnorr signing. The responses zᵢ = kᵢ + c·xᵢ of Exhibit 3 are answers of this kind, which is why Exhibit 2 never lets a preprocessed nonce pair be spent twice.
- **Chaum–Pedersen proof foundation.** David Chaum, Torben Pryds Pedersen. Wallet Databases with Observers. CRYPTO ’92, LNCS 740, pp. 89–105, 1993. [doi:10.1007/3-540-48071-4_7](https://doi.org/10.1007/3-540-48071-4_7). Original Chaum–Pedersen equality-of-discrete-logarithms proof foundation for verifying partial evaluations. The lab separately specifies its Fiat–Shamir transcript, binding factors and aggregate equations.
- **Polynomial threshold sharing.** Adi Shamir. How to share a secret. Communications of the ACM 22(11), pp. 612–613, 1979. [doi:10.1145/359168.359176](https://doi.org/10.1145/359168.359176). Original polynomial threshold-sharing construction underlying the teaching dealer and Lagrange-weighted combination. Sharing alone supplies neither the VRF proof nor distributed key generation; the browser dealer retains the secret.

<!-- END GENERATED FURTHER READING -->

The page and this list share `src/reading.json`. Run `npm run reading:write` in the application directory after editing it; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [VRF Gate](https://systemslibrarian.github.io/crypto-lab-vrf-gate/)
- [FROST Threshold](https://systemslibrarian.github.io/crypto-lab-frost-threshold/)
- [Shamir Gate](https://systemslibrarian.github.io/crypto-lab-shamir-gate/)
- [VSS Gate](https://systemslibrarian.github.io/crypto-lab-vss-gate/)
- [DKG Gate](https://systemslibrarian.github.io/crypto-lab-dkg-gate/)
- [Beacon Lock](https://systemslibrarian.github.io/crypto-lab-beacon-lock/)

<!-- END GENERATED RELATED DEMOS -->

---

*Part of the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*
