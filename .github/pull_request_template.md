## Pull Request Summary

Describe the contract change and the reason behind it.

## Work Package

**Work Package ID:** `WL-...`

**Related ClickUp Task:** [CU-...](ClickUp task URL)

## Contract Changes

**Affected Packages / Files:**
- 

**Affected Services / Consumers:**
- [ ] State Machine Engine
- [ ] Task Queue
- [ ] Gateway
- [ ] Java SDK
- [ ] BFF
- [ ] UI
- [ ] Other: 

**Change Type:**
- [ ] New messages, fields, or RPCs
- [ ] Modified existing messages or fields
- [ ] Modified enums
- [ ] Removed or deprecated definitions
- [ ] Breaking change
- [ ] Documentation only

## Compatibility & Impact

- [ ] Existing field numbers and types are preserved.
- [ ] Removed field numbers and names are reserved and never reused.
- [ ] Enum values and default-value behavior remain compatible.
- [ ] All affected consumers have been identified.
- [ ] Breaking changes and migration requirements are documented.
- [ ] Required Contract Amendment approval has been obtained.

**Breaking Change Details:** 

**Migration / Coordination Notes:**

## Validation

- [ ] `buf lint` passes.
- [ ] `buf build` passes.
- [ ] `buf breaking` checked against the approved baseline, if applicable.
- [ ] Contract definitions and imports are consistent.
- [ ] Documentation updated, if necessary.

## Checklist

- [ ] Added the `contract-change` label.
- [ ] Linked the related Contract Amendment task from `Planning & Decisions`.
- [ ] Requested reviews from affected teams.
- [ ] Branch follows `<type>/CU-<clickup-task-id>-<short-description>`.
- [ ] PR title follows `[WL-<work-package-id>] <short description>`.
- [ ] Commit messages follow Conventional Commits.
- [ ] Changes are limited to the scope of the related ClickUp task.