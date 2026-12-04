---
name: request-reviews
description: Get AI reviews on a GitHub PR from every reviewer I use, then have a judge triage them — runs Codex through its CLI and posts its findings as inline comments prefixed `🤖 Codex reviewer (<model>):`, runs Gemini through the Antigravity CLI (`agy`) with comments prefixed `🤖 Gemini reviewer (<model>):`, runs Claude's `/code-review` with comments prefixed `🤖 Claude reviewer (<model>):` (told to skip issues already raised), then has a Claude Opus judge reply to every AI finding with `👨🏻‍⚖️ Claude judge (<model>):` giving a category (verified, pre-existing, invalid, unsure), a 1-5 severity and a suggested action. Posts a "no major issues" comment when a reviewer finds nothing. Use when the user runs /request-reviews [pr], asks to get reviews on a PR, or wants the AI reviewers re-run after pushing fixes. Also called by delegate-task.
allowed-tools: AskUserQuestion, Skill, Bash, Agent, Read
---

# Request reviews

Put every AI reviewer on a PR in one go, then triage what they found, so the user opens the PR to
find each finding already judged. It works on any PR — ones `delegate-task` opened, ones the user
opened by hand — and it's safe to run again after pushing fixes to get a fresh round.

The round runs in this order, each stage in the background:

1. **Codex reviewer** — the Codex CLI reviews the PR's code and the skill posts its findings.
2. **Gemini reviewer** — the Antigravity CLI (`agy`) reviews the PR's diff and code, told what is
   already on the PR, and the skill posts its findings.
3. **Claude reviewer** — Claude's `/code-review`, told what is already on the PR so it doesn't
   repeat it.
4. **Claude judge** — a Claude Opus agent checks every AI finding against the code and the skill
   posts its verdict as a reply in each thread.

All comments are posted with the user's own GitHub login, so each one starts with a prefix saying
who really wrote it. Work the four out once, at the start, and reuse them:

| Who | Prefix | `<model>` is |
| --- | --- | --- |
| Codex reviewer | `🤖 Codex reviewer (<model>): ` | the Codex model used (Step 1a) |
| Gemini reviewer | `🤖 Gemini reviewer (<model>): ` | the Gemini model used (Step 2a), e.g. `Gemini 4 Hydrogen` |
| Claude reviewer | `🤖 Claude reviewer (<model>): ` | the Fable model the review agent runs as, e.g. `Fable 5.2` |
| Claude judge | `👨🏻‍⚖️ Claude judge (<model>): ` | the Opus model the judge agent runs as, e.g. `Opus 5.5` |

Never hard-code a model version: use whichever model actually did the work.

The four stages deliberately use different models, so each is a real second opinion, and each
runs at high effort because a review is worth a few extra minutes:

| Stage | Model | Effort |
| --- | --- | --- |
| Codex reviewer | the user's Codex default | `high` reasoning effort, for this run only |
| Gemini reviewer | the first `-high` model `agy models` lists | `high`, as part of the model id |
| Claude reviewer | the latest Claude Fable, whatever model the session is on | `high` review level |
| Claude judge | the latest Claude Opus | `high` |

## Step 0 — Find the PR

The PR comes from the arguments: a number (`26`) or a full URL. With no argument, use the current
branch's PR:

```bash
gh pr view [<pr>] --json url,number,headRefName,baseRefName,headRefOid,isDraft,state
```

If there's no PR for the branch, or the PR isn't open, stop and say so — there's nothing to review.
Capture the URL, number, base branch and head commit, and `<owner>/<repo>` from the URL
(`https://github.com/<owner>/<repo>/pull/<number>`); everything below uses them. Use the explicit
`<owner>/<repo>` in `gh api` paths rather than `{owner}/{repo}`, since some of the commands below
run in the background, where the working directory isn't guaranteed to be the repo.

Create a directory for this run's working files, outside the repo: `RUN_DIR="$(mktemp -d)"`.

