# AI Policy Lab

The AI Policy Lab turns a product-owner rule question into one typed change,
requires confirmation, and replays two settlement branches deterministically from
the same frozen inputs. The model proposes; the deterministic engine calculates.

## The experiment

"What if the fund moved its Friday subscription cutoff from 16:00 to 15:00 UTC?"

Fixture P01: two independent EUR 300.00 fund subscriptions (14:50 and 15:30 UTC
on Friday), each investor starting with EUR 1,000.00. Friday NAV 96.00, Monday
NAV 100.00.

| Order | Baseline 16:00 | Candidate 15:00 |
| --- | --- | --- |
| F-1450, 14:50 | Friday, 3.125000 units | Friday, 3.125000 units |
| F-1530, 15:30 | Friday, 3.125000 units | Monday, 3.000000 units |

- Friday 17:01 baseline: 1,400.00 spendable, 0 protected, 6.250000 units.
- Friday 17:01 candidate: 1,400.00 spendable, 300.00 reserved, 3.125000 units.
- Monday 17:01 candidate: 1,400.00 spendable, 0.00 reserved, 6.125000 units.
- Result card: 1 of 2 orders changes dealing date; EUR 300.00 more reserved at
  Friday close; 72 hours later settlement; 0.125000 fewer units.

## Proposal contract

Discriminated JSON Schema with `additionalProperties: false`:

- `proposed`: operation, asset, weekday, timeUtc, timezone and an optional
  stated prior time that must match the baseline;
- `clarify`: question and missingFields;
- `unsupported`: reasonCode.

Release 1.0 supports one change: one weekday's weekly eFUND subscription cutoff,
whole-minute UTC times 00:01–16:59. Redemption deadlines, NAV sources, fees and
eligibility rules stay fixed. A proposed rule equal to the current rule returns
`NO_CHANGE`.

## Guided states

1. Select inputs (fixture, baseline version, calendar, UTC labels, recorded
   question preset or manual fields).
2. Review the structured diff (asset, order type, weekday, old/new UTC cutoff,
   fixture digest, baseline hash, revision and digests) and edit supported fields.
3. Clarify or reject: unclear target, weekday or timezone opens a clarification
   prompt; unsupported requests are shown as unsupported. Neither state enables a
   run.
4. Confirm and compare: the run binds the visible diff to the revision, baseline
   and fixture digest; duplicate submission is disabled.
5. Read the impact: affected/total orders, extra cash reserved, per-order rows,
   Friday/Monday snapshots, timeline, boundary checks, download and reset.

## Deterministic replay

- Same ordered intents and NAV observations in both branches; only the confirmed
  policy patch differs.
- Isolated branch state; integer base units; observation time respected.
- Branches record policy hashes, event-log hashes, engine and schema versions.
- Canonical JSON over sorted keys is hashed with SHA-256; execution timestamps,
  run ids and model prose are excluded.
- The comparison digest is identical in the browser, the service and the CLI.

## Boundary cases

14:59:59 stays Friday; 15:00:00 moves the candidate to Monday; 16:00:00 moves both
to Monday; a closed Monday with a Tuesday NAV moves the candidate to Tuesday; a
missing Monday NAV keeps the candidate order pending with EUR 300.00 reserved.

## Live model drafting

A local model can draft the typed proposal. The adapter is pinned to
`qwen3:4b` with prompt version `p01-live-v10`; invalid output is retried once
with schema feedback and then rejected with a recoverable error, never silently
replaced by the recorded preset. See [[Live Model Adapter]] for the contract and
the 40-prompt A09 evaluation.

## Commands

```bash
pnpm policy:replay            # write the P01 comparison evidence pack
pnpm policy:replay -- --check # reproduce the committed bytes
pnpm policy:verify            # verify digests and replay
```

Full documentation: `docs/policy-lab/p01-friday-cutoff.md` and
`docs/verification/s03-policy-lab.md` in the repository.

## Replay preview

![AI Policy Lab: 1 of 2 orders changes dealing date and EUR 300.00 stays reserved over the weekend](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s03-policy-lab-impact.jpg)

The browser ticket computes the comparison locally from the frozen P01 fixture, shows
affected/total orders, extra cash reserved and per-order quantity changes, and compares its
pack digest with the committed CLI pack. The inline evidence summary with the comparison
identifier, source, affected order, both quantities, digest and verification result opens
from the result card in the current public replay; the film shows the same surface.

![AI Policy Lab live-mode proposal with model metadata and deterministic impact](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s04-policy-lab-live.jpg)

Committed evidence: `evidence/policy-lab/p01-comparison.json` (deterministic comparison),
`evidence/policy-lab/eval.json` (40-prompt evaluation) and
`evidence/policy-lab/live-model-draft.json` (recorded live capture). Verification record:
`docs/verification/s03-policy-lab.md`.

## Inline comparison evidence

After confirmation, the result card opens a focused inline summary before any download. It
shows the deterministic comparison identifier, the P01 source (fixture, origin and revision),
the affected order, both quantities, the comparison/pack digests and the actual verification
result against the committed CLI evidence. On the reference recorded run it selects
`P01-F-1530`: Friday 3.125000 → Monday 3.000000, one of two orders affected, EUR 300 extra
reserved. Other inputs derive the affected row from the computed result. Keyboard activation
and focus return are supported, and the JSON export sits inside the summary as a secondary
action.

![Inline Policy Lab comparison evidence summary](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s26-policy-evidence.png)

Evidence: `evidence/s26/policy-evidence.json` (desktop, keyboard, download and 390 px checks);
verification record `docs/verification/s26-inline-evidence-summary.md`.
