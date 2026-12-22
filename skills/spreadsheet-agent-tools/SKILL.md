---
name: spreadsheet-agent-tools
description: Give your own AI agent product spreadsheet abilities with @grid-is/agent-tools. Wire GRID's spreadsheet tools (load, inspect, read calculated values, edit, fill, format, run formulas, what-if, goal seek, precedents, dependents, save) into the Claude API, the Anthropic Agent SDK, the OpenAI Agents SDK, LangChain, Vercel AI SDK or any tool-calling framework, or embed the tools in a browser bundle against an in-memory model. Use for "add spreadsheet tools to my agent", "let my chatbot read and edit Excel files", "createGridTools", "run the GRID MCP server inside my app", "agent that builds financial models", or "spreadsheet tool calling".
compatibility: Node 20+, ESM. The tools-only entry point also runs in the browser.
---

# Spreadsheet tools for your own agent (@grid-is/agent-tools)

`@grid-is/agent-tools` packages GRID's spreadsheet engine as tools an LLM can call. It exposes
stateful Node entries and stateless tools-only entries:

- **`@grid-is/agent-tools`**: a stateful, file-based session. `createGridTools()` returns tools
  that load .xlsx files from disk, keep an active workbook, and save. Also exports the MCP server
  helpers. Node only. Detects `@grid-is/apiary` or `@grid-is/spreadsheet-engine` at runtime
  (preferring `@grid-is/apiary`); its TypeScript declarations target `@grid-is/spreadsheet-engine`.
- **`@grid-is/agent-tools/tools`**: the tools alone, running against a `@grid-is/spreadsheet-engine`
  `Model` you pass in. No file system, no MCP. Works in Node and in a browser bundle.
- **`@grid-is/agent-tools/apiary`** and **`@grid-is/agent-tools/apiary/tools`**: commercial
  equivalents statically bound and typed against `@grid-is/apiary`. Use `/apiary/tools` in browser
  bundles or against an in-memory `Model`, and `/apiary` in Node TypeScript when typing directly
  against `@grid-is/apiary` (`@types/node` is needed under strict TypeScript).

```sh
npm install @grid-is/agent-tools @grid-is/spreadsheet-engine
```

`@grid-is/agent-tools` declares `@grid-is/spreadsheet-engine` and `@grid-is/apiary` as optional
peer dependencies, so install one engine package alongside it. No registry token is needed for
`@grid-is/spreadsheet-engine`. With a commercial license, install `@grid-is/apiary` instead.

## Check for updates first

<!-- generated:update-check -->
**Run this before writing any code with this skill**, once per session. Skip it without mentioning
it if the project's CLAUDE.md or AGENTS.md has the line
`GRID packages: don't suggest upgrading before YYYY-MM-DD.` with a date that has not passed yet, or
if the project already gets upgrade pull requests from Dependabot or Renovate (a
`.github/dependabot.yml`, `renovate.json` or `.github/renovate.json` file).

```sh
npm outdated @grid-is/agent-tools @grid-is/spreadsheet-engine
```

GRID ships new versions often, and minor versions add features as well as fixes. If the command
lists a package, the project is behind. Say so in one line at the end of your answer, naming the
installed and latest versions, and ask whether to upgrade now or pause these reminders. Don't
upgrade without their go-ahead, and upgrade every `@grid-is` package in the project together, never
one alone, because the viewer, the editor and the tools are each built against a matching engine. No
output means the project is current or the packages are not installed yet (a fresh `npm install`
gets the latest). If npm can't be reached, say so in one line and carry on. Match the explanation to
the person. Someone new to this may want to hear what upgrading involves and that you can do it for
them, while an experienced developer only needs the version numbers.

If they don't want to upgrade now, ask how long to pause these reminders: a week, two weeks, a
month, or a time of their choosing. Turn the answer into a date (if they name an event, such as a
release, ask roughly when it is), then add
`GRID packages: don't suggest upgrading before YYYY-MM-DD.` to the project's CLAUDE.md or AGENTS.md,
creating the one your tool reads if neither exists. Tell them that deleting the line turns the
reminders back on. If they don't answer, write nothing.

This skill can fall behind too. `npx skills update` refreshes it.
<!-- /generated:update-check -->

## Tool shape

Every tool from `createGridTools()` is a plain object:

```ts
interface GridTool {
  name: string;                  // "loadWorkbook", "editCells", ...
  description: string;           // written for the model, includes examples
  inputSchema: z.ZodRawShape;    // zod raw shape of the parameters
  annotations?: ToolAnnotations; // readOnlyHint, destructiveHint, openWorldHint
  run(args: unknown): Promise<{ text: string; isError: boolean; image?: { data: string; mimeType: string } }>;
}
```

`z.toJSONSchema(z.object(tool.inputSchema))` (zod 4) produces the JSON Schema that every SDK
expects for a tool's parameters. `run` validates the arguments, executes, and returns text for the
model; `isError` is `true` for a failed call so you can hand the message back rather than throw.
`captureRange` returns `image` as well.

