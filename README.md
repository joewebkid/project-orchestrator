**English** | [Русский](README.ru.md)

# Project Orchestrator

Split a Codex task into independent assignments, share a limit across subagents and verify the combined result. Small tasks stay with the main agent.

## Shared installer

[Choose one installation method](https://github.com/joewebkid/codex-skills). Git, Codex CLI, Node.js 22.16+.

```sh
npx github:joewebkid/codex-skills install project-orchestrator --en
npx github:joewebkid/codex-skills setup project-orchestrator --en
```

Coordinate work across agents. Run `setup project-orchestrator` for six optional roles.

## Installation

With Git and Node.js (including npx) available, choose one scope. Check for an existing manual installation first to avoid duplicate skills.

**Current project** — run from the project root. Installs under `.agents/skills/project-orchestrator/`.

```sh
npx skills add joewebkid/project-orchestrator -a codex
```

**All projects for your user account** — installs under `~/.agents/skills/project-orchestrator/`.

```sh
npx skills add joewebkid/project-orchestrator -a codex -g
```

Alternatively, copy the repository contents into the corresponding folder. Start a new Codex session and check that the skill appears. The [Skills CLI](https://github.com/vercel-labs/skills) copies the six role templates with the skill. Register any custom roles you want separately using the [setup guide](references/local-setup.md). Delegation requires runtime support.

## Example

> `$project-orchestrator` Have one agent review the patch and another check test coverage. Summarize their findings without editing files.

## Documentation

- [Local setup and role registration](references/local-setup.md)
- [Delegation protocol and slot allocation](references/delegation.md)
- [Optional AGENTS.md fragment](assets/AGENTS.fragment.md)
- [Skill instructions](SKILL.md)
