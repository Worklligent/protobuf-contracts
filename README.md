# Worklligent Protobuf Contracts

This repository is the centralized source of truth for Worklligent
Protocol Buffers (Protobuf) service contracts.

It contains shared `.proto` definitions consumed by services and SDKs
across the Worklligent project.

## Repository Structure

```text
proto/
└── worklligent/
    ├── common/
    │   └── v1/
    ├── api/
    │   └── v1/
    └── statemachine/
        └── v1/
```

- `common/v1`: Shared message types and common definitions.
- `api/v1`: Public-facing API and worker-related contracts.
- `statemachine/v1`: State Machine Engine-related contracts.

The structure is provisional and must be aligned with the
approved service and package definitions.

## Validation

Buf is used to validate Protobuf contracts.

Run locally:

```bash
buf lint
```

GitHub Actions runs validation on pushes and pull requests targeting
the `main` branch.

Breaking-change validation will be enabled once the initial contract
baseline and compatibility policy have been agreed upon.

## Ownership

Service teams own the design and correctness of their respective
service contracts.

Changes must be reviewed by the relevant service owners before merging.

DevOps maintains repository configuration and automated validation.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution rules.
