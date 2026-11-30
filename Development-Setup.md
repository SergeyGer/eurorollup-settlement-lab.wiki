# Development setup

Requirements: Node.js 22 or newer and pnpm 9 or newer (`corepack enable`
provides pnpm).

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
pnpm scenario:golden
pnpm scenario:api
pnpm policy:replay
pnpm policy:verify
pnpm policy:eval -- --verify-only
pnpm verify --pack evidence/g01   # also accepts evidence/g01/manifest.json
pnpm dev
pnpm api
pnpm demo              # alias of demo:partner
pnpm api:openapi
pnpm devnet:up && pnpm devnet:down
pnpm check:line-endings
pnpm release:attest:verify
pnpm check:links
pnpm release:checks && pnpm release:verify
pnpm check:line-endings
pnpm check:sessions
pnpm check:film
pnpm check:social
```

The `--pack` argument accepts either the pack directory or its `manifest.json`; the
earlier manifest-only example was fixed in the repository CLI.

## Commands

The canonical list is `package.json`; these are the reader-facing groups.

### Browser and API

```bash
pnpm dev                 # recorded replay, Local API lab and AI Policy Lab
pnpm api                 # local partner API on http://127.0.0.1:3000
pnpm demo                # SDK quickstart (alias of demo:partner): G01 orders over HTTP
pnpm api:openapi         # regenerate docs/api/openapi.json
```

### Tests, scenarios and evidence

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
pnpm scenario:golden      # replay G01 and write its evidence pack
pnpm scenario:api         # regenerate the A02 and A06 API evidence
pnpm policy:replay        # replay the P01 comparison
pnpm policy:verify        # verify the committed P01 pack
pnpm verify --pack evidence/g01
pnpm eligibility:matrix -- --check
pnpm eligibility:verify
pnpm aa:verify
pnpm a05:verify
pnpm a07:verify
pnpm s15:verify           # each gate verifier is a separate command (s15 through s21)
```

### Rollup devnet and lanes

```bash
pnpm devnet:up            # alias of devnet:local:up (controlled local OP Stack)
pnpm devnet:down          # alias of devnet:local:down
pnpm local:evidence       # capture the A05 protocol and bridge evidence
pnpm net01:up             # consensus-backed blob-DA lane
pnpm net01:down
```

### Model and release

```bash
pnpm policy:model:status  # provider, pinned model, digest, prompt version
pnpm policy:eval          # 40-prompt evaluation (needs Ollama)
pnpm policy:record        # capture a genuine live proposal
pnpm release:package      # deterministic source archive + MANIFEST.json
pnpm a08:public-check
pnpm a08:verify
pnpm release:checks && pnpm release:verify
pnpm release:attest && pnpm release:attest:verify
pnpm check:readme
pnpm check:line-endings
pnpm check:sessions
pnpm check:film
pnpm check:social
pnpm check:links
```

The `--pack` argument accepts either the pack directory or its `manifest.json`.
Browser views run against frozen fixtures and need no wallet, model key or network; the
Local API lab is the only view that expects `pnpm api` to be running.

## Repository layout

## Repository layout

```text
apps/web             Browser replay, Local API lab and AI Policy Lab views
apps/api             Local partner API, event log, journal, outbox worker and scenario service
packages/dealing     Pure deterministic dealing engine shared by browser, CLI and worker
packages/policy-lab  Proposal schema, draft revisions and two-branch replay
packages/sdk         Typed partner SDK and HTTP client
packages/economics   Deterministic economics: reconciliation, cost experiment, funding guard
packages/eligibility Eligibility policy, Noir prover, receipt verification
contracts            Foundry contracts (spot router, fund vault, share token, settlement)
circuits             Pinned Noir eligibility circuit and vectors
devnet               Local OP Stack launcher, consensus lane and docs
fixtures             Frozen synthetic inputs (G01, P01, calendars, instruments)
schemas              Versioned JSON Schemas for receipts, journals and evidence packs
evidence             Committed evidence packs for released gates and release checks
benchmarks           Economics and operations drill evidence
media                Release film metadata, captions, transcript and card designs
docs                 Architecture, fixtures, plan, ADRs, API and verification notes
```

## Working agreements

- One issue per step; pull requests close issues and require green CI.
- English documentation; no current calendar dates.
- Integer base units for money; deterministic replay tests for every rule.
- Never commit credentials. The maintainer's `.git-token` is ignored.
- Fixtures are frozen inputs; do not edit expected values to pass a test.
