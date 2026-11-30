# Public replay and release package

The sandbox is published as a static browser replay on GitHub Pages:

<https://sergeyger.github.io/eurorollup-settlement-lab/>

It needs no wallet, model key or network connection; every view runs against frozen
fixtures. The local API lab is the only view that expects a running local API.

## Current release

The current release is `v1.2.0` (settlement and protocol infrastructure); the replay and its
release film are published from the protected `main` branch, and earlier tagged releases stay
addressable. The current media reference is `docs/release/current.json`.

## Release film view

The replay includes a **Release film** tab with inline desktop/mobile playback, separate
English captions (off by default), transcript, MP4 download and the repository address.
See [[Release-Film]].

## What the replay contains

- Recorded G01 settlement replay with the portfolio, receipts and journal.
- Local API lab driven through the typed SDK.
- AI Policy Lab with the P01 two-branch comparison.
- Eligibility and sponsorship policy matrix and sponsored account receipts.
- Economics and operations: observed bundle reconciliation, editable cost scenario
  and the operating dashboard snapshot.

## Downloadable package

The GitHub Release attaches a deterministic source archive of the release commit with
a SHA-256 `MANIFEST.json`. `pnpm release:package` builds the archive, re-extracts it and
verifies every manifest entry; the record is `evidence/a08/release-package.json`.

## A08 public checks

`pnpm a08:public-check` records, without authentication:

- the public replay HTTP status, title and application mount;
- all five views rendered in a clean Playwright Chromium context, no page errors and
  expected local-API connection messages recorded separately;
- screenshots under `docs/media/`;
- representative documented quickstart commands;
- repository, Wiki and Releases links returning HTTP 200;
- the downloadable package extracted and matched against its manifest.

`pnpm a08:verify` verifies the record offline and is part of the release-check matrix.
A08 **passes** on the current release commit with the completed release film; the current
gate matrix is on [[Release-Verification]] and in `evidence/release-checks.json`. The film is
published on [[Release-Film]].

## Replay preview

The recorded G01 settlement runs the pure dealing engine locally. While the fund request
awaits its authorized NAV, EUR 300.00 is shown once as pending cash and is not counted as a
holding:

![Recorded replay: spendable EUR 499.95 and EUR 300.00 pending while awaiting NAV](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s01-portfolio-reserved.jpg)

The Local API lab drives the partner API through the typed SDK; after NAV publication the
reservation becomes 3.125000 eFUND and the marked portfolio stays at EUR 999.95:

![Local API lab: EUR 300.00 pending while the fund request awaits its NAV](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s02-live-pending.jpg)
![Local API lab after allocation: 3.125000 eFUND at NAV 96.00](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/docs/media/s02-live-allocated.jpg)

The Policy Lab preview and its inline evidence summary are shown on [[Policy-Lab]]. Every
figure is reproducible from the frozen fixtures; see [[Fixtures]] and
[[Evidence-and-Verification]].
