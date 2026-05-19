# Daily Operating Guide

Use this page while operating the primary session-native Boundline loop.

## The Standard Loop

```text
start -> capture -> plan -> confirm -> run -> status -> next -> inspect
```

## Start

Open a session in the target workspace:

```bash
boundline start --workspace .
```

Use this when beginning a new bounded goal or resetting the active local session boundary.

## Capture

Record the goal:

```bash
boundline capture --workspace . --goal "Add email validation to customer import"
```

Add briefs when the goal needs authored context:

```bash
boundline capture --workspace . \
  --goal "Shape onboarding audit logging requirements" \
  --brief docs/product-brief.md \
  --brief docs/security-notes.md
```

Good captures name the intended behavior, relevant area, and success condition.

## Plan

Ask Boundline to draft the plan:

```bash
boundline plan --workspace .
```

Read:

- context summary
- context credibility
- primary inputs
- planning rationale
- verification strategy
- stop or clarification requirements

Confirm only after the plan is credible:

```bash
boundline plan --workspace . --confirm
```

## Run

Execute the next bounded action:

```bash
boundline run --workspace .
```

For a direct fast path:

```bash
boundline run --workspace . --goal "Fix the failing add test"
```

Use `--compatibility` only when you intentionally want the manifest-backed compatibility path.

## Status

Check current state:

```bash
boundline status --workspace .
```

Use JSON for assistant or automation interpretation:

```bash
boundline status --workspace . --json
```

Read `next_command`, failed or blocked states, validation state, checkpoint refs, and guardian summaries literally.
When present, also preserve `reasoning_profile_id`, `reasoning_selection_reason`, `reasoning_contribution`, `reasoning_fallback_disclosure`, `time_to_first_useful_answer_ms`, `time_to_first_useful_answer_command`, `explanation_attribution_rate`, `next_action_acceptance_rate`, and `latest_next_action_outcome` exactly.

## Next

Ask for the next credible action:

```bash
boundline next --workspace .
```

Use this after a run, failure, blocked state, or resumed session.

## Inspect

Inspect trace-backed evidence:

```bash
boundline inspect --workspace .
```

Use this when you need to understand why Boundline selected context, activated guidance, skipped a guardian, blocked a run, or recommended a recovery action.
The `0.63.0` line also uses `inspect` to surface `inspect_context`, `inspect_council`, and `inspect_timeline` closures directly from the authoritative trace summary.

## Recover

Start from runtime state:

```bash
boundline status --workspace .
boundline next --workspace .
boundline inspect --workspace .
```

If the output includes a checkpoint restore command, use that exact command only when you intentionally want to rewind the bounded workspace slice.

## Common Workflow Examples

### Small Bug Fix

```bash
boundline start --workspace .
boundline capture --workspace . --goal "Fix the failing parser test in tests/unit/parser.rs"
boundline plan --workspace .
boundline plan --workspace . --confirm
boundline run --workspace .
boundline status --workspace .
```

### Planning Before A Risky Change

```bash
boundline capture --workspace . \
  --goal "Plan a safe migration for account identifiers" \
  --brief docs/migration-notes.md
boundline plan --workspace .
boundline inspect --workspace .
```

### After Validation Fails

```bash
boundline status --workspace .
boundline inspect --workspace .
boundline next --workspace .
```

Do not continue from memory. Use the reported validation, context, trace, and recovery evidence.
