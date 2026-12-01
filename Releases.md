# Releases

Release notes and evidence artifacts are published as GitHub Releases. A release
is tagged from a protected `main` commit whose CI run passed, and it carries the
evidence for the acceptance gates covered by that step.

## v1.2.1 — Public presentation remediation

Tag: `v1.2.1`.

### Added

- README reduced to the intended-journey page with a documentation map; long material moved
  to the Wiki destinations while keeping executable commands and schemas in the repository.
- Direct addressable public views for the film player, seeded G01 portfolio, P01 experiment
  and example receipt; reload/Back-safe, with a receipt view showing business outcome and a
  real verification result.
- Version consistency: a single declared current release/media reference, aligned Wiki and
  README, and a guard that fails stale current-intent links even when they return HTTP 200.
- Inline Policy Lab comparison evidence summary: deterministic comparison ID, source,
  affected order F-1530, both quantities, digests, VERIFIED result, Download JSON inside the
  summary, keyboard/focus and 390 px.
- Re-cut 60-second film from the tested UI: allocated state held through frame 659, F-1530
  quantities through the 44–55 s hold, inline evidence summary before 55 s; decoded media
  checks 11/11, separate WebVTT captions off by default.
- Deterministic source archive, release matrix, public/playback/link checks, package record,
  independent acceptance record, release attestation and checksums.

### Notes

- Physical phone playback/listening was not measured. The owner confirmed a physical device
  is not available and accepted the recorded mobile-emulation alternative; the limitation is
  recorded in the FILM-01 evidence and on the release page.
- A05 keeps its recorded historical limitation; NET-01 separately demonstrates blob DA,
  consensus-backed finality and the deriving verifier.

## v1.3.0 — Engineering remediation (withheld, not published)

**Status: not published.** There is no `v1.3.0` tag or release. The engineering remediation
work (TRACE-01, T1–T6, BENCH-01 and the S32 handover evidence) is complete, but AI-01's genuine
product-model acceptance run was not performed because no suitable GPU host is available and
paid rental is not approved. No CPU rerun, mock substitution or threshold change is used.
`v1.2.1` remains the public release; handover status is in [[Handover]].

## v1.2.0 — Settlement and protocol infrastructure

Tag: `v1.2.0`. Release-code commit over which the evidence commit and attestation are
recorded; the v1.1.0 film is carried unchanged as the media artifact.

### Added

- **Settlement data availability (SET-04)**: transferable settlement pack whose canonical
  witness, pack digest and receipt log are re-verified from the chain; a tampered copy is
  refused at the first mismatch.
- **On-chain eligibility (SET-02)** with real UltraHonk proofs and root rotation, and
  **sponsored orders (SET-03)** with negative paths against the pinned ERC-4337 EntryPoint.
- **Consensus-backed lane (NET-01)**: pinned clients, blob DA transaction and beacon
  sidecar commitment, L1 finality and an independent deriving verifier matching the
  sequencer activity block hash. The earlier image/genesis blocker and its resolution stay
  on record.
- **Canonical reconciliation (LED-01)**: exact-block-hash anchors, noncanonical rejection,
  orphan marking, rewind/replay, release-once reservations, duplicate delivery, interrupted
  restart and per-asset conservation.
- **Operations (OPS-01/OPS-02)**: six-run batch-setting benchmark (4 and 12 L1 blocks;
  nearest-rank p50/p95, L1 expenditure, per-success cost, 4 blocks selected), money/authority
  reconciliation, RPC failover, batcher pause/resume, indexer restore and a timelocked
  two-of-three upgrade rehearsal with forward recovery.
- **Independent acceptance (S22)**: 19 gates executed from a fresh clone of the accepted
  commit and the clean accepted worktree, with explicit attribution; release-check matrix
  8 pass, 1 pass with recorded limitations (A05), 0 pending, 0 failed.

### Evidence assets

`eurollup-settlement-lab-1.2.0.tar.gz`, `release-film.mp4`, `release-film.vtt`,
`release-film-transcript.md`, `film-metadata.json`, `social-preview-1280x640.png`,
`acceptance.json`, `public-release.json`, `release-package.json`, `release-checks.json`,
`playback-checks.json`, `link-check.json`, `release-attestation-v1.2.0.json`,
`release-assets.json`, `checksums.txt`.

### Notes

- The film is the owner-approved v1.1.0 cut, re-published unchanged; the player in the
  replay starts with captions off.
