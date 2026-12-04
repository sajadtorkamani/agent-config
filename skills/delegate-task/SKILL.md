---
name: delegate-task
description: Take a task end to end in an isolated git worktree and hand back a draft PR — does the work, commits, pushes, opens a draft PR into the branch you choose, assigns it to you, requests you as reviewer, optionally gets AI reviews on it via `request-reviews` (Codex, Gemini, Claude) if you want them, writes the PR description, and offers to check out the PR branches (including related PRs in other repos) locally. Use whenever the user runs /delegate-task, or asks you to do a piece of work "in a worktree" and open a PR for it, or says to go off and build something and come back with a PR to review.
allowed-tools: AskUserQuestion, Skill, EnterWorktree, ExitWorktree, TodoWrite, Read, Write, Edit, Glob, Grep, Bash
---

# Delegate task

Take a task from a one-line description to a draft PR sitting in the user's review queue, doing
the work in a throwaway worktree so their main checkout is never touched.

The whole point is that the user hands off a task and gets back something reviewable. Two things
follow from that: their working tree must come out exactly as it went in, and the PR must arrive
fully dressed — draft, assigned, reviewer requested, described, and AI reviewers on it if they
asked for them — so there's nothing left for them to click.

## Step 0 — Know the task

The task comes from the `/delegate-task` arguments, or from what the user just asked for in
conversation. If neither gives you something concrete enough to build, ask what they want before
touching anything — a worktree created for a misunderstood task is wasted work.

If the task depends on uncommitted changes in the current checkout, stop and say so. The worktree
starts from a clean remote branch, so that work would not come along. Suggest committing (or
stashing and re-applying) first, and let the user decide.

## Step 1 — Work out the base branch and whether to get AI reviews

The base is **not** fixed — the user merges into `staging`, `pre-prod`, `main` and others depending
on the work. Never assume one. It matters here more than in a normal PR skill, because the worktree
branch has to be cut from the base; getting it wrong means the PR diff is full of unrelated commits.

If the arguments name a base (e.g. `/delegate-task fix the date picker, into pre-prod`), use it.
Otherwise gather candidates in parallel (read-only; ignore any that fail):

- `git rev-parse --abbrev-ref HEAD` — current branch.
- `git symbolic-ref --short refs/remotes/origin/HEAD` — remote default branch.
- `git for-each-ref --format='%(refname:short)' refs/heads refs/remotes/origin` — to spot
  `staging`, `pre-prod`, `develop`, release branches.
- `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` — fallback for the default.

Also find out whether the user wants AI code reviews on the PR (Step 6b). If the arguments already
say (e.g. "no reviews", "skip code review", "with reviews"), use that. Otherwise ask — reviews cost
time and tokens, and a small or throwaway change often doesn't need them.

Ask whatever's still unknown in **one** `AskUserQuestion` call, so the user answers once up front
and isn't interrupted later:

- Base branch (if not given):
  - Question: "Which branch should this PR merge into?"
  - Header: `Base branch`.
  - Options: the 2–4 most likely bases, best guess first with "(Recommended)". The branch the user
    is currently on is usually a good guess for where similar work lands. Anything else via "Other".
- AI reviews (if not given):
  - Question: "Do you want AI code reviews (Codex, Gemini, Claude) on this PR?"
  - Header: `AI reviews`.
  - Options: "Yes (Recommended)" — run `request-reviews` once the PR is open; "No" — skip them.

Ask this **before** creating the worktree. Everything downstream depends on the answer.

## Step 2 — Create the worktree

Call `EnterWorktree` with a descriptive name derived from the task (e.g. `fix-date-picker`), not a
random one — the user will see this directory name later.

`EnterWorktree` names the branch after the worktree (e.g. `worktree-fix-date-picker`), which is not
a name the user wants on a PR. Rename it straight away to a conventional `<type>/<name>` branch:

```bash
git branch -m <type>/<name>
```

Pick `<type>` from the nature of the task — `feature/` for new functionality, `bugfix/` for fixes,
`chore/` for maintenance, tooling and config, `refactor/` for restructuring without behaviour
change, `docs/` for documentation only. `<name>` is a short kebab-case slug of the task, without the
`worktree-` prefix (e.g. `bugfix/date-picker-timezone`, `feature/csv-export`).

