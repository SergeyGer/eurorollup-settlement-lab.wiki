# Status

## Current release

**[`v1.2.0`](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.0) —
settlement and protocol infrastructure.** The release page attaches the deterministic source
archive, the carried 60-second film with separate WebVTT captions and transcript, the public
and playback checks, the release-check matrix, the package record, the independent
acceptance record, the release attestation and checksums.

- Release matrix: 8 pass, 1 pass with recorded limitations (A05), 0 pending, 0 failed.
- Independent acceptance: 19/19 gates qualified, 0 incomplete, 0 failed.
- Public replay: <https://sergeyger.github.io/eurorollup-settlement-lab/>.
- Current media reference: `docs/release/current.json` in the repository.

## Active remediation

The published remediation specification splits the next delivery into:

- **M9 · Public presentation remediation (`v1.2.1`)** — README diet and content relocation
  (done), direct addressable views and first-click destinations (done), version
  consistency and the stale-link guard, inline comparison evidence summary, film recut and
  media acceptance. Tracking issue:
  [#86](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/86) through #90.
- **M10 · Trace, benchmark and evaluation remediation (`v1.3.0`)** — sponsored order to
  L1 blob trace pack, T1–T6 platform acceptance and recovery, contract-backed per-order
  latency benchmark, frozen held-out 40-prompt evaluation, handover and portability.
  Tracking: [#96](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/96)
  through #95.

## Historical releases

Earlier tagged releases remain addressable with their own reports and attachments:
`v1.1.0` (presentation update) and `v1.0.0` (final release). See [[Releases]] and
[[Release-Verification]].

## Working agreements

Documentation is English and records no current calendar dates; the repository CHANGELOG is
the versioned record. Every release is tagged from a protected `main` commit whose CI passed.
