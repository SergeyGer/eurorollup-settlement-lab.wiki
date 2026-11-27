# Account Abstraction

The A04 evidence demonstrates three real sponsored UserOperations against the
pinned ERC-4337 EntryPoint v0.7.0 on a local Anvil chain.

## Configuration

- EntryPoint, SimpleAccountFactory, SimpleAccount and VerifyingPaymaster come from
  `@account-abstraction/contracts@0.7.0` prebuilt artifacts (no Solidity
  compilation required).
- The sponsor signs an expiring permit over the normalised UserOperation hash,
  the paymaster address, the chain id and the validity window
  (`validUntil`, `validAfter`).
- The paymaster holds its native deposit at the EntryPoint; validation checks the
  account signature, the sponsor permit and the required prefund.

## Observed cases

| Case | Kind | Observation |
| --- | --- | --- |
| A04-C01 | sponsored success | `UserOperationEvent success=true`, sponsor deposit decreases exactly by `actualGasCost`, user charge 0 |
| A04-C02 | included failure | inner call reverts, `UserOperationEvent success=false`, sponsor still pays, user charge 0 |
| A04-C03 | exhausted sponsor | bundle status 0, no `UserOperationEvent`, `FailedOp(0, AA31 paymaster deposit too low)`, deposit unchanged |

`evidence/a04/aa-receipts.json` records userOp hashes, outer transaction hashes,
inclusion block, gas used, permit windows and sponsor deposit movements.

## Verification

CI cannot start a chain, so `pnpm aa:verify` checks the committed receipts:
three observed cases, hash presence matching inclusion, deposit delta equal to
the negative actual gas cost for included operations and zero for the exhausted
sponsor, zero user charge, expiring permits signed by the recorded sponsor
signer, valid addresses and pinned artifact versions.

## Reproduce locally

```bash
pnpm aa:scenario   # starts Anvil, deploys, observes the three cases
pnpm aa:verify
```

Full documentation: `docs/aa/account-abstraction.md` in the repository.
