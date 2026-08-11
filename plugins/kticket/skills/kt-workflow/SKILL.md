---
name: kt-workflow
description: Use the kt git-backed issue tracker to inspect, create, refine, organize, and complete work. Use when Codex must turn a feature or plan into a detailed epic and small actionable tasks, add parent or dependency relations, find ready or blocked tickets, work through tickets, record progress, verify acceptance criteria and tests, or close completed kt work.
---

# kt workflow

Use `kt` as the source of truth for planned work. Create tickets that another agent can implement without access to the planning conversation.

Read [references/cli.md](references/cli.md) when exact command syntax or behavior is necessary. Read [references/ticket-writing.md](references/ticket-writing.md) before creating or substantially refining an epic or a set of tasks.

## Inspect the project

1. Run `kt help` to confirm that `kt` is available. If it is not available, tell the user to install it with `go install github.com/kostyay/kticket/cmd/kt@latest`.
2. Run `kt ls`, `kt ready`, and `kt blocked` to inspect current work.
3. Search the repository and read relevant domain documents, plans, tests, and code before ticket creation.
4. Use `kt show <id>` for each related ticket. Do not create a duplicate ticket.
5. Resolve unclear product decisions with the user. Do not put unresolved choices into an implementation task as if they are requirements.

If a ticket is unclear, refine it first. Ask concrete questions about missing behavior, scope, constraints, and proof of completion. Do not rewrite the ticket or make product assumptions until the answers are available.

## Pass the creation gate

Do not run `kt create` until the available evidence defines the work. Confirm these facts when they apply:

- The public interface and its command, API, or user flow.
- Input, output, error, compatibility, and migration behavior.
- Data fields, ordering rules, and filter rules.
- Included scope and explicit non-goals.
- Repository test commands and documentation locations.

Get these facts from the user or authoritative repository sources. Do not infer flags, field sets, status values, exit codes, sort keys, compatibility promises, or other product decisions from common practice.

If a required fact is missing, stop before ticket creation. Ask focused questions and list the evidence that is missing. If the repository is empty or does not contain the affected product, do not create implementation tickets unless the user explicitly asks for provisional draft tickets. Mark all approved assumptions as assumptions in the epic.

## Create an epic and tasks

1. Define one user-visible or system-visible outcome for the epic.
2. State the problem, the intended result, the included scope, and the excluded scope.
3. Add design constraints and known decisions. Do not duplicate the acceptance criteria.
4. Write observable epic acceptance criteria. Make each criterion pass or fail without subjective interpretation.
5. Write end-to-end verification for the epic.
6. Create the epic first and keep its returned ID.
7. Split the work into the smallest independently verifiable tasks that still produce a coherent change.
8. Give every task enough local context, design detail, acceptance criteria, and test instructions to be completed in a fresh session.
9. Set `--parent <epic-id>` on each direct child.
10. Add dependencies only for real execution constraints. Run `kt dep add <dependent> <prerequisite>` after both tickets exist.
11. Validate the complete graph with `kt ls --parent <epic-id>`, `kt dep tree <id>`, `kt ready`, and `kt blocked`.

Create child tasks in implementation order when practical. Do not use creation order as a substitute for dependencies.

## Make tasks small and actionable

A good task has one main outcome and one clear verification path. It normally fits in one focused implementation session.

Split a task when one of these conditions is true:

- It changes unrelated components.
- It has more than one independently useful outcome.
- Different parts can run in parallel.
- One part can fail or roll back without the other part.
- Its acceptance criteria need separate test strategies.
- Its title uses “and” to join separate changes.

Do not split work into empty mechanical steps. Keep a schema change with the minimum code needed to prove that schema when separation would leave the repository unusable.

Each task must contain:

- A specific, action-led title.
- A description of the required result and relevant context.
- Design notes with affected areas, constraints, and non-obvious decisions.
- Acceptance criteria that describe observable behavior.
- Exact tests or verification commands, including important failure cases.
- A parent epic ID when the task belongs to an epic.
- Dependencies only when prerequisites must be closed first.

Use priorities with restraint:

- `0`: urgent blocker or critical incident.
- `1`: core path or high-value prerequisite.
- `2`: normal planned work.
- `3`: follow-up or optional improvement.
- `4`: backlog idea.

## Review the plan before implementation

Check all tickets as one execution plan:

- The epic outcome is complete when all child acceptance criteria pass.
- Every in-scope requirement belongs to at least one task.
- No task depends on information that exists only in the chat.
- No two tasks claim the same outcome.
- Dependencies have the correct direction and do not form a cycle.
- The first implementation task appears in `kt ready`.
- Epic and coordination tickets are not selected as implementation leaves.
- Tests cover success, important failure behavior, and integration boundaries.

Show the user the epic ID, child IDs, dependency order, assumptions, and open decisions after ticket creation.

## Work on a ticket

1. Run `kt ready` and select the highest-priority ready leaf ticket. `kt ready` can include an epic, so do not select a parent epic as an implementation task.
2. Run `kt show <id>` and inspect its parent epic and relevant completed dependency notes.
3. Confirm that the ticket is self-contained. Refine it before implementation if necessary.
4. Run `kt start <id>`.
5. Implement only the ticket scope.
6. Record important discoveries, decisions, or blockers with `kt add-note <id> "text"`.
7. Run every test in the ticket. Add focused tests when the stated verification is not sufficient.
8. If the ticket has a Tests section, run `kt pass <id>` only after all listed tests pass.
9. Check each acceptance criterion, then run `kt close <id>`.
10. Give the next task a short handoff from the completed ticket and its notes.

For a long sequence, use a fresh agent session for each task when the environment supports it. Pass the complete ticket and a short handoff from completed dependencies. Do not depend on the old session history.

If work is blocked, add a note with the cause, evidence, and required next action. Do not close the ticket. Use `kt blocked` to distinguish dependency blocks from implementation problems.

## Complete an epic

`kt` does not automatically close a parent epic when its children close.

1. Run `kt ls --parent <epic-id>` and confirm that all direct children are closed.
2. Check the epic acceptance criteria against the integrated result.
3. Run the epic test requirements.
4. Record relevant completion notes.
5. Run `kt pass <epic-id>` if the epic has a Tests section.
6. Run `kt close <epic-id>`.

Do not close an epic only because its child list is empty or because some child tasks are complete.