## Step 0b — Pick a checkout of the PR

The reviewers and the judge read the PR's code from local files. Against the wrong branch they
miss bugs and flag code that does exist on the PR as missing. So pick a checkout that has the PR's
code — the first of these that applies — and call its absolute path the **review dir**. Never
switch branches in, or otherwise touch, the user's current checkout.

1. **The current checkout is on the PR's branch** — `git rev-parse --abbrev-ref HEAD` equals
   `headRefName` and `git rev-parse HEAD` equals `headRefOid`. The review dir is
   `git rev-parse --show-toplevel`.
2. **A worktree already has the branch checked out** (e.g. one `delegate-task` made) — look for
   `branch refs/heads/<headRefName>` in `git worktree list --porcelain`. The review dir is that
   entry's `worktree` path.
3. **Otherwise, create a temporary worktree** at the PR's head commit, outside the repo so it
   never shows up as untracked files. `pull/<number>/head` works for PRs from forks too, and
   `--detach` avoids clashing with a branch of the same name checked out elsewhere:

   ```bash
   git fetch origin "pull/<number>/head"
   REVIEW_DIR="$(mktemp -d)/pr-<number>"
   git worktree add --detach "$REVIEW_DIR" FETCH_HEAD
   ```

   Remember that this run created it — Step 4 removes it once the judge has finished.

If the fetch or `worktree add` fails, say so in one line and fall back to the current checkout as
the review dir, noting that the reviews can only fully trust the diff.

## Step 0c — List what's already on the PR

Fetch the PR's inline review threads in one compact listing — first comment of each, truncated.
Keep the **unresolved** ones, plus resolved ones the judge ruled **Invalid** in an earlier round,
so a re-run after pushing fixes doesn't raise either again:

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<number> -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) { pullRequest(number: $number) {
      reviewThreads(first: 100) { nodes { isResolved path line originalLine
        comments(first: 30) { nodes { author { login } body } } } } } } }' \
  --jq '.data.repository.pullRequest.reviewThreads.nodes[]
        | (any(.comments.nodes[]; (.body | contains("Claude judge (")) and (.body | contains("**Invalid**")))) as $invalid
        | select((.isResolved | not) or $invalid)
        | .comments.nodes[0] as $c
        | "\(.path):\(.line // .originalLine)\(if $invalid then " [judged invalid]" else "" end) [\($c.author.login)] \($c.body
            | gsub("!\\[[^\\]]*\\]\\([^)]*\\)"; "") | gsub("<[^>]+>"; "") | gsub("\\s+"; " ") | .[0:200])"'
```

The truncation keeps this to a few thousand tokens at most; don't fetch full bodies. Call the
result the **already-raised listing**. Step 1 uses it as it is now; Steps 2 and 3 each fetch it
again, so it includes what the reviewers before them posted.

## Step 1 — Codex reviewer

### 1a — Check the Codex CLI

```bash
command -v codex && codex login status
```

If `codex` isn't installed or isn't logged in, say so in one line (the user can fix it with
`codex login`) and go straight to Step 2. Don't fall back to anything else.

The Codex model is the user's default — the `model` line in `~/.codex/config.toml` (e.g.
`gpt-6-astra`). Use that name in the Codex reviewer prefix. Don't override the model unless the
user asks for one; if they do, pass it with `-m` and use that name. The reasoning effort is
always `high` for the review, set on the command line in 1b so the user's config is untouched.

### 1b — Run the review

Write two files to the run dir. `codex-schema.json`, the shape the findings must come back in:

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["findings"],
  "properties": {
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["file", "line", "title", "body"],
        "properties": {
          "file": { "type": "string", "description": "Repo-relative path" },
          "line": { "type": "integer", "description": "1-indexed line in the new version of the file" },
          "title": { "type": "string" },
          "body": { "type": "string" }
        }
      }
    }
  }
}
```

And `codex-prompt.txt`, filled in:

