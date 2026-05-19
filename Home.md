# Boundline Wiki

> [!TIP]
> This wiki is aligned with **Boundline 0.63.0**. For older versions, refer to the repository tags.

![Boundline - Bounded Delivery Runtime](https://github.com/apply-the/boundline/blob/main/docs/images/boundline-banner.jpg)

Boundline is a bounded delivery runtime for AI-assisted software work. It helps an operator move from an idea or problem statement to planned, executed, reviewed, verified, and inspectable work without treating an AI chat transcript as the source of truth.

Use this wiki as the complete operator documentation surface. The repository README remains the fast entry point; the wiki explains the daily workflows, operating model, configuration, integrations, traces, recovery, and Canon boundary in a navigable form.

## What Boundline Solves

AI can generate code quickly. Boundline focuses on the parts that still need disciplined runtime control:

- declaring what work is in scope
- assembling credible context
- planning bounded actions
- running work through an explicit session
- activating relevant guidance and guardians
- preserving evidence, traces, findings, and next actions
- stopping when context, approval, validation, governance, or risk is not ready

The core operator loop is:

```text
start -> capture -> plan -> run -> status -> next -> inspect
```

The `0.63.0` follow-through slice carries reasoning-profile-aware explanation
disclosure, human-facing inspect closures, delight usefulness signals, and
explicit assistant host support modes through that same runtime loop instead of
spawning a second reporting surface.

For failed or blocked work, use recovery and checkpoint guidance from the runtime instead of guessing from chat history.

## Boundline And Canon

Boundline is designed to work alongside [Canon](https://github.com/apply-the/canon), a governed knowledge companion. Boundline manages execution and orchestration; Canon governs packets, approvals, and governed knowledge when a delivery path explicitly crosses a governance boundary.

Boundline and Canon are complementary:

```mermaid
graph TD
    classDef governance fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#075985;
    classDef execution fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b;
    classDef user fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f;
    classDef memory fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#7f1d1d;

    User((User/Agent)):::user -->|Authored Input| Canon[Canon: Governed Knowledge]:::governance
    Canon -->|Governed Packets| Memory[(Project Memory)]:::memory
    Memory -->|Reusable Knowledge| Boundline[Boundline: Runtime Delivery]:::execution
    Boundline -->|Execution & Guidance| Delivery(Software Delivery):::execution

    subgraph Governance Zone
        Canon
        Memory
    end

    subgraph Execution Zone
        Boundline
        Delivery
    end
```

- **Canon** governs meaning: packets, evidence, approvals, lineage, project memory, and semantic authority.
- **Boundline** governs delivery execution: runtime behavior, orchestration, bounded planning and execution, guidance activation, guardian checks, review-council follow-through, reasoning-profile activation, and delivery progression.
- **Boundline** remains the local runtime. **Canon** remains the governed companion at explicit boundaries.

Read more in [[Canon Integration|Canon-Integration]].

## Main Concepts

- [[Ubiquitous Language|Ubiquitous-Language]]: the shared vocabulary and ontology of the system.
- **Bounded session**: the active delivery container for a declared goal, evidence, state, plan, traces, and next action.
- **Runtime state**: workspace-local state under `.boundline/`, especially `.boundline/session.json`.
- **Context pack**: the bounded set of files, briefs, traces, validation output, Canon project memory, and other evidence that makes a plan credible.
- **Expert pack**: reusable expertise for a stack, language, domain, or review role.
- **Guidance**: rules and practices applied before or during work.
- **Guardian**: validation logic that emits structured findings after action or at quality boundaries.
- **Review council**: a bounded governance review assembly used at authority-sensitive boundaries.
- **Reasoning profile**: a bounded runtime challenge such as `bounded_self_consistency`, `independent_pair_review`, `heterogeneous_security_review`, or `bounded_reflexion` when policy or posture requires stronger challenge.
- **Inspect closure**: a human-facing `inspect_context`, `inspect_council`, or `inspect_timeline` view projected from authoritative trace state.
- **Delight feedback signal**: a lightweight session-scoped usefulness measure such as time to first useful answer or next-action acceptance rate.
- **Trace**: inspectable record of what Boundline decided, ran, checked, skipped, blocked, or recommended.

Read more in [[Core Concepts|Core-Concepts]].

## Wiki Map

- [[Home]]
- [[Quick Start|Quick-Start]]
- [[Frequently Asked Questions|FAQ]]
- [[Ubiquitous Language|Ubiquitous-Language]]
- [[Architecture And Decisions|Architecture-And-Decisions]]
- [[Getting Started|Getting-Started]]
- [[Installation And Setup|Installation-And-Setup]]
- [[Assistant Integrations|Assistant-Integrations]]
- [[Core Concepts|Core-Concepts]]
- [[Daily Operating Guide|Daily-Operating-Guide]]
- [[Project-Scale Delivery|Project-Scale-Delivery]]
- [[Guidance And Guardians|Guidance-And-Guardians]]
- [[Expert Packs|Expert-Packs]]
- [[Traces And Inspectability|Traces-And-Inspectability]]
- [[Canon Integration|Canon-Integration]]
- [[Configuration Reference|Configuration-Reference]]
- [[Examples]]
- [[Troubleshooting]]
- [[Reference]]

## Source Documents

The wiki is an operator surface. The repository remains the versioned technical source:

- [README](https://github.com/apply-the/boundline/blob/main/README.md)
- [Getting Started](https://github.com/apply-the/boundline/blob/main/docs/getting-started.md)
- [Advanced Architecture](https://github.com/apply-the/boundline/blob/main/docs/architecture.md)
- [Delivery Pilot Model](https://github.com/apply-the/boundline/blob/main/docs/delivery-model.md)
- [Configuration](https://github.com/apply-the/boundline/blob/main/docs/configuration.md)