- The A05 matrix row keeps its recorded limitation; NET-01 separately demonstrates blob DA
  and consensus-backed finality with the deriving verifier.
- The independent acceptance was not executed on a separate host; the record attributes
  exactly which gates ran in the clean clone, the accepted worktree and from evidence.

## v1.1.0 — Presentation update

Tag: `v1.1.0`.

### Added

- Owner-approved C2 social preview used for the README first screen, GitHub Pages social
  image, Wiki film page, repository Social Preview and film opening frames.
- **Release film** view in the browser replay: streams the release MP4, English WebVTT
  captions as a separate track (off by default, toggle), transcript, MP4 download and the
  repository address.
- Film re-cut: 1800 frames / 60.0 s at 1920x1080, approved-artwork opening, clean captures
  following the narration, full-frame end card with the URL on the optical centre, no
  burned-in captions.
- README/Wiki navigation pass, `pnpm verify --pack` directory/manifest support,
  `pnpm demo`/`devnet:up`/`devnet:down` aliases, `.gitattributes` LF policy,
  `pnpm check:line-endings`, `pnpm check:sessions`, `pnpm check:film`, `pnpm check:social`,
  REL-01 release attestations.

### Evidence assets

`eurollup-release-film-1.1.0.mp4`, `release-film.vtt`, `release-film-transcript.md`,
`film-metadata.json`, `checksums.txt`, `eurollup-settlement-lab-1.1.0.tar.gz`,
`playback-checks.json`, `release-checks.json`, `release-attestation-v1.1.0.json`,
`link-check.json`, `social-preview.json`.

### Notes

- A human listening pass on speakers and a phone was not performed in the automation
  environment; playback control checks and public asset checks are recorded instead.
- A05 chain-lane limitations remain recorded with cause and follow-up; M8 targets them.

## v0.5.0 — Eligibility and sponsorship

Delivers development step S05: the issuer's eligibility decision becomes a real
zero-knowledge proof, the dealing policy becomes a documented three-persona
matrix, and the sponsored account lane runs against the pinned ERC-4337
EntryPoint.

- Noir UltraHonk eligibility circuit with committed artifact, verification key and
  verifier metadata; two issuer epochs with a root rotation.
- Three-persona policy matrix with 19 decisions and 9 assertions, all passing;
  root-rotation hold keeps reserved cash and mints no units.
- Independent `SPONSOR_LIMIT` decision; holdings untouched.
- Browser proving measured on the release build: cold 20,530 ms including backend
  initialisation, warm 3,334/3,285 ms, verification ~1.3 s.
- Sponsored UserOperations on a local Anvil chain: sponsored success, included
  failure that still costs the sponsor, exhausted sponsor reverting with
  `FailedOp(0, AA31 paymaster deposit too low)`.
- Six new API endpoints (25 documented paths) and a managed-order eligibility
  gate that writes no state when it declines.

Evidence assets attached to the release:

- `policy-matrix.json` — 19 decisions, 9 assertions.
- `proof-vectors.json` — 3/3 positive proofs verified, 5/5 negative vectors
  rejected.
- `browser-proving.json` — cold/warm proving and verification measurements.
- `aa-receipts.json` — the three observed sponsored UserOperations.
- `openapi.json` — 25 documented API paths.

Verification record: `docs/verification/s05-eligibility-aa.md`.

## v0.4.0 — Live local model adapter

Delivers development step S04: a working local inference adapter, the
confirmation boundary, a genuine recorded live capture and the 40-prompt A09
evaluation.

- Ollama-backed adapter pinned to `qwen3:4b`, prompt version `p01-live-v10`,
  temperature 0, seed 42, context 4096, 120-token budget.
- Structured-output contract: decoding schema plus full proposal-schema
  validation; one retry with schema feedback; recoverable `MODEL_OUTPUT_INVALID`,
  `MODEL_TIMEOUT` and `MODEL_UNAVAILABLE` errors with `Retry-After`; no silent
  preset fallback.
- A09 evaluation: 20/20 valid paraphrases, 10/10 clarifications, 10/10
  non-executable unsupported dispositions, no model errors.
- Genuine recorded live capture in the recorded preset; captured draft and
  deterministic comparison exported as separate files.
- Scenario API live mode and `GET /v1/model/status`; browser live mode with model
  metadata and always-available recorded/manual paths.

