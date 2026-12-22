---
name: catchup
description: Trigger this skill when the user says "catch up" or "catch me up" on an existing thread or branch.
---

# Catch Up

Get the user back into flow on a stale thread with minimal cognitive load—or eliminate the thread completely if the work is no longer needed.

## Pre-Authorized Actions
A catch-up request authorizes you to:
- Close **this thread's own** PRs and obsolete issues (with a one-line reason).
- Post a teammate handoff comment on a superseding PR.
- Fetch latest `origin` and rebase the branch using `--force-with-lease`.
- Stop and clean up resources started specifically by this thread.

**Hard guardrails:**
- **Never** merge or close a teammate's PR.
- **Never** touch dirty local worktree edits owned by the user or shared data.
- **Never** kill processes by port number, process name, or wildcard pattern.

## Step 1: Audit Live Reality (Before Reading Everything)
Fetch the latest `origin` and verify the thread's goal against live GitHub state and the current default branch (`main`):
1. **PR status:** Was our PR already merged or closed?
2. **Problem validity:** Does the bug/feature still exist on `main`, or was it fixed, removed, or made obsolete by newer architecture?
3. **Teammate overlap:** Is a teammate already further along on a PR solving the same problem?
4. **Worthiness:** Is this still significant enough to deserve the user's attention?

**Decision rule:** Choose **DROP** only when the evidence is unambiguous. If it is a borderline call, choose **CONTINUE**.

## Step 2A: DROP Path (Work Is Obsolete)
1. **Close artifacts:** Close this thread's PR and any obsolete issues with a one-line explanation.
2. **Teammate handoff:** If closing in favor of a teammate's open PR, comment on *their* PR linking your closed PR and asking them to ping the user directly if theirs ends up not merging.
3. **Strict cleanup:** Stop dev servers, watchers, tunnels, preview processes, temp databases, or branches started by this thread **strictly by their recorded handle/PID**. Leave unhandled items and user-owned dirty files untouched and note them. Disable any recurring status pings or PR watchers.
4. **Archive/Settle:** *(If your harness supports thread archiving, e.g., T3 Code's `thread organize` -> `settle`, call it as your final tool call.)* Post a brief receipt of what was closed/cleaned. If anything fails to clean up, report the blocker and leave the thread open.

## Step 2B: CONTINUE Path (Work Still Matters)
1. **Modernize the branch:**
   - Rebase onto the freshly fetched default branch and resolve straightforward conflicts (push with `--force-with-lease` if a PR exists; rebase locally and keep dirty edits untouched if no PR exists).
   - If the goal still matters but `main` drifted so far that the current implementation no longer fits, **stop**—do not hack through a massive merge. Propose a small, credible rewrite path instead.
   - Check live CI and automated code review status (e.g., CodeRabbit or other bots).
2. **Deliver a 15-second ELI5 brief** (no commit logs, no diff play-by-play):
   - **What this is:** One sentence on the problem and why it still matters.
   - **Where it's at:** PR/issue links, what's built, rebase/conflict status, and live CI/review state.
   - **What's left:** Short bullets on actual blockers or remaining work.
   - **Next step:** One concrete action or single decision you recommend first.