If the task comes from a Jira ticket (a pasted Jira link or a ticket key like `DEV-101`), put the
ticket key straight after the type: `<type>/<TICKET>-<name>`, e.g. `feature/DEV-101-csv-export`,
`bugfix/DEV-101-date-picker-timezone`, `chore/DEV-102-upgrade-eslint`. Read the ticket (Atlassian
tools) and use its issue type to help pick `<type>` — a Bug is `bugfix/`, a Story or new
functionality is `feature/`, a Task is whichever fits the actual work. Keep the key uppercase as
Jira writes it, so the branch links back to the ticket.

If the name is already taken locally or on the remote, add a distinguishing suffix rather than
reusing it.

The worktree's base ref is governed by the `worktree.baseRef` setting, which usually branches from
the repo's **default** branch. If the chosen base is anything else, re-point the branch before
writing a line of code, while the worktree is still empty and this is free:

```bash
git fetch origin <BASE>
git reset --hard origin/<BASE>
```

Confirm with `git log --oneline -1` that HEAD is now the tip of the base.

Then get the worktree actually usable. A fresh worktree has no gitignored files, so anything the
project needs but doesn't track is missing — `.env` files, `node_modules`, `vendor`, local config.
Check what the project expects (`.env.example`, the README, lockfiles) and set it up:

- Copy env files across from the main checkout (`cp <main-checkout>/.env .env`) — these are
  gitignored, so this is the only way they get there.
- Install dependencies if the task needs to build, lint, or run tests (`npm ci`, `composer install`).
  Skip it for a change you can verify by reading alone; it's slow and often unnecessary.

If you can't get the project into a runnable state, carry on with the work but say so in the report
— an unverified change is fine as long as the user knows it's unverified.

## Step 3 — Do the work

Build the thing. This is ordinary work, with the usual expectations: follow the repo's conventions
and CLAUDE.md, match the surrounding code, and verify what you reasonably can (types, lint, the
relevant tests) rather than declaring it done on inspection.

A few things specific to being delegated:

- **Stay inside the task.** The user isn't watching closely and will review a diff, so unrequested
  refactors and drive-by fixes cost them review time they didn't agree to.
- **Don't stop early to ask.** If a decision is genuinely ambiguous, pick the most defensible option,
  note the assumption, and flag it in the PR description under "Notes" — that's what the draft
  status is for. Only stop if proceeding either way would be unsafe or make the work useless.
- **If the task turns out to be blocked or wrong-headed**, do every part you can, and say plainly in
  the report and the PR what you left out and why. Scaling the task down isn't your call.

## Step 4 — Commit and push

Invoke the `commit` skill (Skill tool, `skill: commit`) — it handles the conventional-commit title (ticket scope included),
and splitting logical changes. Then push:

```bash
git push -u origin HEAD
```

If the push is rejected, stop and report it; don't force-push.

## Step 5 — Write the PR description

Invoke the `pr-summary` skill (Skill tool, `skill: pr-summary`), passing the base branch as the
argument so it doesn't ask again. Write its markdown output to a file rather than pasting it into a
shell argument — PR bodies contain backticks, quotes and newlines that don't survive the round trip:

```bash
cat > "<scratchpad>/delegate-task/pr-body.md" <<'EOF'
<the markdown from pr-summary>
EOF
```

Use the session's scratchpad directory if it lists one, otherwise `${TMPDIR:-/tmp}`.

Add anything the user should know before reviewing: assumptions you made, parts of the task you
couldn't do, whether you were able to run the tests.

## Step 6 — Open the PR

Create it as a draft, then request the reviewer in a separate step. Doing it all in one
`gh pr create` means a rejected reviewer takes the whole PR down with it:

```bash
gh pr create --draft \
  --base "<BASE>" \
  --title "<title>" \
  --body-file "<scratchpad>/delegate-task/pr-body.md" \
  --assignee @me
```

Use the same conventional-commit title format as the `commit` skill, e.g.
`feat(DEV-636): rewrite welcome email`. Capture the PR URL it prints.

Then:

- **Reviewer** — `--add-reviewer` takes a literal login and does not understand `@me`, so resolve
  it first: `gh pr edit <url> --add-reviewer "$(gh api user -q .login)"`. GitHub refuses to request
  a review from the PR's own author, so when the user's own token opened the PR this returns
  "Review cannot be requested from pull request author". That's expected, not a bug: mention it in
  one line in the report and move on. The PR is already assigned to them, which is what actually
  puts it on their dashboard.

Verify the end state with `gh pr view <url> --json isDraft,assignees,reviewRequests` so the
report reflects what GitHub actually has, not what you asked for.

## Step 6b — Request AI reviews (if wanted)

Skip this step if the user said no to AI reviews in Step 1.

