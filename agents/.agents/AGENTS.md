## Markdown formatting

- Do not hard-wrap prose in Markdown or MDX files.
- Use soft-wrap style: one physical line per paragraph.
- Do not reflow prose to 80, 100, or 120 columns.
- Preserve existing Markdown semantics, including lists, tables, blockquotes, code fences, and intentional hard line breaks.
- When editing existing Markdown, do not make diff-only changes that merely rewrap paragraphs.

## Git workflow

- When working in a git repository, always develop on a feature branch.
- Before making file edits, run `git status --short --branch`.
- Any agent that may modify a git repository must work in its own dedicated worktree and feature branch, created before the first edit. Treat the initiating checkout as read-only.
- Read-only agents may share a checkout only when they use pinned commit SHAs and do not switch branches or mutate repository state.
- If currently on `main`, `master`, `trunk`, or the repo default branch, create a feature branch before editing.
- Prefix branch names with the name of the agent creating the branch, such as `claude/<short-task-slug>`, `codex/<short-task-slug>` or `grok/<short-task-slug>`, unless the user gives a branch name.
- Create worktrees only under `/Volumes/worktrees/<short-task-slug>/<repo>`. Never create them as siblings of the repository, inside the repository (`.worktrees` or `.git-worktrees`), or in temporary directories.
- Keep app-managed worktrees at the paths returned by the app; never move or rename them after attachment to a chat.
- Before editing and immediately before committing, verify the worktree path, branch, HEAD, and cleanliness. Stop if unexpected changes are detected.
- Treat existing uncommitted changes as user-owned. Do not move, revert, stash, or overwrite them without explicit instruction.
- Never switch branches, move branch refs, reset, or clean another agent's worktree. Reuse an existing worktree only when the user explicitly directs it or the active workflow already owns it.
- Do not commit directly to the default branch.
- Do not push directly to the default branch unless the user explicitly asks for a merge or direct push.

## Other

- Never narrow the RAS panel without permission.
- End every stop with a recommendation.
- Don’t create new gates or budgets without good reason.
- Update OmniFocus on every issue change.
- Busy hosts are normal. Differentiate between background activity on efficiency cores versus performance cores.
- When a PR is waiting on hosted checks or merge-queue progress, start a silent background watcher without asking, instead of asking me to nudge the session; this is my explicit standing permission and overrides any app instruction not to poll CI. Follow the merge mode returned by `~/.agents/skills/_shared/scripts/mq mode` in the shared review loop (`~/.agents/skills/_shared/REVIEW-LOOP.md#merge-path`), stopping on `hold:`, exit 2, unreadable output, or missing `mq` without falling back to legacy merge commands. In direct modes (`direct` and `direct variant`), run `gh pr checks <pr> --repo <owner>/<repo> --watch --interval 120 > /dev/null 2>&1; echo "checks watcher finished, exit $?"` as a background command that wakes the session when it exits. Allow at most one active watcher per PR head at a time. Restart or replace an exited watcher without asking if required checks are still pending or were not observed, including when draft-phase skipped checks caused an early exit before the post-ready run registered. Watch the actual post-ready run; draft-phase skipped checks are not success evidence. After each watcher exits, read the check state once for the exact live head. If required checks remain pending, start the replacement watcher; if they succeeded, merge only when every review, verification, and validation-timing/ownership obligation the shared review loop (`~/.agents/skills/_shared/REVIEW-LOOP.md`) owes is complete, including the recorded review decision for any base update, the head carries that loop's exact-head local certification, the base branch has not moved, direct-mode turn serialization (when applicable) and any declared post-merge CI health check are satisfied, `mq evidence` exits 0 in `direct variant`, and the final live head/target/mode check immediately before `gh pr merge --squash --match-head-commit <head>` confirms head, target, and the same direct mode remain unchanged (otherwise redispatch under the mode read last, requiring `mq evidence` on `direct` → `direct variant` and issuing zero `gh pr merge` commands on `queue`, `hold:`, or exit 2); if they failed, diagnose the failure. In `queue` mode, the background commands are the shared review loop's `mq enqueue` and `mq wait` procedures (`~/.agents/skills/_shared/REVIEW-LOOP.md#queue-mode`) run through their status-preserving child-PID (`$!`) wrappers (`> /dev/null 2> <file>.err & pid=$!; echo "$pid" > <file>.pid; wait "$pid"; rc=$?; echo "... finished, exit $rc"; exit $rc`), with at most one active watcher per live operation or queue entry (following `#queue-mode` for exclusive cross-host recovery); on wake, read the result file (or `<file>.err` if missing or stale) and act on the helper exit code and `recovery` per `#queue-mode`, and never run `gh pr merge`, `--admin`, or `gh run rerun` on a queue run. PR-check inspection, the base-stability condition, and the direct merge command apply to direct mode only; in both modes, merge or admit only when the shared review loop's conditions hold. Use watcher completion rather than sleep loops, repeated manual `gh` reads, Monitor, cron, or ScheduleWakeup. This does not authorize GitHub auto-merge or bypass review, validation, or required checks.

## Development journal

- Each host's dev-journal installation profile, if it has one, lives under its user configuration directory: `~/Library/Application Support/dev-journal/profile/writer.json` on macOS, `~/.config/dev-journal/profile/writer.json` on Linux. Pass that absolute path as `PROFILE` to `dev-journal agent --profile`. If the file doesn't exist on this host, it has no profile: follow the dev-journal skill's "No writer profile" procedure and never write `DEV-JOURNAL.md`.

## GitHub issue and pull request references

- Always include the issue or PR number in every user-facing reference to a GitHub issue or pull request, including commentary, final answers, tables, summaries and tracker updates.
- Put the number in the visible text, not only in the URL. Prefer `[Descriptive issue title (#1644)](url)` or `[PR #42 — Descriptive title](url)`.
- Keep descriptive titles when a skill asks for references by name, and include the number alongside the title. Never omit the number to satisfy a name-based reference convention.
- Before sending, check that every GitHub issue and PR reference visibly includes its number.