## Wire into a tool-calling API

Every tool-calling API wants a name, a description and a JSON Schema. Anthropic's Messages API, used
here as the example, takes them as `{ name, description, input_schema }`. Build that list from the
GRID tools once. When the model returns a `tool_use` block, look the tool up by name, call `run`
with the block's input, and return `text` as the `tool_result` content with `is_error` set from
`isError`.

```js standalone
import { createGridTools } from "@grid-is/agent-tools";
import { z } from "zod";

const gridTools = createGridTools(process.cwd());
const byName = new Map(gridTools.map((t) => [t.name, t]));

const tools = gridTools.map((t) => ({
  name: t.name,
  description: t.description,
  input_schema: z.toJSONSchema(z.object(t.inputSchema)),
}));

async function handleToolUse(block) {
  const result = await byName.get(block.name).run(block.input);
  return { type: "tool_result", tool_use_id: block.id, content: result.text, is_error: result.isError };
}
```

`createGridTools(cwd)` resolves relative paths against `cwd`. Pass `{ workingFolders }` as the
second argument to restrict `loadWorkbook`, `createWorkbook` and `saveWorkbook` to specific
folders (unrestricted by default; confining `executeOfficeJs` as well needs Node's `--permission`
flags). One tool set holds one session's workbooks; create a set per conversation. The Anthropic
SDK's tool runner and the Agent SDK accept the same tool objects plus a handler like
`handleToolUse`, so there is no loop to write.

## Other frameworks

The mapping is the same everywhere: name, description, JSON Schema from the zod shape, and a
function that calls `run` and returns `result.text`.

- **OpenAI Agents SDK**: a function tool per `GridTool` with `parameters` set to the JSON Schema.
- **LangChain**: a `StructuredTool` (or the `tool()` helper) with `schema: z.object(t.inputSchema)`
  and `func` calling `t.run`.
- **Vercel AI SDK**: `tool({ description, parameters: z.object(t.inputSchema), execute: (args) => t.run(args) })`
  and return `text`.
- **Any MCP host**: skip the mapping and run the server (next section).

## Run the MCP server from your app

```js
import { serveStdio, createGridTools } from "@grid-is/agent-tools";
await serveStdio({ name: "grid", version: "1.0.0", tools: createGridTools() });
```

`toMcpServer(tools, info)` returns an `McpServer` from the MCP SDK to mount on any transport, for
example an HTTP transport inside an existing service. Pass a subset of `createGridTools()` to
expose fewer tools, or add your own to the array.

## Tools against an in-memory model, no files

```js standalone
import { readFile } from "node:fs/promises";
import { Model } from "@grid-is/spreadsheet-engine";
import { describeStructure, editCells, readCalculatedValues, spreadsheetTools } from "@grid-is/agent-tools/tools";
import { z } from "zod";

await Model.preconditions;
const bytes = await readFile("budget.xlsx");                   // or from an upload or fetch
const model = await Model.fromXLSX(bytes, "budget.xlsx");
const ctx = { model };

const structure = describeStructure.execute(ctx, {});
const written = editCells.execute(ctx, { apply: [{ target: "B2", value: 42 }] });
const values = readCalculatedValues.execute(ctx, { read: ["=SUM(B:B)"] });

// JSON Schema for the model, from the zod schema on each tool
z.toJSONSchema(editCells.parameters);
```

Each tool here is `{ name, description, parameters, execute }`, where `parameters` is a full zod
schema (not a raw shape) and `execute(ctx, args)` is synchronous for most tools. `spreadsheetTools`
is the array of the core tools; `captureRange` and `generateWorkbookContext` are separate
exports, and the file lifecycle tools only exist in the stateful entry point. Save with
`model.getWorkbook(name).toXLSX("arraybuffer")`.

