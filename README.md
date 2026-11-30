# Worklligent Protobuf Contracts

Centralized repository for Worklligent gRPC and Protobuf service contracts.

This repository is the single source of truth for shared Protobuf definitions
used by Worklligent services and clients.

## Repository Structure

```text
── api
│   └── v1
│       ├── poll_messages.proto
│       ├── task_report_messages.proto
│       ├── worker_service.proto
│       ├── workflow_messages.proto
│       └── workflow_service.proto
├── common
│   └── v1
│       ├── command.proto
│       ├── common.proto
│       ├── errors.proto
│       └── history.proto
├── statemachine
│   └── v1
│       ├── state_machine_service.proto
│       └── task_claim_service.proto
└── taskqueue
    └── v1
        ├── task_queue_service.proto
        └── task_scheduling_service.proto
├── CONTRIBUTING.md
├── README.md
├── buf.yaml