Evidence assets attached to the release:

- `eval.json` — A09 40-prompt evaluation report.
- `live-model-draft.json` — genuine captured live proposal with draft and
  confirmation digests.
- `p01-comparison.json` and `p01-manifest.json` — deterministic comparison pack.
- `openapi.json` — 19 documented API paths including `/v1/model/status`.

Verification record: `docs/verification/s04-live-model.md`.

## v0.3.0 — AI Policy Lab

Delivers development step S03: the typed proposal contract, revisioned drafts
with confirmation binding, the deterministic P01 two-branch comparison, scenario
API endpoints and the browser AI Policy Lab view.

- `packages/policy-lab`: discriminated proposal schema, draft revisioning,
  confirmation digests and the shared two-branch replay.
- Scenario API: drafts, edits, confirmation-bound runs, run status and evidence
  download, with session ownership and idempotent run retries.
- Browser Policy Lab implementing the five guided states and verifying its locally
  computed pack digest against the committed CLI evidence at runtime.
- Boundary replay cases: cutoff instants, closed Monday with Tuesday NAV, missing
  Monday NAV.

Evidence assets attached to the release:

- `p01-comparison.json` — P01 evidence pack, comparison digest
  `c5405bc564a1a2d44b5485aa14bddf6e29af91dfba2d560177cde58e8d1f5f2f`, pack digest
  `653646b2f9031af28b7b7a95687fd02e3ab368b72456d4605503c65296c1738d`.
- `p01-manifest.json` — file digest and pack identifiers.
- Policy Lab screenshots.
- OpenAPI document with the scenario endpoints.

Verification record: `docs/verification/s03-policy-lab.md`.

## v0.2.0 — Settlement core

Delivers development step S02: the local partner API, durable event log and
outbox worker, typed SDK and the A02/A06 evidence.

- Partner API endpoints: quotes, orders (accept/read/list/cancel), portfolios,
  issuer NAV publication and local fixture controls; OpenAPI 3.1 committed.
- Event-sourced persistence: the event log is the source of truth, projections
  and the journal rebuild on startup, and the outbox worker is the only
  settlement event writer.
- Idempotent order acceptance, cancellation windows, fixed EUR 0.05 spot charge,
  fund reservation and authorized-NAV allocation, redemption at the next
  applicable NAV.
- Typed SDK with a runnable quickstart that reproduces the G01 golden portfolio
  over HTTP.
- Browser Local API lab with the order ticket, live portfolio buckets, receipts,
  money movements and fixture controls.

Evidence assets attached to the release:

- `golden-run.json` — G01 and G01-R replay for engine 0.2.0, digest
  `e2dc0b07bca023a90d05f8f72a26d849066df694e766499a65b280ea350657df`.
- `api-dealing-cases.json` — 19/19 A02 API dealing cases, digest
  `95b542d22198fef92a078c52dd305babfc3229d5f7e12ec70e5028c28bbf5e43`.
- `invariants.json` — 6/6 A06 invariants, digest
  `14620af3535c0f4fbb9a6783cd7eac97589b34e97a5c321b371e7a55ae864104`.
- `dealing-cases.json` — 8/8 boundary assignments.
- `openapi.json` — generated OpenAPI 3.1 document.
- Local API lab screenshots.

Verification record: `docs/verification/s02-settlement-core.md`.

## v0.1.0 — Foundation

Delivers development step S01: the frozen vocabulary of the project plus a
deterministic portfolio replay with a reproducible evidence pack.

- Workspace boundaries: `apps/web`, `apps/api`, `packages/dealing`, `packages/sdk`.
- Instrument registry (dEUR 6 decimals, tWETH 18, eFUND 6), integer base-unit
  money arithmetic, round-down unit issuance, residual cash return.
- Versioned UTC calendar `LAB-UTC-1` with cutoff boundaries, weekends and a
  closed-Monday variant.
- Frozen fixtures G01, G01-R, P01 and A02 boundary cases, plus versioned JSON
  Schemas.
- Pure settlement engine, CLI evidence runner (`scenario:golden`,
  `scenario:boundary`, `verify`) and the browser replay UI.
- CI with typecheck, tests, build, evidence byte checks and pack verification.

Evidence assets attached to the release:

- `golden-run.json` — G01 and G01-R replay, business digest
  `72b49ec1256c38fe68f1d63f12a73bc299cbeaa2e74108eb09f86f7b4c0d08cf`.
