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
flowchart LR
    T["Task"] --> B["Load using-baspowers"]
    B --> W["Git worktree"]
    W --> I["Implement"]
    I --> P["Stage 1 pre-gate"]
    P -->|Changes requested| I
    P -->|Approved| R["Stage 2 cross-family review<br/>(two families in parallel)"]
    R --> F["Triage & fix<br/>(cap: 3 rounds)"]
    F -->|Fixes made| V["Sequential post-fix verification"]
    V -->|Changes requested| F
    F -->|Approved without fixes| C["Cleanup scan & live check"]
    V -->|Approved| C
    C -->|Cleanup changes code| V
    C -->|Checks pass| S["Score PR & report ready"]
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

1. **Copy the workspace** from the repository root into a new MindRoom agent directory (fails safely if `$WORKSPACE` already exists; keeps `.gitignore`, drops the config snippet):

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

3. **Wire it up:** merge `plugins:` and `agents:` from [`config.yaml`](config.yaml) into your MindRoom `config.yaml` (updating `access.users` with your Matrix user ID, plus `model` and `rooms`), then customize `<placeholders>` in `AGENTS.md`, `ARCHITECTURE.md`, `TOOLS.md`, and `skills/developing-example-app/SKILL.md`.

   Validate with `mindroom config validate --path <config-path>`. Use current plugin versions; legacy copies that import Agno are incompatible.

<details>
<summary><b>Key behaviors built into AGENTS.md</b></summary>

- **Minimal always-loaded prompt:** only `AGENTS.md` and `MEMORY.md` preload on standard turns. Minimal-mode subagents (`run_subagent(..., minimal=true)`) skip preloaded files and receive explicit constraints via the task brief or `minimal_instructions`.
- **Staged review:** a fresh pre-gate must approve the full diff before two independent model families review in parallel. After fixes, continue the original reviewers first, then run the required blind full-diff checks (pre-gate, then second family).
- **Anti-bloat triage & cap:** distinguishes real bugs/regressions from contrived edge cases (declined in a 1-line PR note), and triggers `stopping-runaway-prs` after 2 consecutive rounds with new Majors or 3 rounds total.
- **Cleanup and ready checks:** run `scanning-for-simplifications` for larger or multi-subsystem PRs, gather throwaway live evidence when applicable, and report a mobile-friendly PR scorecard before calling the PR ready.
- **Three-tier tools:** keeps `shell`, `coding`, `code_mode`, and `matrix_message` eager; puts `browser` and `website` behind `defer: code_mode`; and makes tools such as `triggers`, `memory`, and thread helpers discoverable with `defer: true` via `tool_search`.
- **Proactive context compaction:** call `compact_context` at milestones, around cache expiry, or when large tool outputs can be summarized. Skip it when recent history is light.
- **Cache-friendly memory:** thread status notes go into `memory/threads-YYYY-MM.md` instead of churning `MEMORY.md`, keeping prompt caches warm across parallel threads.

</details>
