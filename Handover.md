# Handover readiness

The release-evidence and sign-off record for the engineering revision is
`evidence/s32/handover.json`. **`v1.3.0` is withheld**, not passed.

## Gate table

| Gate | Disposition |
| --- | --- |
| Public entry points | qualified (v1.2.1, README/Wiki, destination table, clean-session screenshots) |
| Film and UI | qualified with the owner-accepted physical-device fallback and its recorded limitation |
| Order trace | qualified (TRACE-01 + T1–T6, negative controls) |
| Cost and latency | qualified (six contract-backed runs, recomputable p95/cost, 12-block selection) |
| Policy evaluation (AI-01) | **acceptance run not performed — no suitable host**; frozen set 3.0.0, adapter and blind review ready; deferred |
| Portability | qualified — Linux checkout and real GitHub Actions Native Windows run |
| Deferred user study | qualified (owner-approved deferral remains visible) |

The maintainer checklist records 26/26 checks passing; commands, exit codes and environment
are in `evidence/s32/handover.json`.

## Why the release is withheld

The only incomplete shipping gate is AI-01. Its genuine product-model acceptance run
(qwen3:4b, product prompt/settings, frozen set 3.0.0, all 40 prompts, 15 s per attempt, two
attempts, timeouts included) was **not performed**: the owner has no GPU-host access, paid
rental is not approved and no suitable free/authorized GPU runner is available. The CPU-only
host cannot satisfy the product configuration; no CPU rerun, mock substitution or threshold
change is used.

The **40/40** figure in the AI-01 record is the label agreement in the blind review performed by
an AI subagent, not an independent human reviewer. The product adapter, visitor-path tests and
failure behaviour are complete.

## When a suitable host exists

Run `OLLAMA_MODEL=qwen3:4b S31_MODEL_TIMEOUT_MS=15000 pnpm s31:acceptance` on the frozen set, or
use the `ai01-gpu-acceptance` workflow on a self-hosted GPU runner. The verifier checks the
frozen digests, raw model responses, adapter decisions, attempt timings, full user latency and
the three category thresholds. Only after a passing result will S32 handover be regenerated and
`v1.3.0` considered for release; `v1.2.1` remains the public version meanwhile.
