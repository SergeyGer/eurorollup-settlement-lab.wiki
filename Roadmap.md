# Roadmap

Release 1.0 is delivered in documented steps. Each step is a GitHub Issue with
scope, acceptance evidence and specification references; milestone-sized steps
are tagged as GitHub Releases.

| Step | Focus | Exit evidence |
| --- | --- | --- |
| S00 | Repository publication and governance | Protected `main`, Wiki, issue plan, security settings |
| S01 | Foundation: fixtures, money, calendar, replay | G01 evidence pack, fixture tests, replay UI, `v0.1.0` |
| S02 | Settlement core and partner API | G01 via UI/API/SDK, dealing and invariant evidence, `v0.2.0` |
| S03 | Policy Lab simulation | P01 comparison pack, cross-runtime hash equality, `v0.3.0` |
| S04 | Live model adapter | Typed contract, 40-prompt evaluation, `v0.4.0` |
| S05 | Account abstraction and eligibility | Persona matrix, sponsored receipts, proof vectors, `v0.5.0` |
| S06 | Pinned local rollup | Protocol run, bridge trace, ADRs, `v0.6.0` |
| S07 | Economics and operations | Benchmarks, drills, provider evaluation, `v0.7.0` |
| S08 | Verification gates A01-A09 | Per-gate artifacts, offline verifier, `v0.8.0` |
| S09 | Public release | Public replay, release package, `v1.0.0` |
| S10 | Release film | MP4, WebVTT, transcript |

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
