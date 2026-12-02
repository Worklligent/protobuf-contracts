# Contributing to Protobuf Contracts

## 1. General Rules

- This repository is the centralized source of truth for Protobuf contracts.
- Service teams are responsible for defining and maintaining their contracts.
- Do not introduce service or business logic into this repository.
- Keep package names, service names, and message definitions consistent
  with the approved architecture.

## 2. File Organization

Place `.proto` files under the appropriate package and version directory:

- `proto/worklligent/common/v1/`
- `proto/worklligent/api/v1/`
- `proto/worklligent/statemachine/v1/`

Do not create new package paths or versions without agreement from
the relevant service owners.

## 3. Branch Naming

Use the following convention:

`<type>/<clickup-task-id>-<short-description>`

Examples:

- `feature/CU-123-example-contract`
- `fix/CU-456-correct-message-field`
- `docs/CU-789-update-contract-docs`

## 4. Pull Request Workflow

1. Create a branch from the latest `main`.
2. Make the contract changes related to the ClickUp task.
3. Run `buf lint` locally.
4. Open a Pull Request targeting `main`.
5. Link the related ClickUp task.
6. Obtain approval from the relevant service owner.
7. Resolve review comments and ensure CI passes.
8. Merge only after required reviews and checks are complete.

## 5. Contract Change Requirements

Every contract change must:

- Explain the reason for the change.
- Identify the affected service and consumers.
- Consider backward compatibility.
- Preserve existing field numbers.
- Avoid reusing deleted field numbers or names.
- Include migration or rollout considerations when needed.

For changes that may affect compatibility, coordinate with all
affected service owners before merging.

## 6. Breaking Changes

Breaking-change policy and automated baseline comparison are pending
agreement between the service teams.

Until that policy and baseline are established, reviewers must manually
assess compatibility and document the decision in the Pull Request.

## 7. Validation

Run:

```bash
buf lint
```

GitHub Actions runs the configured validation automatically on
Pull Requests and pushes to `main`.

## 8. Ownership and Reviews

The relevant service team must review changes affecting its contracts.

Shared contract changes must be reviewed by all affected owners.

DevOps maintains CI, repository settings, and validation tooling;
DevOps does not independently approve service API semantics.

## 9. Artifact Generation, Versioning, and Consumption

- **Consuming Java & C# Artifacts:** See [`docs/CONSUMING.md`](./docs/CONSUMING.md).
- **Versioning & Release Process:** See [`docs/RELEASING.md`](./docs/RELEASING.md).

