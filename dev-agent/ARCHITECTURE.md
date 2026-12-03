# ARCHITECTURE.md — Project Stack Reference (On-Demand)

This file is **not** preloaded every turn. Read it with `read_file` when working on cross-component changes, deployments, or unfamiliar repos. Replace every `<placeholder>` with your real paths, services, and commands.

## Overview

`<project-name>` is the primary codebase this agent develops. Document how the backend, client, shared libraries, and infrastructure repositories relate so neither the main agent nor subagents guess paths.

## Repositories & Commands

### Backend / Core Application

- **Source:** `<repos-root>/<backend-repo>`
- **Worktrees:** `<worktrees-root>/<backend-repo>-<topic>`
- **Primary branch:** `origin/main`
- **Dev run:** `<backend-run-command>`
- **Tests:** `<backend-test-command>`
- **Lint / typecheck:** `<backend-lint-command>`
- **Deploy checkout (do not develop here):** `<backend-deploy-checkout>`

### Web / Client App (Optional)

- **Source:** `<repos-root>/<client-repo>`
- **Worktrees:** `<worktrees-root>/<client-repo>-<topic>`
- **Build:** `<client-build-command>`
- **Unit tests:** `<client-test-command>`
- **E2E / screenshot tests:** `<client-e2e-command>`

### Infrastructure / Deployment Repo (Optional)

- **Source:** `<repos-root>/<infra-repo>`
- **Deploy / rebuild:** `<deploy-command>`
- **Secrets manager:** `<secrets-system>`

## Services

| Service | Port | Environment | Safe for agent to restart? |
|---|---|---|---|
| `<app-prod-service>` | `<port>` | production | No — ask human first |
| `<app-staging-service>` | `<port>` | staging / lab | Yes (if configured) |
| `<frontend-service>` | `<port>` | web client | `<yes/no>` |
| `<reverse-proxy>` | `80/443` | TLS / routing | No — ask human first |

## Verification Model

- **Unit & integration tests:** run in the worktree before opening or updating a PR.
- **Live / end-to-end tests:** when applicable, verify on a fresh, throwaway deployment built from the worktree (never production) and tear it down afterwards. Run real restart/hot-reload checks when touching recovery, restart, or reload persistence.
- **UI changes:** capture before/after screenshots with invented placeholder data and inspect them before opening a PR.
- **Staged review:** a fresh pre-gate must approve the full diff against `origin/main` before two independent model families review it in parallel. After fixes, continue the original reviewers first; then run the required blind pre-gate and second-family checks in order.
- **Simplification:** run `scanning-for-simplifications` (sliced whole-file scan + two-owners pass) before calling a multi-subsystem PR or one over ~250 production LOC ready. Re-run the staged verification ladder if code changes.
- **Ready to merge:** verify that approvals and evidence cover the final head, and report a mobile-friendly scorecard from `scoring-pull-requests`. Wait for human merge approval by default.
