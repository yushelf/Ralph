# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **Ralph** — a small, file-based driver that runs an autonomous coding-agent loop. Ralph is not the software being built; it is the engine. The work Ralph performs is defined entirely by `.ralph/prd.json` (a list of user stories), and Ralph executes that work against some target project's working tree. The whole system lives in `.ralph/`; the repository root otherwise holds whatever target project Ralph is currently operating on.

## How the loop works

`ralph.sh` runs up to `MAX_ITERATIONS` (default 10) iterations. Each iteration **spawns a fresh `amp` or `claude` process with no memory of previous iterations** — state survives only through files. Per iteration:

1. The spawned agent is fed `.ralph/CLAUDE.md` (claude mode) as its prompt. That file is the **agent's instructions, not repository documentation** — do not confuse it with this file.
2. The agent reads `prd.json` + `progress.txt`, picks the highest-priority story where `passes: false`, implements that single story, runs the target project's quality checks, sets that story's `passes: true`, and appends a learnings entry to `progress.txt`. **The agent does not commit** — see next point.
3. After the agent returns, `ralph.sh` itself commits the working-tree changes using the configured VCS (`--vcs git|svn|none`), building the message `feat: [Story ID] - [Story Title]` from `prd.json`. Committing is decoupled from the agent so switching to SVN or disabling commits needs no agent changes. The commit fires only when the passing-story count went up that iteration.
4. When every story has `passes: true`, `ralph.sh` stops (it reads `prd.json` directly; the agent's `<promise>COMPLETE</promise>` is kept only as a cross-check). Otherwise the loop continues.

**Resilience for busy company APIs:** each agent call is wrapped in retry-with-exponential-backoff. A transient failure — non-zero exit *or* output matching busy/overload phrases (`overloaded`, `rate limit`, `529`, `繁忙`, `满载`, `超时`, `限流`, …) — is retried up to `--max-retries` (default 5) times with backoff (`--retry-base-delay`, capped by `--retry-max-delay`). If retries are exhausted, that iteration is skipped and the loop continues, so an overloaded API never permanently stalls an unattended run.

**Context guard (200k windows):** because `progress.txt` is append-only and would otherwise keep growing, `ralph.sh` trims it every `--summarize-every` iterations (default 3) — purely by truncation, no extra API calls. The full file is archived first, then rewritten to keep the header, the entire `## Codebase Patterns` block, and the last `--keep-entries` (default 5) story entries.

Because each iteration starts cold, the **"Codebase Patterns" section at the top of `progress.txt`** plus any nearby `CLAUDE.md` files in the target tree are the only mechanism for carrying knowledge between iterations — keep them current.

## Running Ralph

`ralph.sh` is a bash script — run it via Git Bash / WSL on Windows, not PowerShell:

```
.ralph/ralph.sh                          # claude, git commits, 10 iterations (defaults)
.ralph/ralph.sh --tool claude 5          # claude code, 5 iterations
.ralph/ralph.sh --vcs svn                # commit each story via SVN instead of git
.ralph/ralph.sh --vcs none               # edit files only, never commit
.ralph/ralph.sh --max-retries 8 --retry-max-delay 600   # more patient on a busy API
.ralph/ralph.sh --summarize-every 2 --keep-entries 3    # trim progress.txt more aggressively
```

`--tool` accepts `amp` (kept for backwards compat) or `claude` (default). Claude mode invokes `claude --dangerously-skip-permissions --print`.

**All flags (each also settable via a `RALPH_*` env var; the flag wins):**

| Flag | Env var | Default | Purpose |
|---|---|---|---|
| `--tool amp\|claude` | — | `claude` | Which agent CLI to invoke |
| `--vcs git\|svn\|none` | `RALPH_VCS` | `git` | Version control for commits; `none` = no commits |
| `--max-retries N` | `RALPH_MAX_RETRIES` | `5` | Per-iteration retry cap on API-busy errors |
| `--retry-base-delay N` | `RALPH_RETRY_BASE` | `10` | Backoff base seconds |
| `--retry-max-delay N` | `RALPH_RETRY_MAX` | `300` | Backoff ceiling seconds |
| `--summarize-every N` | `RALPH_SUMMARIZE_EVERY` | `3` | Trim `progress.txt` every N iterations (0 = never) |
| `--keep-entries N` | `RALPH_KEEP_ENTRIES` | `5` | Story entries to keep when trimming |

## Authoring work for Ralph

Two user-invocable skills drive the authoring pipeline:

- **`/prd`** (`.ralph/skills/prd/SKILL.md`) — generates a PRD markdown file in `tasks/` from a feature description, after asking clarifying questions.
- **`/ralph`** (`.ralph/skills/ralph/SKILL.md`) — converts an existing PRD into `.ralph/prd.json`. Enforces the rules that make Ralph work: each story must be **small enough to finish in one iteration** (one context window), stories must be ordered by dependency (schema → backend → UI → aggregations), and acceptance criteria must be verifiable — "Typecheck passes" on every story, "Verify in browser using dev-browser skill" on UI stories.

`prd.json` shape: `project`, `branchName` (e.g. `ralph/feature-name`), `description`, and `userStories[]` where each story has `id` (US-001…), `title`, `description`, `acceptanceCriteria[]`, `priority` (execution order), `passes` (boolean — Ralph works on `false`, stops at all-`true`), `notes`. `prd.json.example` is a filled-in reference.

## Cross-iteration state & gotchas

- **`progress.txt` is append-only for the agent**, but the driver trims it periodically (see Context guard above). The agent must only append; `ralph.sh` is the sole thing that rewrites the file, and it always archives the full copy to `.ralph/archive/` first. Read the top-of-file Codebase Patterns section before starting any iteration — it is preserved verbatim across trims and is the durable cross-iteration memory.
- **Branch-change archiving:** when `branchName` in `prd.json` differs from `.ralph/.last-branch`, `ralph.sh` copies the current `prd.json` + `progress.txt` into `.ralph/archive/YYYY-MM-DD-feature/` and resets `progress.txt` to a fresh header. Changing features therefore auto-archives the previous run.
- **amp mode reads `.ralph/prompt.md`**, which is not present in this repo; claude mode reads `.ralph/CLAUDE.md` instead. To use amp mode, create `prompt.md` (typically mirroring `CLAUDE.md`).
- **This directory is not a git repo.** Ralph's `feat:` commits land in the *target* project's repo/working copy (the tree Ralph operates on), not here. With `--vcs git` the driver runs `git add -A && git commit`; with `--vcs svn` it runs `svn add --force . && svn commit`; with `--vcs none` it makes no commit at all. The driver auto-detects changed files via the VCS tool, so the agent never needs to say what it changed.
- **Branch handling moved to the driver / is VCS-specific.** The agent no longer checks out branches (that instruction was removed from `.ralph/CLAUDE.md`). In `git` mode, create/checkout the `branchName` in the target repo before running Ralph; in `svn`/`none` mode `branchName` is used only to name the archive folder. This keeps the agent from running VCS commands from a cold start.
