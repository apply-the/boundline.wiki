# Canon Integration

Boundline is Canon-aware but not Canon-dependent. Most local delivery sessions can run without Canon. When Canon-governed knowledge exists, Boundline can consume it as authoritative external evidence while keeping runtime orchestration in Boundline.

## Boundary Architecture

```mermaid
graph LR
    subgraph "Boundline (Runtime Orchestration)"
        B_Session[Session State]
        B_Plan[Execution & Planning]
        B_Guardians[Guardians & Guidance]
    end

    subgraph "Canon (Governed Knowledge)"
        C_Memory[Project Memory]
        C_Lineage[Lineage & Evidence]
        C_Auth[Approvals & Authority]
    end

    C_Memory -.->|Consumes| B_Plan
    C_Auth -.->|Stops/Gate| B_Session
    B_Guardians -.->|Evidence| C_Lineage
```

## Boundary

Boundline owns:

- runtime orchestration
- bounded planning
- execution progression
- validation and guardian activation
- session state
- traces and inspection
- recovery and checkpoint projection
- assistant command surfaces over the runtime

Canon owns:

- governed packets
- approvals
- evidence
- lineage
- project memory
- governed standards
- authority semantics
- producer-side governance facts

Canon is not the orchestrator. Boundline is not the governed knowledge system.

## What Boundline Consumes From Canon

When configured and compatible, Boundline can consume:

- project memory
- governed standards
- packet metadata
- evidence references
- approval state
- lineage and provenance
- authority-governance sidecar metadata
- compatibility status for governed artifacts

Boundline applies runtime policy to those inputs. It may continue, warn, stop, or fail closed depending on compatibility and authority posture.

## Project Memory

Canon-promoted project memory can help Boundline plan from durable knowledge instead of ad hoc chat context. Boundline should preserve producer attribution and source refs when projecting this memory.

Default repo-visible locations may include:

```text
docs/project/
docs/evidence/
```

Repositories can override knowledge roots through configuration when supported.

## Governed Standards

Canon-governed standards can shape guidance and guardian behavior when they are compatible with the active Boundline release and governance posture.

Use this for standards that require approval, lineage, or governed authority. Use workspace overrides for local conventions that do not need governance.

## Approvals And Stop Semantics

Boundline should stop rather than guessing when Canon reports:

- missing required approval
- blocked governance
- unsupported contract line
- missing required source artifacts
- incompatible authority metadata
- hard-stop semantics

**Authority-Zoned Councils (0.56.0+)**
Boundline now consumes Canon `authority-governance-v1` metadata to resolve an explicit governance posture before crossing an acceptance boundary.
- **Semantic Authority:** Canon provides the `authority_zone`, `change_class`, `intended_persona`, `approval_state`, and `risk`.
- **Runtime Resolution:** Boundline uses this semantic data to compute an effective control class (`green`, `yellow`, `red`, `restricted`) and assigns a bounded council profile (e.g., `yellow_pair` or `red_five`).
- **Fail-Closed:** If the Canon contract line is unsupported or required authority fields are missing, Boundline will stop explicitly (`hard_stop`) rather than silently downgrading to an ungoverned path.

These stops are part of the product model, not failures to be worked around.

## Canon-Default Setup

When governed delivery is expected:

```bash
boundline init \
  --workspace . \
  --canon-mode-selection auto-confirm \
  --risk medium \
  --zone engineering \
  --owner platform
```

Mode selection values:

- `manual`: operator must choose the Canon mode
- `auto-confirm`: Boundline can infer and ask before proceeding
- `auto`: Boundline can proceed when confidence is high enough

## What Boundline Does Not Own

Boundline does not invent Canon approvals, rewrite governed lineage, or treat local chat claims as governed knowledge. It consumes compatible Canon outputs and projects how those outputs affect the runtime.

## Related Pages

- [Configuration Reference](Configuration-Reference)
- [Guidance And Guardians](Guidance-And-Guardians)
- [Traces And Inspectability](Traces-And-Inspectability)
