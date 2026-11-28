# Org-level Configuration for legendu-net

- `.github/workflows/` — Reusable `workflow_call` definitions (and `self-*.yaml` callers for this repo).
- `workflow-templates/` — Canonical caller workflow templates synced to consumer repositories via `gh-workflows-mgr`.
  - Default `main`-only set: `pr-workflow.yaml`, `merge-pr.yaml`, `create-pr-to-main.yaml`, `remove-branch.yaml`, `claude.yaml`.
  - Optional publishable package workflow: `release.yaml`.
  - Optional `dev` + `main` branch workflows: `create-pr-to-dev.yaml`, `create-pr-dev-to-main.yaml`.
