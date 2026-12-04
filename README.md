# agent-config

My personal config for coding agents: global instructions and skills. Not tied to one tool. It currently sets up [Claude Code](https://claude.com/claude-code) and [Codex](https://github.com/openai/codex), and other agents can be added.

## Install

```bash
git clone git@github.com:sajadtorkamani/agent-config.git ~/code/agent-config
~/code/agent-config/install.sh
```

`install.sh` symlinks each folder in `skills/` into `~/.claude/skills/`, `CLAUDE.md` into `~/.claude/CLAUDE.md`, and `AGENTS.md` into `~/.codex/AGENTS.md` (for Codex), so edits here take effect immediately. Re-run it after adding a new skill.

## AGENTS.md and CLAUDE.md

`AGENTS.md` holds the global instructions for every project on this machine, in the [AGENTS.md](https://agents.md) format that most coding agents read. Codex reads it directly. Claude Code doesn't read `AGENTS.md` itself, so `CLAUDE.md` just imports it (`@~/code/agent-config/AGENTS.md`). Edit `AGENTS.md`, not `CLAUDE.md`.

## Private instructions and skills

Work-specific instructions and skills live in a separate private repo, `agent-config-private`, cloned next to this one at `~/code/agent-config-private`. It's optional: without it, everything here works the same.

- `CLAUDE.md` also imports `~/code/agent-config-private/AGENTS.md`. Claude Code skips the import if the file isn't there.
- `install.sh` symlinks the private repo's `skills/` into `~/.claude/skills/` too.
- Codex doesn't support imports, so when the private repo is present, `install.sh` writes `~/.codex/AGENTS.md` as a merged copy of both `AGENTS.md` files instead of a symlink. Re-run `install.sh` after editing either one so Codex picks up the change.

## Skills

The skills are written for Claude Code.

- `address-pr-comment`: takes a pasted PR review comment, checks whether it's worth fixing (asks first for edge cases), fixes it in a worktree on a `<branch>--patch-<slug>` branch, opens a draft PR into the original PR's branch, and replies on the comment with the patch link and again once it's merged.
- `build-in-slices`: splits a large change into small numbered slices and shows the list first, then builds one slice at a time, keeping the tests passing and stopping to report after each. Only runs when invoked with `/build-in-slices [task]`.
- `commit`: commits changes with a concise title (≤72 chars) and an optional description.
- `commit-and-push`: runs `commit`, then pushes the branch to the remote.
- `deal-with-pr-comment`: takes a link to a PR review comment (or a screenshot of it) and checks whether it's valid and worth fixing. If it isn't, it stops and explains why. If it is, it fixes it on the PR's branch, commits, pushes, replies on the comment and resolves the thread.
- `delegate-task`: does a task end to end in a throwaway worktree, then opens a draft PR into the branch you pick — assigned to you, with the description already written, and AI reviews requested via `request-reviews`.
- `explain-review-comment`: takes a pasted PR review comment (usually a screenshot), checks it against the code, says whether it's a real issue in plain terms, and offers a fix.
- `grill-me-before-starting-roam-task`: before starting the `IN PROGRESS` item on a Roam task page from this session, checks it against the code, says whether it makes sense, asks about anything ambiguous however small, then describes the plan with the assumptions behind it. Questions and a plan only: no code or Roam changes.
- `implement-linear-issue`: builds a Linear issue and each of its sub-issues, after clarifying anything ambiguous (and offering to write the answers back to Linear). Asks whether to build in the background in a worktree via `delegate-task` (ending in a draft PR) or on the current or a new branch, then comments on each sub-issue with how it was implemented, its automated tests, how to check it manually and any caveats. Only runs when invoked with `/implement-linear-issue <issue>`.
- `plan-linear-issue`: studies a Linear issue (with its sub-issues and comments) and the codebase, drafts an implementation plan with a section for each sub-issue, and once you approve it posts the plan as one comment on that issue, editing the earlier plan comment if there is one. Only runs when invoked with `/plan-linear-issue <issue>`.
- `pr-summary`: asks for the base branch and any related PRs, then summarises the branch's commits as markdown for the GitHub PR description.
- `qa-roam-tasks`: tests every item in the `QA` block of a Roam task page in the running app (or by API or automated test when the app can't show it), then writes a `QA result` (passed, failed, partly verified or problematic task) with the evidence under each item. Re-running re-checks and updates earlier results. Uses `scripts/roam-api.sh`, which calls the Roam API without printing the token.
- `request-reviews`: gets AI reviews on a PR, then triages them: runs Codex through its CLI, Gemini through the Antigravity CLI (`agy`) and Claude's `/code-review`, posting findings as inline comments prefixed `🤖 Codex reviewer (<model>):`, `🤖 Gemini reviewer (<model>):` and `🤖 Claude reviewer (<model>):` (or a "no major issues" comment when one finds nothing). A Claude Opus judge then replies to each finding with `👨🏻‍⚖️ Claude judge (<model>):`, giving a category (verified, pre-existing, invalid, unsure), a 1-5 severity and a suggested action. Re-run it after pushing fixes.
- `resolve-conflicts`: for an in-progress merge, rebase or cherry-pick, explains each conflict in plain terms (checking the common ancestor, so "both sides added code here" isn't mistaken for a clash), asks how you want it resolved, applies your choices and checks the result with the project's linters. Never commits or continues the merge for you.
- `review-handoff`: asks for the base branch, then writes a review prompt for another agentic CLI (Codex, Gemini CLI, a fresh Claude Code session) to run in the same checkout, and triages the findings you paste back.
- `review-linear-issue`: reviews a Linear issue's requirements (with its sub-issues and comments) against the codebase before planning, asks about anything unclear, flags clashes with existing functionality, and offers to write the answers back to Linear. Only runs when invoked with `/review-linear-issue <issue>`.
- `simplify-code`: takes a reference to some code (a path, `file:line`, symbol, GitHub link or screenshot) and rewrites it so a very junior developer could follow it, without changing what it does. Runs the formatter, linter and tests, and reports any bugs it noticed separately instead of fixing them. Doesn't commit.
- `summarise-changes`: recaps the uncommitted work and unpushed commits in the current repo, for when you've lost track of what you were doing.
