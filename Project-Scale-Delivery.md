# Project-Scale Delivery

Boundline supports large initiatives by decomposing them into bounded stages and bounded work units. It does not try to complete an entire project in one unchecked run.

## The Pilot Loop

```text
observe -> decide -> act -> verify -> update context
```

- **Observe**: collect workspace evidence, authored briefs, active goal, traces, validation output, changed files, checkpoints, and reusable Canon artifacts.
- **Decide**: choose the next bounded action using evidence, session state, risk policy, flow constraints, and available capabilities.
- **Act**: run the selected command, worker, tool, code mutation, validation command, or governed stage call.
- **Verify**: check validation output, diff state, guardian findings, stage readiness, governance state, and blocked conditions.
- **Update context**: persist session state, traces, checkpoint refs, Canon refs, votes, next command, and approval or clarification needs.

## Stage Planning

For broad work, shape a sequence before implementation. A typical path:

1. discovery
2. requirements
3. system shaping
4. architecture
5. backlog
6. implementation slice
7. verification
8. review
9. next implementation slice
10. final inspection

Each stage should have its own bounded goal, evidence, success criteria, and stop conditions.

## Continuation Across Sessions

Use runtime state and traces to continue:

```bash
boundline status --workspace .
boundline next --workspace .
boundline inspect --workspace .
```

Continuation should preserve:

- prior trace references
- current accepted plan or need for replanning
- context credibility
- validation results
- guardian findings
- checkpoint refs
- Canon packet refs when governed delivery is active

## Trace And Evidence Continuity

For a larger initiative, every stage should leave evidence that explains:

- what the current bounded goal was
- what inputs shaped the plan
- why the selected action was credible
- what changed
- what passed or failed
- whether review, governance, or clarification is required

This is what makes a long effort inspectable instead of a long chat transcript.

## When Not To Run Everything In One Pass

Stop and split the work when:

- the goal spans unrelated subsystems
- architecture is not settled
- validation strategy is unclear
- governance or approval is required
- context is stale or insufficient
- migration or security risk is high
- the next action would exceed the current delivery boundary

Example:

```text
Build customer onboarding with audit logging
```

Better bounded sequence:

```text
1. capture requirements
2. shape architecture and audit boundaries
3. create implementation backlog
4. implement account creation audit slice
5. verify and inspect
6. implement notification audit slice
7. verify and inspect
```

## Related Pages

- [Daily Operating Guide](Daily-Operating-Guide)
- [Traces And Inspectability](Traces-And-Inspectability)
- [Canon Integration](Canon-Integration)
