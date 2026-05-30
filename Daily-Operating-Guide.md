# Daily Operating Guide

Use this page while operating the main session-native Boundline loop.

## The Standard Loop

```text
init -> goal -> plan -> run -> status -> next -> inspect
```

Two optional preflight steps can happen before the loop:

- `boundline models auth ...` when the selected provider route needs a stored credential
- `boundline probe` when you want a read-only readiness answer

## Goal

Record the bounded objective:

```bash
boundline goal --goal "Add email validation to customer import"
```

Add a brief when the goal needs authored context:

```bash
boundline goal --goal "Shape onboarding audit logging requirements" --brief docs/product-brief.md
```

Good goals name the intended behavior, relevant area, and success condition.

## Plan

Ask Boundline to draft the plan:

```bash
boundline plan
```

Read:

- context summary
- context credibility
- primary inputs
- planning rationale
- validation posture
- stop or clarification requirements

Planning can stop explicitly. If the runtime surfaces `goal_quality_state`,
`plan_quality_state`, `backlog_quality_state`, or `planning_analysis_state`,
follow that output literally.

## Run

Execute the next bounded action:

```bash
boundline run
```

For a deliberate fast path after init:

```bash
boundline run --goal "Fix the failing add test"
```

Use `--compatibility` only when you intentionally want the manifest-backed
route.

## Status

Check current state:

```bash
boundline status
```

Use JSON for assistant or automation interpretation:

```bash
boundline status --json
```

Read `next_command`, blocked or degraded states, validation posture,
checkpoint refs, and any assistant-safe follow-up fields literally.

## Next

Ask for the next credible action:

```bash
boundline next
```

Use this after a run, failure, blocked state, or resumed session.

## Inspect

Inspect trace-backed evidence:

```bash
boundline inspect
```

Use this when you need to understand why Boundline selected context, blocked a
run, requested clarification, or recommended recovery.

## Recover

Start from runtime state:

```bash
boundline status
boundline next
boundline inspect
```

If the output includes a checkpoint restore command, use that exact command
only when you intentionally want to rewind the bounded workspace slice.

## Common Workflow Examples

### Small Bug Fix

```bash
boundline goal --goal "Fix the failing parser test in tests/unit/parser.rs"
boundline plan
boundline run
boundline status
```

### Planning Before A Risky Change

```bash
boundline goal --goal "Plan a safe migration for account identifiers" --brief docs/migration-notes.md
boundline plan
boundline inspect
```

### After Validation Fails

```bash
boundline status
boundline inspect
boundline next
```

Do not continue from memory. Use the reported validation, context, trace, and
recovery evidence.