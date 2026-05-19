# Architecture

Boundline is a bounded delivery runtime designed to orchestrate AI-assisted software work through one explicit session-native control loop. Unlike a generic chat interface, Boundline treats delivery as a sequence of inspectable, governed, and recoverable runtime states.

## System Overview

The architecture is built on four persistent pillars: **session runtime**, **bounded context**, **quality surfaces**, and an optional **Canon governance boundary**.

```mermaid
graph TD
    classDef user fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f;
    classDef core fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#075985;
    classDef logic fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95;
    classDef external fill:#f3f4f6,stroke:#4b5563,stroke-width:2px,color:#1f2937;

    User([Operator / Assistant]):::user --> CLI[Boundline CLI]:::core

    subgraph "Boundline Runtime (Local Workspace)"
        CLI --> SessionRuntime[Session Runtime]:::core
        SessionRuntime --> Session[(.boundline/session.json)]:::core
        SessionRuntime --> Planner[Context Assembly & Planning]:::core
        SessionRuntime --> Executor[Bounded Execution]:::core
        SessionRuntime --> Guidance[Guidance Activation]:::logic
        SessionRuntime --> Guardians[Guardian Evaluation]:::logic
        Executor --> Traces[(.boundline/traces/)]:::core
        Executor --> Checkpoints[(.boundline/checkpoints/)]:::core
    end

    subgraph "External Boundaries"
        SessionRuntime <--> Canon[Canon: Governed Knowledge]:::external
        SessionRuntime <--> Hosts[Assistant Hosts / Provider Routes]:::external
    end
```

## Primary Runtime Model

The primary operator journey is still session-native:

```text
start -> capture -> plan -> run -> status -> next -> inspect
```

Boundline persists that story in workspace-local state under `.boundline/` and keeps traces alongside the same session model. `run`, `status`, `next`, and `inspect` project the same route, follow-through, and evidence story instead of making the operator infer state from shell logs or chat history.

The `0.63.0` follow-through slice extends that same loop with reasoning-profile
explanation disclosure, human-facing inspect closures, delight usefulness
signals, and explicit host support modes. None of those surfaces create a
parallel runtime.

## Core Components

### 1. Session Runtime

The session runtime owns lifecycle transitions, current goal state, next-action projection, and recovery posture. It is the authoritative control plane for the active workspace slice.

### 2. Context Assembly And Planning

Planning is evidence-driven rather than chat-driven. Boundline assembles a bounded context pack from authored goals, optional briefs, workspace evidence, recent traces, and reusable Canon artifacts when they are compatible.

### 3. Bounded Execution

Execution stays inside explicit boundaries. Boundline performs reads, edits, validation, and follow-through as bounded actions and can create checkpoints before mutating the filesystem.

### 4. Guidance And Guardians

Guidance shapes work before and during action. Guardians evaluate the result after action or at quality boundaries and emit structured findings rather than free-form narrative.

### 5. Traces And Checkpoints

Traces preserve why a path was selected, what ran, what was skipped, what failed, and what should happen next. Checkpoints provide an explicit rewind surface when mutating work must be rolled back.

### 6. Canon Boundary

Canon is an external governed-knowledge system, not Boundline's orchestrator. The current Boundline `0.63.0` line documents Canon `0.59.0` support for `canon governance start|refresh|capabilities --json` `v1`.

## Implemented Algorithm Families

Boundline currently ships two runtime-owned algorithm families:

- review-council assembly, independence guarding, vote resolution, and bounded adjudication projection
- reasoning-profile activation, independence assessment, bounded profile outcomes, and confidence handoff

The concrete reasoning algorithms implemented in the current product line are:

- `bounded_self_consistency`
- `independent_pair_review`
- `heterogeneous_security_review`
- `bounded_reflexion`
- debate as bounded substrate rather than a standalone shipped profile
- adjudication as a shared primitive rather than a standalone shipped profile

## Used Technologies

- **Runtime:** Rust CLI and Rust workspace crates
- **State Surfaces:** workspace-local `.boundline/session.json`, `.boundline/config.toml`, `.boundline/traces/`, and optional `.boundline/checkpoints/`
- **Structured Storage:** Rust-native serialization and local data surfaces; SQLite-backed retrieval surfaces may be enabled where the runtime supports them
- **Governance Boundary:** Canon `0.59.0` machine-facing adapter surface
- **Host Integrations:** assistant hosts and provider routes are external integrations, not embedded Node or Python sub-runtimes inside Boundline

## Data Flow: The Observe-Decide-Act-Verify Loop

1. **Observe:** Boundline assembles a bounded context pack from workspace evidence, authored input, traces, and compatible Canon artifacts.
2. **Decide:** The runtime plans the next bounded action and resolves whether governance, review-council, or reasoning-profile behavior is required.
3. **Act:** The executor performs the action and persists session plus trace updates.
4. **Verify:** Guardians, validation commands, and any required council or reasoning follow-through determine whether the session may continue, degrade, or stop.
