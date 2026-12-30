# DevAgent

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../LICENSE)
[![Agents](https://img.shields.io/badge/docs-agents-blue)](https://docs.mindroom.chat/configuration/agents/)
[![Skills](https://img.shields.io/badge/skills-baspowers-purple)](https://github.com/basnijholt/baspowers)

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/mindroom-ai/mindroom/main/assets/logo/logo-mark-animated.svg" />
  <img src="https://raw.githubusercontent.com/mindroom-ai/mindroom/main/assets/logo/logo-mark.svg" alt="MindRoom Logo" align="right" width="120" />
</picture>

A MindRoom development agent modeled after MindRoom's live `DevAgent` — driven by [`baspowers`](https://github.com/basnijholt/baspowers) skills, staged cross-model reviews, three-tier tool loading, and cache-stable file memory.

```mermaid
flowchart TD
    I["Worktree & implement<br/>(using-baspowers)"] --> P["Stage 1 pre-gate"]
    P -->|Approved| R["Stage 2 cross-family review<br/>(two families in parallel)"]
    P -->|Changes requested| F["Triage & fix"]
    R -->|Changes requested| F
    F -->|Stage 1 fixes| P
    F -->|Stage 2 fixes| V["Sequential post-fix verification"]
    V -->|Changes requested| F
    F -->|Cap reached| X["Stop & simplify<br/>(2 consecutive rounds with new Majors<br/>or 3 rounds total)"]
    R -->|Approved| C["Cleanup scan (once, when required)"]
    V -->|Approved| C
    C -->|Code changed| K["Re-verify via the staged ladder"]
    C -->|No code changes| L["Final live verification (when applicable)"]
    K -->|Approved| L
    L -->|Checks pass| S["Score PR & report ready"]
```

## What's inside

| File | Loaded | Purpose |
|---|---|---|
| [`config.yaml`](config.yaml) | Config snippet | PR/worktree plugins + `agents.dev` setup: self-delegation, `code_mode`, deferred tools (`triggers`, `compact_context`, …), file memory, `skill_learning`, `room_activity` |
| [`AGENTS.md`](AGENTS.md) | Every standard turn | Operating rules, proactive compaction, staged review and rechecks, cleanup scan, and PR scorecard |
| [`MEMORY.md`](MEMORY.md) | Every standard turn | Curated `<200`-line operational lessons (shell/git safety, subagent hygiene, review heuristics) |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | On demand | Project repos, service ports, verification model |
| [`TOOLS.md`](TOOLS.md) | On demand | Git/forge brokering, browser automation, secrets rules |
| [`skills/`](skills/README.md) | On demand | `baspowers` install guide + starter [`developing-example-app`](skills/developing-example-app/SKILL.md) skill |
| [`memory/`](memory/README.md) | Recall & search | Monthly thread logs (`threads-YYYY-MM.md`) and deeper topic notes |

## Quick start

This template requires MindRoom `v2026.12.194` or later for the tool APIs used here, including `skill(name=..., path=...)`.
To use Code Mode offline with automatic tool dependency installation disabled (`MINDROOM_NO_AUTO_INSTALL_TOOLS=1`), install `mindroom[code_mode]` into the Python environment that runs MindRoom before going offline.

The commands below use MindRoom's auto-detected config. For a non-default config file, pass `--path <config-path>` with the same path to every `mindroom` command below.

1. **Copy the workspace** from the repository root into `<storage-path>/agents/dev/workspace` under your active MindRoom storage directory. The example uses the default storage path; adjust `WORKSPACE` as needed. The copy fails safely if the workspace already exists.

   ```bash
   WORKSPACE=~/.mindroom/mindroom_data/agents/dev/workspace
   mkdir -p "$(dirname "$WORKSPACE")" && mkdir "$WORKSPACE" \
     && cp -R dev-agent/. "$WORKSPACE/" && rm "$WORKSPACE/config.yaml"
   ```

2. **Install `baspowers` skills and required MindRoom plugins** (`baspowers` must be copied as real directories — MindRoom does not follow symlinks inside `skills/`):

   ```bash
   TMP=$(mktemp -d) && git clone --depth 1 https://github.com/basnijholt/baspowers "$TMP" \
     && cp -R "$TMP/skills/"* "$WORKSPACE/skills/" && rm -rf "$TMP"
   mindroom plugins install pull-request-plugin
   mindroom plugins install thread-worktree-plugin
   ```

   If the plugins are already installed, run `mindroom plugins update pull-request-plugin` and `mindroom plugins update thread-worktree-plugin` instead of reinstalling them.

3. **Wire it up:** `mindroom plugins install` prints a snippet but does not edit your config. Merge both `plugins:` and `agents.dev` from [`config.yaml`](config.yaml) into your MindRoom `config.yaml`. Set `access.users` and `credential_managers` to your Matrix user ID, adjust `model` and `rooms`, and replace `<project-name>` in `role`.

   Replace `<placeholders>` in `AGENTS.md`, `ARCHITECTURE.md`, `TOOLS.md`, and `skills/developing-example-app/SKILL.md`. Map every model role in `AGENTS.md` (`<planner-model>`, `<implementer-model>`, `<pregate-reviewer>`, `<reviewer-a>`, `<reviewer-b>`, `<fast-model>`) to an alias defined under top-level `models:`; otherwise delegation fails with unknown-model errors. Pick Stage 2 reviewers from two distinct model families, neither using the implementer's model.

   Run `mindroom config validate`.

<details>
<summary><b>Key behaviors built into AGENTS.md</b></summary>

- **Minimal always-loaded prompt:** only `AGENTS.md` and `MEMORY.md` preload on standard turns. Minimal-mode subagents (`run_subagent(..., minimal=true)`) skip preloaded files and receive explicit constraints via the task brief or `minimal_instructions`.
- **Durable workflows:** use the [built-in workflow toolkit](AGENTS.md#workflows) for multi-step tasks and save reusable scripts in `workflows/*.py`.
- **Staged review:** a fresh pre-gate must approve the full diff before two independent model families review in parallel. After fixes, continue the original reviewers first, then run the required blind full-diff checks (pre-gate, then second family).
- **Anti-bloat triage & cap:** distinguishes real bugs/regressions from contrived edge cases (declined in a 1-line PR note), and triggers `stopping-runaway-prs` after 2 consecutive rounds with new Majors or 3 rounds total.
- **Cleanup and ready checks:** run `scanning-for-simplifications` for larger or multi-subsystem PRs, gather throwaway live evidence when applicable, and report a mobile-friendly PR scorecard before calling the PR ready.
- **Three-tier tools:** keeps `shell`, `coding`, `code_mode`, and `matrix_message` eager and puts `browser` and `website` behind `defer: code_mode`. With `defer: true`, schemas for `triggers`, `memory`, and thread helpers stay out of prompts until discovered via provider-native tool search on supported Claude/GPT routes or MindRoom's `tool_search` on other models.
- **Proactive context compaction:** call `compact_context` at milestones, around cache expiry, or when large tool outputs can be summarized. Skip it when recent history is light.
- **Cache-friendly memory:** thread status notes go into `memory/threads-YYYY-MM.md` instead of churning `MEMORY.md`, keeping prompt caches warm across parallel threads.

</details>
