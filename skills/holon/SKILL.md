---
name: holon
description: Build, run, deploy, and troubleshoot Holon apps and MCP servers. Use for Holon projects, app composition, identity and access rules, or Holon Cloud.
metadata:
  author: holon-sh
  version: "0.0.1-dev.1"
---

# Holon

Holon runs applications for humans and agents, with shared identity, authorization,
and MCP access. Use the existing project and selected installation as context.

## Find the relevant guide

Read the relevant [Holon docs](https://holonlabs.ai/holon/docs/) before implementing
version-sensitive details. Use authenticated browser access or the Docs MCP
resources when needed; do not invent behavior if the docs are unavailable.

- Install the CLI, create an app, run `holon dev`, and deploy: [Quickstart](https://holonlabs.ai/holon/docs/quickstart).
- Connect AI agents and your installation's control MCP server: [Agents](https://holonlabs.ai/holon/docs/agents).
- Configure projects, what an app declares, pages, external apps, bindings (such as Postgres), lifecycle hooks, and registries: [Apps](https://holonlabs.ai/holon/docs/apps).
- Declare functions, errors, confirmations, files, live updates, tasks, and tests: [Functions](https://holonlabs.ai/holon/docs/functions).
- Look up an SDK's functions, types, and options: [Python](https://holonlabs.ai/holon/docs/reference/python), [TypeScript](https://holonlabs.ai/holon/docs/reference/typescript), [Go](https://pkg.go.dev/github.com/holon-sh/sdk-go), or [ui](https://holonlabs.ai/holon/docs/reference/holon-ui).
- Call other apps and MCP servers with typed or dynamic clients: [Types](https://holonlabs.ai/holon/docs/types).
- Manage dev sessions, production deploys, config, secrets, memory, and PR previews: [Sessions and deploys](https://holonlabs.ai/holon/docs/sessions-and-deploys).
- Configure verified identity, delegation, access rules, tokens, service accounts, and egress: [Security](https://holonlabs.ai/holon/docs/security).
- Read logs and traces, troubleshoot crashes/memory, or emit custom spans: [Telemetry](https://holonlabs.ai/holon/docs/telemetry).
- Develop, deploy, inspect apps, or manage configuration: [CLI](https://holonlabs.ai/holon/docs/cli).
- Inspect aggregate MCP tools (`search`, `describe`, `call`, `execute`) or control-plane Console MCP tools (including testing your active dev sessions and calling apps): [MCP](https://holonlabs.ai/holon/docs/mcp-gateway) and [MCP (console)](https://holonlabs.ai/holon/docs/mcp-console).
- Edit project/server manifests: [Project](https://holonlabs.ai/holon/docs/#config/project), [server](https://holonlabs.ai/holon/docs/#config/server).

## Resolve the target

Inspect any `holon.yaml`/`holon.yml` (optional for a single app or a directory of
apps), the user's selected origin, and what each app declares: in its constructor (or,
with another MCP SDK, either its `server.json` or its `sh.holon/app` capability extension)
if its source is local, its `descriptor` file if it is an image, or its MCP Registry
entry. An HTTPS MCP endpoint has no declaration.
Use `holon --version` and command `--help` to check the installed CLI before
following examples; the website may document a newer version.

Replace example origins with the selected origin. Ask if the target remains
ambiguous before changing a deployment.

## Connect the Console MCP

Each installation serves its own control-plane MCP server at its address with
`console.` before the host. When setting up Holon, or when a task needs the
installation and this server is not connected, add it with the agent's own MCP
configuration, named after the host's first label. For `https://acme.holon.tools`:

```sh
# Claude Code
claude mcp add --transport http acme-control https://console.acme.holon.tools/mcp

# Codex
codex mcp add acme-control --url https://console.acme.holon.tools/mcp
```

Ask the user to complete sign-in when the agent requests it, and to start a new
session if the agent loads new servers only then. The Docs MCP
(`https://holonlabs.ai/mcp/docs`) only serves documentation; it cannot reach an
installation.

## Work in the project

Follow the project's language and existing MCP SDK conventions. An app's entry file
is `app.py`, `app.ts`, `app.js`, or `app.go` (or the same with `server`), and the
Holon SDK's constructor declares everything Holon reads: name, version, description,
`settings` (environment variables), `egress`, `requires`, `bindings`, and well-known URIs.
Holon starts the app without its settings to read them, so connect to other services when a
function runs, not on import. Declare peer MCP dependencies in `requires` and use generated
typed clients for app calls (Go clients work from their zero value; Python/TS use `apps`).
Use verified request identity for authorization (`context().principal` / `holon.Context(ctx).Principal()`).
Access rules and registry listings are set on the installation with `holon access set`,
`holon registries set`, the console, or the Console MCP.

Use `bindings` (such as `["postgres"]`) for provisioned per-app,
per-session environment variables and egress, and read them from the generated code
(`postgres.DATABASE_URL` / `postgres.DATABASE_URL()`). Any app with no-input `bind` and
`unbind` tools can act as a binding provider. Put flat lifecycle hooks in
`hooks/{pre,post}-{deploy,delete}` as `.py`, `.ts`, or `.js` files defining or
exporting `run()`, or as executable scripts (`hooks/pre-deploy` runs before
production rollouts and `holon dev` reloads with bound credentials such as
`DATABASE_URL`). A Go app's hook is a script that runs the compiled app, such as
`exec .holon/server migrate`.

Use `holon dev` for development and `holon deploy` for persistent deployment.
Prefer named apps when updating part of an installation; apps a deploy doesn't
name keep running. Before deploying, resolve the target origin and app set
from the user's request and project. Check the relevant types and verify the
changed app through its browser or MCP interface. Through the Console MCP, test
active owned `holon dev` sessions directly with `list_sessions`,
`list_app_features`, `read_app_resource`, and `call_app_tool` (omitting `session`
when one owned dev session is active, or passing `"production"` for production)
without adding per-session MCP URLs.
