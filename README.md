<img src=".github/project-cover.svg" width="100%" alt="Fixo CLI, a terminal showing the agent planning, editing and testing a fix">

# Fixo CLI

A coding agent for your terminal. Describe a task and it reads your project, writes a plan, edits the files, and runs your tests until they pass or it needs you.

[Source](src/) · [Safety guide](docs/SAFETY.md) · [Resilience guide](docs/RESILIENCE.md) · [Website](https://fixo.firehox.com)

> The website describes a newer Rust preview. This repository holds the TypeScript version. It is a fork of [Abrar-Akhunji/FIXO_CLI](https://github.com/Abrar-Akhunji/FIXO_CLI), Abrar's other account.

## How it works

```mermaid
flowchart LR
    A[Your task] --> B[Map the code] --> C[Plan] --> D{You approve}
    D --> E[Edit files] --> F[Run tests]
    F -->|Something failed| E
    F -->|All passed| G[Done]
```

- **It reads code as code.** Tree-sitter maps JavaScript, TypeScript, Python and Go projects, so the model gets the relevant parts.
- **It asks first.** Every tool call goes through a permission check, and files can only change in build mode.
- **It can change provider.** Requests go through a FreeLLMAPI server, and a provider that hits its limit is rested while another takes over.
- **It guards your files.** Edits are staged, checked and rolled back if something goes wrong.

## Install it

You need Node.js 22.13 or newer, and a FreeLLMAPI server or account.

```bash
git clone https://github.com/abrar225/FIXO_CLI.git
cd FIXO_CLI
npm ci
npm run build
npm link
fixo
```

The first run opens a short setup that asks for your server and API key, which starts with `freellmapi-`. It saves them in `~/.fixocli/config.json`. A project can add its own settings in `.freellmapi.yml`.

Models, limits and cost depend on the providers behind your server. A free tier can run out or change.

## Commands to know

| Command | What it does |
|---|---|
| `/plan` | Write a plan before changing anything |
| `/mode` | Switch between planning and building |
| `/model` | Choose a model |
| `/providers` | Manage provider keys |
| `/diff` | Show what changed in Git |
| `/undo` | Undo a change |
| `/compact` | Shorten a long conversation |
| `/diagnose` | Check that everything is set up |
| `/help` | List every command |

## Go deeper

- **[Safety](docs/SAFETY.md):** loop detection, staged writes, code checks, how keys are kept from the model, every setting, and fixes for common problems.
- **[Resilience](docs/RESILIENCE.md):** broken connections, provider rest periods and context limits.

## Work on it

```bash
npm run dev
npm test
```

All 564 tests pass on Node.js 24.

## Licence

[Apache 2.0](LICENSE)
