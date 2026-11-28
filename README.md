# IA-ci

Shared, reusable GitHub Actions workflows for the Industrial Algebra
organization. Public by requirement: GitHub only allows workflows to call
reusable workflows from **public** repositories or the same repository —
private-repo reusable workflows are unreachable from our (public) product
repos, which is how the review-ingest pilot originally failed.

## Workflows

| Workflow | Purpose | Callers |
|---|---|---|
| `review-ingest.yml` | Land a closed PR's inline review comments on the Ijima org wall (`ns_ia_shared`) as memory — permalink `Url` citations, `Interpreted` evidence, content-hash dedup (200 store / 409 duplicate both success) | Ijima, Amari, Thatch |

Callers forward **all three secrets** (`IJIMA_REVIEW_INGEST_TOKEN`,
`IJIMA_INGEST_URL`, `IJIMA_TS_AUTH_KEY`) — reusable workflows inherit
nothing from their source repo. The runner joins the tailnet for the job's
duration via an ephemeral reusable auth key; the daemon URL rides a
secret, never a literal (topology privacy).

## Conventions

- Workflow files must be **topology-opaque**: no hostnames, no tailnet
  names, no literals that would leak deployment topology. Secrets carry
  all such values.
- License: Apache-2.0 (IA ecosystem standard).
