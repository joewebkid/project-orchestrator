**English** | [Русский](delegation.ru.md) · [Project Orchestrator](../README.md)

# Delegation protocol

Read this before delegating for the first time. Use it as a short brief. JSON is optional. The main agent owns the plan, budget and final project state. Each child owns its assignment.

## What to send

| Field | Contents |
|---|---|
| `task_id`, `parent_id` | Short IDs linking related results |
| `role`, `goal` | Specialty and concrete deliverable |
| `project_root` | Absolute working directory, even if the child might inherit it |
| `inputs` | Required files, links, data period and prior decisions |
| `dependencies` | Available inputs and pending work |
| `allowed_changes` | Specific paths, resources and permissions |
| `done` | Verifiable completion criterion |
| `model`, `effort` | Available model and reasoning effort |
| `depth`, `descendant_slots` | Current depth and slots allocated to descendants |
| `output` | Return format and artifact path if writing is authorized |

Combine fields into a few sentences for a simple task. Omit irrelevant conversation history and data from other projects. For a fresh context, include applicable restrictions and exact source references. Preserve user requirements when shortening the brief.

## What to return

- Status of `done`, `partial` or `blocked`.
- Result and evidence, including files, lines or symbols, URLs, dates and data sources.
- Actual changes and checks, with commands and brief outcomes where useful.
- Open issues and the next required step.

Aim for 200–400 words when appropriate. Keep full tables, code or text in the assigned artifact. If writing is prohibited, return the result to the parent. Retain material caveats and supporting evidence.

## Slot management

A budget of four allows four open child threads across the entire task. A specialist occupying one slot can receive two for descendants, leaving one for another direct child. Avoid launching four leads who all need additional slots.

Assign depth 2 and zero descendant slots to grandchildren. Report opened and closed threads to the parent. Request more slots from the parent before expanding. If nesting is unavailable, the parent can make equivalent direct assignments.

When a branch is blocked, do available work yourself, narrow the plan or release completed threads. Keep dependencies acyclic.

## Edit boundaries

Give each task its own files or an explicit edit area. Assign one owner for shared configuration, lockfiles and the final journal. For Git worktrees, agree in advance who integrates and tests the combined changes. Give each active browser tab a single operator. Separate tabs can still affect the same service object.

## Failure and retry

Report the cause, current state and preserved outputs. Retry when inputs change, the cause is resolved or a suitable authorized tool becomes available. Avoid spawning a replacement agent with an identical approach.

If an external write may have succeeded, check the object and its ID first. Never switch permissions, accounts or tools to bypass denied access. The parent continues independent work and reports the actual blocker.
