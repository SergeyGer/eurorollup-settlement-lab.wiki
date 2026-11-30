# Architecture

EuroRollup Settlement Lab is a TypeScript monorepo: one web application, an API
and worker, a relational projection, a pure dealing engine shared by the worker
and the browser, and a later pinned local rollup with Foundry contracts and a
Noir eligibility circuit.

## Components

| Component | Responsibility | Evidence |
| --- | --- | --- |
| Portfolio and partner API | Capture intents, disclose charges, present spendable and pending positions | Intent IDs, quote expiry, policy reasons, statements |
| Dealer, issuer and policy services | Seeded spot quotes, signed NAVs, eligibility roots with separate role identities | Signed input versions, valuation dates, policy epochs |
| EntryPoint, bundler and paymaster | Validate the smart account and sponsor approved operations within budget | UserOperation hashes, outer transaction hashes, deposit movements |
| Spot router, fund vault and share token | Atomic spot legs; escrow, allocation and share movement rules | Receipt events, cash and inventory legs, escrow and supply balances |
| Indexer, journal and verifier | Derive the per-asset journal; compare contract reads at the same block | Block hashes, finality, postings, reconciliation differences |
| AI Policy Lab and simulation worker | Validate and confirm a typed rule, freeze inputs, replay two branches | Proposal versions, confirmation digest, per-order changes, manifests |

Scenario storage has no settlement write credentials. The model adapter has one
capability: drafting a typed scenario.

## Two independent state fields

**Business state:** spot orders move through quoted, submitted, filled, expired
or declined; fund requests through reserved, awaiting NAV, allocated, redeemed,
cancelled or held. **Chain state:** submitted, unsafe, safe and finalized,
tracked independently. A blocked preflight has no transaction hash, and a
business intent remains attributed when execution fails.

## Determinism rules

1. Integer base units, decimal-string serialization, no floating-point money.
2. One pure dealing engine for worker, browser and CLI.
3. Replay from a snapshot before the first order, respecting observation time.
4. Isolated branch state; the confirmed policy patch is the only variable.
5. Canonical JSON with sorted keys and stable arrays; SHA-256 over UTF-8 bytes.
6. The same confirmed patch reproduces the same business digest everywhere.

## Money and rounding

dEUR and eFUND use 6 decimals, tWETH 18. Issued units round down and residual
cash returns to the investor. Zero-unit fills are rejected. The spot lane
charges a fixed EUR 0.05; the fund lane charges the investor EUR 0. Price
sources older than 60 seconds are refused.

## Reader journeys

| Journey | What a visitor can do |
| --- | --- |
| Investor portfolio | Buy or sell test wrapped ETH, subscribe or redeem fictional fund units, inspect cash reservations and policy holds. |
| Product owner workspace | Ask an English question about the weekly fund cutoff, inspect the typed rule change, confirm it and compare affected orders side by side. |
| Institutional developer | Place the same orders through the typed API, reproduce a scenario from saved policy versions and verify the evidence pack with a command-line verifier. |
| Issuer and operator | Publish a synthetic NAV, rotate an eligibility root, diagnose a delayed batch and recover a projection, each with a defined authority and audit event. |
| Public visitor | Watch the release film, step through the recorded settlement and run the reference policy comparison in the browser. |

Model output and computed simulation results are always labelled separately: a proposal is
not an execution, and every numerical outcome is calculated by the deterministic engine
after confirmation.

## Workspace and reader destinations

The full workspace inventory and command list live on [[Development-Setup]]; architecture
decisions are recorded in `docs/architecture/adr-01-execution.md` through
`docs/architecture/adr-04-authority-and-upgrades.md`.
