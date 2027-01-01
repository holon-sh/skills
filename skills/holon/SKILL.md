---
name: holon
description: Build, run, deploy, and troubleshoot Holon apps and MCP servers. Use for Holon projects, app composition, identity and access rules, or Holon Cloud and self-hosted installations.
metadata:
  author: holon-sh
  version: "0.0.1-dev.1"
---

# Holon

Holon runs applications for humans and agents, with shared identity, authorization,
and MCP access. Use the existing project and selected installation as context.

## Find the relevant guide

Read the relevant [Holon docs](https://holonlabs.ai/docs/) before implementing
version-sensitive details. Use authenticated browser access or the Docs MCP
resources when needed; do not invent behavior if the docs are unavailable.

- Install the CLI or select Cloud/local Holon: [Installation](https://holonlabs.ai/docs/#installation).
- Build an app or MCP App: [Build an app](https://holonlabs.ai/docs/#build-an-app).
- Compose apps with an agent: [Build an agent](https://holonlabs.ai/docs/#build-an-agent).
- Declare an app's settings, egress and dependencies: [Declarations](https://holonlabs.ai/docs/#declarations).
- Generate typed app clients: [Types](https://holonlabs.ai/docs/#types).
- Bind provisioned resources (such as databases) or write a binding provider: [Bindings](https://holonlabs.ai/docs/#bindings).
- Run migrations or deploy/delete tasks: [Lifecycle hooks](https://holonlabs.ai/docs/#lifecycle-hooks).
- Configure sign-in and verified identity: [Identity](https://holonlabs.ai/docs/#configure-identity).
- Set app and tool access rules: [Authorization](https://holonlabs.ai/docs/#configure-authorization).
- Configure outbound connections: [Outbound access](https://holonlabs.ai/docs/#limit-outbound-access).
- Connect external MCP servers: [External apps](https://holonlabs.ai/docs/#add-external-apps).
- Preview pull requests or deploy from GitHub Actions: [Previews](https://holonlabs.ai/docs/#preview-pull-requests).
- Operate a self-hosted production installation: [Kubernetes](https://holonlabs.ai/docs/#deploy-on-kubernetes).
- Develop, deploy, inspect apps, or manage configuration: [CLI](https://holonlabs.ai/docs/#cli-reference).
- Edit project/server manifests or installation values: [Project](https://holonlabs.ai/docs/#config/project), [server](https://holonlabs.ai/docs/#config/server), [Helm](https://holonlabs.ai/docs/#config/helm).

## Resolve the target

Inspect `holon.yaml`/`holon.yml`, the user's selected origin, and what each app
declares: in its constructor (or, with another MCP SDK, either its `server.json` or its
`sh.holon/app` capability extension) if its source is local, its `descriptor` file if it
is an image, or its MCP Registry entry. An HTTPS MCP endpoint has no declaration.
Use `holon --version` and command `--help` to check the installed CLI before
following examples; the website may document a newer version.

Cloud and self-hosted installations share app workflows. Apply only the relevant
installation guidance: Cloud manages the platform; local/self-hosted operation
may require Docker, Kubernetes, Helm, DNS, and identity-provider configuration.
Replace example origins with the selected origin. Ask if the target remains
ambiguous before changing a deployment.

## Work in the project

Follow the project's language and existing MCP SDK conventions. An app's entry file
is `app.py`, `app.ts`, `app.js`, or `app.go` (or the same with `server`), and the
Holon SDK's constructor declares everything Holon reads: name, version, description,
`settings` (environment variables), `egress`, `requires`, `bindings`, and well-known URIs.
Holon starts the app without its settings to read them, so connect to other services when a
function runs, not on import. Declare peer MCP dependencies in `requires` and use generated
typed clients for app calls. Use `bindings` (such as `["postgres"]`) for
provisioned per-app, per-session environment variables and egress, and read them
from the generated code, such as `postgres.DATABASE_URL`. Any app can provide
them with `bind` and `unbind` tools that take no input. Put flat lifecycle hooks
in `hooks/{pre,post}-{deploy,delete}` as `.py`, `.ts`, or `.js` files defining
or exporting `run()`, or as executable scripts (`hooks/pre-deploy` runs before
production rollouts and `holon dev` reloads with bound credentials such as
`DATABASE_URL`). Use verified request identity for authorization. Access rules
and registry listings are set on the installation with `holon access set`,
`holon registries set` or the console.

Use `holon dev` for development and `holon deploy` for persistent deployment.
Prefer named apps when updating part of an installation; apps a deploy doesn't
name keep running. Before deploying, resolve the target origin and app set
from the user's request and project. Check the relevant types and verify the
changed app through its browser or MCP interface.
