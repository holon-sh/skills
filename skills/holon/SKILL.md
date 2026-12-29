---
name: holon
description: Build, run, deploy, and troubleshoot Holon apps and MCP servers. Use for Holon projects, app composition, identity and access rules, or Holon Cloud and self-hosted installations.
metadata:
  author: holon-sh
  version: "0.0.1-dev.1"
---

# Holon

Holon runs apps for humans and agents with shared identity, authorization, and MCP.

## Find the relevant guide

Read the [Holon docs](https://holonlabs.ai/docs/) or Docs MCP resources for
version-sensitive details; do not invent behavior.

- Install the CLI or select Cloud/local Holon: [Installation](https://holonlabs.ai/docs/#installation).
- Build an app or MCP App: [Build an app](https://holonlabs.ai/docs/#build-an-app).
- Compose apps with an agent: [Build an agent](https://holonlabs.ai/docs/#build-an-agent).
- Generate typed app clients: [Types](https://holonlabs.ai/docs/#types).
- Test an app's functions and peer calls: [Tests](https://holonlabs.ai/docs/#tests).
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

Inspect `holon.yaml`/`holon.yml`, app dependencies, and the selected origin;
check `holon --version` and `--help` because the site may document a newer CLI.
Cloud manages the platform, while self-hosted installations may need Docker,
Kubernetes, Helm, DNS, and identity setup. Replace example origins with the
selected origin, and ask before changing an ambiguous deployment.

## Work in the project

Keep each app self-contained without `../` paths, follow its MCP SDK
conventions, declare acyclic `sh.holon.requires` and `sh.holon.bindings`, and
call peers with generated typed clients. In Go, import `<module>/holon/<alias>`
without hyphens and run `holon types generate` before `go mod tidy`. Effects
apply transitively: read, non-destructive, destructive write.

Binding providers set `sh.holon.binding: true` and expose zero-argument `bind`
and `unbind` tools. Open database pools on first use after checking
`DATABASE_URL`, cap pools within 30 connections, and keep migrations additive
within 300 seconds. Put hooks in `hooks/{pre,post}-{deploy,delete}` as `.py`,
`.ts`, or `.js` files with `run()`, or executable scripts; `pre-deploy` runs
before deploys and `holon dev` reloads with bound credentials. Authorize with
verified request identity. Set access rules and registries on the installation
with `holon access set`, `holon registries set`, or the console; declare egress
and well-known URIs in `server.json`.

Use `holon dev` for development and `holon deploy` for production. Prefer named
apps with `holon deploy`; it deploys missing required apps, leaves running ones
untouched, and checks calls against live production contracts. Run type checks
and verify changed apps through their browser or MCP interface.
