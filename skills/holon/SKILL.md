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

- Install the CLI or select Cloud or local Holon: [Installation](https://holonlabs.ai/docs/installation).
- Build an app or MCP App: [Build an app](https://holonlabs.ai/docs/build-an-app).
- Declare functions, live updates, tasks, and tests: [Functions](https://holonlabs.ai/docs/functions), [Tests](https://holonlabs.ai/docs/functions#tests).
- Call other apps and MCP servers with typed clients: [Types](https://holonlabs.ai/docs/types).
- Add Postgres or bind provisioned resources: [Add a database](https://holonlabs.ai/docs/add-a-database), [Bindings](https://holonlabs.ai/docs/apps#bindings).
- Run migrations or deploy and delete tasks: [Lifecycle hooks](https://holonlabs.ai/docs/apps#lifecycle-hooks).
- Configure sign-in and verified identity: [Identity](https://holonlabs.ai/docs/configure-identity).
- Set app and tool access rules: [Authorization](https://holonlabs.ai/docs/configure-authorization).
- Configure outbound connections: [Outbound access](https://holonlabs.ai/docs/limit-outbound-access).
- Connect external MCP servers: [External apps](https://holonlabs.ai/docs/add-external-apps).
- Preview pull requests or deploy from GitHub Actions: [Previews](https://holonlabs.ai/docs/preview-pull-requests).
- Operate a self-hosted production installation: [Kubernetes](https://holonlabs.ai/docs/#deploy-on-kubernetes).
- Develop, deploy, inspect apps, or manage configuration: [CLI](https://holonlabs.ai/docs/cli-reference).
- Edit project or server manifests or installation values: [Project](https://holonlabs.ai/docs/#config/project), [server](https://holonlabs.ai/docs/#config/server), [Helm](https://holonlabs.ai/docs/#config/helm).

## Resolve the target

Inspect `holon.yaml` or `holon.yml`, app `server.json` files, and the selected
origin. Check `holon --version` and `--help`, because the site may document a
newer CLI. Cloud manages the platform, while self-hosted installations may need
Docker, Kubernetes, Helm, DNS, and identity setup. Replace example origins with
the selected origin, and ask before changing an ambiguous deployment.

## Work in the project

Keep each app self-contained without `../` paths, follow its MCP SDK
conventions, keep `sh.holon.requires` and `sh.holon.bindings` acyclic, and call
peers with generated typed clients. In Go, import generated clients from
`<module>/holon/<pkg>`, with hyphens removed from the alias, and run
`holon types generate` before `go mod tidy`. Effects follow the order read,
non-destructive write, and destructive write; reads cannot call writes, and
non-destructive writes cannot call destructive writes.

Binding providers set `sh.holon.binding: true` and expose zero-argument `bind`
and `unbind` tools. Open database pools on first use after checking
`DATABASE_URL`. Keep all of an app's pools within its limit, 30 connections by
default. Keep migrations additive, compatible with the serving version, and
within 300 seconds. Put hooks in `hooks/{pre,post}-{deploy,delete}` as `.py`,
`.ts`, or `.js` files with `run()`, or executable scripts such as
`exec .holon/server migrate` in Go. `hooks/pre-deploy` runs before deploys and
`holon dev` reloads with bound credentials. Authorize with verified request
identity. Set access rules and registries with `holon access set`,
`holon registries set`, or the console; declare egress and well-known URIs in
`server.json`.

Use `holon dev` for development and `holon deploy` for production. Development
sessions inherit running production apps except those with `reach: person`,
such as `workflow`. Prefer named apps with `holon deploy`; it deploys missing
required apps, runs hooks only for new or changed apps, leaves unnamed apps
running, and checks calls against live production contracts. Run type checks
and verify changed apps through their browser or MCP interface.