- `manifest.json` — input and file digests with the pack checklist.
- `dealing-cases.json` — 8/8 boundary dealing cases, digest
  `0340e01bac5e8edb72f40c0a33beb017d328c9c75d73c50b6beeecaaaa0273f2`.
- Portfolio replay screenshots.

Verification record: `docs/verification/s01-foundation.md`.

## v0.6.0 — Controlled rollup devnet and bridge withdrawal

Tag: `v0.6.0`.

### Added

- Controlled local OP Stack devnet (`devnet/local/`, `pnpm devnet:local:up` and
  `pnpm devnet:local:down`): anvil L1 with a synthetic two-second block clock,
  op-deployer `v0.6.0` deploying the full L1 contract stack, op-reth `v2.4.0`,
  op-node `v1.19.3` sequencer, op-batcher `v1.16.11` (calldata DA) and
  op-proposer `v1.16.3`.
- A05 evidence capture (`pnpm local:evidence`) and the offline verifier
  (`pnpm a05:verify`, run in CI).
- ADR-01 to ADR-04, `devnet/README.md` and `docs/verification/s06-protocol-run.md`.

Evidence assets attached to the release:

- `protocol-run.json` — chain ids `11155111` / `16584`, contract addresses, actor
  roles, pinned images with resolved digests, a 0.5 ETH deposit, six labelled L2
  settlement transactions and ten calldata batch transactions that advanced the L2
  safe head to block 189.
- `bridge-trace.json` — withdrawal
  `0xfbdf46187f8f6d34e864473ee7b1c56d1c05d6c4a1aa32cd4f2acc4125ef79bc` proven
  against dispute game 17, resolved to `DEFENDER_WINS`, and finalized on L1 with
  tx `0xee79950e4773d3bd95fac9c71f28e7554aa739e26272ac342abbc37a7136b951`; the
  recipient received exactly `100000000000000000` wei.

Recorded limitations: the execution-only local L1 means batches use calldata mode
(`blobDataAvailability: false`) and L1 consensus finality is not modelled; the
real portal timers were satisfied with recorded private-clock accelerations. Blob
DA remains an open gap.

Verification record: `docs/verification/s06-protocol-run.md`.

## v0.7.0 — Economics and operations

Tag: `v0.7.0`.

### Added

- `@eurorollup/economics`: measured bundle reconciliation, interactive cost experiment,
  sponsorship funding guard and chain operator economics.
- `pnpm a07:economics`, `pnpm a07:operations`, `pnpm a07:batch-drill` evidence builders
  and the offline `pnpm a07:verify` verifier (also in CI).
- Browser view **Economics & operations** and API endpoints for the observed run,
  scenario evaluation and the operating dashboard.
- `docs/economics/` and `docs/operations/` (drills, provider evaluation, incident
  postmortem).

Evidence assets attached to the release:

- `bundle-reconciliation.json` — real two-operation sponsored ERC-4337 bundle: sponsor
  payment `472351559302104` wei; allocations plus failed/unattributable bucket plus
  residual reproduce the bundle total; unavailable fee components recorded as null.
- `cost-experiment.json` — five scenarios, budget exhaustion and unavailable handling.
- `rpc-failover.json`, `indexer-restore.json`, `nav-source-drill.json`,
  `batch-publication-drill.json` — operating drills with measured recovery and
  reconciliation results.
- `performance.json` — 200 portfolio reads and 30 real proof generations.
- `operations-dashboard.json`, `provider-evaluation.json`, `incident-report.json` —
  dashboard snapshot, weighted provider evaluation and simulated incident postmortem.

Verification record: `docs/economics/README.md`, `docs/operations/README.md`.

## v0.8.0 — Verification gates and release candidate

Tag: `v0.8.0`.

### Added

- `pnpm release:checks`: runs the full verification command set, validates every
  committed evidence pack against its versioned JSON Schema, records SHA-256 digests and
  assembles the A01–A09 gate matrix into `evidence/release-checks.json`.
- `pnpm release:verify`: offline verification of the committed matrix, wired into CI.
- `schemas/release-checks.schema.json`, S07 and S08 verification records.

### Gate matrix

| Gate | Status |
| --- | --- |
| A01 Portfolio | pass |
| A02 NAV and dealing | pass |
| A03 Eligibility | pass |
| A04 Account abstraction | pass |
| A05 Chain | pass with recorded limitations |
| A06 Accounting | pass |
| A07 Economics and operations | pass |
| A08 Public release | pending (S09/S10) |
| A09 AI Policy Lab | pass |

