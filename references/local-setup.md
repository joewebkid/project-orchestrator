**English** | [Русский](local-setup.ru.md) · [Project Orchestrator](../README.md)

# Local Codex setup

Use this guide when asked to configure the team. For the skill alone, follow the [installation instructions](../README.md#installation). Resolve the skill directory from the loaded SKILL.md, including installations that renamed the folder.

## Inspect the environment

1. Determine where execution takes place. Check `codex --version` if available, applicable AGENTS.md files, existing role names and relevant settings. Avoid exposing credentials or entire configuration files.
2. If you cannot access the user's computer, explain that the portable files are ready but local settings remain unapplied. Changes to a remote environment affect only that environment.
3. Check which custom agent format and configuration keys the installed client supports. Skip unsupported settings. Preserve trust, permissions, authentication, providers and connections.

## Choose a scope

| Component | User | Project |
|---|---|---|
| Skill | `~/.agents/skills/project-orchestrator/` | `.agents/skills/project-orchestrator/` |
| Custom agents | `~/.codex/agents/` | `.codex/agents/` |
| Configuration | `~/.codex/config.toml` | `.codex/config.toml` |
| Instructions | `~/.codex/AGENTS.md` | Project root `AGENTS.md` |

Here `~` means the home directory. If CODEX_HOME is set, resolve user configuration and role paths according to that setting and the installed client. Leave HOME and CODEX_HOME unchanged. Check whether Codex already discovers the skill by name before adding a copy.

Use user scope for all projects and project scope for a single project. Read existing files first. Back them up or use version control. Merge only requested fields. Ask before replacing an existing role with a conflicting purpose.

## Register optional roles

The [six role templates](../assets/codex-agents/) cover research, analysis, domain work, implementation, browser operations and review. For example, to register the reviewer for a single project:

1. Open `.agents/skills/project-orchestrator/assets/codex-agents/project-reviewer.toml`.
2. If the client supports this format, copy it into `.codex/agents/project-reviewer.toml` under the project root. Create the directory if needed. Skip identical files and resolve conflicts before writing.
3. Repeat only for roles you need. Check that the client discovers each role.

The skill's `agents/openai.yaml` describes its interface. Role registration is separate. The `project-` prefix keeps these names distinct from built-in roles such as `worker` and `explorer`.

The templates omit `model` and `model_reasoning_effort` so the launcher can choose. Pin them only on request, accounting for precedence. Read-only roles inspect sources and report back. Assign temporary writes and analysis artifacts to an authorized executor. Avoid mixing incompatible sandbox and permission profile settings.

## Set a budget

Check the [configuration example](../assets/codex-config.example.toml) against the installed version before using it. The following settings are version-dependent.

```toml
[agents]
enabled = true
max_concurrent_threads_per_session = 4
default_subagent_model = "gpt-5.6-terra"
default_subagent_reasoning_effort = "medium"
```

Merge supported fields into the existing `[agents]` table. Preserve explicit user choices and avoid conflicting legacy `max_threads` values. The intent is to limit open child threads, excluding the main session. The [delegation protocol](delegation.md) sets additional rules for the entire tree and two levels of descendants. Verify nested launch support separately. Use only depth settings supported by the client.

Keep the main session model. If asked for a starting point, consider Sol at medium effort, high for complex planning or Astra for tasks needing its capabilities, subject to availability. Verify the model in the client before choosing it or claiming a switch.

## Connect project instructions

For automatic use on request, merge only the team coordination section of the [AGENTS.md fragment](../assets/AGENTS.fragment.md) into the selected instructions. Skip the navigation links. Preserve existing content and avoid assumptions about project layout, CMS, tests or KPIs.

Keep product and client context inside the corresponding project. Roles are reusable across projects. Explicit invocation with `$project-orchestrator` works without adding the fragment everywhere.

## Connect tools separately

A browser role alone provides no extension, MCP server, browser or login. Verify that the operator can open the target page, inspect its state and confirm the account. CLI and IDE environments may lack the app's built-in browser. If a connection is missing, prepare what you can and identify the missing integration. Keep passwords out of skill text.

Prefer suitable authorized official tools and APIs for repeatable operations. Use a connected browser for UI work. A read-only shell sandbox does not enforce external account or tool permissions.

## Verify the installation

- Parse the skill YAML, role TOML and merged configuration. Verify behavior separately.
- Check whether the client discovers the skill and roles. Disclose any gaps.
- Try a small local task with two independent agents, then one that needs no delegation. Keep live campaigns and publishing out of installation tests.
- Report installation paths, completed checks and missing connections. Measure savings before claiming them.

Reference links from the original setup notes (September 11, 2026): [Skills](https://learn.chatgpt.com/docs/build-skills), [Custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents), [Configuration](https://learn.chatgpt.com/docs/config-file/config-reference), [Browser](https://learn.chatgpt.com/docs/browser).
