# Examples

These examples show how to shape bounded work. Replace paths and goals with real workspace evidence.

## Small Implementation Task

Goal: fix one failing test or add one narrow behavior.

Why it stays bounded: one behavior and one validation slice are in scope.

```bash
boundline start --workspace .
boundline capture --workspace . --goal "Fix the failing email parser test in tests/unit/email_parser.rs"
boundline plan --workspace .
boundline plan --workspace . --confirm
boundline run --workspace .
boundline status --workspace .
```

Success conditions:

- files were changed when implementation ran
- validation passed
- terminal or clear next command
- trace location available

## Refactor Task

Goal: preserve behavior while improving structure.

Why it stays bounded: public behavior stays fixed while structure changes.

```bash
boundline capture --workspace . \
  --goal "Refactor invoice calculation into focused helpers without changing public behavior"
boundline plan --workspace .
boundline inspect --workspace .
```

Good plan evidence includes current tests, affected files, behavior preservation strategy, and verification command.

## Architecture-Guided Change

Goal: change behavior that crosses boundaries.

Why it stays bounded: the brief narrows the boundary-crossing change before execution begins.

```bash
boundline capture --workspace . \
  --goal "Introduce audit events for account lifecycle changes" \
  --brief docs/architecture/account-events.md
boundline plan --workspace .
boundline inspect --workspace .
```

Use `inspect` before confirming the plan. Check that context includes the relevant architecture notes, existing event flow, validation strategy, and risk boundaries.

## Test Or Safety-Net Task

Goal: add coverage before later mutation.

Why it stays bounded: the immediate objective is to lock current behavior before later changes.

```bash
boundline capture --workspace . \
  --goal "Add regression coverage for expired session recovery before changing auth logic"
boundline plan --workspace .
boundline plan --workspace . --confirm
boundline run --workspace .
```

This is useful when current behavior is unclear but needs to be locked before refactor or migration.

## Security-Sensitive Task

Goal: make a security-relevant change with explicit inspection.

Why it stays bounded: inspection happens before execution and the brief supplies the risk boundary.

```bash
boundline capture --workspace . \
  --goal "Replace plaintext API token persistence with hashed token storage" \
  --brief docs/security/token-storage.md
boundline plan --workspace .
boundline inspect --workspace .
```

Before running, check guidance sources, guardian expectations, migration safety, and verification strategy.

## Migration Task

Goal: change schema, storage, or compatibility-sensitive behavior.

Why it stays bounded: migration work is intentionally split into slices.

```bash
boundline capture --workspace . \
  --goal "Plan and implement the first bounded slice of account id migration" \
  --brief docs/migrations/account-id-migration.md
boundline plan --workspace .
boundline inspect --workspace .
```

Split migration work into bounded slices. Do not combine schema design, data migration, API compatibility, and cleanup in one uncontrolled run.

## Canon-Integrated Task

Goal: use governed knowledge or approvals.

Why it stays bounded: governed inputs affect planning and stop semantics, not ownership of runtime control.

```bash
boundline init \
  --workspace . \
  --canon-mode-selection auto-confirm \
  --risk medium \
  --zone engineering \
  --owner platform

boundline capture --workspace . \
  --goal "Implement governed audit logging requirements for onboarding" \
  --brief docs/product/onboarding-audit.md
boundline plan --workspace .
boundline inspect --workspace .
```

Expect Boundline to project Canon compatibility, governed memory, approval state, or stop semantics when those inputs apply.

## High-Risk Governed Task (Authority-Zoned)

Goal: perform a structural change that requires a Delivery Council based on Canon authority semantics.

Why it stays bounded: the council profile and stop semantics are explicit before the boundary is crossed.

```bash
boundline capture --workspace . \
  --goal "Replace the core routing mechanism to support multi-region traffic" \
  --brief docs/architecture/multi-region-routing.md
boundline plan --workspace .
boundline run --workspace .
```

Success conditions:
- Boundline reads Canon `authority-governance-v1` metadata and classifies the change as `red`.
- A **Council Profile** (e.g., `red_five`) is assembled before the boundary is crossed.
- If blocking findings are emitted, the session enters an `adjudication_required` or `hard_stop` state.
- The operator responds to the findings (e.g., `accepted`), which generates explicit remediation work before the stage can proceed.

## Failed Validation Follow-Up

After a failed run:

```bash
boundline status --workspace .
boundline next --workspace .
boundline inspect --workspace .
```

Use the reported next command, failed validation evidence, and checkpoint guidance. Do not continue from chat-only assumptions.