```text
Review the changes on the current branch against its base branch: `git diff origin/<base>...HEAD`.
Read the surrounding code (callers, helpers, config, tests) as needed before reporting anything.

Report bugs and risks a careful reviewer would want fixed before merge: wrong behaviour, missed
edge cases, security or permission gaps, data loss, broken migrations, and tests that don't test
what they claim. Skip style nits and anything a linter or formatter would catch. Follow the
project's own rules in AGENTS.md and CLAUDE.md files where they exist.

For each finding give the repo-relative file, the 1-indexed line in the new version of the file
that best shows the problem (a line the diff adds or changes where possible), a short title, and
a body that says what goes wrong, with a concrete example, and how to fix it. Return an empty
findings list if there is nothing worth raising. Don't change any files.

The title and body are posted as GitHub markdown. Wrap every piece of code or file name in
backticks: file names and paths (with any `:line`), class, function, method, property and
variable names, routes, database tables and columns, commands, config keys and literal values,
e.g. `ReferralVoter.php:263`, `hasSigningCodeIfRequired()`, `section7216ConsentDuration`.

These comments are already on the PR. Don't report a finding with the same root cause as one of
them, even on a different line or worded differently:
<the already-raised listing, one per line>
```

Leave out the last paragraph when the listing is empty.

Start the review as a **background** Bash command (`run_in_background: true`); the harness
re-invokes you when it exits. Go on to Step 5 and report now — don't wait in the foreground.

```bash
cd "<review dir>" && git fetch -q origin "<base>" &&
  codex exec --ephemeral -s read-only -c model_reasoning_effort='"high"' \
    --output-schema "<run dir>/codex-schema.json" -o "<run dir>/codex-findings.json" \
    - < "<run dir>/codex-prompt.txt" > "<run dir>/codex.log" 2>&1
echo "codex exit: $?"
```

This uses plain `codex exec`, not `codex exec review`: the review subcommand ignores
`--output-schema` and refuses custom instructions together with `--base`. `-s read-only` stops
Codex changing files, and the `git fetch` runs outside it because the sandbox has no network.

### 1c — Post the findings

When the command finishes with exit 0 and `codex-findings.json` parses as JSON, post each finding
as its own inline review comment on the PR's head commit. GitHub only accepts inline comments on
lines in the diff, so fall back to a comment on the file, then to a top-level PR comment:

```bash
bash <<'EOF'
findings="<run dir>/codex-findings.json"
prefix="🤖 Codex reviewer (<codex model>): "
api="repos/<owner>/<repo>/pulls/<number>/comments"
count="$(jq '.findings | length' "$findings")"
index=0
while [ "$index" -lt "$count" ]; do
  path="$(jq -r ".findings[$index].file" "$findings")"
  line="$(jq -r ".findings[$index].line" "$findings")"
  body="$(jq -r --arg prefix "$prefix" '.findings['"$index"'] | "\($prefix)**\(.title)**\n\n\(.body)"' "$findings")"
  if gh api "$api" -f body="$body" -f commit_id="<head sha>" -f path="$path" -F line="$line" -f side=RIGHT --silent 2>/dev/null; then
    echo "inline: $path:$line"
  elif gh api "$api" -f body="$body

_Refers to line $line._" -f commit_id="<head sha>" -f path="$path" -f subject_type=file --silent 2>/dev/null; then
    echo "file-level: $path:$line"
  elif gh pr comment "<url>" --body "$body

_Refers to \`$path:$line\`._" >/dev/null; then
    echo "top-level: $path:$line"
  else
    echo "FAILED: $path:$line"
  fi
  index=$((index + 1))
done
EOF
```

Run it with `bash`, as shown, not the user's shell. If any line says `FAILED`, tell the user which
findings weren't posted.

### 1d — No findings, or a failed run

