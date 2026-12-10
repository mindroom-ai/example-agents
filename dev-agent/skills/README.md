# Workspace Skills

MindRoom automatically loads every valid skill directory under `<workspace>/skills/` for the owning agent — no `skills:` allowlist entry in `config.yaml` is required.

Use `skill(name=...)` to load `SKILL.md` and list supporting files. Read one with `skill(name=..., path=...)`, using its path relative to the skill directory (e.g. `references/api.md`).

## Installing `baspowers`

`dev-agent/AGENTS.md` is built around the [`baspowers`](https://github.com/basnijholt/baspowers) skill library, including:

- **Plan and implement:** `using-baspowers`, `brainstorming`, `consulting-cross-model`, `writing-plans`, `test-driven-development`, `systematic-debugging`, `subagent-driven-development`
- **Review and verify:** `requesting-code-review`, `stopping-runaway-prs`, `scanning-for-simplifications`, `verification-before-completion`, `scoring-pull-requests`
- **Manage PRs:** `orchestrating-pr-programs`, `triaging-pr-backlogs`, `merging-when-approved`

Copy the `baspowers` skills as **real directories** (MindRoom does not follow symlinks inside `skills/`). Set `WORKSPACE` to `<storage-path>/agents/dev/workspace` under your active MindRoom storage directory; the example uses the default path.

```bash
WORKSPACE=~/.mindroom/mindroom_data/agents/dev/workspace
TMP=$(mktemp -d) && git clone --depth 1 https://github.com/basnijholt/baspowers "$TMP" \
  && cp -R "$TMP/skills/"* "$WORKSPACE/skills/" && rm -rf "$TMP"
```

To update later, run the same command again.

> If you prefer manual approval gates between every stage instead of autonomous progression, you can install [obra/superpowers](https://github.com/obra/superpowers) instead — update the opening line of `AGENTS.md` and remove or replace the `baspowers`-only skill references (`consulting-cross-model`, `stopping-runaway-prs`, `scanning-for-simplifications`, `scoring-pull-requests`).

## Adding Project-Specific Skills

Keep domain-specific runbooks (build quirks, release steps, repo conventions) as separate workspace skills alongside `baspowers` instead of bloating `AGENTS.md`.

See `developing-example-app/SKILL.md` for a minimal starter template:
- directory name matches the frontmatter `name:` (lowercase, hyphenated)
- `description:` is one short trigger-first sentence (≤60 chars works best with `skill_manage`)
- never store literal credentials in skill files
