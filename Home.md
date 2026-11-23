# devctl wiki

`devctl` is a configuration-driven local development orchestrator. It starts and stops services, resolves environment, optional Google identity, an auth-aware proxy, health checks, and centralized logs — from a keyboard-first TUI, a CLI, an optional MCP server for coding agents, or an opt-in loopback web console.

The running product is TypeScript on [Bun](https://bun.sh) with an [OpenTUI](https://opentui.com/docs/) interface. There is no Go binary.

## Start here

| Page | What you get |
|------|----------------|
| [How it fits together](overview) | Supervisor, TUI, CLI, MCP, and what lives on disk |
| [Installation](installation) | npm, release binaries, source install, optional `gcloud` |
| [Quick start](quickstart) | First session: setup → doctor → TUI |
| [Onboard your repository](onboarding) | Inventory, configure, validate, and verify your own stack |
| [Examples & recipes](examples) | Frontend, workers, containers, proxy, and tracing workflows |
| [Developer setup](developer-setup) | Day-to-day loop without admin privileges |
| [Demo platform](https://github.com/amr-m-abdelgawad/Devctl/blob/main/examples/demo-platform/README.md) | Local invoicing example (no Google Cloud; opt-in Docker `data` profile) |
| [Agent skills](https://github.com/amr-m-abdelgawad/Devctl/blob/main/skills/README.md) | Onboard a repo, or debug a service devctl is already running |

## Using it

| Page | Side |
|------|------|
| [Web console](web) | Browser controls, dependency graph, logs, traces, LLM, traffic, doctor, identity |
| [TUI](tui) | Screens, keys, slash commands, themes, settings |
| [CLI](cli) | Commands, flags, exit codes, attach vs start |
| [MCP](mcp) | Localhost Streamable HTTP for Claude, Cursor, Codex, Kilo |
| [Logs](logs) | Buffer, filters, export, history |
| [LLM inspector](llm) | LiteLLM spend logs and proxy-capture sources in MCP, web, TUI, CLI |
| [Proxy](proxy) | Auth-aware reverse proxy, expose, and optional body inspect |
| [Telemetry](telemetry) | OTLP receiver, traces, and the opt-in loopback [web console](telemetry#web-ui) |
| [Doctor](doctor) | Environment and Google diagnostics |
| [Troubleshooting](troubleshooting) | Symptom → fix |

## Configuration

| Page | Side |
|------|------|
| [Configuration](configuration) | Discovery, merge, validation, JSON Schema, reload |
| [Services](services) | Commands, ports, health, restart, dependencies |
| [Profiles](profiles) | Named sets, session recovery |
| [Tests and CI](ci) | `devctl test`, `start --wait`, failure bundles, a GitHub Actions example |
| [Parallel stacks](parallel-stacks) | Several checkouts of one config at once, port slots, `devctl instances` |
| [Environment](environment) | Source order, `${…}` refs, secrets |
| [Custom HTTP APIs](http) | Named outbound recipes, token cache, local expose |
| [Plugins](plugins) | SDK contract, extension points, generic OIDC provider |

## Identity and proxy

| Page | Side |
|------|------|
| [Authentication](authentication) | ADC, project source, `devctl auth` |
| [Impersonation](impersonation) | Service-account tokens without keys |
| [IAP](iap) | Audience, user vs SA identity tokens |
| [Proxy](proxy) | Loopback routes, token endpoint, recipe expose, body inspect |
| [Admin setup](admin-setup) | IAM and APIs administrators own |
| [Security](security) | Redaction, bind rules, credential files |

## Contribute to this repository

These pages are **not** the operator manual. They map the TypeScript tree for people changing `devctl` itself.

| Page | Side |
|------|------|
| [Internals (contributor guide)](https://github.com/amr-m-abdelgawad/Devctl/blob/main/docs/internals/index.md) | How to read the repo, every layer, RPC, adding features |
| [Contributing](https://github.com/amr-m-abdelgawad/Devctl/blob/main/CONTRIBUTING.md) | Source loop, tests, and where to edit docs |

## Reference

| Page | Side |
|------|------|
| [Building from source](typescript) | `app/` layout, tests, TUI config file |
| [Architecture](architecture) | Layers, composition roots, import rules |
| [Roadmap](roadmap) | Phases before v1.0, experimental features, feedback from other stacks |
| [Platform bets](platform-bets) | Remote/multi-repo/k8s/OIDC/signing — design separately |
| [npm publishing](npm-publishing) | Maintainer bootstrap, trusted publishing, and release trust |
| [Changelog](https://github.com/amr-m-abdelgawad/Devctl/blob/main/CHANGELOG.md) | Notable changes, newest first |
| [License](https://github.com/amr-m-abdelgawad/Devctl/blob/main/LICENSE) | MIT |
| [Security policy](https://github.com/amr-m-abdelgawad/Devctl/blob/main/SECURITY.md) | How to report a vulnerability |

Configuration never hard-codes service names, ports, or service accounts. Those belong in `.devctl/`.
