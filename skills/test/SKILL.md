---
name: test
description: Use when there is meaningful behavior or regression risk to validate. Choose the smallest useful checks, run them, and capture fresh evidence.
maturity: core
kind: workflow
owner: radforge
lastReviewed: "2026-12-03"
compatibility: bootstrap routing and repo-local workflow contracts
---

# test

## Purpose

Validate behavior changes and capture evidence.

## Validation Tiers

- Tier 1 `smoke`: one narrow high-signal check for small or low-blast-radius work
- Tier 2 `targeted`: direct behavior or regression checks for the changed area
- Tier 3 `broad`: multiple checks, cross-boundary validation, or manual flows for high-impact work

Default tier selection:

- choose Tier 1 for one-file or one-boundary local work
- choose Tier 2 for changed-area regression risk or multi-file work within one coherent boundary
- choose Tier 3 for cross-boundary, install, upgrade, uninstall, or shared workflow changes

Choose the lowest tier that can support the claim.
Escalate only when narrower evidence is not enough.

## When To Use

- code or configuration changes may affect behavior
- regression risk exists
- the user explicitly asked for tests or validation
- completion claims need stronger evidence than implementation alone

## When Not To Use

- there is nothing meaningful to validate
- the task is still blocked on root-cause analysis and needs `debug` first

## When `implement` Must Hand Off Here

- the claim needs Tier 2 `targeted` or Tier 3 `broad` evidence
- the change crosses files or behavior boundaries that need regression confidence
- install, update, uninstall, config, or shared workflow semantics changed
- completion would otherwise depend on broader proof than one local smoke check

## Shared Contract

Load the `use-radforge` skill's `references/workflow-contract.md` once per task, before other steps. Repository-local rules win on conflict. If the file is missing, say so and keep the approval, evidence, and closeout gates anyway.

## Process

1. Recover the handoff context, as described in the shared contract. Define whether the current validation covers a checkpoint, the whole request, or an explicitly validation-only request.
2. Choose a validation tier and state why it matches the current risk and changed boundary.
3. Start from `templates/validation-report-template.md` for any non-trivial validation summary.
4. Run the smallest meaningful checks inside the chosen tier first.
5. For install, update, uninstall, config, or workflow changes, the default minimum evidence is a dry-run or rehearsal when available, readback of the changed file or installed artifact when relevant, verification of state or output shape when relevant, and uninstall or rollback impact when that surface changed.
6. Broaden validation only when the earlier evidence is weak, a higher-risk boundary is involved, or a previous check failed to prove the claim.
7. Capture the command, check, or manual step used as evidence, along with the expected signal and observed result.
8. State whether the evidence validates the checkpoint or satisfies the original request's acceptance criteria, and choose the continuation below. Carry the updated task context into the next handoff.
9. If validation fails, do not guess; hand off to `debug`.
10. If validation is limited by the environment, say exactly what could not be checked.

## Continuation After Validation

- If a checkpoint passes and approved implementation tasks remain, hand off to `implement` with the next task and preserved constraints and authorization. Continue unchanged, already authorized work without asking for approval again.
- If implementation is finished but acceptance evidence remains incomplete, stay in `test` and gather the missing evidence. If the environment prevents it, report the limit and pause without claiming whole-task completion.
- If validation fails, hand off to `debug` with the failure evidence and original task context.
- Stop as complete only when the original authorized scope and acceptance criteria are satisfied.
- When the whole authorized scope is satisfied and the work was substantial or risky (a multi-task plan, Tier 3 validation, or a change to shared workflow, install, or config behavior), `review` is an optional last step. The agent decides whether to run it or to offer it in one line, and the user can ask for it or skip it at any time. A user's decline or stop request always wins. `review` only reads and reports, so running it needs no extra approval. Do not wait on it before calling the work complete. Do not run or offer it after validation-only or checkpoint-only requests, after small Tier 1 changes, or when `review` already ran for this task.
- Honor explicit validation-only or checkpoint-only requests: stop at that requested boundary, report remaining product work and evidence limits, and do not automatically start implementation. A complete validation report does not imply the product is complete or passing.

## Guardrails

- do not broaden validation just for ceremony when narrower checks already provide enough signal
- do not describe tests as passing unless the command or check actually succeeded
- do not choose a broad validation tier without naming the risk that justified it
- do not make `review` mandatory; the agent or the user may skip it, and a user's decline always wins

## Supporting Files

- read `references/validation-tiers.md` when you need help choosing the smallest sufficient validation depth
- use `templates/validation-report-template.md` as the default output shape for non-trivial validation; when saving it to a file, choose HTML or Markdown with the contract's Artifact Format rule, and for HTML follow the `use-radforge` skill's `references/html-artifacts.md` with a pass, fail, or skipped mark on every check
- read `references/example-validation-report.md` when the template alone is too abstract and you need a concrete filled example

## Output Contract

Use this structure:

```text
Target
Tier
Checks Run
Result
Closeout
Skipped Validation
Limits
Next Handoff
```

Each check should include:

- command or action
- expected signal
- observed result

The `Target` section should preserve the original goal and acceptance criteria, validation scope, plan/task position or `none`, remaining work, user constraints, and existing authorization.

The `Result` section should distinguish checkpoint evidence from evidence sufficient for the original request.

The `Closeout` section should cover what changed, what was validated, what was skipped, remaining risk, and completion state when validation stops here for non-trivial work.

## Handoff Rules

- `test` -> `debug`
- `test` -> `implement`
- `test` -> `review` (optional; the agent or the user decides)
- `test` -> stop
