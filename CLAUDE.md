# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

An **unofficial, research-only reconstruction** of the `@anthropic-ai/claude-code` npm package (currently version `2.1.88`). The TypeScript sources under `restored-src/` are not original — they were recovered by reading the `sourcesContent` field of the published `cli.js.map`. Treat this repo as a read-only artifact for studying Claude Code's internals; it is **not** a buildable project, has no `package.json` at the root, no test runner, no lint config, and no install step.

When the user asks you to "find how X works in Claude Code" or "look at how the BashTool implements Y", they mean: read the corresponding file under `restored-src/src/`.

## Layout

```
.
├── README.md                  # Project description (中英)
├── extract-sources.js         # The reconstruction script (see below)
├── claude-code-2.1.88.tgz     # The original npm tarball (reference)
├── package/                   # Unpacked npm tarball: cli.js, cli.js.map, package.json, sdk-tools.d.ts, vendor/
└── restored-src/              # Recovered sources
    ├── src/                   # ~1884 .ts/.tsx files — the actual Claude Code source
    ├── node_modules/          # Sources of bundled deps (also recovered from the map)
    └── vendor/                # Vendored modules
```

`restored-src/node_modules/` contains source for third-party packages whose contents were embedded in the sourcemap. Do not confuse it with an installed `node_modules` — running `npm install` here does nothing useful.

## Re-running the extraction

`extract-sources.js` (~50 lines) reads `package/cli.js.map`, iterates `sources[]`, sanitizes each path (strips `webpack://`, neutralizes `..`, etc.), and writes `sourcesContent[i]` to `restored-src/<path>`. To regenerate after dropping in a newer `cli.js.map`:

```bash
node extract-sources.js
```

It needs the `source-map` npm package available somewhere on the resolution path. There is no CI or lint step — verification is "did the file count look right and do imports resolve sensibly".

## Architecture of the recovered code (`restored-src/src/`)

Claude Code is an Ink/React TUI built on top of a streaming Anthropic SDK query loop, with a large permission/tool/MCP layer wrapped around it. The pieces that take multiple files to understand:

**Entry & startup.** `main.tsx` is the binary entry. The first ~20 lines deliberately fire side effects (`profileCheckpoint`, `startMdmRawRead`, `startKeychainPrefetch`) **before** the rest of the imports load — comments explain that these parallelize ~135ms of import time with subprocess/keychain reads. Don't reorder them. `entrypoints/cli.tsx` and `entrypoints/init.ts` carry the rest of the boot. `bootstrap/state.ts` holds module-level mutable state (cwd, remote-mode flag, model overrides) that other subsystems read.

**The query loop.** `QueryEngine.ts`, `query.ts`, and `query/` (`config.ts`, `deps.ts`, `stopHooks.ts`, `tokenBudget.ts`) implement the core "send messages → stream assistant response → run tools → loop" cycle. `Tool.ts` defines the `Tool` interface every tool implements; `tools.ts` is the registry that assembles the active tool list (with feature-flag-gated entries — see below).

**Tools.** Each tool is a directory under `src/tools/<Name>Tool/` containing the tool implementation (`*.tsx`), a `prompt.ts` (the model-facing description), often a `UI.tsx` (Ink renderer for tool calls), and helpers. When studying a tool's behavior, read `prompt.ts` first — that's what the model sees — then the main `.tsx`. `BashTool/` is the most elaborate (sandboxing, sed validation, read-only detection, destructive-command warnings). `AgentTool/` implements subagents and has its own `built-in/`, `runAgent.ts`, `forkSubagent.ts`, `agentMemory.ts`.

**Commands (slash commands).** `commands.ts` imports every command from `src/commands/<name>/index.ts` (or `src/commands/<name>.ts`) and exports the merged list via `getCommands()`. To find what `/foo` does, open `src/commands/foo/`. Many commands are conditionally loaded via `feature(...)` flags — e.g. `bridge`, `assistant`, `voice`, `proactive`, `brief`, `remoteControlServer`, `agentsPlatform`. The `feature(X)` calls come from `bun:bundle` and are statically resolved at bundle time, so unreached branches are dead-code-eliminated in the published `cli.js`.

