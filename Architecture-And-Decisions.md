# Architecture

Boundline is a **bounded cognitive runtime** designed to orchestrate AI-assisted software delivery. Unlike a generic chat interface, Boundline treats the delivery process as a series of governed, verifiable, and recoverable stages.

## System Overview

The architecture is built on three pillars: **Orchestration**, **Context**, and **Governance**.

```mermaid
graph TD
    classDef user fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f;
    classDef core fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#075985;
    classDef logic fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95;
    classDef external fill:#f3f4f6,stroke:#4b5563,stroke-width:2px,color:#1f2937;

    User([Operator / Assistant]):::user --> CLI[Boundline CLI]:::core
    
    subgraph "Boundline Runtime (Local Workspace)"
        CLI --> Core[Orchestration Core]:::core
        Core --> Session[(.boundline/session.json)]:::core
        Core --> Planner[Dynamic Planner]:::core
        Core --> Executor[Bounded Executor]:::core
        
        Planner --> ContextPack[Context Assembly]:::core
        Executor --> Traces[(.boundline/traces/)]:::core
        Executor --> Checkpoints[(.boundline/checkpoints/)]:::core
    end

    subgraph "Expertise & Logic"
        Packs[Expert Packs]:::logic --> Core
        Guidance[Guidance - Rules]:::logic --> Core
        Guardians[Guardians - Checks]:::logic --> Core
    end

    subgraph "External Systems"
        Core <--> Canon[Canon: Governance & Memory]:::external
        Core <--> LLM[LLM Providers / Adapters]:::external
    end
```

## Core Components

### 1. Orchestration Core
The brain of the system. It manages the session lifecycle, selects the appropriate "Expert Packs," and ensures that every action is recorded in a **Trace**. It is responsible for the transition between states (e.g., from `plan` to `run`).

### 2. Dynamic Planner
Instead of a static list of steps, the Planner uses **Evidence-Driven Planning**. It analyzes the current goal, available files, and previous findings to propose a confirmed plan. 

### 3. Bounded Executor
Executes actions (read, search, modify, test, ask, replan) within a safe boundary. It creates **Checkpoints** before mutating the filesystem, allowing for reliable rollbacks.

### 4. Guidance & Guardians
*   **Guidance:** Injects engineering principles into the planning phase.
*   **Guardians:** Automated quality gates that run after execution to emit structured **Findings**.

---

## Roadmap & Future Evolution

Boundline is evolving from a single-agent orchestrator to a **multi-agent delivery system**.

### Current Phase (0.57.0): Authority & Adaptive Governance
The current focus is on **Authority-Zoned Delivery** and **Adaptive Governance**. Boundline consumes `authority-governance-v1` metadata from Canon to enforce policies when governance requirements are met. With 0.57.0, it introduces **Control Graduation**: governance starts in `advisory` mode for new workspaces and dynamically graduates to stronger enforcement (`catch`, `rule`, `hook`) based on runtime confidence, trust, and evidence, preventing immediate hard-stops on day one.

### Upcoming Architecture Enhancements

```mermaid
graph LR
    classDef roadmap fill:#fff1f2,stroke:#e11d48,stroke-width:2px,color:#881337;

    subgraph "Future Roadmap"
        S5[S5: Context Intelligence]:::roadmap
        S6[S6: Multi-Agent Reasoning]:::roadmap
    end

    S5 -->|Graph/Semantic Memory| S6
```

#### S5: Advanced Context Intelligence
Moving beyond simple file-based context to **Semantic Retrieval** and **Graph-based Project Memory**. This will allow Boundline to "understand" deep code dependencies across large repositories.

#### S6: Multi-Agent Reasoning Profiles
Introduction of specialized reasoning profiles that allow multiple agents to collaborate on a single plan, simulating a "team" environment for complex software delivery.

---

## Data Flow: The "Observe-Decide-Act-Verify" Loop

1.  **Observe:** Boundline assembles a **Context Pack** (files, traces, Canon memory).
2.  **Decide:** The Planner selects a **Next Action** based on guidance and evidence.
3.  **Act:** The Executor performs the action and records a **Trace**.
4.  **Verify:** **Guardians** check the result and emit **Findings**. If findings are "Blockers," the loop returns to "Decide" for a recovery plan.
