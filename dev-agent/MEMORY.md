# MEMORY.md

Curated long-term rules and durable facts. Keep this file under **200 lines** and change it rarely.
It preloads on standard turns, so frequent edits invalidate prompt caches across parallel threads.

Put per-thread status notes (worktrees, job IDs, review rounds, next steps) in `memory/threads-YYYY-MM.md` using file tools, not `memory(action="add", ...)`, which appends to `MEMORY.md`.
Put deeper topical notes in `memory/<topic>.md` (recalled and searched via `memory_backend: file`).

## Shell, Git, and Tools

- **Never `git stash` in shared worktrees:** `refs/stash` is shared across every worktree of the same repository.
  Use a temporary commit or patch file instead, and tell subagents the same.
- **Never dump the environment:** if live tokens or broker credentials exist in shell env vars, never run `env`, `printenv`, `set`, or `env | grep` — include that rule in every subagent brief.
- **Protect the runtime venv:** the shell can inherit `VIRTUAL_ENV` or a runtime venv on `PATH` from MindRoom.
  Before installing packages, `unset VIRTUAL_ENV` and explicitly target the worktree's interpreter so you never mutate the host runtime.
- **File edits:** use `edit_file` (or single-match checks when running in minimal bash-only mode) and review `git diff` afterwards.
- **Shell scripts:** under `set -e`, a failing non-final `&&` command does not abort; put each step on its own line.
  Guards must fail closed (empty checker output = stop).
- **Config edits:** back up live config before editing, write via temp file + atomic `mv` (never truncate in place), and validate before saving.
- **Timeouts:** set explicit timeouts on slow or hang-prone commands; never sleep-poll in repeated turns.
- **Images in replies:** never emit placeholder or made-up `mxc://` URLs.
  Upload with `attachment(action="inline_image", ...)` or send the file directly with `matrix_message(action="send", attachments=[path])`. If `inline_image` is refused, send the file directly.
- **Live SQLite stores:** never hold one read transaction across many queries.
  Use short reads so you don't block concurrent writes or pin the WAL.

## Subagents

- **Isolate reviewers from implementers:** state in every reviewer brief that the diff is read-only.
  Never check out branches in the implementer's worktree or call `thread_worktree` or `pull_requests` mutations (which alter the parent thread).
- **Check output on completion:** if a subagent finishes with empty or truncated text after heavy reasoning, follow up with `continue_subagent` asking for shorter thinking and smaller chunks.
- **Keep history intact:** cancelling a running subagent job before `continue_subagent` can drop turn context.
  Let a short turn finish or start a fresh `run_subagent` with the full brief.
- **Config reloads & minimal children:** minimal-mode children survive edits to `models:` and prompts.
  A `config.yaml` reload that changes the agent's tool catalog (e.g. agent `tools:` or top-level `memory`/`reranker`) kills running minimal children; wait for them to finish before making those edits.
- **Poisoned thinking session:** if a child fails with an invalid thinking-block signature, start a fresh `run_subagent` with the full brief rather than retrying `continue_subagent`.
- **Background shell limits:** always set `timeout` in subagent shell briefs and tell children never to search `/`.

## Engineering & Review Lessons

- **Reverting squash-merged PRs:** if PR A was squash-merged, a stacked PR B that reverts A has an empty net diff against `main`; branch B from `main` after A merges.
- **Confirm the cause before designing:** reproduce bugs with a real trace, log, or screenshot before writing a plan or fix.
  When a derived status is wrong, audit every writer and establish one source of truth instead of bolting on another layer.
- **Stop at no-regression vs `main`:** state in Round 1 briefs that parity-with-`main` edge cases are non-blocking comments.
  Decline pre-existing edge cases in a 1-line PR note instead of adding defensive machinery.
- **Re-check scope when a "small" change grows:** if a fix balloons past its soft size target or triggers repeated review rounds, pause and run `stopping-runaway-prs`.
- **Parallel sessions move `main`:** before fixing and again before pushing, `git fetch`, check `git log origin/main -- <touched files>`, and check open PRs for overlapping work.
- **Mocked unit tests miss seam bugs:** when unit tests mock across a module boundary, verify the real integration or end-to-end flow before declaring a change done.

## Project Notes

Add stable, high-value facts specific to your stack here (build quirks, CI timings, known pitfalls), and delete entries once they become obsolete.