- **No findings** (an empty list): say so on the PR with a top-level comment
  (`gh pr comment <url> --body-file -`):

  ```markdown
  🤖 Codex reviewer (<codex model>) Review: Didn't find any major issues.

  **Reviewed commit:** `<first 10 characters of head sha>`
  ```

- **Failed** (non-zero exit, or no valid JSON): say so in one line, quoting the last lines of
  `codex.log`, and move on to Step 2. Don't retry, and don't post the "no issues" comment.

## Step 2 — Gemini reviewer

Run this once Step 1 has finished, whatever its outcome. Gemini runs through the Antigravity CLI
(`agy`), which replaced Gemini CLI for personal Google accounts.

### 2a — Check the Antigravity CLI

```bash
command -v agy && agy models
```

If `agy` isn't installed, or `agy models` fails (not signed in: the user can fix it by running
`agy` once and signing in), say so in one line and go straight to Step 3. Don't fall back to
`gemini` or anything else.

`agy models` prints one model per line as `<id><tab><name>`, with the effort level as part of
both, e.g. `gemini-4-hydrogen-high` and `Gemini 4 Hydrogen (High)`. Use the first one whose id
ends in `-high`:

```bash
agy models 2>/dev/null | awk -F'\t' '$1 ~ /-high$/ { print; exit }'
```

Pass its id with `--model` in 2b, and use its name without the effort level in the Gemini
reviewer prefix (`🤖 Gemini reviewer (Gemini 4 Hydrogen): `). Don't pick another model unless the
user asks for one.

### 2b — Run the review

Fetch the already-raised listing again (Step 0c), so it now includes Codex's findings. If Step 1
didn't write `codex-schema.json` (it was skipped at 1a), write it now: Gemini's findings come
back in the same shape.

Write `gemini-prompt.txt` to the run dir, filled in:

```text
Review the changes on the current branch against its base branch. The diff is in the file
<run dir>/gemini/pr.diff - read it first. Then read the surrounding code in the current directory
(callers, helpers, config, tests) as needed before reporting anything.

You are in a read-only mode: shell commands are blocked and trying one ends the run with no
output, so use only your file read and search tools.

Report bugs and risks a careful reviewer would want fixed before merge: wrong behaviour, missed
edge cases, security or permission gaps, data loss, broken migrations, and tests that don't test
what they claim. Skip style nits and anything a linter or formatter would catch. Follow the
project's own rules in AGENTS.md and CLAUDE.md files where they exist.

For each finding give the repo-relative file, the 1-indexed line in the new version of the file
that best shows the problem (a line the diff adds or changes where possible), a short title, and
a body that says what goes wrong, with a concrete example, and how to fix it. Return an empty
findings list if there is nothing worth raising.

The title and body are posted as GitHub markdown. Wrap every piece of code or file name in
backticks: file names and paths (with any `:line`), class, function, method, property and
variable names, routes, database tables and columns, commands, config keys and literal values,
e.g. `ReferralVoter.php:263`, `hasSigningCodeIfRequired()`, `section7216ConsentDuration`.

These comments are already on the PR (ones marked "[judged invalid]" were checked and ruled
out). Don't report a finding with the same root cause as one of them, even on a different line
or worded differently:
<the already-raised listing, one per line>
```

Leave out the last paragraph when the listing is empty.

Start the review as a **background** Bash command (`run_in_background: true`), as in Step 1b:

```bash
cd "<review dir>" && git fetch -q origin "<base>" && mkdir -p "<run dir>/gemini" &&
  git diff "origin/<base>...HEAD" > "<run dir>/gemini/pr.diff" &&
  agy --mode plan --model "<gemini model id>" --print-timeout 30m \
    --output-format json --json-schema "<run dir>/codex-schema.json" --add-dir "<run dir>/gemini" \
    -p "$(cat "<run dir>/gemini-prompt.txt")" > "<run dir>/gemini-out.json" 2> "<run dir>/gemini.log"
echo "agy exit: $?"
jq -e '{findings: .structured_output.findings} | select(.findings | type == "array")' \
  "<run dir>/gemini-out.json" > "<run dir>/gemini-findings.json"
echo "findings json: $?"
```

