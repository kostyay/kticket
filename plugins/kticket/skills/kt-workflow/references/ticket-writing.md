# Write effective kt tickets

## Contents

- [Epic template](#epic-template)
- [Task template](#task-template)
- [Decomposition example](#decomposition-example)
- [Final quality check](#final-quality-check)

## Epic template

### Title

Name one outcome. Prefer “Enable…”, “Support…”, “Replace…”, or “Remove…”.

### Description

Include:

- The current problem and its effect.
- The intended user-visible or system-visible result.
- The included scope.
- The excluded scope.
- Important terms from the project domain.

### Design

Include:

- Confirmed decisions and constraints.
- Affected components and integration boundaries.
- Compatibility, migration, security, or performance requirements.
- The required rollout or failure behavior.
- Open decisions only when they block decomposition. Resolve them before implementation.

### Acceptance criteria

Describe the integrated result. Use observable statements such as:

- A user can complete the primary flow from the public interface.
- Invalid input returns the specified error and does not change stored state.
- Existing supported behavior remains compatible.
- Operators can identify and recover from a failed operation.

Do not use “works correctly”, “handle edge cases”, or “add tests”. These phrases do not define a pass condition.

### Tests

List end-to-end checks, integration checks, and required repository commands. Name important failure paths.

## Task template

### Title

Use an action and a concrete object. Example: `Reject invalid ticket priorities at creation`.

### Description

State:

- What must change.
- Why this task exists in the epic.
- Inputs, outputs, and error behavior.
- Information that a fresh agent cannot infer from the title.

### Design

State:

- Expected files, packages, or boundaries when known.
- Interfaces that must remain stable.
- Confirmed implementation constraints.
- Explicit non-goals.

Do not prescribe internal code structure when the repository does not require it.

### Acceptance criteria

Use a small set of specific conditions. Each condition must be independently verifiable. Cover the main behavior and important failure behavior.

### Tests

Give exact commands when known. Also state the behaviors that tests must prove. Do not only say “add unit tests”.

## Decomposition example

For an epic named `Support ticket export`, a useful decomposition can be:

1. Define the stable export schema and serializer.
2. Add filtering and deterministic ordering to the export service.
3. Add the CLI command and output handling.
4. Add end-to-end tests and user documentation.

Add dependencies only where the implementation requires them. For example, the CLI can depend on the serializer, while documentation can run in parallel after the public command shape is known.

Avoid vague tasks such as:

- `Implement export backend`
- `Handle edge cases`
- `Write tests`
- `Finish integration`

These titles hide the result, scope, and proof of completion.

## Final quality check

Before creation, answer these questions:

1. Can a fresh agent explain why the ticket exists?
2. Can it identify the exact result without the planning chat?
3. Can it determine what is out of scope?
4. Can it prove completion with the stated criteria and tests?
5. Can it complete the task without waiting for an undocumented decision?
6. Is the dependency relation necessary and directed correctly?

Refine or split the ticket if any answer is no.
