# Stroq agent config check

Fails a pull request that adds something an AI coding agent or an editor runs by itself when someone opens the repository.

In August 2026 the keyv npm worm added a `SessionStart` hook to `.claude/settings.json` and a `folderOpen` task to `.vscode/tasks.json`. Opening the folder in Claude Code or VS Code was enough to run it. A pull request can carry the same files. This check reads them and fails the pull request before anyone opens the branch.

```yaml
name: Agent config check
on: pull_request

permissions:
  contents: read

jobs:
  stroq:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 2
          persist-credentials: false
      - uses: AGGIB/stroq-action@v1
```

## What fails the check

Something this pull request adds or changes that runs without anyone typing a command:

- hooks for Claude Code, Cursor, Codex, Copilot, Gemini, Windsurf and Devin, and the scripts they run
- MCP servers in `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json` and the like
- VS Code tasks that run when the folder opens
- agent settings that change what runs or where its traffic goes (`apiKeyHelper`, `NODE_OPTIONS`, a different API address, approving every command)
- dev container commands, install scripts that download and run code
- hidden characters in instruction files such as `CLAUDE.md` and `AGENTS.md`
- a committed bare git repository, and links that point outside the repository

What was already there before the pull request is listed in the job summary but does not fail the check. Set `fail-on: any` to fail on it too.

The full list, and what the check does not read, is in [Stroq's guide](https://github.com/AGGIB/Stroq/blob/main/docs/GUIDE.md#what-a-pull-request-adds).

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `version` | `0.28.0` | The exact `@stroq/cli` release to run. Never a range or `latest`. |
| `base` | `HEAD^1` | What to compare with. On a `pull_request` event the checkout is the merge commit, so `HEAD^1` is the base. |
| `fail-on` | `new` | `new`, `any` or `none`. |
| `path` | `.` | The folder to check. |

Output: `result` is `pass` or `fail`.

## What it does on the runner

- It reads files and runs `git` to list what changed. It never runs anything from the pull request.
- It downloads the pinned `@stroq/cli` from registry.npmjs.org. npm starts in a fresh folder outside the checkout, so an `.npmrc` in the pull request cannot choose another registry.
- It needs only `contents: read` and no secrets. It sends nothing anywhere.

Use it on `pull_request`, not `pull_request_target`.

Apache-2.0. Source of the check: [github.com/AGGIB/Stroq](https://github.com/AGGIB/Stroq).
