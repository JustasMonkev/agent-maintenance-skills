# Suggested skills

Reusable agent skills for common software maintenance, research, and review workflows.

## Skills

| Skill | Purpose |
|---|---|
| `audit-docs` | Verify documentation claims against the actual codebase. |
| `be-ambitious` | Choose a stronger outcome, evidence, or cross-disciplinary method without expanding scope. |
| `catchup` | Check a stale thread or branch against live state, then drop it or bring it up to date with a short brief. |
| `design-principles` | Write and apply a short list of project rules that decide tradeoffs, kept in `PRINCIPLES.md`. |
| `doc-diff` | Polish the names and inline docs in a diff to public developer documentation quality, with Go as the main target. |
| `empirical-research` | Test a new idea with the cheapest check that could prove it wrong, then record an adopt, adapt, reject, or ask verdict. |
| `finish-with-evidence` | Turn rough requests into bounded work with observable checks and evidence-backed completion. |
| `grade-skill` | Evaluate an agent skill with a rubric and realistic task prompts. |
| `lean-first` | Predict contract bugs in consequential state logic, triage by reading, and check a small Lean model only where it pays. |
| `monitor-upstream` | Track upstream repository changes that may affect a local fork or wrapper. |
| `prevent-mistakes` | Catch avoidable implementation mistakes before review: understand first, name risks, make the smallest correct change, verify the actual claim. |
| `prior-art-search` | Search for existing projects and libraries before building something new. |
| `project-goals` | Define success as metrics with a baseline, target, guardrail, and measurement method, kept in `GOALS.md`. |
| `security-scan-sharded` | Coordinate a sharded security review and validate findings. |
| `trim-diff` | Simplify a diff to net less code, then retest it with three parallel sub-agents. |
| `update-deps-verify` | Update dependencies in safe batches with verification after each batch. |


## Assumptions

Some skills assume access to common development tools such as `gh`, `npm`, Git, and an agent environment that can run parallel/subagent review tasks. If a required tool is unavailable, adapt the command while preserving the workflow.

## License

MIT — see [LICENSE](LICENSE).

`design-principles`, `empirical-research`, and `project-goals` come from [elemental-agent-skills](https://github.com/frankchu91/elemental-agent-skills) — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
