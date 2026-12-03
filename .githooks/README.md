# Shared git hooks

Identical hook set used by all Neoxider repos. Install per clone with:

```
git config core.hooksPath .githooks
```

## pre-commit

Checks the staged diff and **rejects** the commit when it:

- adds a line containing `com.coplaydev.unity-mcp` to `Packages/manifest.json`
  (local-only MCP tooling must never be committed);
- adds `MIRROR` or `EDGEGAP` to a `scriptingDefineSymbols` line in
  `ProjectSettings/ProjectSettings.asset` (local-only defines);
- **warns only** when a newly added `.meta` file has no matching asset file
  (Unity generates `.meta` files itself; a hand-written orphan is the risk).

## commit-msg

**Rejects** commit messages containing `Co-Authored-By:` (any case) or
`Generated with`. Commits are authored as Neoxider with no AI attribution
trailers.

## Emergency bypass

`git commit --no-verify` skips these hooks. The owner's rule is to **never
bypass without asking first**.