**Feature flags / conditional code.** Throughout the code you'll see `feature('KAIROS')`, `feature('COORDINATOR_MODE')`, `feature('BRIDGE_MODE')`, `feature('AGENT_TRIGGERS')`, `feature('VOICE_MODE')`, `process.env.USER_TYPE === 'ant'`, `process.env.CLAUDE_CODE_VERIFY_PLAN === 'true'`, etc., guarding `require(...)` blocks. Treat these as compile-time switches — at runtime in the published binary only one branch exists. The `// Dead code elimination:` comments mark them. Code under `coordinator/`, `assistant/`, `buddy/`, `voice/`, `vim/`, `bridge/`, `remote/` is largely behind such flags.

**Services.** `services/api/` is the Anthropic API client layer (`claude.ts`, `client.ts`, retry, error handling, usage, bootstrap). `services/mcp/` is the full Model Context Protocol implementation (transports `InProcessTransport`/`SdkControlTransport`, OAuth, elicitation, official registry, channel permissions). `services/analytics/` includes the GrowthBook integration and event sink. `services/policyLimits/`, `claudeAiLimits.ts`, `mockRateLimits.ts` handle rate/policy enforcement.

**State, hooks, UI.** `state/AppState.tsx` is the root state container. `hooks/` is full of React/Ink hooks for input, keybindings, history, IDE integration, voice, swarm, plugins, MCP — naming follows `useX.ts(x)`. `screens/` has the top-level Ink screens (`REPL.tsx`, `Doctor.tsx`, `ResumeConversation.tsx`). `ink/` contains a fork/extension of Ink primitives.

**Plugins & skills.** `plugins/bundled/` and `skills/bundled/` are the in-tree built-ins, registered via `initBuiltinPlugins()` / `initBundledSkills()` from `main.tsx`. `skills/loadSkillsDir.ts` loads user/project skills from disk.

**Permissions & sandboxing.** Permission types live in `types/permissions.ts`. The permission flow is `hooks/useCanUseTool.tsx` → `hooks/toolPermission/` → tool-specific validators (e.g. `tools/BashTool/bashPermissions.ts`, `bashSecurity.ts`, `pathValidation.ts`). `utils/permissions/` and `utils/classifierApprovals.ts` add the higher-level approval logic.

## Conventions to respect when reading/quoting this code

- **Imports use `.js` extensions** even though the files are `.ts`/`.tsx` — this is ESM-with-TypeScript style, not a typo.
- **Lazy `require()` calls** appear deliberately in modules like `tools.ts`, `main.tsx`, `commands.ts` to break circular import cycles. The surrounding comments name the cycle (e.g. *"Lazy require to avoid circular dependency: teammate.ts -> AppState.tsx -> ... -> main.tsx"*). Don't "fix" them into top-level imports.
- **`biome-ignore-all assist/source/organizeImports: ANT-ONLY import markers must not be reordered`** at the top of files like `commands.ts` and `tools.ts` means import order is load-bearing. Do not reorder.
- **The recovered sources are not always 1:1 with what a developer wrote.** Some identifiers, comments, and file boundaries survive intact; others reflect post-bundling transforms. When something looks oddly named (e.g. `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`), it's the actual symbol from the map — don't "clean it up".

## Working in this repo

- The user's typical request is *exploration* — "show me how X is implemented", "trace what happens when /Y runs", "what tools are gated behind feature flag Z". Prefer `Grep`/`Read` over guessing. Useful starting points:
  - tool by name → `restored-src/src/tools/<Name>Tool/<Name>Tool.tsx` then its `prompt.ts`
  - slash command by name → `restored-src/src/commands/<name>/index.ts` (or `<name>.ts`)
  - hook by name → `restored-src/src/hooks/use<Name>.ts(x)`
  - feature flag usage → grep for `feature('FLAG_NAME')` across `src/`
- If asked to compare versions, the source of truth is `package/cli.js.map`'s `sourcesContent`. Re-run `extract-sources.js` after replacing `cli.js.map`; don't hand-edit files under `restored-src/`.
- Do not write tests, lint configs, or build tooling unless the user explicitly asks — none of that exists here on purpose.
