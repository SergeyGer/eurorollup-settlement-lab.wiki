# Eligibility and Sponsorship

The sandbox keeps three decisions separate: the issuer decides class membership,
the dealing policy decides whether a movement may execute, and the sponsor
decides whether to pay for gas.

## Issuer proof

The issuer commits wallet-bound credentials in versioned Merkle roots
(`fixtures/eligibility/personas.json`, `epochs.json`). Each leaf is
`pedersen_hash([wallet, class, epoch, expiry, salt])`; the tree is a depth-3
binary Merkle tree. A real Noir UltraHonk circuit
(`circuits/eligibility/src/main.nr`) proves that the credential is committed in
the current root and binds the proof to wallet, chain id, gate address, class,
epoch and expiry. The compiled circuit, verification key and verifier metadata
(circuit hash, verification-key hash, toolchain versions, public inputs) are
committed under `packages/eligibility/artifacts/`.

Epoch 1 contains three demo personas plus filler leaves. Epoch 2 rotates the
first leaf away from `persona-verified`, so an epoch-1 approval is invalid at
execution.

## Three personas and the policy matrix

| Persona | Spot | Fund subscription | Fund redemption | Share transfer |
| --- | --- | --- | --- | --- |
| Verified | allow | allow | allow | allow |
| Basic | allow | `ELIGIBILITY_REQUIRED` before reserving cash | allow | `ELIGIBILITY_REQUIRED` |
| Flagged | `SCREENING_DECLINED` | `SCREENING_DECLINED` | `SCREENING_DECLINED` | `SCREENING_DECLINED` |

Stale screening, `REVIEW` dispositions, missing proofs and expired credentials
hold the movement with a reason. A root rotation between a fund request and its
allocation holds the reserved cash, mints no units and exposes `POLICY_CHANGED`
with `authorized_refund` and `revalidate_with_current_proof`.

`evidence/a03/policy-matrix.json` records 19 decisions (8 allow, 4 hold,
7 decline) and 9 assertions, all passing.

## Proof vectors and verification

`evidence/a03/proof-vectors.json` records three positive proofs that verify and
five negative vectors that are rejected: the epoch-2 root, a flipped proof byte,
a rotated-out persona, a wrong gate binding and an expired credential.
`pnpm eligibility:verify` re-verifies the committed proofs and checks the
circuit and verification-key hashes against the committed artifacts.

## Browser proving

The browser view generates and verifies the proof locally; the synthetic demo
witness stays in the tab and is discarded after proving. Measured on the release
build in headless Chromium: cold proving 20,530 ms including backend
initialisation, warm proving 3,334 ms and 3,285 ms, verification about 1.3 s.
Warm proving is below the 5-second target.

## Sponsorship

Sponsorship is independent of the business decision. `GET /v1/sponsorship/status`
exposes the budget, native deposit and the current decision. The demo
configuration exceeds the remaining daily budget, so sponsorship is declined with
`SPONSOR_LIMIT`; holdings are untouched.

## Commands

```bash
pnpm eligibility:matrix -- --check
pnpm eligibility:verify
pnpm eligibility:fixtures    # regenerate roots/witnesses (nargo 1.0.0)
pnpm eligibility:artifacts   # recompile circuit and vk metadata
pnpm eligibility:proofs      # generate proof vectors
```

Full documentation: `docs/policy-lab/eligibility.md` and
`docs/verification/s05-eligibility-aa.md` in the repository.