Why it's shaped this way:

- `--mode plan` is what keeps Gemini read-only. Without it, a headless `agy` can edit files and
  run any command the user's `agy` settings allow (which may include `gh`). Never drop it, and
  never pass `--dangerously-skip-permissions` or a `--settings` allow rule.
- Plan mode blocks every shell command, `git` included, and one blocked command ends the run
  with no output. So the skill writes the diff to a file and the prompt tells Gemini not to try.
- `--add-dir` points at a folder holding only the diff, not the whole run dir, so Gemini can't
  read Codex's findings.
- `-p` must come last, with the prompt as its value: it takes the next argument as the prompt.
- `agy` exits 0 even when it produced nothing, so the `jq` line is the real success check. The
  findings are under `structured_output` in `gemini-out.json`.

### 2c — Post the findings

When both exit codes are 0, post the findings with the script from Step 1c, changing only these
two lines:

```bash
findings="<run dir>/gemini-findings.json"
prefix="🤖 Gemini reviewer (<gemini model>): "
```

### 2d — No findings, or a failed run

- **No findings** (an empty list): say so on the PR with a top-level comment
  (`gh pr comment <url> --body-file -`):

  ```markdown
  🤖 Gemini reviewer (<gemini model>) Review: Didn't find any major issues.

  **Reviewed commit:** `<first 10 characters of head sha>`
  ```

- **Failed** (either exit code is non-zero): say so in one line, quoting the last lines of
  `gemini.log` and any `denied_actions` in `gemini-out.json`, and move on to Step 3. Don't
  retry, and don't post the "no issues" comment. A run that hit the free tier's weekly quota
  fails this way too.

## Step 3 — Claude reviewer

Run this once Step 2 has finished, whatever its outcome.

1. Fetch the already-raised listing again (Step 0c), so it now includes Codex's and Gemini's
   findings.
2. Record the time just before launching, for step 4 below: `date -u +%Y-%m-%dT%H:%M:%SZ`.
3. Launch the review through the **Agent tool** (`subagent_type: "general-purpose"`,
   `model: "fable"`, description e.g. `Claude review of PR <number>`), not by invoking
   `code-review` directly. Always pass `model: "fable"`, so the review runs on the strongest
   Claude model even when the session is on another one, and never on the judge's model. `code-review`
   runs as a forked agent that doesn't see anything you write before invoking it, and its args
   can't carry extra instructions (everything after the level and flags is read as the review
   target). An agent's prompt is the one place the rules are guaranteed to reach. Fill in this
   prompt:

   ```text
   Run the `code-review` skill (Skill tool, skill: code-review) with
   args: "high --max-findings all --comment <url>". Always pass the level "high" and
   "--max-findings all" explicitly.

   Rules for the review, which take precedence over the skill's own defaults:
   - Start every comment you post on the PR with "<Claude reviewer prefix>"
     (e.g. "🤖 Claude reviewer (Fable 5.2): ").
   - Format every piece of code or file name in a comment as code, in backticks: file names
     and paths (with any `:line`), class, function, method, property and variable names,
     routes, database tables and columns, commands, config keys and literal values, e.g.
     `ReferralVoter.php:263`, `hasSigningCodeIfRequired()`, `section7216ConsentDuration`.
   - The PR's code is checked out at <review dir>. Read it from there, not from your current
     working directory: open files by their absolute paths under it, run git and other
     commands with `cd <review dir> &&` or `git -C <review dir>`, and pass the full PR URL to
     every `gh` command (e.g. `gh pr diff <url>`) so it can't resolve to another repo.
   - These comments are already on the PR (some may be the author's own notes rather than
     issues; ones marked "[judged invalid]" were checked and ruled out):
     <the already-raised listing, one per line>
     Review the whole PR as normal, but don't post a finding with the same root cause as one
     of these, even if it's on a different line or worded differently. Only skip it when
     you're confident it's the same issue; if unsure, post it. A finding about the same code
     but a different defect is not a duplicate.

   When done, reply with how many findings you posted, and list any you skipped as already
   raised (file:line and which existing comment). Don't edit comments after they're posted,
   even to add a missing prefix: your caller does that.
   ```

   Leave out the "already on the PR" rule when the listing is empty. Always pass the level and
   `--max-findings all` explicitly — without them the review reuses whatever level the user last
   typed and caps how many findings it reports, so a real bug can be dropped.