Summary: 7 pass, 1 pass with recorded limitations, 1 pending, 0 failed; release-candidate
flag true.

### Recorded A05 limitations

- Blob data availability is not demonstrated: the execution-only local L1 posts calldata
  batches; the consensus-backed Kurtana lane is blocked by an upstream image/genesis
  mismatch. Follow-up is recorded in the matrix.
- L1 consensus finality is not modelled: L2 safe/finalized heads and the L1 head are
  recorded instead.

### Release candidate

`v0.8.0` is a release candidate. Final `v1.0.0` requires A08 on its commit: the public
replay URL verified signed out, a clean-browser replay check, a downloadable evidence
pack and the 60-second film.

Evidence asset: `release-checks.json`.

## v0.9.0 — Public replay and release packaging

Tag: `v0.9.0`.

### Added

- GitHub Pages replay: <https://sergeyger.github.io/eurorollup-settlement-lab/>
- `pnpm release:package`: deterministic source archive with a SHA-256 manifest,
  re-extracted and verified before publication.
- `pnpm a08:public-check` and `pnpm a08:verify`: public replay, clean-browser, quickstart,
  public-link and downloadable-package checks with an offline verifier in the
  release-check matrix.
- Release documentation and A08 evidence schemas.

### Evidence assets

- `eurollup-settlement-lab-0.9.0.tar.gz` — downloadable release package (289 manifest entries).
- `public-release.json` — unauthenticated public replay/clean-browser/quickstart/link/package checks.
- `release-package.json` — deterministic package manifest verification.
- `release-checks.json` — A01–A09 matrix: 7 pass, 1 pass with recorded limitations (A05), 1 pending (A08 film), 0 failed.

### Status

A08 stays pending until the 60-second film exists in S10. Final `v1.0.0` requires A08
on its commit.

## v1.0.0 — Release film and final release

Tag: `v1.0.0`.

### Release film

- 60.0 s, exactly 1800 frames at 1920×1080 and constant 30 fps, H.264 video with AAC
  48 kHz stereo audio.
- Frames 0–149: social preview; frames 1650–1799: uninterrupted repository card with
  the canonical URL on one line, readable at 720p.
- Both journeys recorded from the release build: G01 portfolio (€200 tETH buy, €0.05
  charge, €300 fund reservation, 3.125 units at €96) and the Policy Lab P01 comparison
  with a genuine live `qwen3:4b` proposal (F-1450 Friday vs F-1530 Monday, €300 extra
  reserved, 3.125 vs 3.000 units).
- English narration follows the 131-word script; −15.9 LUFS integrated, −2.2 dBTP;
  WebVTT captions burned inside a 5% safe margin; verbatim transcript and checksums.

### Final gate matrix

`evidence/release-checks.json`: 8 pass, 1 pass with recorded limitations (A05),
0 pending, 0 failed. A08 passes with the completed film and signed-out public checks.

| Gate | Status |
| --- | --- |
| A01 Portfolio | pass |
| A02 NAV and dealing | pass |
| A03 Eligibility | pass |
| A04 Account abstraction | pass |
| A05 Chain | pass with recorded limitations |
| A06 Accounting | pass |
| A07 Economics and operations | pass |
| A08 Public release | pass |
| A09 AI Policy Lab | pass |

### Assets

`eurollup-release-film-1.0.0.mp4`, `release-film.vtt`,
`release-film-transcript.md`, `film-metadata.json`, `checksums.txt`,
`social-preview-1280x640.png`, `eurollup-settlement-lab-1.0.0.tar.gz`,
`release-checks.json`, `public-release.json`, `release-package.json`.

### Publications

- Public replay: <https://sergeyger.github.io/eurorollup-settlement-lab/>
- Compatibility manifest, known limitations, benchmark conditions and dependency
  notices under `docs/reference/`; per-step verification records under
  `docs/verification/`.

## Release rules

- A release requires the acceptance gates covered by its step to have evidence
  on the release commit.
- Evidence packs are reproducible: `pnpm verify` rebuilds the journal and
  digests and fails on the first mismatch.
- Release notes are written in English and never record current calendar dates.
- Larger steps produce a new tag; the release train is listed on the Roadmap
  page.
