# Roadmap

**Latest release:** [`v1.2.0` — Settlement and protocol infrastructure](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.0).
The `v1.1.0` presentation update and the `v1.2.0` infrastructure update are complete. The
public presentation remediation (`v1.2.1`) is published; its only pending acceptance item is
the owner's physical phone playback/listening check. The trace/benchmark/evaluation
remediation (`v1.3.0`) is the active engineering programme.

Release 1.0 is delivered in documented steps. Each step is a GitHub Issue with
scope, acceptance evidence and specification references; milestone-sized steps
are tagged as GitHub Releases.

## Status

| Step | Focus | Status |
| --- | --- | --- |
| S00 | Repository publication and governance | Complete: protected `main`, Wiki, issue plan and security settings |
| S01 | Foundation: fixtures, money, calendar, replay | Released as `v0.1.0` |
| S02 | Settlement core and partner API | Released as `v0.2.0` |
| S03 | AI Policy Lab and P01 comparison | Released as `v0.3.0` |
| S04 | Live local model adapter and 40-prompt evaluation | Released as `v0.4.0` |
| S05 | Eligibility circuit, policy matrix and sponsored account lane | Released as `v0.5.0` |
| S06 | Controlled local rollup, protocol run and bridge withdrawal | Released as `v0.6.0` |
| S07 | Economics and operations | Released as `v0.7.0` |
| S08 | Verification gates A01–A09 and release candidate | Released as `v0.8.0` |
| S09 | Public replay and release packaging | Released as `v0.9.0` |
| S10 | 60-second release film | Released as `v1.0.0` |
| S08 | Verification gates A01-A09 | Planned |
| S09 | Public release | Planned |
| S10 | Release film | Planned |

## Exit evidence by step

| Step | Exit evidence |
| --- | --- |
| S00 | Protected `main`, Wiki, issue plan, security settings |
| S01 | G01 evidence pack, fixture tests, replay UI, `v0.1.0` |
| S02 | G01 via UI/API/SDK, dealing and invariant evidence, `v0.2.0` |
| S03 | P01 comparison pack, cross-runtime hash equality, `v0.3.0` |
| S04 | Typed contract, 40-prompt evaluation, `v0.4.0` |
| S05 | Persona matrix, sponsored receipts, proof vectors, `v0.5.0` |
| S06 | Protocol run, bridge trace, ADRs, `v0.6.0` |
| S07 | Benchmarks, drills, provider evaluation, `v0.7.0` |
| S08 | Per-gate artifacts and offline verifier, `v0.8.0` |
| S09 | Public replay and release package, `v1.0.0` |
| S10 | MP4, WebVTT and transcript |

## Acceptance gates

Release 1.0 requires A01-A09 evidence attached to its release commit: A01
portfolio, A02 NAV and dealing, A03 eligibility, A04 account abstraction, A05
chain, A06 accounting, A07 economics and operations, A08 public release, A09 AI
Policy Lab.

## Working agreements

Pull requests and green CI are required on `main`; linear history, no force
pushes. Money is integer base units. Simulation results are reproducible from
canonical JSON hashes. Model output never executes directly. Repository
documentation is English and does not record current calendar dates.

## Release train

Published: `v0.1.0` Foundation, `v0.2.0` Settlement core, `v0.3.0` AI Policy
Lab, `v0.4.0` Live model adapter, `v0.5.0` Eligibility and sponsorship.
Planned: `v0.6.0` Pinned local rollup, `v0.7.0` Economics and operations,
`v0.8.0` Verification gates, `v1.0.0` Public release.

See the Releases page for published artifacts.

## Remediation programme

The published `v1.2.0` remediation specification splits the next delivery into two
independently publishable milestones, tracked as GitHub Issues:

- **M9 · Public presentation remediation (`v1.2.1`)** — README diet and content relocation;
  direct addressable replay views and first-click destinations; version consistency with a
  stale-link test; inline comparison evidence summary; film recut and media acceptance.
  Tracking issues: [#86](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/86)
  through #90.
- **M10 · Trace, benchmark and evaluation remediation (`v1.3.0`)** — sponsored order to L1
  blob trace pack; T1–T6 platform acceptance and recovery; contract-backed per-order
  latency benchmark; frozen held-out 40-prompt evaluation; handover, portability and
  release sign-off. Tracking issues:
  [#96](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/96) through #95.

The public presentation release ships once its own checks pass and does not wait for the
engineering benchmark runs.


## Handover readiness

The `v1.3.0` handover gate table and maintainer checklist are recorded in
[Handover](Handover). The release is **withheld**: AI-01 still needs a model-capacity or gate decision. Native
Windows portability is qualified by the recorded native `windows-latest` run.
