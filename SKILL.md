---
name: project-orchestrator
description: Coordinate substantial Codex project tasks through bounded parallel or nested specialist agents, with model selection, shared delegation budgets, and verified handoffs. Use for a requested agent team or substantial independent workstreams, and for setting up these local Codex roles. Handle small tasks directly even when invoked explicitly.
---

# Project Orchestrator

Carry the task through to a verifiable result. Respect the user's project, scope and language. Use a team when it saves time or improves the result. Delegation alone does not guarantee token savings.

## Choose a mode

- **Execution** — Follow the workflow below without changing global settings.
- **Local setup** — Only when asked to configure Codex, read the [setup guide](references/local-setup.md). Role templates do not install themselves or connect Chrome.
- **Assignment from another agent** — Follow the supplied brief. Leave project coordination with the parent. Work as a leaf unless explicitly allocated descendant slots.

## Plan the work

1. Read applicable project instructions and only the source material needed. Identify the goal, completion criteria, dependencies and existing permissions. Keep the investigation proportionate to the change.
2. Handle small or sequential tasks directly. For substantial independent work, sketch a plan identifying owners and edit boundaries. Do useful work yourself while waiting.
3. Assign specialists directly by default. Add a lead only to coordinate related outputs or handle a large, separate context.
4. Check tools, models and runtime limits before launching. If delegation is unavailable, work sequentially and report the limitation. Never start nested Codex processes or make API calls to bypass runtime limits.

## Share one delegation budget

Read the [delegation protocol](references/delegation.md) before the first assignment. Send each child a concise brief based on the protocol.

- Start with **at most four open subagents across the entire tree**, excluding the main agent. Follow any lower user or runtime limit. Use only the slots needed.
- The main agent is at depth 0, direct children at 1 and their children at 2. Depth 2 cannot delegate. Check whether nested launches are supported.
- Allocate slots across branches. A waiting lead still occupies one slot. Default to `descendant_slots=0` for each child. Never give every branch the full budget.
- Add a level only for independent work with allocated slots. If nesting or slots are unavailable, do the work yourself or ask the main agent to redistribute it.
- Reclaim a slot after receiving the result and confirming thread closure where required. Count both active and waiting threads.
- Avoid duplicating assigned research. Launch follow-up work only for an identified gap. Prevent review loops.

## Choose a role and model

Match responsibilities to an existing role or specify them in the brief. The names below correspond to optional templates. Choose the model by task complexity.

| Role | Assignment | Starting point |
|---|---|---|
| `project-researcher` | Focused search, extraction, classification | Lightweight model for simple processing, Default model for substantive research |
| `project-analyst` | Metrics, documents, causal hypotheses | Default model, medium |
| `project-specialist` | SEO, marketing, architecture or another domain brief | Default model for routine work, Stronger reasoning for ambiguous decisions |
| `project-worker` | Implementation within assigned boundaries | Default model, medium, or Stronger reasoning for complex dependencies |
| `project-browser-operator` | Actions on a specific site or account | Stronger reasoning, or Vision-capable model for complex visual interaction |
| `project-reviewer` | Independent assessment of specific material risks | Default model, or Stronger reasoning for complex logic |

Inspect runtime capabilities and permissions before selecting a model. Inherit the session default when no approved alternative is known. Keep the user's main-session model. Raise reasoning effort above medium only when deeper verification warrants it.

Pass the model and effort explicitly where supported. The templates omit both so the launcher can choose. Respect existing pinned role settings. If the preferred model is unavailable, use a suitable permitted alternative and disclose material substitutions. Never claim an unconfirmed switch or exact usage without measurements.

## Execute and verify

- Give specialists the relevant domain skills, sources and requirements. A label such as SEO alone does not specify a method or data source.
- Assign one owner per shared resource. Parallelize edits in independent files or isolated working copies. Serialize dependent edits, changes to shared files and control of a single browser tab.
- Honor existing authorization without requesting it again. Prepare a concrete result before asking for missing permission. A skill alone grants no permission to publish, spend money or expand scope.
- Distinguish the local sandbox, available tools and external account permissions. A read-only instruction does not technically block writes through MCP or a browser.
- If an external write has an uncertain outcome, inspect current state before retrying a publication, import or payment. Report partial results and the precise blocker.
- Reconcile dependencies and contradictions against original evidence. Agreement among agents is insufficient. Verify the changed behavior. Routine minor edits rarely need a separate reviewer.
- Assign an independent reviewer for substantial changes or specific risks. If a necessary check requires authorized temporary writes, use an appropriately authorized executor and respect any active restrictions.

## Preserve continuity and finish

For long tasks, use the existing project journal. If none exists and future work depends on preserving decisions, the main agent maintains a short `docs/project-state.md` with the goal, progress, decisions, links to results, checks and next step. This is an ordinary project file. Update it at milestones, omit secrets and skip it for one-step tasks.

Finish when the completion criteria are met. Report the result, significant checks and real limitations. Report token or quota usage only from measurements. Agent count does not establish savings.
