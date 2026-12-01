# Roadmap

**Latest published release:** [`v1.2.1` — Public presentation remediation](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.1).
`v1.3.0` is **withheld**: no tag, release or version bump. The only incomplete handover gate is
AI-01, whose genuine product-model acceptance run was not performed because no suitable GPU host
or authorized free GPU runner is available and paid rental is not approved. See [[Handover]].

## Remediation programme

The v1.2.0 remediation specification split delivery into two milestones, tracked as GitHub
Issues under the v1.2.0 remediation roadmap
([#96](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/96)).

| Milestone | Issue | Status |
| --- | --- | --- |
| M9 · Public presentation (`v1.2.1`) | [#86–#90](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/86) | **Complete and published**; film physical-device playback is the owner-accepted mobile-emulation fallback with the limitation recorded on the release page |
| M10 · Trace, benchmark and evaluation (`v1.3.0`) | [#91–#95](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/91) | **Trace, acceptance and benchmark complete**; AI-01 acceptance run deferred (no suitable host); handover prepared and release withheld |

### M10 detail

| Step | Issue | Status |
| --- | --- | --- |
| S28 TRACE-01 | [#91](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/91) | Complete: sponsored order → EntryPoint → business event → L2 block → batcher blob → beacon slot → L1 finality, independent deriving verifier, API/SDK and read-only public recording |
| S29 T1–T6 | [#92](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/92) | Complete: golden order, continuous trace, duplicate/restart recovery, canonical anchors, five negative controls, operating evidence and cost reporting |
| S30 BENCH-01 | [#93](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/93) | Complete: six contract-backed raw runs, hash-correlated per-order p95 ≈ 29.9 s, reproducible rebuild and the corrected 12-block selection |
| S31 AI-01 | [#94](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/94) | **Deferred — acceptance run not performed (no suitable host).** Frozen set 3.0.0, product adapter guardrails, failure behaviour and blind label review are complete; 40/40 is the label agreement in the blind review performed by an AI subagent (not an independent human reviewer). The genuine qwen3:4b product-model run at the product 15 s/two-attempt settings is deferred until a suitable authorized GPU host exists; no CPU reruns or threshold changes were made. |
| S32 Handover | [#95](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/95) | Prepared: gate table and 26/26 maintainer checks; Native Windows qualified by a real GitHub Actions `windows-latest` run; `v1.3.0` withheld |

## Historical milestones

| Milestone | Release | Status |
| --- | --- | --- |
| M0–M6 original delivery | `v0.1.0`–`v1.0.0` | Complete |
| M7 presentation update | `v1.1.0` | Complete |
| M8 settlement and protocol infrastructure | `v1.2.0` | Complete |
| M9 public presentation remediation | `v1.2.1` | Complete and published |
| M10 trace/benchmark/evaluation remediation | `v1.3.0` | Withheld — AI-01 acceptance run deferred |

## Release train

| Tag | Contents |
| --- | --- |
| `v0.1.0`–`v0.9.0` | Foundation, settlement core, Policy Lab, live adapter, eligibility/sponsorship, controlled rollup, economics/operations, verification and public replay |
| `v1.0.0` | Public release: replay, evidence packs, 60-second film and captions |
| `v1.1.0` | Presentation update: owner-approved artwork, re-cut film and accessible player |
| `v1.2.0` | Settlement and protocol infrastructure: settlement pack, eligibility, sponsorship, consensus blob lane, reconciliation and 19-gate acceptance |
| `v1.2.1` | Public presentation remediation: README/Wiki navigation, direct views, inline evidence, re-cut film and decoded media acceptance — **current public release** |
| `v1.3.0` | **Not published / withheld** until AI-01 is accepted on a suitable host |

## Acceptance gates

The historical A01–A09 release matrix remains published with the releases. The remediation
programme adds TRACE-01/T1–T6, BENCH-01 and AI-01; their current evidence is described in
[[Evidence and Verification]] and the handover record. AI-01 is the only incomplete shipping
gate and no threshold or product-setting change was made to make the release possible.

## Working agreements

Pull requests and green CI are required on `main`; linear history, no force pushes. Money is
integer base units. Simulation results are reproducible from canonical JSON hashes. Model
output never executes directly. Documentation is English and does not record current calendar
dates; chat reports are Russian.
