# Releases

Release notes and evidence artifacts are published as GitHub Releases. A release
is tagged from a protected `main` commit whose CI run passed, and it carries the
evidence for the acceptance gates covered by that step.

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

## Release rules

- A release requires the acceptance gates covered by its step to have evidence
  on the release commit.
- Evidence packs are reproducible: `pnpm verify` rebuilds the journal and
  digests and fails on the first mismatch.
- Release notes are written in English and never record current calendar dates.
- Larger steps produce a new tag; the release train is listed on the Roadmap
  page.
