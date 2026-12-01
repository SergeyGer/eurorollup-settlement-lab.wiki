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

## A05 protocol evidence

The rollup evidence consists of two packs:

- `evidence/a05/protocol-run.json` — chain ids, contract addresses, actor
  inventory, pinned image digests, the L1 -> L2 deposit, six labelled L2
  settlement transactions and the calldata batch transactions that advanced the
  L2 safe head.
- `evidence/a05/bridge-trace.json` — withdrawal initiation, output-root proof,
  dispute-game resolution and portal finalization with the real configured
  timers.

Verify offline with `pnpm a05:verify` (also part of CI). Re-capture locally with
`pnpm devnet:local:up && pnpm local:evidence`. Both packs record the calldata
data-availability mode and the absence of blob-DA evidence explicitly.

## A07 economics and operations

- `evidence/a07/bundle-reconciliation.json` — measured two-operation sponsored bundle in
  wei with allocations, failed/unattributable bucket, residual and named reconciliation
  differences.
- `benchmarks/` — cost experiment, RPC failover, batch publication, indexer restore,
  delayed NAV, performance, operating dashboard, provider evaluation and incident
  report.

Verify offline with `pnpm a07:verify` (also in CI). Regenerate with
`pnpm a07:economics`, `pnpm a07:operations` and `pnpm a07:batch-drill`.

## A08 film

- `media/film/film-metadata.json` — frame count, duration, codecs, static frame ranges,
  loudness, captions, transcript, end-card URL readability at 720p, signed-out links
  and checksums.
- `media/film/release-film.vtt` — English WebVTT captions; the MP4 is attached to the
  `v1.0.0` release as `eurollup-release-film-1.0.0.mp4`.

## A08 public release

- `evidence/a08/public-release.json` — unauthenticated public replay, clean-browser
  checks, quickstart commands, public links and downloadable package verification.
- `evidence/a08/release-package.json` — deterministic package manifest verification.

Verify offline with `pnpm a08:verify`; regenerate with `pnpm release:package` and
`pnpm a08:public-check`.

## Release checks

`evidence/release-checks.json` is the machine-readable A01–A09 gate matrix: it lists each
gate's status, validated evidence files with SHA-256 digests, the commands that were run,
recorded limitations and missed targets. Verify offline with `pnpm release:verify`
(also in CI); regenerate with `pnpm release:checks`. A08 stays pending until the public
replay, downloadable pack and film exist.

## Verification

```bash
pnpm verify --pack evidence/<pack>/manifest.json
pnpm a05:verify
```

The verifier validates the schema version and file digests, rebuilds the
journal, recomputes the stable digest, reads contract balances in devnet mode,
and exits non-zero with the first mismatch. Packs are read-only for verifiers.

## Committed evidence by step

| Path | Gate | Reproduce with |
| --- | --- | --- |
| `evidence/g01/golden-run.json` | A01 | `pnpm scenario:golden -- --check` |
| `evidence/a02/dealing-cases.json` | A02 boundary | `pnpm scenario:boundary -- --check` |
| `evidence/a02/api-dealing-cases.json` | A02 API | `pnpm scenario:api -- --check` |
| `evidence/a06/invariants.json` | A06 | `pnpm scenario:api -- --check` |
| `evidence/policy-lab/p01-comparison.json` | A09 deterministic subset | `pnpm policy:replay -- --check` |
| `evidence/policy-lab/eval.json` | A09 live-model evaluation | `pnpm policy:eval -- --verify-only` |
| `evidence/policy-lab/live-model-draft.json` | A09 recorded live capture | `pnpm policy:record` |
| `evidence/a03/policy-matrix.json` | A03 eligibility policy matrix | `pnpm eligibility:matrix -- --check` |
| `evidence/a03/proof-vectors.json` | A03 proof vectors | `pnpm eligibility:verify` |
| `evidence/a03/browser-proving.json` | A03 browser proving measurement | Playwright measurement |
| `evidence/a04/aa-receipts.json` | A04 sponsored UserOperations | `pnpm aa:verify` |

The partner API also reproduces the G01 journey over HTTP with
`pnpm demo:partner`, the generated OpenAPI document is checked with
`pnpm api:openapi -- --check`, and the P01 Policy Lab pack is verified with
`pnpm policy:verify`. The browser Policy Lab compares its locally computed pack
digest with the committed CLI pack at runtime. The live-model evaluation is
validated with `pnpm policy:eval -- --verify-only`, and the recorded live capture
is produced with `pnpm policy:record`. The eligibility policy matrix, proofs and
sponsored UserOperation receipts are verified with `pnpm eligibility:verify` and
`pnpm aa:verify`; the browser proving measurement is recorded in
`evidence/a03/browser-proving.json`.

Committed release evidence lives under `evidence/`; transient runs stay in the
ignored `evidence/tmp/`.

## Release verification and current records

```bash
pnpm release:verify              # A01-A09 matrix, digests and commands
pnpm s22:verify                  # independent acceptance record
pnpm release:attest:verify       # release attestation
pnpm check:readme                # README stays the intended-journey page
```

Current records: `evidence/release-checks.json` (matrix), `evidence/s22/acceptance.json`
(19-gate independent acceptance), `evidence/release-attestation-v1.2.1.json` (release
attestation) and `evidence/a08/public-release.json` (public replay/film/package checks).
The release page for the current tag links the same artifacts with checksums. Verification
records live in `docs/verification/`; the gate matrix and release notes are linked from
[[Release-Verification]] and [[Releases]].

## AI-01 current state

`evidence/s31/` holds the frozen final held-out set 3.0.0, the product adapter regression
replay, the blind-review record, the frozen digests and failure-behaviour logs. The **40/40**
figure is the label agreement in the blind review performed by an AI subagent, not an independent
human reviewer. The genuine qwen3:4b product-model acceptance run (15 s per attempt, max two
attempts, all 40 prompts, timeouts included) was **not performed — no suitable host**; it is
deferred until an authorized GPU host exists. AI-01 is not claimed as passed and `v1.3.0` is
withheld; `v1.2.1` remains public. `pnpm s31:verify` will validate the acceptance report once
it exists, and `pnpm s31:acceptance` runs eval → verify → S32 handover on the GPU host.
