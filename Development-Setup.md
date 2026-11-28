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

## Repository layout

```text
apps/web             Browser replay and Local API lab ticket
apps/api             Local partner API, event log and outbox worker
packages/dealing     Pure deterministic dealing engine
packages/policy-lab  Proposal schema, draft revisions, P01 two-branch replay and live model adapter
packages/eligibility Eligibility policy, Noir prover, receipt verification and A03 evidence
circuits             Pinned Noir eligibility circuit and offline hash tools
packages/sdk         Typed partner SDK and HTTP client
contracts            Foundry contracts
circuits             Noir eligibility circuit and vectors
fixtures             Frozen synthetic inputs
schemas              Versioned JSON Schemas
evidence             Committed evidence packs
docs                 Architecture, plan, fixtures, evidence, ADRs
```

## Working agreements

- One issue per step; pull requests close issues and require green CI.
- English documentation; no current calendar dates.
- Integer base units for money; deterministic replay tests for every rule.
- Never commit credentials. The maintainer's `.git-token` is ignored.
- Fixtures are frozen inputs; do not edit expected values to pass a test.
