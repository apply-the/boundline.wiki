# Canon Integration

Boundline is Canon-aware but not Canon-dependent. Most local delivery sessions
can run without Canon. When a route explicitly crosses a governance boundary,
Boundline consumes Canon outputs while keeping orchestration in Boundline.

The current Boundline `0.64.0` line documents Canon `0.61.0` support for the
machine-facing `canon governance start|refresh|capabilities --json` `v1`
surface.

## Boundary

Boundline owns:

- runtime orchestration
- bounded planning and execution
- validation and follow-through
- session state, traces, inspection, and recovery
- assistant-facing runtime commands

Canon owns:

- governed packets
- approvals
- evidence and lineage
- governed project memory
- governed standards and authority semantics

Canon is not the orchestrator. Boundline is not the governed knowledge system.

## What Boundline Consumes From Canon

When configured and compatible, Boundline can consume:

- project memory
- governed standards
- packet metadata
- evidence references
- approval state
- lineage and provenance

Boundline applies runtime policy to those inputs. It may continue, warn, or
stop explicitly depending on compatibility and authority posture.

## How Operators See The Boundary

The boundary stays explicit in normal operator commands:

- `boundline doctor --install` reports the documented Canon compatibility target
- `boundline init ... --canon-mode-selection ...` keeps Canon setup explicit
- `boundline probe` can report whether the workspace still needs bootstrap or
  repair before governed work is credible
- `status`, `next`, and `inspect` surface compatibility, blocked governance,
  and Canon-attributed follow-through instead of hiding them

## Project Memory

Canon-promoted project memory can be reused as bounded planning context inside
the normal session-native path. Boundline preserves source attribution instead
of flattening Canon and Boundline evidence together.

Boundline surfaces project-memory compatibility explicitly as `compatible`,
`warning`, or `unsupported`.

The default repo-visible inputs for that path live under `docs/project/`.
Durable feature outputs should be promoted under `docs/evidence/`, while raw
runtime artifacts stay in `.boundline/` and `.canon/`. See
[[Project Memory Structure|Project-Memory-Structure]].

## Approvals And Stop Semantics

Boundline should stop rather than guess when Canon reports:

- missing required approval
- blocked governance
- unsupported contract line
- missing required source artifacts
- incompatible authority metadata

These stops are part of the product model, not failures to be worked around.

## Canon-Default Setup

When governed delivery is expected:

```bash
boundline init \
  --assistant codex \
  --canon-mode-selection auto-confirm \
  --risk medium \
  --zone engineering \
  --owner platform
```

If the Canon surface is unavailable or incompatible, install diagnostics and
init keep that boundary explicit instead of silently downgrading to a different
governed path.

## Related Pages

- [[Configuration Reference|Configuration-Reference]]
- [[Daily Operating Guide|Daily-Operating-Guide]]
- [[Traces And Inspectability|Traces-And-Inspectability]]