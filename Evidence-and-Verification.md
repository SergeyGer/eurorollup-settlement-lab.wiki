# Evidence and verification

An evidence pack lets an independent reviewer reproduce a released result from
versioned inputs without trusting the application database.

## Pack structure

- `manifest.json` — commit, fixture seed, schema and engine versions, chain IDs,
  block hashes, input versions, file digests.
- `inputs/` — frozen fixture inputs and the confirmed policy patch.
- `journal.json` — per-asset postings across investor, dealer, escrow, issuer
  treasury, fee recipient and issuance control accounts.
- `receipts.json` — order and chain receipts including native cost data.
- `policy.json` — policy versions, decisions, reason codes, approved fields.
- `result.json` — branch results, deltas and per-order changes.
- `checksums.json` — SHA-256 for every file plus the stable business digest.

## Hashing rules

Canonical JSON (sorted object keys, stable arrays) is hashed as UTF-8 with
SHA-256. The stable business digest excludes model prose, execution timestamps
and run IDs, so a fixed confirmed patch reproduces the same digest in the
browser, the local service and the CLI. Chain-dependent values are observations
and never enter the stable digest.

## Verification

```bash
pnpm verify --pack evidence/<pack>/manifest.json
```

The verifier validates the schema version and file digests, rebuilds the
journal, recomputes the stable digest, reads contract balances in devnet mode,
and exits non-zero with the first mismatch. Packs are read-only for verifiers.

Committed release evidence lives under `evidence/`; transient runs stay in the
ignored `evidence/tmp/`.
