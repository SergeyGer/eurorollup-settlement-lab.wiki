# EuroRollup Settlement Lab

An open-source euro settlement sandbox for crypto trades and tokenized fund
orders, with an AI Policy Lab that turns a plain-English dealing-rule question
into a confirmed, replayable comparison.

**Synthetic data only.** The sandbox uses invented balances, prices, instruments
and identities. It moves no real funds, serves no real investors, and is not
financial, legal or regulatory advice.

![Owner-approved EuroRollup Settlement Lab social preview: a fund order moves through euro clearing to an OP Stack Layer 2 settlement record, with an AI-proposed rule kept for human review](https://raw.githubusercontent.com/SergeyGer/eurorollup-settlement-lab/main/media/social-preview/approved-1280x640.png)

## Latest release

[`v1.2.1` — Public presentation remediation](https://github.com/SergeyGer/eurorollup-settlement-lab/releases/tag/v1.2.1)
adds direct addressable public views, inline Policy Lab comparison evidence, a re-cut 60-second film and version-consistent navigation. It builds on the settlement pack with a canonical witness and tamper refusal, on-chain eligibility,
sponsored orders, a consensus-backed blob-DA lane with an independent deriving verifier,
canonical reconciliation and reorg recovery, operations benchmarks and money/authority
reconciliation, and the 19-gate [independent acceptance record](https://github.com/SergeyGer/eurorollup-settlement-lab/blob/main/docs/verification/s22-independent-acceptance.md).
The carried 60-second film is attached to the release with separate WebVTT captions.

## What the project demonstrates

A crypto purchase has filled while a fund subscription waits for its net asset
value (NAV). EuroRollup shows exactly when cash becomes an asset, reserves
pending cash explicitly, and links every state change to a reproducible receipt.

- **Investor portfolio** — buy or sell test wrapped ETH, subscribe or redeem
  fictional fund units, inspect cash reservations and policy holds.
- **Product owner workspace** — ask an English question about the weekly fund
  cutoff, inspect the typed rule change, confirm it and compare affected orders.
- **Institutional developer** — place the same orders through the typed API and
  verify the evidence pack with a command-line verifier.
- **Public visitor** — watch the release film, step through the recorded
  settlement and run the reference policy comparison in the browser.

## Golden fixtures

The frozen G01 portfolio lifecycle and P01 Friday-cutoff experiment are summarised with
their checkpoints, calendars and fixture file links on [[Fixtures]]; the Policy Lab
comparison and its inline evidence summary are on [[Policy-Lab]]. The reference results are
EUR 799.95 spendable after the EUR 200 spot fill plus fee, 3.125000 eFUND after the EUR 300
reservation settles at NAV 96.00, and F-1530 moving from Friday 3.125000 to Monday 3.000000
units when the cutoff moves from 16:00 to 15:00 UTC.

## Start here

- [[Release-Film]] — 60-second film re-cut with separate captions, transcript and the accessible browser player
- [[Public-Replay]] — public replay URL, downloadable release package and A08 public checks
- [[Release-Verification]] — A01–A09 gate matrix, offline release-check verifier and release candidate
- [[Economics-and-Operations]] — measured bundle reconciliation, cost experiment, drills and dashboard
- [[Rollup-Devnet]] — controlled local OP Stack, protocol-run and bridge evidence
- [[Architecture]] — components, settlement states and determinism rules
- [[Fixtures]] — G01, P01, calendar and instruments
- [[Roadmap]] — delivery steps and release train
- [[Evidence-and-Verification]] — reproducible packs and the verifier
- [[Development-Setup]] — local commands and repository layout
- [[Security]] — controls, reporting and scope
- [[Partner API]] — endpoints, roles, idempotency and error contract
- [[Policy Lab]] — the Friday cutoff experiment, contract and digests
- [[Live Model Adapter]] — pinned local model, failure policy and A09 evaluation
- [[Eligibility and Sponsorship]] — Noir proofs, three personas and policy gaps
- [[Account Abstraction]] — sponsored UserOperations and offline receipts
- [[Releases]] — published versions and evidence artifacts
- [[Glossary]] — shared vocabulary

## Status

The current release is **`v1.2.1`** — public presentation remediation: shorter README with Wiki delegation, direct addressable views, inline comparison evidence, version-consistent navigation and a re-cut 60-second film. Built on `v1.2.0` —
settlement and protocol infrastructure: settlement pack with canonical witness and tamper
refusal, on-chain eligibility, sponsored orders, the consensus-backed blob-DA lane with an
independent deriving verifier, canonical reconciliation and reorg recovery, operations
benchmarks, money/authority reconciliation and the 19-gate independent acceptance record.

The public presentation remediation (`v1.2.1`: README/reader navigation, direct public
views, inline comparison evidence and film recut) is published; physical-phone playback is
an owner-accepted mobile-emulation alternative with the limitation recorded. The engineering
remediation release `v1.3.0` is **withheld**: AI-01's genuine product-model acceptance run was
not performed because no suitable GPU host is available. See [[Status]] for the detailed
current state and [[Roadmap]] for the delivery train.

- `v1.2.1` — public presentation remediation (current; physical-device playback accepted as a recorded mobile-emulation alternative).
- `v1.3.0` — **not published / withheld**; AI-01 acceptance run deferred until a suitable GPU host exists.
- `v1.2.0` — settlement and protocol infrastructure.
- `v1.1.0` — presentation update: owner-approved C2 artwork, re-cut 60-second film with
  separate WebVTT captions and an accessible player, README/Wiki navigation, portability
  and release attestations.
- `v1.0.0` — final release: 60-second English-narrated film, public replay, downloadable
  package and the complete A01–A09 matrix (A05 with recorded chain-lane limitations).
- `v0.1.0`–`v0.9.0` — foundation, settlement core, AI Policy Lab, live local model,
  eligibility/sponsorship, controlled rollup devnet, economics/operations, release
  verification and public replay.

The source specification is preserved at `docs/reference/specification.md`. Fixture dates
are test content; documentation records no current calendar dates.