4. The agent runs in the background and its result arrives later as a task notification. Don't
   wait for it. When the notification arrives, **fix the prefix before anything else**. Always
   run this check, whatever the agent's report says: `code-review` posts its comments itself, in
   a forked context that never sees the prefix rule, so they usually arrive unprefixed. Fetch the
   user's comments on the PR created since the recorded time — inline review comments, review
   bodies, and top-level comments:

   ```bash
   ME="$(gh api user -q .login)"
   gh api "repos/<owner>/<repo>/pulls/<number>/comments" --paginate \
     --jq ".[] | select(.user.login == \"$ME\" and .created_at >= \"<since>\") | {id, body}"
   gh api "repos/<owner>/<repo>/pulls/<number>/reviews" --paginate \
     --jq ".[] | select(.user.login == \"$ME\" and .submitted_at >= \"<since>\" and .body != \"\") | {id, body}"
   gh api "repos/<owner>/<repo>/issues/<number>/comments" --paginate \
     --jq ".[] | select(.user.login == \"$ME\" and .created_at >= \"<since>\") | {id, body}"
   ```

   For each one whose body doesn't already start with the Claude reviewer prefix, prepend it and
   save it back — `PATCH repos/<owner>/<repo>/pulls/comments/<id>` for inline comments,
   `PUT repos/<owner>/<repo>/pulls/<number>/reviews/<id>` for review bodies,
   `PATCH repos/<owner>/<repo>/issues/comments/<id>` for top-level comments, each with
   `-f body=<new body>`. Re-fetch afterwards to confirm every body now starts with the prefix.
   If an edit is denied or fails, tell the user which comments are still unprefixed (with links)
   rather than moving on silently.
5. If the review completed but posted **no findings**, say so on the PR with a top-level comment
   (`gh pr comment <url> --body-file -`):

   ```markdown
   🤖 Claude reviewer (<model>) Review: Didn't find any major issues.

   **Reviewed commit:** `<first 10 characters of head sha>`
   ```

   If it skipped findings as already raised, write "Didn't find any major issues beyond those
   already raised." instead. Only post this when the review actually finished — not when it
   failed.