Invoke the `request-reviews` skill (Skill tool, `skill: request-reviews`) with the PR URL as the
argument. It runs Codex's review, Gemini's review and Claude's `/code-review` with prefixed comments, then has a
judge reply to each finding with a verdict. Do this **before** leaving the worktree, so the
reviewers and the judge can read the branch's code, not just the diff.

The stages run one after another in the background and finish after you've handed back; follow
`request-reviews`' instructions for each one (posting Codex's and Gemini's findings, prefixing
Claude's comments, posting the judge's verdicts) when the notifications arrive. Keep the worktree until
the judge has finished — `ExitWorktree` with `keep` in Step 7 does.

## Step 7 — Hand back

Leave the worktree with `ExitWorktree` (`action: "keep"`) so the branch and directory survive for
follow-up work while the session returns to the main checkout.

### Offer to check the branches out locally

The user often wants to run or poke at the PR in their usual checkout rather than the worktree. Ask
before the report, so the report can say what happened and still end with the PR URL.

Work out which branches to offer:

- This repo's PR branch, in the main checkout.
- The branch of each related PR in **another** repo, e.g. the API PR a front-end PR depends on —
  from the task, the PR's `## Related` section or the conversation. Get its branch with
  `gh pr view <url> --json headRefName -q .headRefName`. Find the user's local clone by checking
  sibling directories of this repo's root for a git repo whose `origin` remote is that `owner/repo`.
  If there's no clone, leave it out and say so in the report.

Ask with **one** `AskUserQuestion` call:

- One branch: "Do you want to check out `<branch>` in `<repo path>`?" — header `Checkout`, options
  "Yes" and "No".
- Several: "Which branches do you want checked out locally?" — header `Checkout`,
  `multiSelect: true`, one option per repo labelled `<repo>: <branch>` with the clone's path in the
  description, plus "None".

For each one picked:

1. If that checkout has uncommitted changes (`git -C <path> status --porcelain`), don't switch it
   and don't stash. Skip it and say why in the report — switching would carry their changes onto
   the PR branch or fail halfway.
2. Git won't check out a branch that a worktree already has checked out. If one does (this
   delegation's worktree, or another listed by `git -C <path> worktree list`), detach it first with
   `git -C <worktree> switch --detach`. The worktree keeps the same commit, so a Claude review still
   running from it isn't affected.
3. `git -C <path> fetch origin <branch>`, then `git -C <path> switch <branch>`. This creates a
   local branch tracking `origin/<branch>` if there isn't one. If a local branch with that name
   already exists and has diverged from the remote, don't reset it. Skip it and say so.

Then report, briefly:

- The PR URL and title, and that it's a draft.
- Base branch and commit count.
- Which of assignee / reviewer actually stuck, and anything that didn't, plus the
  one-line-per-reviewer status from `request-reviews` — or that AI reviews were skipped at the
  user's request.
- What you verified (tests run, types checked) and what you couldn't.
- Any assumptions or unfinished parts — repeat them here even though they're in the PR body; this is
  the bit the user reads first.
- The worktree path and branch name, so they can jump back in.
- Which branches were checked out locally and where, and any that were skipped and why. Leave
  this out if the user said no.

End the report with the PR URL on its own line, as the very last thing printed — the full
`https://github.com/...` URL as plain text (not wrapped in backticks, a code block or markdown link
syntax), so the terminal renders it as a clickable link the user can open straight away. For
example, a final line of `PR: https://github.com/<owner>/<repo>/pull/<number>`, written without the
backticks. Print it even if later steps failed, as long as the PR was created. If related PRs
in other repos were involved, list each on its own line just above it, the same way.

Keep it short. The PR description carries the detail.

## Rules

- Never touch the user's original checkout — no commits, no branch switches, no stashing there. The
  only reasons to touch it are copying gitignored config into the worktree, and switching it to a
  PR branch at the end when the user picks it in Step 7.
- Never force-push, and never mark the PR ready for review — it stays a draft until the user says
  otherwise.
- Don't merge, don't request review from any human but the user, and don't add any labels
  unless asked. The AI reviews from `request-reviews` (Codex, Gemini, Claude, and the judge's verdicts) are
  the exception — they go on every delegated PR unless the user said no in Step 1.
- No Claude attribution or co-author trailers in commits or the PR body. The prefixes `request-reviews`
  puts on review comments and verdicts are deliberate and are the only attribution.
- If the work fails partway, still report where things stand and leave the worktree in place —
  half-finished work the user can inspect beats a silent rollback.
