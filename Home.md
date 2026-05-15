# Boundline

![Boundline - Cognitive Delivery Runtime](https://github.com/apply-the/boundline/blob/main/docs/images/boundline-banner.jpg)

**Boundline is a bounded cognitive runtime for AI-assisted software delivery.**

It helps teams plan, execute, review, verify, trace, and inspect engineering work through explainable orchestration, governance-aware controls, expert packs, guidance, guardian checks, and runtime evidence.

## What Boundline Is

Boundline is the runtime layer for AI-assisted delivery.

It owns:

- bounded delivery sessions
- planning and execution loops
- runtime state
- traces and inspection
- expert pack composition
- guidance and guardian activation
- review and verification orchestration
- governance-aware delivery behavior

Boundline is not just a prompt collection or assistant pack. It is designed to make AI-assisted engineering work bounded, inspectable, recoverable, and explainable.

## Core Idea

AI makes software generation cheaper. Boundline exists because judgment, review, coordination, and system coherence remain scarce.

Boundline helps answer:

- What are we trying to do?
- What context matters?
- What guidance applies?
- What should be checked?
- What evidence exists?
- What changed?
- Why did the runtime choose this path?
- Is it safe to continue?

## Relationship With Canon

Boundline and Canon are complementary.

- **Canon** governs meaning, packets, evidence, approvals, lineage, and project memory.
- **Boundline** governs runtime behavior, orchestration, execution, inspection, guidance activation, guardian checks, and delivery progression.

Canon defines what is governed knowledge.

Boundline uses that knowledge during delivery.

## Main Concepts

### Bounded Sessions

A Boundline session keeps work inside a declared goal, context, and delivery boundary.

### Context Packs

Context Packs assemble the relevant files, artifacts, guidance, expert roles, and evidence for a delivery step.

### Expert Packs

Expert Packs provide reusable expertise for languages, frameworks, domains, review roles, and engineering practices.

### Guidance

Guidance shapes work before action. It may include language practices, framework rules, architecture patterns, testing strategy, security expectations, or domain conventions.

### Guardians

Guardians validate work after action. They emit structured findings about violations, risks, missing evidence, or design concerns.

### Traces

Traces preserve what Boundline decided, executed, checked, skipped, warned about, and why.

## Typical Flow

    start
    → capture
    → plan
    → run
    → verify
    → inspect
    → next

For larger work, Boundline should progress through bounded sessions rather than attempting to complete an entire project in one uncontrolled run.

## Assistant Surfaces

Boundline can be used from:

- CLI
- Codex
- Claude
- GitHub Copilot
- Cursor
- other assistant hosts through generated packages

The assistant surface should remain compact and focused. Boundline commands should expose useful cognitive affordances, not a noisy command palette.

## Useful Commands

Common command families:

    boundline init
    boundline start
    boundline capture
    boundline plan
    boundline run
    boundline status
    boundline next
    boundline inspect
    boundline recover

Assistant commands may expose equivalent slash commands depending on the host.

## Governance-Aware Runtime

Boundline can operate with or without Canon.

When Canon-governed knowledge exists, Boundline can consume it as the highest external governed authority.

When Canon is absent, Boundline can still operate using:

- workspace overrides
- shared expert packs
- built-in guidance
- deterministic tools
- runtime evidence

## Where To Start

1. Read the repository README.
2. Run `boundline init`.
3. Configure assistant packages if needed.
4. Create or install expert packs.
5. Run a bounded delivery session.
6. Inspect traces and findings.

## Recommended Wiki Pages

- Getting Started
- Core Concepts
- Bounded Sessions
- Expert Packs
- Guidance And Guardians
- Runtime Traces
- Assistant Integrations
- Canon Integration
- Configuration
- Troubleshooting
