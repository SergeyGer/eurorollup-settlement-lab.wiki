# Development setup

Requirements: Node.js 22 or newer and pnpm 9 or newer (`corepack enable`
provides pnpm).

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
pnpm scenario:golden
pnpm dev
```

## Repository layout

```text
apps/web             Browser replay and portfolio UI
apps/api             HTTP API, order worker and simulation worker
packages/dealing     Pure deterministic dealing engine
packages/policy-lab  Typed AI proposal schemas and adapters
packages/sdk         Typed partner SDK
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
