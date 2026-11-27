# Rollup devnet and protocol evidence

S06 adds a reproducible two-layer OP Stack network and the A05 evidence for batch
publication and one canonical ETH withdrawal.

## Components

| Layer | Component | Reference |
| --- | --- | --- |
| L1 | execution | anvil (Foundry 1.10.1), Cancun hardfork, chain id `11155111`, synthetic two-second block clock |
| L2 execution | op-reth `v2.4.0` | pinned image |
| L2 consensus | op-node `v1.19.3` sequencer | pinned image |
| Batch submission | op-batcher `v1.16.11`, calldata DA | pinned image |
| Output proposals | op-proposer `v1.16.3` | pinned image |
| L1 contracts | op-deployer `v0.6.0` custom intent | pinned GitHub release binary |

The L2 chain id is `16584`, the L2 block time is two seconds and the gas limit is
60,000,000. The launcher records the resolved image digests in
`evidence/a05/protocol-run.json`.

## Commands

```bash
pnpm devnet:local:up     # deploy the L1 contracts and start the network
pnpm local:evidence      # capture evidence/a05/protocol-run.json and bridge-trace.json
pnpm a05:verify          # verify the committed packs offline (also in CI)
pnpm devnet:local:down   # stop the network
```

## What the evidence shows

- A 0.5 ETH deposit travels from L1 through the portal and is minted on L2.
- Six labelled L2 settlement transactions are published as ten calldata batch
  transactions on the batch inbox, and the L2 safe head advances to cover them.
- A 0.1 ETH withdrawal is initiated on L2, proven against dispute game 17,
  resolved to `DEFENDER_WINS`, and finalized through the portal. The recipient
  receives exactly `100000000000000000` wei via the L1CrossDomainMessenger relay.
- The real portal timers (604800 s proof maturity, 302400 s dispute-game
  finality, 302400 s game clock, 10800 s clock extension) are recorded; the
  private anvil clock acceleration used to satisfy them is recorded too.

## Known limitations

- The local L1 is execution-only: no L1 consensus client, no beacon API and no
  blob sidecars. Batches therefore use calldata mode and the evidence marks
  `blobDataAvailability: false`. Blob DA remains an open gap.
- L1 consensus finality is not modelled; L2 safe/finalized heads come from
  op-node.
- The production timers are satisfied with a recorded private-clock
  acceleration, which does not measure production latency.

Architecture decisions: `docs/architecture/adr-01-execution.md` to
`docs/architecture/adr-04-authority-and-upgrades.md`. Verification record:
`docs/verification/s06-protocol-run.md`.
