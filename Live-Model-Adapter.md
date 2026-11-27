# Live Model Adapter

The AI Policy Lab can draft a typed rule proposal from a short English question
with a local model runtime. The model proposes; the deterministic engine still
computes every outcome.

## Pinned configuration

| Item | Value |
| --- | --- |
| Runtime | local Ollama at `http://127.0.0.1:11434` |
| Pinned model | `qwen3:4b` |
| Prompt version | `p01-live-v10` |
| Temperature / seed | `0` / `42` |
| Context / generation budget | 4096 tokens / 120 tokens |
| Attempt deadline | 15 s per attempt, one retry with schema feedback |
| Structured output | decoding schema with status/field enums and no additional properties |

The model content digest is recorded in the evaluation report and in the captured
live-model draft. `OLLAMA_MODEL` can override the model locally, but committed
evidence always records the model that produced it.

## Setup

```bash
ollama serve
ollama pull qwen3:4b
pnpm policy:model:status
```

## Behaviour

- One structured response per attempt; every parsed object is validated against
  the full proposal schema before it can become a draft.
- Malformed output is retried once with schema feedback. A second failure, a
  timeout or an unreachable runtime returns a recoverable error; the scenario API
  surfaces it as `503` with `Retry-After`.
- A failed free-text request is never silently replaced by the recorded preset;
  the recorded preset and manual editor stay usable.
- The adapter has no signing keys, shell tools, chain RPC methods or portfolio
  writes. The model never contributes numbers to the comparison.
- Raw free text remains session-local in persisted revisions.
- The first live request pays a one-time model and prompt-prefix warm-up.

## A09 evaluation

`pnpm policy:eval` runs 40 versioned prompts:

- 20 valid paraphrases with expected normalized fields;
- 10 ambiguous requests that must yield clarifications;
- 10 unsupported requests that must stay non-executable.

Thresholds: at least 18/20 exact valid drafts, 10/10 clarifications and 10/10
non-executable unsupported dispositions. The committed report passes 20/20,
10/10, 10/10 with no model errors and records settings, per-prompt elapsed time
and every failure. `pnpm policy:eval -- --verify-only` validates the committed
report without a runtime (CI); `--adapter mock` exercises the harness with a
scripted model (CI).

## Recorded capture

`pnpm policy:record` captures a genuine adapter proposal for the recorded P01
question into `fixtures/policy-lab/p01-recorded-proposal.json` and writes
`evidence/policy-lab/live-model-draft.json`. The deterministic comparison stays
in `evidence/policy-lab/p01-comparison.json`; model capture and computed
comparison are exported separately.

## Verification

`docs/policy-lab/live-model-adapter.md` and
`docs/verification/s04-live-model.md` in the repository record the contract,
failure table and test inventory. Release `v0.4.0` attaches the evaluation
report, the captured draft and the comparison pack.
