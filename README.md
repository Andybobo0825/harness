# Harness Coding Agent

Start Codex as a repo-scoped coding agent with automatic checkpoints, selective memory, HUD status, and replayable execution evidence.

[![Version](https://img.shields.io/badge/version-1.1.0-blue)](./pyproject.toml)
[![Python](https://img.shields.io/badge/python-%3E%3D3.11-brightgreen)](https://www.python.org/)
[![Runtime](https://img.shields.io/badge/runtime-.harness%2F-6f42c1)](#what-harness-writes)

Harness Coding Agent does not replace Codex. It keeps Codex as the execution engine and adds a local runtime around it so each repository can carry its own agent boundary, checkpoints, memory, replay evidence, and recovery state.

## What It Is

Harness is a thin product layer for day-to-day Codex coding sessions:

- `harness-codex` launches Codex with repo preparation, lifecycle checkpoints, optional tmux HUD, and capture-on-exit.
- `harness-agent` records major workflow checkpoints and writes selective hot/warm/archive memory.
- `harness-status` prints the current harness session state for humans, scripts, or HUD panes.
- `harness-capture-codex` converts Codex session JSONL into `.harness` replay/state records.

Harness owns its repo runtime under `.harness/` and manages one verified OMX compatibility version globally for Codex hook delivery. OMX workflow state remains separate from Harness project state.

## Why Use It

Use Harness if you already use Codex CLI and want each coding repo to have:

- a clear repo-local `AGENTS.md` boundary
- automatic git initialization for fresh coding repos
- session start / complete / failed lifecycle checkpoints
- checkpoint-driven memory that records only durable decisions, corrections, milestones, and verified facts
- capture-on-exit as a fallback transcript-to-replay path
- a one-line status surface for long sessions
- non-destructive evidence collection for later debugging or iteration

If you only want plain Codex with no persistent repo memory or replay trail, you probably do not need Harness.

## Install

Requirements:

- Python 3.11+
- Node.js 20+ and npm
- OpenAI Codex CLI installed and authenticated
- `tmux` if you want the recommended HUD pane experience

Bootstrap from the immutable `v1.1.0` GitHub Release, then run the transactional installer:

```bash
python3 -m pip install --user \
  https://github.com/Andybobo0825/harness/releases/download/v1.1.0/personal_harness-1.1.0-py3-none-any.whl
export PATH="$(python3 -m site --user-base)/bin:$PATH"
harness install --version 1.1.0
```

Run install, update, doctor, recovery, and rollback with the same base Python interpreter; Harness rejects virtual-environment-scoped updates so a shared manifest cannot point at a project-only installation. Harness verifies the wheel checksum and pinned OMX tarball SRI, applies a preimage/postimage-verified native-hook overlay, refreshes Codex hooks, migrates known state, and runs post-install smoke tests. It never installs from `main`.

For local development from a clone:

```bash
python3 -m pip install -e .
```

Verify the installed commands:

```bash
harness version --json
harness doctor --json
harness-codex --help
harness-agent --help
harness-status --help
harness-capture-codex --help
```

Upgrade to the latest stable GitHub Release:

```bash
harness update
harness doctor
```

Rollback to the most recent pre-update backup:

```bash
harness rollback
```

If a process or machine stops during an update, `harness doctor` reports the durable transaction journal. Recover the journal's verified backup before retrying:

```bash
harness recover
harness doctor
```

## Before You Launch: YOLO Is On by Default

Read this before running `harness-codex` for the first time.

- **Default (YOLO):** `harness-codex` adds `--dangerously-bypass-approvals-and-sandbox` to the `codex` command. Codex then runs without approval prompts and without its sandbox. It can run any command, edit any file, and use any network access or credentials your user account has (for example `git push`, cloud CLIs, or tokens in your environment). The HUD shows `YOLO`.
- **`--no-yolo`:** removes only that one flag. Harness does not add `--sandbox`, `--ask-for-approval`, `--full-auto`, or any other policy flag. Codex falls back to its own defaults and your Codex config (for example `~/.codex/config.toml` or a profile). Everything else stays the same: git init, `AGENTS.md` creation, checkpoints, capture-on-exit, and tmux. The HUD shows `guarded`.
- **Harness is not a sandbox and not a per-action approval tool.** It never blocks, filters, or asks you to confirm a Codex command. Checkpoints and replay are evidence recorded after the fact. Isolation and approvals come only from Codex's own policy, or from your environment (container, VM, separate OS user).

Check the exact command before launching:

```bash
harness-codex --root my-coding-repo --dry-run            # shows the YOLO flag
harness-codex --root my-coding-repo --no-yolo --dry-run  # same command without it
```

`--dry-run` prints the command and writes no session state.

## Quick Start

Create or enter a coding repo, then start Harness:

```bash
mkdir my-coding-repo
harness-codex --root my-coding-repo
```

The default launch profile is `gpt-5.6-sol` with `medium` reasoning. Override it per session with `--model` and `--reasoning` when needed.

Before Codex starts, Harness will:

- create the target directory if needed
- run `git init -q` if the target is not already a git repo
- create a repo-local `AGENTS.md` if one does not exist
- write active session state under `.harness/state/`
- record a `harness-codex-session-started` checkpoint

Codex then runs with the target repo as its working directory, in YOLO mode unless you passed `--no-yolo`.

## Recommended First Smoke Test

Use a tiny task so you can inspect the full loop:

```bash
harness-codex --root /tmp/harness-smoke --no-auto-tmux --no-tmux-status -- \
  exec "Create stats_cli.py with a sum command, add unittest coverage, run python3 -m unittest -v, then record a harness-agent flow checkpoint with milestone memory."
```

After it exits, inspect:

```bash
harness-status --root /tmp/harness-smoke
cat /tmp/harness-smoke/.harness/flow-checkpoints/checkpoints.jsonl
cat /tmp/harness-smoke/.harness/memory/hot.md
```

## Daily Workflow

The default path is intentionally simple:

1. Start from the repo you want Codex to edit.
2. Launch with `harness-codex --root .`.
3. Let Codex choose the coding workflow from the request, repo context, and `AGENTS.md`.
4. At each major workflow boundary, record a checkpoint through `harness-agent`.
5. Let capture-on-exit record the final transcript as a fallback.

Manual checkpoint example:

```bash
harness-agent --root . \
  --flow-checkpoint \
  --flow-id fix-tests \
  --status complete \
  --evidence "python3 -m unittest -v passed" \
  --memory-category milestone \
  --memory-text "Unit test fix completed and verified." \
  --memory-source "flow:fix-tests" \
  --json
```

## Checkpoint-Driven Memory

Harness memory is selective. It is for durable repo knowledge, not transcripts.

Allowed categories:

| Category | Use it for |
| --- | --- |
| `decision` | Accepted project or workflow decisions |
| `correction` | Mistakes, failed assumptions, and verified fixes |
| `milestone` | Delivered or verified progress |
| `verified-fact` | Facts established by inspection, tests, or official sources |

Memory layers:

```text
.harness/memory/hot.md      # recent memory, default layer
.harness/memory/warm.md     # older memory for manual retrieval
.harness/memory/archive.md  # cold historical memory
```

Harness rejects memory entries that use an unsupported category or whose text, source, or reason matches a short list of secret-like patterns (for example `AKIA...`, `sk-...`, private-key headers, `token=` / `password=` / `api_key=`, `.env`). A matching entry is rejected, not redacted. This is a narrow pattern check, not a guarantee. Do not store raw transcripts, long logs, API keys, tokens, `.env` contents, personal data, speculation, or unresolved discussion.

### Memory Filtering vs. Replay Retention

The memory filter applies **only** to `.harness/memory/*.md`. Other records are kept as written, without filtering or redaction:

| Record | Where | What is kept |
| --- | --- | --- |
| Checkpoint `--evidence` text | `checkpoints.jsonl` and `replay.jsonl` | Exactly what was passed |
| Captured Codex session (on exit or `harness-capture-codex`) | `replay.jsonl` | Assistant messages, every tool call's **arguments** (including full shell commands), and every tool **output**, verbatim |

If a command or its output printed a secret, that secret can be in `replay.jsonl`. Treat `.harness/` as sensitive. Recommendation: Harness does not create a `.gitignore`, so add `.harness/` to the target repo's `.gitignore` unless you want to commit it.

`--no-capture-on-exit` only skips the automatic capture after Codex exits. It does **not**:

- stop Codex from writing its own session logs (Harness reads them from `~/.codex/sessions` by default)
- stop lifecycle checkpoints (they still record, with `capture_on_exit=disabled` in the evidence)
- stop manual `harness-agent` checkpoints or `harness-capture-codex` runs from writing to replay
- delete replay that was already recorded

## What Harness Writes

Harness's own project records go only into the target repo:

```text
.harness/state/personal-harness-state.json
.harness/replay/replay.jsonl
.harness/flow-checkpoints/checkpoints.jsonl
.harness/memory/hot.md
.harness/memory/warm.md
.harness/memory/archive.md
.harness/candidates/
```

The source repo is not required at runtime after installation. Installed CLI commands call package entrypoints, not local `scripts/...` paths.

Outside `.harness/`, `harness-codex` also: creates the target directory, runs `git init -q`, and writes `AGENTS.md` when missing; reads Codex session logs under `~/.codex/sessions` (or `--capture-sessions-root`) for capture; and, inside tmux, changes the session's `mouse` / `status-left` options and opens a HUD pane, restoring the options when it exits. Codex itself is not limited to the repo. In YOLO mode it can write anywhere your user can (see [Before You Launch](#before-you-launch-yolo-is-on-by-default)).

Global installation metadata is separate from every project:

```text
~/.local/share/harness-codex/install/manifest.json
~/.local/share/harness-codex/install/transaction.json  # only while recovery is required
~/.local/share/harness-codex/releases/
~/.local/share/harness-codex/backups/
~/.local/share/harness-codex/logs/transactions.jsonl
```

## Permissions and Approval

"Current" columns describe what this checkout does. Recommendations are listed separately and are **not** enforced by the code or workflows.

| Surface | Resources touched (current) | Minimum permission it needs (current) | Who approves (current) | Revoke / undo |
| --- | --- | --- | --- | --- |
| Runtime (`harness-codex`, `harness-agent`, `harness-status`, `harness-capture-codex`) | Target repo and its `.harness/`; read-only access to `~/.codex/sessions`; tmux options. Codex in YOLO mode: anything your user account can reach. | Read/write on the target repo; read on Codex session logs. Harness code does not read Codex or GitHub credentials. Codex's own login is managed by Codex. | You, once, when you choose YOLO or `--no-yolo`. In YOLO mode nothing approves each action. With `--no-yolo`, Codex's own approval policy decides. | Exit Codex. Revert repo changes with git. Delete `.harness/` to drop records. Revoke tokens at the provider (see below). |
| Installer (`harness install` / `update` / `doctor` / `rollback` / `recover`) | `api.github.com` release metadata and assets (unauthenticated); `registry.npmjs.org` OMX tarball (sha512-pinned); `pip install --user` into base Python; npm global prefix (`oh-my-codex`, `omx`, two overlaid hook files); `~/.codex/{config.toml,hooks.json,AGENTS.md,prompts,skills,agents}` via `omx setup --scope user --force`; `~/.local/share/harness-codex` (releases, backups, manifest, transaction log); `.harness/state` of known project roots (schema migration). | Write access to user site-packages, the npm global prefix, `CODEX_HOME`, and `HARNESS_HOME`; outbound HTTPS to GitHub and npm. No GitHub token is sent. | The local user who runs the command. There is no interactive confirmation step; checksums on the release manifest, wheel, and OMX tarball are the only gate. | Automatic rollback on a failed install. Manual: `harness rollback [--backup-id ID]`, or `harness recover` after an interrupted transaction, then `harness doctor`. |
| CI / release (`.github/workflows/ci.yml`, `release.yml`) | `ci.yml` (PRs, pushes to `main`): runs tests, builds a wheel and release candidate, uploads an artifact. `release.yml` (tags `v*`): `macos-release-smoke` job, then `release` job publishes assets with `gh release create`. | `ci.yml` declares no `permissions:`, so the repository's default `GITHUB_TOKEN` scope applies. `release.yml` sets `contents: write` at workflow level and `contents: read` for `macos-release-smoke`; the `release` job uses `GH_TOKEN: ${{ github.token }}`. | Anyone who can push a `v*` tag. The workflows define no `environment:`, so this repo configures no required-reviewer gate. Whether GitHub repository settings (rulesets, tag protection) add one cannot be determined from this checkout. | Delete the GitHub Release and the tag (`gh release delete vX.Y.Z`, `git push --delete origin vX.Y.Z`). The job token expires when the job ends. Machines that already installed the release must run `harness rollback` themselves. |

Recommendations (not current behavior):

- **Runtime:** for untrusted repos or prompts, use `--no-yolo` together with an explicit Codex sandbox/approval configuration, or run inside a container/VM. Keep long-lived tokens out of the shell environment of YOLO sessions. Gitignore `.harness/`.
- **Installer:** run it only from the base Python you intend to keep. Run `harness doctor` afterwards and keep the `backup_id` from the install output. Review `~/.codex` changes if you keep other Codex hooks.
- **CI / release:** add `permissions: contents: read` to `ci.yml`. Scope `contents: write` to the `release` job only. If you want human approval before publishing, add a GitHub `environment` with required reviewers and protect `v*` tags with a ruleset. None of this is configured in this repo today.

### Local Rollback Does Not Undo Remote Effects

`harness rollback` / `harness recover` only restore local files and the previously installed Harness package. Neither command, nor `git revert`, nor deleting `.harness/`, undoes anything that already left your machine:

- API calls, `git push`es, deployments, or messages a Codex session made (especially in YOLO mode)
- published GitHub Releases or tags
- OpenAI/Codex, GitHub, cloud, or other tokens that were used or exposed, for example by appearing in command output that is now stored in `replay.jsonl` or in Codex session logs

Revoke or rotate those tokens and delete the remote objects at the provider. Rollback also does not delete existing `.harness/` replay or memory.

## Command Reference

| Command | Purpose |
| --- | --- |
| `harness install --version 1.1.0` | Install an immutable GitHub Release and all compatible runtime changes |
| `harness update` | Update to the latest stable GitHub Release; never read `main` |
| `harness doctor` | Verify wheel, OMX overlay, and Codex hook checksums |
| `harness rollback` | Restore a previous transactional backup |
| `harness recover` | Restore the backup named by an interrupted transaction journal |
| `harness version` | Show package and committed installation versions |
| `harness-codex --root .` | Launch Codex inside the Harness runtime (YOLO by default) |
| `harness-codex --root . --no-yolo` | Launch without `--dangerously-bypass-approvals-and-sandbox`; Codex's own config decides sandbox/approvals |
| `harness-codex --root . --dry-run` | Print the Codex launch command without running it or writing state |
| `harness-codex --root . --no-capture-on-exit` | Skip only the automatic session capture after Codex exits |
| `harness-codex --root . --no-auto-checkpoint` | Disable lifecycle checkpoints |
| `harness-agent --flow-checkpoint ...` | Record a major workflow checkpoint |
| `harness-agent --memory-sync ...` | Rotate/write selective memory without a checkpoint |
| `harness-status --root . --compact` | Print one-line status |
| `harness-capture-codex --latest --cwd . ...` | Capture a Codex session JSONL manually |

## Safety Model

Harness records evidence. It does not enforce isolation. What it guarantees about its own behavior:

- no destructive git commands in checkpoint recording
- no overwrite of existing `AGENTS.md`
- no `.omx/` project runtime ownership (the global installer does manage OMX; see [Permissions and Approval](#permissions-and-approval))
- no memory writes unless the entry passes category and sensitive-pattern checks (replay and checkpoint evidence are not filtered)
- no cross-repo session capture when `cwd` and launch time do not match
- no update from a Git branch, draft release, prerelease, or checksum-mismatched artifact
- automatic rollback when OMX setup, state migration, or any post-install smoke test fails
- durable transaction phases and recovery instructions after process or machine interruption

Lifecycle checkpoints carry a unique session ID and persist detailed capture failures. They are compact JSONL evidence records, not prompt text that is automatically loaded into Codex context, so adding the session ID does not make sessions materially longer or consume tokens unless a workflow explicitly reads those files.

`harness-codex` launches Codex in YOLO mode **by default**. Pass `--no-yolo` to hand sandbox and approval decisions back to Codex's own configuration. Only use the default in repositories and environments where giving Codex your full local authority is acceptable.

## Architecture

The product surface is small, but the runtime keeps extension points for later harness evolution:

- `personal_harness.launcher` owns `harness-codex` and `harness-status`
- `personal_harness.flow_checkpoint` records non-destructive major-flow evidence
- `personal_harness.memory` owns hot/warm/archive memory validation and rotation
- `personal_harness.codex_capture` converts Codex session JSONL into execution records
- `personal_harness.execution_controller` turns executions into replay, state, and candidate requests
- `personal_harness.aegis`, `evolution`, `eval`, and `variants` provide the current adaptation/gating seams

The current LLM/coding backend is Codex itself. Candidate handoff uses files under `.harness/candidates/`; there is no separate model service hidden behind the CLI.

## Development

Run the local verification suite:

```bash
python3 -m unittest discover -s tests -p 'test_*.py' -v
python3 -m compileall personal_harness tests scripts
python3 -m pip install --dry-run .
git diff --check
```

## Current Boundaries

Version `1.1.0` is a versioned global CLI and release installer, not a hosted service.

Current intentional limits:

- no real GRPO or model fine-tuning yet
- GitHub Releases are the only production update channel; PyPI is not an update source
- no automatic interactive candidate rewrite loop beyond the file-backed handoff
- variant routing and AEGIS candidate forking are present as seams, not a complete autonomous product loop

These are roadmap surfaces, not required setup steps for using `harness-codex`.
