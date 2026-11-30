# Handover readiness

The release-evidence and sign-off record for the candidate engineering revision is
`evidence/s32/handover.json`. The `v1.3.0` release is **withheld**, not passed.

| Gate | Disposition |
| --- | --- |
| Public entry points | qualified |
| Film and UI | qualified with the recorded owner-accepted physical-device fallback |
| Order trace | qualified |
| Cost and latency | qualified |
| Policy evaluation (AI-01) | **incomplete** — strict held-out thresholds not met; user decision needed |
| Portability | **incomplete** — Linux verified, native Windows not available on this host |
| Deferred user study | qualified (owner-approved deferral remains visible) |

Maintainer checks: 26/26 passed on candidate commit `94d261b`; commands/exit codes are in the
handover record. Required user actions: choose the AI-01 path (faster model host/GPU, approved
documented operator-deadline/model substitution, or gate revision) and provide a native-Windows
checkout record or approve recording it as an open follow-up.