If the review fails, say so in one line (and don't post the "no issues" comment), and move on to
Step 4 — don't retry.

## Step 4 — Claude judge

Run this once Step 3 has finished, whatever its outcome. The judge is a second opinion on the
reviewers, so it runs as a different agent with a fresh context, checks every finding against the
code, and only reads — the skill posts its verdicts.

### 4a — Collect the findings to judge

Fetch every review thread with its comments, and write the ones to judge to
`<run dir>/findings.json`:

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F number=<number> -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) { pullRequest(number: $number) {
      reviewThreads(first: 100) { nodes { isResolved path line originalLine
        comments(first: 30) { nodes { databaseId author { login } body } } } } } } }' \
  --jq '[.data.repository.pullRequest.reviewThreads.nodes[]
         | .comments.nodes[0] as $first
         | select(.isResolved | not)
         | select(($first.author.login | startswith("chatgpt-codex-connector"))
                  or ($first.body | test("^🤖 (Codex reviewer|Gemini reviewer|Claude reviewer|Claude) \\(")))
         | select(any(.comments.nodes[]; .body | contains("Claude judge (")) | not)
         | {id: $first.databaseId, path, line: (.line // .originalLine), body: $first.body}]' \
  > "<run dir>/findings.json"
jq length "<run dir>/findings.json"
```

That keeps a thread only when all of these hold:

- **An AI reviewer started it** — a comment starting with a reviewer prefix (the plain
  `🤖 Claude (` form covers comments from before the prefix changed), or one from the Codex
  GitHub app, in case it reviewed the PR separately. Human reviewers'
  comments and the user's own notes are never judged.
- **It's unresolved.**
- **The judge hasn't replied yet**, so a re-run only judges new findings.

Findings Step 1c or 2c had to post as top-level PR comments (file not in the diff) aren't in review
threads: add each of this round's to `findings.json` by hand, with the comment's id and
`"top_level": true`.

If there is nothing to judge, skip to 4d.

### 4b — Run the judge

Launch it through the **Agent tool** with `subagent_type: "general-purpose"`, `model: "opus"`
(the latest Claude Opus) and `effort: "high"`, description e.g. `Judge findings on PR <number>`. The judge prefix uses
that Opus model's name and version. Fill in this prompt:

```text
You are judging AI code review findings on <url>. Other models wrote them; some are wrong.
Your job is to check each one against the code and say what should happen to it.

The findings are in <run dir>/findings.json: a list of {id, path, line, body}. The PR's code is
checked out at <review dir>, and its base branch is origin/<base>. Read files by their absolute
paths under the review dir, and use `git -C <review dir> diff origin/<base>...HEAD` to see what
the PR changes. Only read: don't edit files, and don't post, edit or resolve anything on GitHub.

For every finding, open the code it points at and what it depends on (callers, tests, config)
and work out whether the claim is true. Don't judge on how plausible the comment sounds. Then
give:

- category, one of:
  - "verified": the problem is real and the PR's changes cause it or make it worse.
  - "pre-existing": the problem is real but was already there on origin/<base>; the PR's changes
    don't cause it or make it worse.
  - "invalid": the claim is wrong, or it describes behaviour that is intended.
  - "unsure": you can't settle it from the code (e.g. it depends on production data, a product
    decision or an external service). Use this instead of guessing.
- severity, 1 to 5, or null when the category is "invalid". For "unsure", give the severity it
  would have if it were real.
  - 1 nit: style, naming or wording; no effect on behaviour.
  - 2 low: wrong behaviour only in a rare edge case, or a maintainability problem; easy to work
    around.
  - 3 medium: wrong behaviour users will hit on a normal path that isn't the main one; nothing
    is lost or exposed.
  - 4 high: breaks a main flow, saves or shows wrong data, or misses a validation or permission
    check with limited exposure.
  - 5 critical: loses or corrupts data, exposes data or opens a security hole, or would break
    the deploy.
- action, one of: "Fix before merge", "Fix in a follow-up", "Ignore", "Your call".
  Use "Your call" for "unsure" and whenever the right answer is a product or trade-off decision.
- reason: one or two sentences saying what you checked and found, citing the code as
  `path:line`. For "invalid", say exactly why the claim is wrong.
  The reason is posted as GitHub markdown: wrap every piece of code or file name in backticks,
  including the `path:line` citations, class, function, method, property and variable names,
  routes, database tables and columns, commands and literal values, e.g.
  "`ReferralVoter` returns true before `hasSigningCodeIfRequired()` is reached
  (`src/Security/Voter/Custom/ReferralVoter.php:220-229`)".

Write the verdicts to <run dir>/verdicts.json as a JSON list with one entry per finding, in the
same order: {"id": <id>, "category": "...", "severity": <1-5 or null>, "action": "...",
"reason": "..."}. Reply with just the counts per category.
```

It runs in the background; its result arrives as a task notification.

### 4c — Post the verdicts

When the judge finishes, read `verdicts.json` (it's compact) and post one reply per finding, in
the finding's own thread. Every reply has the same shape, so the user can scan them:

```markdown
👨🏻‍⚖️ Claude judge (<model>): **Verified** · **High (4/5)** · **Fix before merge**

<reason>
```

The three parts are the category (`Verified`, `Pre-existing`, `Invalid`, `Unsure`), the severity
(`Nit (1/5)`, `Low (2/5)`, `Medium (3/5)`, `High (4/5)`, `Critical (5/5)`; leave it out for
`Invalid`) and the action.

```bash
bash <<'EOF'
verdicts="<run dir>/verdicts.json"
findings="<run dir>/findings.json"
prefix="👨🏻‍⚖️ Claude judge (<judge model>): "
count="$(jq length "$verdicts")"
index=0
while [ "$index" -lt "$count" ]; do
  id="$(jq -r ".[$index].id" "$verdicts")"
  body="$(jq -r --arg prefix "$prefix" '.['"$index"']
    | {"1": "Nit", "2": "Low", "3": "Medium", "4": "High", "5": "Critical"} as $names
    | {"verified": "Verified", "pre-existing": "Pre-existing", "invalid": "Invalid", "unsure": "Unsure"} as $categories
    | ([$categories[.category]]
       + (if .severity then ["\($names[.severity | tostring]) (\(.severity)/5)"] else [] end)
       + [.action] | map("**\(.)**") | join(" · ")) as $headline
    | "\($prefix)\($headline)\n\n\(.reason)"' "$verdicts")"
  if [ "$(jq --argjson id "$id" '[.[] | select(.id == $id and .top_level == true)] | length' "$findings")" != 0 ]; then
    gh pr comment "<url>" --body "$body

_Judging [this comment](<url>#issuecomment-$id)._" >/dev/null && echo "posted (top-level): $id" || echo "FAILED: $id"
  else
    gh api "repos/<owner>/<repo>/pulls/<number>/comments/$id/replies" -f body="$body" --silent \
      && echo "posted: $id" || echo "FAILED: $id"
  fi
  index=$((index + 1))
done
EOF
```

If a verdict is missing, has a category or action outside the lists above, or a reply fails,
tell the user which findings have no verdict rather than moving on silently.

The judge never resolves a thread, and never edits or hides a reviewer's comment — not even one
it rules invalid. Resolving is the user's call.

### 4d — Clean up

If Step 0b created a temporary worktree, remove it now:
`git worktree remove --force "$REVIEW_DIR"`. Never remove the user's checkout or a worktree that
already existed. If the judge fails, say so in one line, clean up, and don't retry.

## Step 5 — Report

Report right after starting Step 1's background command — don't hold the report until the round
finishes. One short line per stage: Codex review running (and with which model), Gemini's review, Claude's review and the judge queued behind it — or what failed. Say which checkout
they read (current checkout, existing worktree, or a temporary one at the PR head).

Add a line as each stage finishes: how many findings Codex posted, how many Gemini posted, how
many Claude posted and how many it skipped as already raised — or that a reviewer found none and the "no issues" comment
went up.

When the judge finishes, show the verdicts here in the conversation (not on the PR) as a table
sorted by severity, highest first, with `Invalid` last: severity, category, action, reviewer,
`path:line`, and a few words on the finding. Then one line of counts per category.

When called from another skill, keep it to those lines so the caller can fold them into its own
report.

## Rules

- Only add reviews and verdicts. Don't approve, merge, change the PR's draft state, labels or
  description, or request review from any human.
- Never check out a branch in the user's current checkout. Only remove the worktree this run
  created.
- Only edit comments that Claude's review posted in this run, and only to add the prefix. Never
  edit anyone else's comments, or the user's own from before the run.
- Never resolve, hide or delete a comment or thread. Dedupe by having the reviewers skip
  findings, and leave invalid findings for the user to resolve.
- Judge only AI reviewers' findings — never a human reviewer's comment.
- No summary comment on the PR: verdicts go in the threads, and the overview goes to the user in
  the conversation.
