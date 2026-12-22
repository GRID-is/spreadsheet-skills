# agent-tools plugin

Claude Code and Codex plugin for [GRID's Agent Tools](https://docs.grid.is/agent-tools). Runs the
published [`@grid-is/agent-tools`](https://www.npmjs.com/package/@grid-is/agent-tools) MCP server
via `npx`, with no build step and no bundled dependencies, and ships these skills:

- `spreadsheet-mcp`: setup, the full tool catalogue, and the conventions for references, values
  and formulas.
- `excel-formula-debugging`: tracing errors and wrong results through precedents and dependents.

Both are copies of the top-level skills in this repo, kept in sync by `npm run sync`. Edit the
originals under `skills/`.

## Install in Claude Code

```sh
claude plugin marketplace add GRID-is/spreadsheet-skills
claude plugin install agent-tools@grid
```

Or from a running session: `/plugin marketplace add GRID-is/spreadsheet-skills` then
`/plugin install agent-tools@grid`.

## Install in Codex

```sh
codex plugin marketplace add GRID-is/spreadsheet-skills
codex plugin add agent-tools@grid
```

This works in local Codex sessions. Codex with a separate executor starts the server in the
plugin's install folder, not the project. For that, use the Codex executor setup in the
`spreadsheet-mcp` skill, which names the executor and the project's path on it.

## What you get

- The `grid` MCP server: `loadWorkbook`, `describeStructure`, `viewRange`,
  `editCells`, `fillCells`, `runFormula`, `goalSeek`, `whatIf`, `precedents`, `dependents`,
  `listErrors`, `saveWorkbook` and more. See the
  [tool reference](https://docs.grid.is/agent-tools/tools/).
- The skills above, loaded automatically when a task involves .xlsx files, formulas or
  financial models.

## Updating

The server is resolved by `npx` at launch, so new `@grid-is/agent-tools` releases are picked up on
the next MCP server start. Pin a version by changing the `args` in `.claude-plugin/plugin.json` and
`.mcp.json` to `["-y", "@grid-is/agent-tools@x.y.z", "--working-folder", "."]` (versions before
0.8.0 ignore `--working-folder`).

In Claude Code and local Codex sessions the server starts in the project folder and, from agent-tools 0.8.0, reads and writes files only
there (`--working-folder .`). To work on files elsewhere, add more `--working-folder` arguments, or
use the server-only setup in the `spreadsheet-mcp` skill with your own folders.
