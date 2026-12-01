# Handover readiness

The release-evidence and sign-off record for the candidate engineering revision is
`evidence/s32/handover.json`. The `v1.3.0` release is **withheld**, not passed.

| Gate | Disposition |
| --- | --- |
| Public entry points | qualified |
| Film and UI | qualified with the recorded owner-accepted physical-device fallback |
| Order trace | qualified |
| Cost and latency | qualified |
| Policy evaluation (AI-01) | **acceptance run not performed — no suitable host**; final set 3.0.0, blind review and adapter ready; deferred |
| Portability | qualified — Linux checkout and real GitHub Actions native Windows run |
| Deferred user study | qualified (owner-approved deferral remains visible) |

Maintainer checks: 26/26 passed on candidate commit `94d261b`; commands/exit codes are in the
handover record. Required user actions: choose the AI-01 path (faster model host/GPU, approved
documented operator-deadline/model substitution, or gate revision) and provide a native-Windows
checkout record or approve recording it as an open follow-up.
