# Canon Integration

Boundline is Canon-aware but not Canon-dependent. Most local delivery sessions can run without Canon. When Canon-governed knowledge exists, Boundline can consume it as authoritative external evidence while keeping runtime orchestration in Boundline.

The current Boundline `0.63.0` line documents Canon `0.59.0` support for the machine-facing `canon governance start|refresh|capabilities --json` `v1` surface.

## Boundary Architecture

```mermaid
graph LR
    classDef governance fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#075985;
    classDef execution fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b;
    classDef memory fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#7f1d1d;

    subgraph "Boundline (Runtime Orchestration)"
        B_Session[Session State]:::execution
        B_Plan[Execution & Planning]:::execution
        B_Guardians[Guardians & Guidance]:::execution
    end

    subgraph "Canon (Governed Knowledge)"
        C_Memory[Project Memory]:::memory
        C_Lineage[Lineage & Evidence]:::governance
        C_Auth[Approvals & Authority]:::governance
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
- review-council and reasoning-profile follow-through when local policy or Canon posture requires stronger challenge
- assistant command surfaces over the runtime
- reasoning-profile explanation disclosure, inspect closures, and delight usefulness signals projected from runtime state

Canon owns:

- governed packets
- approvals
- evidence
- lineage
- **Project Memory** (long-term semantic authority)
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

Canon-promoted project memory can be reused as bounded planning context inside the normal session-native path. Boundline still treats Canon as the producer of those facts and preserves source attribution instead of flattening Canon and Boundline evidence together.

Boundline surfaces project-memory compatibility explicitly as `compatible`, `warning`, or `unsupported` rather than silently assuming that every Canon artifact is reusable.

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

**Authority-Zoned Councils & Adaptive Governance (0.62.0+)**
Boundline consumes Canon governance semantics to resolve an explicit governance posture before crossing an acceptance boundary.
- **Semantic Authority:** Canon provides the required `authority-governance-v1` metadata (`authority_zone`, `change_class`, `intended_persona`, `approval_state`, and `risk`).
- **Adaptive Companion (Optional):** Canon can optionally supply `adaptive-governance-v1` metadata as additive semantic input. Boundline uses this alongside local evidence to compute confidence, trust, and degradation logic locally.
- **Runtime Resolution:** Boundline uses semantic data to compute an effective control class (`green`, `yellow`, `red`, `restricted`), assigns a bounded council profile, and determines the runtime governance state (`advisory`, `catch`, `rule`, `hook`).
- **Fail-Closed:** If the required Canon contract line (`authority-governance-v1`) is unsupported or missing, Boundline will stop explicitly (`hard_stop`) rather than silently downgrading to an ungoverned path.

These stops and adaptive graduations are part of the product model, not failures to be worked around.
The same rule applies to the new S7.1 follow-through surfaces: assistants should preserve Canon-backed or Canon-missing wording exactly instead of smoothing it into generic explanations.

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
