---
name: resolve-conflicts
description: Resolve git merge, rebase or cherry-pick conflicts interactively - for each conflicted file, explain in plain language what each side changed (using the common ancestor), ask the user how to resolve it, then apply their choices safely and verify the result. Use when the user runs /resolve-conflicts or asks for help resolving conflicts by explaining them and asking what to do.
---

# Resolve conflicts

Help the user resolve the conflicts from an in-progress merge, rebase or cherry-pick. Explain each
conflict, let the user decide, then apply the decision. Never pick a side silently.

Never commit, continue the merge/rebase (`git merge --continue`, `git rebase --continue`), abort,
or push unless the user asks in their current message.

## Step 1 - Find the conflicts

Run in parallel:

- `git status --short | grep -E '^(UU|AA|DD|AU|UA|DU|UD)'` - the conflicted files and their kind
  (`UU` both modified, `AA` both added, `DU`/`UD` deleted on one side).
- Work out what is happening and the names of the two sides: `.git/MERGE_HEAD` (merge),
  `.git/rebase-merge` or `.git/rebase-apply` (rebase - note that "ours" is the branch being
  rebased onto and "theirs" is the commit being replayed), `.git/CHERRY_PICK_HEAD` (cherry-pick).
  Show the incoming commit with `git log -1 --format='%h %s' <HEAD file>`.
- `grep -n -E '^(<<<<<<<|=======|>>>>>>>)' <file>` for each file - where the hunks are.

If nothing is conflicted, say so in one line and stop.

## Step 2 - Understand each conflict against the common ancestor

The markers in the working file only show "ours" and "theirs", and git trims lines both sides share
out of them. That makes it look like the sides clash when often both just added code at the same
spot. Rebuild each file with the common ancestor visible, in the scratchpad (not the repo):

```bash
git show :1:<file> > <scratch>/<name>.base
git show :2:<file> > <scratch>/<name>.ours
git show :3:<file> > <scratch>/<name>.theirs
cp <scratch>/<name>.ours <scratch>/<name>.work
git merge-file -p --diff3 -L ours -L base -L theirs \
  <scratch>/<name>.work <scratch>/<name>.base <scratch>/<name>.theirs > <scratch>/<name>.diff3
```

(For `AA` there is no stage 1; treat the base as empty. For `DU`/`UD` one stage is missing: the
question is whether to keep the file with the other side's changes, or delete it.)

For each hunk, classify it:

- **Both added** - the base section is empty. Usually keep both; check they don't define the same
  thing twice (same method, property, import, constructor argument, route, array key).
- **One side changed, the other deleted or moved** - say which and why, from the commits
  (`git log --oneline <base>..<side> -- <file>`).
- **Both changed the same lines** - describe each side's intent; this is where a real decision or a
  hand-merged combination is needed.

Read enough of the surrounding code to know whether each side's additions are used elsewhere (e.g.
grep for an imported class), so you can say what breaks if it's dropped.

## Step 3 - Ask the user

Use `AskUserQuestion`, one question per file (or per hunk when a file's hunks need different
answers), up to 4 per call. Each question must stand on its own: name the file, say what each side
added or changed in plain language, and say what would break if one side were dropped. Offer the
sensible options, with the recommended one first, labelled `(Recommended)`:

- Keep both (and in what order, and any glue needed - e.g. a closing brace between two methods)
- Keep ours only / keep theirs only
- A specific combination, when both sides changed the same lines
- "Show me the code first", when the hunk is big or subtle

If the user picks "show me the code", show the relevant lines (ancestor, ours, theirs) and ask again.

## Step 4 - Apply the decisions

Don't just delete the marker lines in the working file. Because git trims shared lines out of the
markers, that can drop a closing brace or a `return` or leave a duplicate. Build the result from the
`.diff3` file instead:

- **Keep both**: take the whole "ours" section followed by the whole "theirs" section, and drop the
  base section. A small script that walks the `.diff3` markers does this reliably.
- **Keep one side**: take just that section.
- **Combination**: write it by hand.

Then tidy up what a mechanical union gets wrong: keep `use`/import lists in the project's order
(usually alphabetical), and remove anything now defined twice.

Before copying the result over the working file, `diff` it against the working file and check that
the only differences are removed marker lines plus the glue you meant to add. Then copy it into place.

## Step 5 - Verify

- `grep -n -E '^(<<<<<<<|=======|>>>>>>>)'` across the resolved files - no markers left.
- Run the project's syntax check and formatter/linter on the resolved files the way the project
  says to (for example `php -l` and `php-cs-fixer fix --dry-run --diff` inside the container,
  `tsc --noEmit` or `eslint` for TypeScript). Fix anything the merge itself caused.
- Mention any follow-up the merge creates (e.g. migrations from both sides that both need running,
  caches to clear), but don't run migrations without asking.

Stage the resolved files with `git add <file>` so git sees them as resolved, then report: each file,
what was kept, and what was checked. Leave committing / `--continue` to the user unless they asked.