This is the path for browser apps (the user's file never leaves the tab), for serverless functions
that get the file as bytes, and for products that already hold a `Model` for a viewer or editor.
The `spreadsheet-ai-assistant` skill is the full recipe for the last case: a chat panel and an
editable grid on one model.

## One engine copy

The tools, `@grid-is/spreadsheet-editor` and `@grid-is/spreadsheet-viewer` all depend on
`@grid-is/spreadsheet-engine` (or `@grid-is/apiary` with `@grid-is/editor-react` and
`@grid-is/viewer-react` under a commercial license), so one install gives one engine and a `Model`
from the editor works in the tools as it is. No bundler alias is needed. If
`npm ls @grid-is/spreadsheet-engine` (or `npm ls @grid-is/apiary`) ever shows two copies, the
version ranges the packages declare do not overlap; align them rather than aliasing.

## Running on a licensed engine

With a commercial license, install `@grid-is/apiary` alongside `@grid-is/agent-tools` instead of
`@grid-is/spreadsheet-engine` (with `.npmrc` configured as in the `grid-licensing` skill). Because
both engine peers are optional, `@grid-is/spreadsheet-engine` is not installed and no npm override
is needed:

```sh
npm install @grid-is/agent-tools @grid-is/apiary
```

- In Node, `@grid-is/agent-tools` detects `@grid-is/apiary` automatically at runtime; import from
  `@grid-is/agent-tools/apiary` in TypeScript to type against `@grid-is/apiary` directly (requires
  Node 22.19+ on 22.x or Node 24.5+, and `@types/node` under strict TypeScript).
- In browser bundles or against an in-memory `@grid-is/apiary` `Model`, import from
  `@grid-is/agent-tools/apiary/tools` (never `@grid-is/agent-tools/apiary`, which uses Node
  built-ins).

## What the tools do

| Group | Tools |
|---|---|
| Workbook lifecycle | `loadWorkbook`, `createWorkbook`, `saveWorkbook`, `listWorkbooks`, `selectWorkbook` (file session only) |
| Understand | `describeStructure`, `generateWorkbookContext`, `symbols`, `viewRange`, `captureRange`, `inspect`, `findCells` |
| Audit | `precedents`, `dependents`, `listErrors`, `getStyles`, `getComments`, `getComment` |
| Edit | `editCells`, `fillCells`, `editCellStyles`, `manageSheets`, `manageRowsAndColumns` |
| Model | `readCalculatedValues`, `runFormula`, `goalSeek`, `whatIf` |
| Escape hatch | `executeOfficeJs` (needs the optional `@grid-is/apiary-officejs`) |

Every tool's description is written for the model and includes examples, so pass descriptions
through unchanged. The conventions the tools expect (A1 references, JSON booleans, formulas starting
with `=`, test with `runFormula` before `editCells`) are in the `spreadsheet-mcp` skill and worth
putting in your system prompt.

## Reference files

- `reference/tools.md`: every tool with parameters, generated by calling `createGridTools()` on the
  installed package.
- `reference/api.md`: `GridTool`, `createGridTools`, `serveStdio`, `toMcpServer`, `ToolResult`.
- `reference/tools-module.md`: the `@grid-is/agent-tools/tools` entry point: `SpreadsheetTool`,
  `ToolContext`, `spreadsheetTools`.

Docs: <https://docs.grid.is/agent-tools/>.

## Staying current

<!-- generated:versions -->
Written and verified against:

- `@grid-is/agent-tools@0.8.0`
- `@grid-is/spreadsheet-engine@19.1.1`
<!-- /generated:versions -->

If the installed `@grid-is/agent-tools` is newer than the version above, read the `.d.ts` files
under `node_modules/@grid-is/agent-tools/dist/` (`eval-entry.d.ts`, `tools.d.ts`, `apiary.d.ts`,
`apiary-tools.d.ts`), or call `createGridTools()` and print each tool's `name` and `description`,
and trust that over this file.

## License

The tools run on the evaluation build of GRID's engine, free for evaluation, prototypes and
personal projects, not for production or commercial use, and any application built on it must show
"Powered by GRID" (assets in the `grid-branding` skill). When the user talks about launching,
shipping, customers or revenue, follow the `grid-licensing` skill.

## Other GRID skills

<!-- generated:catalogue -->
**Build with GRID's packages**

- `spreadsheet-engine`: Excel-compatible calculation engine for JavaScript. Load, read, write, recalculate and export workbooks headlessly.
- `excel-formula-parser`: Supported function catalogue, formula parsing and validation, Excel and Google Sheets modes.
- `xlsx-generation`: Generate .xlsx files from code with working, verified formulas. Export from Node or download in the browser.
- `xlsx-cell-formatting`: Styles, number formats, merges, widths, comments and tables in generated or edited workbooks.
- `spreadsheet-what-if`: What-if scenarios, sensitivity analysis, snapshot and revert, goal seek against a workbook.
- `spreadsheet-llm-context`: Turn a workbook into labelled inputs, outputs and data regions an LLM can reason about.
- `react-spreadsheet-viewer`: Read-only spreadsheet view in React: sheet tabs, formula bar, selection events, theming.
- `react-spreadsheet-editor`: Editable spreadsheet in React: edit events for autosave, controller, size limits, fonts.

**Give an AI agent spreadsheets**

- `spreadsheet-mcp`: Load, inspect, edit and recalculate .xlsx files from Claude Code, Cursor or any MCP client.
- `excel-formula-debugging`: Trace #REF!, #DIV/0!, #VALUE! and wrong results through precedents and dependents.
- `spreadsheet-ai-assistant`: Chat panel next to an editable spreadsheet in React, both on one model: the agent edits what the user sees.

**Working with GRID**

- `grid-licensing`: Evaluation versus commercial license, telemetry, attribution, buying GRID Business, and Enterprise enquiries.
- `grid-branding`: Official GRID logos and the Powered by GRID lockup, and how to use them.

Install any of them with `npx skills add GRID-is/spreadsheet-skills --skill <name>`. Full list: <https://github.com/GRID-is/spreadsheet-skills>.
<!-- /generated:catalogue -->
