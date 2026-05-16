# Architecture

Boundline is a **bounded cognitive runtime** designed to orchestrate AI-assisted software delivery. Unlike a generic chat interface, Boundline treats the delivery process as a series of governed, verifiable, and recoverable stages.

## System Overview

The architecture is built on three pillars: **Orchestration**, **Context**, and **Governance**.

```mermaid
graph TD
    User([Operator / Assistant]) --> CLI[Boundline CLI]
    
    subgraph "Boundline Runtime (Local Workspace)"
        CLI --> Core[Orchestration Core]
        Core --> Session[(.boundline/session.json)]
        Core --> Planner[Dynamic Planner]
        Core --> Executor[Bounded Executor]
        
        Planner --> ContextPack[Context Assembly]
        Executor --> Traces[(.boundline/traces/)]
        Executor --> Checkpoints[(.boundline/checkpoints/)]
    end

    subgraph "Expertise & Logic"
        Packs[Expert Packs] --> Core
        Guidance[Guidance - Rules] --> Core
        Guardians[Guardians - Checks] --> Core
    end

    subgraph "External Systems"
        Core <--> Canon[Canon: Governance & Memory]
        Core <--> LLM[LLM Providers / Adapters]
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

### Current Phase (0.56.0): Authority & Governance
The current focus is on **Authority-Zoned Delivery**. Boundline now consumes `authority-governance-v1` metadata from Canon to enforce "fail-closed" policies when governance requirements (like approvals or contract lines) are not met.

### Upcoming Architecture Enhancements

```mermaid
graph LR
    subgraph "Future Roadmap"
        S3[S3: Delivery Councils]
        S4[S4: Adaptive Governance]
        S5[S5: Context Intelligence]
        S6[S6: Multi-Agent Reasoning]
    end

    S3 -->|Personas & Roles| S6
    S4 -->|Control Graduation| S3
    S5 -->|Graph/Semantic Memory| S4
```

#### S3: Authority-Zoned Delivery Councils
Expansion of the review system into **Personas** and **Councils**. Different agents will take on specific roles (e.g., Security Reviewer, Architect) with distinct authority levels to approve or block a session.

#### S4: Control Graduation & Adaptive Governance
The system will dynamically adjust its "strictness" based on the risk profile of the task. High-risk changes will trigger more Guardians and require higher authority approvals.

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
