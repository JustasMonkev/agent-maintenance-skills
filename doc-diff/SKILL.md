---
name: doc-diff
description: Polish the current diff's API names and write its inline doc comments to public developer documentation quality, with idiomatic Go as the main target. Use when the user asks for an API, documentation or naming pass on a diff, or runs /doc-diff.
---

# Doc diff

Treat the diff as if it ships tomorrow as a public library. A developer who has never seen the code should be able to use it from the docs alone.

Change names and documentation only. Behavior stays the same.

## 1. Pick the diff

Use the first one that exists:

1. The PR, branch, commit range or path the user named.
2. Uncommitted changes, staged and unstaged, plus untracked source files that belong to the task.
3. The current branch against its merge base with the default branch.

If none exists, say there is no diff and stop.

Check the project's rules for comments. If they ban code comments, do the naming pass only and report the conflict.

Done when you have a list of every new or changed package, type, function, method, field, constant and variable in the diff.

## 2. Fix the names

Check every name on the list. For Go:

- Use `MixedCaps` or `mixedCaps`. Keep initialisms in one case: `userID`, `ServeHTTP`, `parseURL`.
- Read the name with its package: `ring.New`, not `ring.NewRing`.
- Name a getter after the thing it returns: `Owner()`, not `GetOwner()`.
- Give receivers one or two letters, the same on every method of the type.
- Match name length to scope: `i` in a short loop, a descriptive name at package level.
- Name one-method interfaces after the method: `Reader`, `Closer`.
- Name error values `ErrNotFound` and error types `ParseError`.
- Keep package names short, lowercase and specific. Avoid `util` and `common`.
- Export only what callers outside the package need.

For another language, apply its official style guide and the conventions of nearby code.

Rename with the language server when there is one, and update every caller, test and doc. A name that is already released, serialized, stored or used over the network is a contract: keep it and list the better name in the report.

Done when every name on the list is kept, renamed or reported.

## 3. Write the docs

Read the code and its callers before describing it. Document what the code does today.

For Go:

- Give every exported name a doc comment, directly above it, in full sentences that start with the name.
- Start package comments with `Package name`. One file per package holds it.
- Say what a function returns or does, then what the caller must know: errors, zero values, `nil`, ownership, cleanup and safety for concurrent use. Include only the ones that apply.
- Link other names with `[Name]` or `[pkg.Name]`.
- Mark old API with a paragraph starting `Deprecated:` that names the replacement.
- Add a testable `Example` function when a caller has to combine several calls.

Comment unexported code only where the reason is not clear from the code.

For another language, use its standard doc format, such as KDoc, Javadoc, TSDoc or docstrings.

### Style

- Put the most useful fact first. One idea per sentence.
- Use plain, common words. Explain a technical term the first time it is needed.
- Use periods and commas in place of em dashes and semicolons.
- State facts. Leave out praise, history and words like "simply", "robust" and "seamless".

Before:

```go
// GetUser — robustly fetches the user; handles missing records gracefully.
func (store *Store) GetUser(userId string) (*User, error)
```

After:

```go
// User returns the user with the given ID.
// It returns [ErrNotFound] if no such user exists.
func (s *Store) User(id string) (*User, error)
```

Update any README, guide or changelog text that the diff made wrong.

Done when every public name on the list has accurate docs.

## 4. Check it

1. Run the formatter, linter and tests. For Go: `gofmt -l` on the changed files, `go vet ./...` and `go test ./...`.
2. Read the rendered docs as a new user would. For Go, run `go doc -all` on each changed package.
3. Search the added lines for em dashes and stray semicolons in prose.
4. Compare each doc claim about errors, `nil`, defaults and concurrency with the code.
5. Read the final diff and confirm that only names, docs and examples changed.

Fix what you find and repeat the affected check.

Done when all five pass, or a check that could not run is reported with the reason.

## 5. Report

- Renames, as `old` to `new`.
- What was documented.
- Released names worth changing later.
- Bugs or confusing behavior you noticed while documenting, left unfixed.
- Checks run and their results.

Leave committing and pushing to the user.
