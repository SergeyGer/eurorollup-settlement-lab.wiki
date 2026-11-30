# Status

## Current release

**[`v1.2.1`](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.1) —
public presentation remediation.** The release page attaches the deterministic source
archive, the carried 60-second film with separate WebVTT captions and transcript, the public
and playback checks, the release-check matrix, the package record, the independent
acceptance record, the release attestation and checksums.

- Public presentation gates PUB-01/02/03, UI-01 and FILM-01 automated checks: qualified
  (FILM-01 11/11 automated).
- FILM-01 physical phone playback/listening: **accepted alternative with a recorded
  limitation**. The owner confirmed a physical device is not available; the mobile-emulation
  fast decode/seek and captions checks are accepted, and physical playback/speaker listening
  remain unmeasured (not claimed as passed).
- Release matrix: 8 pass, 1 pass with recorded limitations (A05), 0 pending, 0 failed.
- Independent acceptance (v1.2.0 infrastructure milestone): 19/19 gates qualified.
- Public replay: <https://sergeyger.github.io/eurorollup-settlement-lab/>.
- Current media reference: `docs/release/current.json` in the repository.

## Active remediation

The published remediation specification splits the next delivery into:

- **M9 · Public presentation remediation (`v1.2.1`)** — complete: README diet and content
  relocation, direct addressable views and first-click destinations, version consistency and
  the stale-link guard, inline comparison evidence summary, film recut and automated media
  acceptance; physical-device playback is the owner-accepted emulator alternative with the
  limitation recorded. Tracking issue:
  [#86](https://github.com/SergeyGer/eurorollup-settlement-lab/issues/86) through #90.
- **M10 · Trace, benchmark and evaluation remediation (`v1.3.0`)**
  - S28 TRACE-01 sponsored order → L1 blob trace pack, API/SDK extension and read-only
    public recording: done.
  - S29 platform acceptance T1–T6, duplicate/restart recovery, negative tests and cost
    reporting: done (`pnpm s29:verify`).
  - S30 contract-backed per-order benchmark: six raw runs, corrected per-order p95 ≈ 29.9 s,
    L1 cost per success and the 12-block selection (changed from the historical 4-block
    baseline) recorded (`pnpm s30:verify`). — sponsored order to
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
