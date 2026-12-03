---
name: simplify-code
description: Rewrite a piece of code so a very junior developer can read it top to bottom and understand it, without changing what it does. Takes a reference to the code (a file path, `file:line` or line range, a symbol name, a GitHub link, or a screenshot of the code). Use when the user runs /simplify-code <reference or image>, or points at some code and asks to make it simpler, easier to read, or easier for a junior to follow.
---

# Simplify code

The user points at some code. Rewrite it so that a very junior developer could read it once, top to
bottom, and say what it does and why. Behaviour must stay exactly the same. This is about
readability, not about hunting bugs or making the code shorter.

## Step 1 - Find the code

- **File path, `file:line`, line range or symbol**: open it in the local checkout.
- **GitHub link**: take the path and lines from it. If it points at a PR or another branch, check
  the current branch matches. If it doesn't, ask whether to switch or work in a worktree.
- **Screenshot**: pick out the file name, line numbers and a few distinctive lines, then search the
  repo for them to find the real file. Work from the file, not the screenshot.

If the input is unreadable or matches more than one place equally well, ask and stop.

Scope is the code the user pointed at. If they pointed at one line, take the smallest enclosing unit
that makes sense on its own (the condition, the function, the component).

## Step 2 - Understand it before touching it

- Read the surrounding code, the callers, the types and any tests, so you know exactly what the code
  does, including edge cases (`null`, empty strings, `0`, empty arrays, errors, async ordering).
- Note anything that looks like a bug. Don't fix it as part of the simplification: report it
  separately at the end, so the rewrite stays a pure refactor.
- Read the repo's CLAUDE.md / AGENTS.md and match its conventions and the surrounding code's style.

## Step 3 - Simplify

Aim for code a junior can follow without holding several things in their head at once. Use the
techniques that actually help this code; don't apply all of them for the sake of it:

- **Name things.** Replace a clever expression with a well-named variable or function
  (`const isLetterSigned = ...`) so the name says what it means. Prefer long descriptive names
  over short ones.
- **One idea per line.** Split long chained or nested expressions, nested ternaries and
  `a && b || c` tricks into plain steps or `if` statements.
- **Flatten.** Use early returns instead of deep nesting.
- **Be explicit.** Replace implicit coercion (`!!`, `||` fallbacks that also swallow `0` or `''`)
  with the explicit check, when the explicit form is clearer and behaves the same.
- **Read top to bottom.** Put the high-level steps first and the helpers below them.
- **Reuse existing helpers** from the codebase instead of hand-rolled logic, when they do exactly
  the same thing.
- **Comment the why, not the what.** Add a short comment only where the reason isn't obvious from
  the code (a business rule, an API quirk). Don't narrate what each line does. Remove comments
  that only repeated the code.
- **Remove dead code** that the rewrite makes obviously unused, but nothing outside the scope.

Don't:

- Change behaviour, public names, props, types or return values that callers rely on.
- Add new abstractions, generic helpers or files unless they make this code clearly easier to
  read.
- Reformat or restyle code outside the scope.

If the code is already simple, say so and change nothing. If a clearer version would need a
behaviour change, describe it and ask before making it.

## Step 4 - Verify

- Run the repo's formatter and linter on the changed files, following its instructions.
- Run the tests that cover the code. If there are none and the logic is non-trivial, say so and
  offer to add some.
- Re-read the before and after side by side and check every input still produces the same result.

Don't commit unless the user asks.

## Step 5 - Report

Keep it short:

- What changed and why each change makes it easier to read, with `file:line` references. Show a
  short before/after snippet when it makes the point clearer.
- What you ran to verify it, and the result.
- Any bugs or oddities you noticed but left alone.
