# kt CLI reference

## Contents

- [Storage and IDs](#storage-and-ids)
- [Create tickets](#create-tickets)
- [Model order and relations](#model-order-and-relations)
- [Inspect work](#inspect-work)
- [Change status and record progress](#change-status-and-record-progress)
- [Edit an existing ticket](#edit-an-existing-ticket)
- [Wait for parallel work](#wait-for-parallel-work)

## Storage and IDs

`kt` stores Markdown tickets with YAML frontmatter in `.ktickets/`. Set `KTICKET_DIR` to use a different directory. Full and unique partial IDs are accepted.

The hierarchy is `epic > task > subtask`. A parent relation groups work. It does not impose execution order.

## Create tickets

```sh
kt create "Title" \
  --type epic \
  --priority 1 \
  --description "Problem, context, intended outcome, and scope." \
  --design "Constraints, decisions, affected areas, and exclusions." \
  --acceptance '- Observable result one
- Observable result two' \
  --tests '- Exact end-to-end verification'
```

Create a child and capture its ID:

```sh
epic_id="<epic-id>"
task_id=$(kt create "Add the validation boundary" \
  --type task \
  --priority 1 \
  --parent "$epic_id" \
  --description "Add validation at the public input boundary. Return the existing structured error form for invalid input." \
  --design "Keep parsing separate from domain validation. Do not change persistence." \
  --acceptance '- Invalid input is rejected before persistence
- Valid input keeps its current behavior' \
  --tests '- Run the focused validation tests
- Run the package test suite')
```

Create flags:

- `-d, --description`: required result and context.
- `--design`: constraints and technical decisions.
- `--acceptance`: observable completion conditions.
- `--tests`: exact verification. A ticket with tests cannot close until `kt pass` is set.
- `-t, --type`: `bug`, `feature`, `task`, `epic`, or `chore`.
- `-p, --priority`: `0` through `4`; `0` is highest.
- `-a, --assignee`: assignee. The default is `git user.name`.
- `--external-ref`: external issue or document ID.
- `--parent`: parent ticket ID.

## Model order and relations

```sh
kt dep add <dependent-id> <prerequisite-id>
kt dep rm <dependent-id> <prerequisite-id>
kt dep tree <ticket-id>
kt dep tree --full <ticket-id>

kt link add <id> <other-id> [other-id...]
kt link rm <id> <other-id>
```

`kt dep add b a` means that `b` cannot become ready until `a` is closed. Use links for related work that has no execution constraint.

## Inspect work

```sh
kt ls
kt ls --status open
kt ls --status in_progress
kt ls --parent <epic-id>
kt show <id> [id...]
kt ready
kt blocked
kt closed --limit 20
kt stats
kt --json query
```

Piped output and `--json` use JSON. Use JSON for robust scripts and detailed filtering.

## Change status and record progress

```sh
kt start <id> [id...]
kt add-note <id> "Decision, result, blocker, or handoff"
kt pass <id> [id...]
kt close <id> [id...]
kt reopen <id> [id...]
```

Run `kt pass` only after the listed tests pass. `kt close` rejects a tested ticket when `tests_passed` is false.

`kt status` accepts an arbitrary value, but standard workflows must use only `open`, `in_progress`, and `closed`.

## Edit an existing ticket

`kt edit <id>` opens `$EDITOR`. Use it only when an interactive editor is suitable. For automated changes, resolve the full ID with `kt show --json <id>`, then use the available file-editing tool on `.ktickets/<full-id>.md`. Preserve the YAML structure and existing notes.

## Wait for parallel work

```sh
kt wait <id>
```

Use this command when another session owns a prerequisite and the current workflow must wait until that ticket closes.
