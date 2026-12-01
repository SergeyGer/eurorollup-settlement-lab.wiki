# Security

EuroRollup Settlement Lab is a synthetic-data research sandbox, not a production
settlement system. It holds no real funds, identities or market data.

## Repository controls

- `main` is protected: pull request required, required CI status checks, linear
  history, no force pushes, no branch deletion.
- Dependabot alerts and Dependabot security updates are enabled.
- Dependabot malware alerts are enabled where the platform exposes the setting.
- Secret scanning and push protection are enabled.
- Private vulnerability reporting is enabled.
- Local credentials, including the maintainer's `.git-token`, are ignored and
  never committed.
- Current alert audit: **0 open Dependabot, code-scanning and secret-scanning alerts**.
  Dependabot security updates are enabled; secret-scanning non-provider patterns and
  validity checks are disabled by repository settings.

## Reporting

Do not open a public issue for a suspected vulnerability. Use the repository
Security tab ("Report a vulnerability") for private reporting. Include the
affected component, release or commit, reproduction steps and expected versus
actual behaviour.

## Model and scenario boundaries

The model adapter has no signing keys, shell tools, chain RPC write methods or
portfolio write access. Scenario storage has no settlement write credentials.
Model output is validated against a strict schema and never reaches confirmation
unless it is a typed, supported proposal.
