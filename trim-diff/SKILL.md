---
name: trim-diff
description: Simplify the current diff so it ends with net less code, then retest it with 3 parallel sub-agents. Use when the user asks for a simplification pass that applies the cuts and retests, or runs /trim-diff. Not for report-only reviews.
---

# Trim diff

Behavior stays the same. Code gets smaller. Three fresh agents check it.

## 1. Pick the diff

Use the first one that exists:

1. The PR, branch, commit range or path the user named.
2. Uncommitted changes, staged and unstaged, plus untracked source files that belong to the task.
3. The current branch against its merge base with the default branch.

If none exists, say there is no diff and stop.

Save the starting diff to a temporary file outside the repo. Step 4 compares against it.

Done when every changed file is listed as in scope or out of scope.

## 2. Find cuts

Read each in-scope hunk with its callers and callees. Look for:

- **Overdefensive checks**: a guard for something already asserted earlier, or guaranteed by the type or the caller. Name the line that guarantees it.
- **Pointless error checks**: handling for a failure that is unrecoverable downstream anyway. Name where it fails.
- **Overly general functions**: parameters, options or type variables that only ever take one value.
- **One-time helpers**: a small function with one caller that reads as clearly inline.
- **Low-value tests**: a test that repeats another test's coverage, or that no realistic bug would fail. Name the test that still covers the behavior.

Keep a cut only if it is net less code, preserves behavior, and stays inside the diff. Keep checks at trust boundaries: user input, files, network, stored data and platform callbacks.

Done when every in-scope hunk has a cut or a decision to leave it. Finding none is a valid result: say "Nothing to simplify" and go to step 4, because the diff still gets retested.

## 3. Apply the cuts

Make the cuts, then run the narrowest check that covers them. Undo any cut that breaks behavior; leave the test as it was.

Done when the focused check passes and `git diff --stat` shows fewer lines than the starting diff.

## 4. Retest with 3 sub-agents

Launch all three in one message. Give each the repo path, the starting diff file, the current diff, the intended behavior, and its lane. Leave out your own opinion of whether the cuts are safe.

| Agent | Lane |
| --- | --- |
| Suite | Run the project's full tests, build and lint, using the CI command when there is one. Only this agent runs the full suite. |
| Behavior | Compare the starting and current diffs. For each removed check, helper and test, try to find an input or state that now behaves differently. With no cuts, attack the diff's own edge cases. |
| Real use | Run the real app, CLI or API and walk through the changed behavior, using the project's own run or verify skill when there is one. Build only what it needs to launch; if a build lock is held, wait for it. |

All three report only and leave source files unchanged. Each returns the exact commands it ran, the results, and anything it could not test.

Reproduce each reported failure yourself. Fix the ones the diff caused, then rerun every lane the fix affects. List failures that were there before the diff separately.

Done when all three have reported and each failure is fixed, shown to be older than the diff, or reported as open.

## 5. Report

- Each cut: `file:line`, what went, and why it was safe.
- Net lines removed.
- One line per agent: passed, failed, or could not test, with the reason.

Leave committing and pushing to the user.
