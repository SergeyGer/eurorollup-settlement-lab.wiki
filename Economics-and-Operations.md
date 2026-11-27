# Economics and operations

S07 instruments both sides of the settlement charge and documents the operating
drills that back the A07 gate.

## Measured bundle reconciliation

A real two-operation sponsored ERC-4337 bundle is measured on a local Anvil chain:
one successful call and one included failure in a single `handleOps` transaction
(pinned EntryPoint `v0.7.0`, SimpleAccount factory, VerifyingPaymaster). The
reconciliation records:

- sponsor payment and bundler beneficiary balance movement in wei;
- per-operation gas, cost, success flag and user charge;
- allocations by measured gas with a separate failed/unattributable bucket and an
  explicit residual; allocations plus residual reproduce the bundle total exactly;
- named reconciliation differences instead of hidden adjustments;
- an explicit 0.05 dEUR investor charge leg and a timestamped demo EUR/ETH
  conversion; unavailable L1 data fee and operator fee are recorded as null.

## Interactive cost experiment

`pnpm a07:economics` writes five scenarios: observed default, cheap DA, low batch
utilization, lower investor fee and higher volume. Each reports the sponsor cost per
order, contribution per successful order, daily sponsorship need, remaining budget,
the first daily order count that exhausts the budget and the break-even investor
charge. Missing inputs display as unavailable, never zero.

The browser view **Economics & operations** shows the observed bundle beside an
editable scenario; the API exposes `GET /v1/economics/observed`,
`POST /v1/economics/scenario` and `GET /v1/operations/dashboard`.

## Operating drills

| Drill | Evidence |
| --- | --- |
| RPC failover (two-node lab, chain id and finalized checkpoint verified) | `benchmarks/rpc-failover.json` |
| Batch publication pause/restore on the local OP Stack devnet | `benchmarks/batch-publication-drill.json` |
| Indexer restore with a refused corrupted statement | `benchmarks/indexer-restore.json` |
| Delayed NAV source with a single valid release | `benchmarks/nav-source-drill.json` |
| Performance publication: 200 portfolio reads and 30 real proof generations | `benchmarks/performance.json` |
| Operating dashboard snapshot, provider evaluation, incident postmortem | `benchmarks/operations-dashboard.json`, `benchmarks/provider-evaluation.json`, `benchmarks/incident-report.json` |

## Commands

```bash
pnpm a07:economics    # measure the bundle and regenerate the economics evidence
pnpm a07:operations   # run the RPC, indexer, delayed-NAV and performance drills
pnpm a07:batch-drill  # batch publication drill (requires pnpm devnet:local:up)
pnpm a07:verify       # offline verification of all A07 evidence (also in CI)
```

Documentation: `docs/economics/README.md` and `docs/operations/`. Release assets:
`v0.7.0`.
