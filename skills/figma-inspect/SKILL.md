---
name: figma-inspect
description: Use when a task references Figma, a Figma URL, a design-system component, visual specs, layouts, variants, or implementation from an existing design. Find components by name across configured teams and export compact node or section contracts.
---

# Figma Inspect

Use the installed `figma-inspect` CLI directly. The workflow is host-agnostic
and has no nested-agent or MCP dependency.

## Runtime access

Use `figma-inspect` directly when it is installed and the environment is already
prepared. Version `0.9.0` or newer is required. `FIGMA_API_TOKEN` provides access;
`FIGMA_TEAMS` (or legacy single-team `FIGMA_TEAM_ID`) is needed for team
discovery and `--preflight`, not URL or `--file-key`/`--node-id` operations.
`FIGMA_INDEX_ROOT` is optional. Do not prepare credentials again when the host
has provided them.

For a supplied Figma URL, start with the inspection below. If a command fails
because of installation or access, run `figma-inspect --version` to confirm the
binary is on `PATH` and meets the version requirement. Missing or old
installations need `npm install --global figma-inspect-cli@latest` through the
host's normal setup. For access errors when `FIGMA_TEAMS` or `FIGMA_TEAM_ID` is
configured, run `figma-inspect --preflight --json` (for a known team, pass
`--team <alias>` to preflight, e.g. `figma-inspect --preflight --team <alias> --json`).
Do not run `--preflight` in URL-only setups where only `FIGMA_API_TOKEN` is
set — `--preflight` requires a configured team, so diagnose URL-only failures
from the command's error output and confirm that `FIGMA_API_TOKEN` is set. Do
not check every team before inspecting a known URL.

Do not print environment values or place the token on a command line. Preflight
output omits tokens, so its status and reasons are safe to report. A `failed`
result means credentials or team access must be fixed. An `unavailable` result
means Figma could not be reached or returned a transient/rate-limit error; local
index operations may still be used.

## Find a component

For name-based discovery, use the persistent indexes:

1. Run `figma-inspect --index-status --json`.
2. Refresh an index when it is missing, has no `generatedAt`, or `ageSeconds`
   is greater than `86400`.
3. Search by the user's component name or the most specific known substring.
4. Present ambiguous matches with their team, project, file, type, and URL
   before choosing one.

```sh
figma-inspect --index-status --json
figma-inspect --refresh-index --json
figma-inspect --search-components --name "Button" --json
```

With `FIGMA_TEAMS`, omitting `--team` searches or refreshes every configured
team. If the prompt, attached context, or project docs name a team that exactly
maps to a configured alias, pass `--team <alias>`. Otherwise search all teams;
do not guess an id or invent aliases.

Indexes live outside the plugin under `FIGMA_INDEX_ROOT`, defaulting to
`~/.figma-inspect-cli/indexes`, so plugin and npm reinstalls do not erase them.
There is no background refresh.

A refresh downloads only files changed since the last one and keeps every
finished file if it is interrupted, so rerunning it continues the work. Figma
rate-limits file downloads to roughly 10–20 per minute, so the first build of a
large team can take tens of minutes: redirect its JSON and stderr progress to
files and wait for the process instead of restarting it. Do not crawl Figma files with ad-hoc
API scripts; they share the token's rate limit with the CLI.

Exit status 1 with `failedFiles` or a team `error` means everything else was
indexed; a failed file keeps its previous version and the next refresh retries
it. Search the index (with `--team <alias>` for available teams if another team
has no index yet), and report failed files or teams when they could hold the
answer. If a refresh cannot run but an index exists, use it only when it can
still answer the request and state its age.

## Inspect or export a match

For a supplied URL, skip index discovery. Choose the representation the task
needs, and reuse the saved response for follow-up questions.

For a description or questions about structure, dimensions, colors, or
typography, save the node response and query the requested fields with Python 3
or Node.js JSON parsing. This includes actual values alongside variable bindings
and the contents of every screen in a section. Keep the complete file; send only
the fields relevant to the question to model context.

```sh
figma-inspect --inspect-file-node --url "<figma-url>" --json > ./figma-node.json
```

For implementation contracts or a section index, export into a task-owned
directory. Use a separate directory for each source URL. URL and
`--file-key`/`--node-id` exports need no team selection.

```sh
figma-inspect --export-contract --output-dir ./figma-contract --url "<figma-url>"
```

Read `section.index.yaml` first for SECTION exports. It links to separate child
contracts and `section.source.json`, the complete original response. Child
contracts can be large for deeply nested screens; inspect the requested
properties rather than concatenating every file. Python 3 or Node.js can query
the JSON source directly, including annotations and actual typography values.
Use child meta, geometry, visuals, and structure DSL files (plus
`*.component-set.layout-risks.*` when emitted for `COMPONENT_SET` targets) when
implementing the selected screen or component.

`--variables <path>` is optional. Without it, contracts preserve unresolved
variable aliases and the CLI warns; use source values when the task needs
actual numbers rather than token names.

Node responses list the components their instances use in `components` and
`componentSets`, keyed by node id. An entry with `remote: false` is defined in
the same file, so inspect or export it directly with `--file-key <key> --node-id <id>`
instead of building a URL (use the same file key and the exact colon-separated
node id key from the response, without converting `:` to `-`). For
`--export-contract`, if a `components` entry has a `componentSetId`, pass that
`componentSetId` instead of the variant id (variant ids work with
`--inspect-file-node`, while `--export-contract` expects a `COMPONENT_SET` or
standalone `COMPONENT`):

```sh
figma-inspect --inspect-file-node --file-key "<file-key>" --node-id "<node-id>" --json > ./component-node.json
figma-inspect --export-contract --output-dir ./component-contract --file-key "<file-key>" --node-id "<component-or-set-id>"
```

If `nodes[id]` is `null` or returns an empty placeholder with no content, its
main component was deleted and the instances in the design are the only source.
A `remote: true` entry comes from a library; when team indexes are configured,
search by its parent component set name (or standalone component name) with
`--search-components`, or request the library node URL if no matching team index
is available. Figma's published-component endpoints cover only published library
components, so a `404` from them does not mean the component is missing.

Add `--export-preview` (writes `.webp` by default on CLI `0.10.0+`; pass
`--preview-format svg` for vector output) when the user requests an image or the
visual question cannot be resolved from node data. Open the resulting image and
share it through the host's ordinary file tools when requested. A property
overview normally needs only the structured data.

## Rules

- Treat Figma as read-only; the CLI does not modify Figma documents.
- Never expose `FIGMA_API_TOKEN` in output, logs, files, or error reports.
- Do not refresh a finished index that is at most 24 hours old unless a search
  misses a component the request expects or the user requests fresh data.
- Use `--team` only with a configured alias, never a raw team name guessed from
  natural language.
- Report the selected Figma URL and any unresolved ambiguity with the result.
