# Status

## Current release

**[`v1.2.1`](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.1) — Public presentation remediation** is the current public version. The release page attaches the deterministic source archive, the re-cut 60-second film with separate WebVTT captions and transcript, public/playback checks, the release-check matrix, package record, independent acceptance record, release attestation and checksums.

- PUB-01/02/03, UI-01 and FILM-01 automated checks: qualified (FILM-01 11/11 automated).
- FILM-01 physical phone playback/listening: **owner-accepted mobile-emulation alternative with a recorded limitation**; physical playback/speaker listening remain unmeasured and are not claimed as passed.
- Release matrix: 8 pass, 1 pass with recorded limitations (A05), 0 pending, 0 failed.
- Independent acceptance (v1.2.0 infrastructure milestone): 19/19 gates qualified.
- Public replay: <https://sergeyger.github.io/eurorollup-settlement-lab/>.

## Remediation programme

- **M9 · Public presentation remediation (`v1.2.1`) — complete and published.** README/Wiki navigation, direct addressable views, version consistency, inline Policy Lab evidence and re-cut film.
- **M10 · Trace, benchmark and evaluation remediation (`v1.3.0`) — engineering work complete except AI-01 acceptance; release withheld.**
  - S28 TRACE-01: complete — sponsored order → EntryPoint → `OrderSettled` → L2 block → batcher blob → beacon → L1 finality, independent deriving verifier; API/SDK and read-only `?view=trace`.
  - S29 T1–T6: complete — golden order, continuous trace, duplicate/restart recovery, canonical anchors, five negative controls and cost reporting.
  - S30 BENCH-01: complete — six contract-backed raw runs, corrected per-order p95 ≈ 29.9 s, reproducible rebuild and 12-block selection.
  - S31 AI-01: **acceptance run not performed — no suitable host.** Frozen set 3.0.0 (20 valid / 10 incomplete / 10 unsupported), product adapter guardrails in the visitor path, failure behaviour and blind label review are complete. **40/40 is the label agreement in the blind review performed by an AI subagent (not an independent human reviewer).** The genuine qwen3:4b product-model acceptance run at the product 15 s / two-attempt settings is deferred until a suitable authorized GPU host exists; no CPU reruns or threshold changes were made.
  - S32 Handover: prepared — gate table and 26/26 maintainer checks; Native Windows qualified by a real GitHub Actions `windows-latest` run; `v1.3.0` withheld.
- Tracking: [#94](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/94), [#95](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/95), roadmap [#96](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/96).

## Release status

- Public version: **`v1.2.1`**.
- `v1.3.0`: **withheld** — no tag, release or version bump. Decision follows the actual AI-01 acceptance result when a suitable host becomes available.
- Historical releases: `v1.1.0` (presentation update), `v1.2.0` (settlement/protocol infrastructure) and `v1.0.0` remain addressable from the Releases page.

## Security and operations

- 0 open Dependabot, code-scanning and secret-scanning alerts at the current audit; Dependabot alerts/security updates, secret scanning, push protection and private vulnerability reporting are enabled. See [[Security]].
- The five-participant usability pilot remains an owner-approved deferral; the published script and accessibility checklist are the current fallback and are separate from the shipping gates.

## Working agreements

Documentation is English and records no current calendar dates; the repository CHANGELOG is the versioned record. Every release is tagged from a protected `main` commit whose CI passed.
