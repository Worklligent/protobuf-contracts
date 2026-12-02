# Worklligent Protobuf Contracts

Centralized repository for Worklligent gRPC and Protobuf service contracts.

This repository is the single source of truth for shared Protobuf definitions
used by Worklligent Java and C# services and clients.

## Repository Structure

```text
protobuf-contracts/
├── api/v1/              # Client & worker gRPC contracts (Gateway)
├── common/v1/           # Shared messages, commands, history events, errors
├── statemachine/v1/     # Gateway <-> SME & TQ <-> SME gRPC contracts
├── taskqueue/v1/        # Gateway <-> TQ & SME <-> TQ gRPC contracts
├── packaging/
│   ├── java/pom.xml     # Maven packaging for io.worklligent:protobuf-contracts
│   └── csharp/          # NuGet packaging for Worklligent.Protobuf.Contracts
├── docs/
│   ├── CONSUMING.md     # How Java and C# teams consume published artifacts
│   └── RELEASING.md     # Versioning policy and automated release process
├── buf.yaml             # Buf lint and breaking-change rules
└── buf.gen.yaml         # Pinned Buf managed-mode code generation config
```

## Documentation

- **Contract Contribution Guidelines:** [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- **Consuming Java & C# Artifacts:** [`docs/CONSUMING.md`](./docs/CONSUMING.md)
- **Versioning & Releasing Artifacts:** [`docs/RELEASING.md`](./docs/RELEASING.md)

## Quick Local Validation

```bash
buf lint
buf build
buf generate
```
