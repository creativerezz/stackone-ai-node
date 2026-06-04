# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`@stackone/ai` is the StackOne AI SDK: a unified TypeScript interface for performing actions on SaaS tools through AI-friendly APIs. Its core `StackOneToolSet` fetches tool definitions dynamically from StackOne's MCP (Model Context Protocol) endpoint, and exposes them as tools for AI SDKs (Vercel AI SDK, OpenAI, Anthropic) and MCP clients.

## Commands

Package manager is **pnpm** (`packageManager: pnpm@10.26.0`, enforced via `preinstall: only-allow pnpm`). Use only pnpm. A Nix dev shell (`nix develop`) provides node 24, pnpm 10, oxlint, and oxfmt.

- `pnpm install` — install dependencies.
- `pnpm build` — build the package with tsdown (outputs to `dist/`).
- `pnpm test` — run the full Vitest suite (unit + examples + scripts).
- `pnpm vitest src/path/to/file.test.ts` — run a single test file; `pnpm vitest -t "name"` to match by name.
- `pnpm coverage` — run tests with v8 coverage.
- `pnpm lint` — run all `lint:*` checks (oxfmt --check, oxlint type-aware, knip).
- `pnpm format` — auto-fix with oxfmt, oxlint --fix, and knip --fix.
- `pnpm run:example` — run an example via `tsx --env-file .env` (e.g. `pnpm run:example examples/ai-sdk-integration.ts`).

## Architecture

Library entry point is `src/index.ts` (the package `exports` map points `.` at `src/index.ts` in dev, `dist/index.mjs` when published). Key modules under `src/`:

- `toolsets.ts` — `StackOneToolSet` and `SearchTool`; the main public API for fetching/filtering tools by account and action glob.
- `tool.ts` — `BaseTool`, `StackOneTool`, `Tools`; tool representation and execution, plus AI-SDK/MCP conversion.
- `mcp-client.ts` / `rpc-client.ts` — clients that fetch tool definitions from the StackOne MCP/RPC endpoints.
- `requestBuilder.ts` — builds outbound HTTP requests for tool execution (native `fetch`).
- `local-search.ts` / `semantic-search.ts` / `utils/tfidf-index.ts` — local and semantic tool search (semantic uses `@orama/orama`).
- `headers.ts`, `feedback.ts`, `schema.ts`, `types.ts`, `consts.ts` — auth headers, feedback tooling, zod schemas, shared types/constants.
- `utils/` — errors (`error-stackone*.ts`), binary response handling, normalization, dynamic import helpers.

Tests are colocated as `*.test.ts` / `*.test-d.ts` (type tests) beside source, run with Vitest + MSW (`mocks/`) for HTTP mocking and `vitest.setup.ts`. `examples/` holds runnable integration examples (its own `package.json`/`tsconfig`), exercised by `tests/examples`. `scripts/benchmark-search.ts` benchmarks search. Build is configured in `tsdown.config.ts`; lint/format in `.oxlintrc.jsonc` / `.oxfmtrc.jsonc`; dead-code in `knip.config.ts`.

## Rules and Skills Structure

- **Rules** (`.claude/rules/`): Automatically loaded based on file paths. Source of truth for project conventions.
- **Skills** (`.agents/skills/`, `.claude/skills/`): Managed by Nix via [agent-skills-nix](https://github.com/Kyure-A/agent-skills-nix). Skills are sourced from [StackOneHQ/skills](https://github.com/StackOneHQ/skills) and installed automatically when entering `nix develop`.
- **Cursor rules** (`.cursor/rules/`): Symlinks to `.claude/rules/` for consistency.

## Available Rules

| Rule                     | Applies To     | Description                                        |
| ------------------------ | -------------- | -------------------------------------------------- |
| **pnpm-usage**           | All files      | pnpm commands and troubleshooting                  |
| **git-workflow**         | All files      | Commit conventions, branch strategy, PR guidelines |
| **development-workflow** | All files      | Code style, file naming, project conventions       |
| **nix-workflow**         | All files      | Nix development environment and CI setup           |
| **typescript-patterns**  | `**/*.ts`      | Type safety, exhaustiveness checks, clean code     |
| **typescript-testing**   | `**/*.test.ts` | Vitest, MSW mocking, fs-fixture                    |
| **file-operations**      | `**/*.ts`      | Native fetch API patterns and error handling       |

## Available Skills

| Skill                 | Usage                       | Description                                        |
| --------------------- | --------------------------- | -------------------------------------------------- |
| **orama-integration** | N/A                         | Integrating with Orama search/indexing             |
| **release-please**    | `/release-please <version>` | Trigger a release-please PR for a specific version |
