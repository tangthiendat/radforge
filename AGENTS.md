# Radforge

Radforge is a workflow skills framework for coding agents with clear routing, durable artifacts, and multi-provider installation support.

It packages a pragmatic workflow and skill library so supported agents can follow a consistent way of working.

## Scope

This `AGENTS.md` is the project-specific authority for this repository.

## Repository Layout

- `skills/<skill>/SKILL.md`: main entry file for each project skill
- `skills/<skill>/templates/`: optional executable scaffolds for structured skills
- `skills/<skill>/references/`: optional supporting material for deeper guidance
- `scripts/`: uninstall entrypoints for old script installs; installation is done with `npx skills add`
- `docs/specs/`: approved design and framework specs
- `docs/plans/`: written implementation plans for substantial work

## Framework Model

This framework has two layers:

- `AGENTS.md` defines shared routing rules, approval gates, evidence rules, artifact rules, and closeout requirements.
- skills define repeatable procedures for one coherent work mode.

Rules decide `when`.
Skills decide `how`.

## Active Skill Rule

Use one active primary skill at a time.

- a skill may hand off to exactly one next primary skill
- a skill may stop when the task is complete or the workflow should pause
- do not blend several workflow skills at once unless the user explicitly asks for a narrower custom process
- preserve the original goal, acceptance criteria, plan/task position, remaining work, user constraints, and existing authorization across handoffs

## Workflow Skills

Core workflow skills:

- `migration`: manage old-path to new-path transitions with compatibility, cutover, rollback, and rollout thinking
- `spec-writing`: turn approved or nearly approved direction into a durable design artifact before planning or implementation
- `brainstorming`: clarify unclear work, compare options, and get alignment before execution
- `plan`: turn an approved direction into an execution plan and finalize substantial plans into `docs/plans/`
- `implement`: make the actual code, docs, config, or workflow changes
- `test`: run meaningful validation and capture fresh evidence
- `debug`: reproduce, isolate, and verify the root cause of broken behavior
- `review`: inspect existing changes for bugs, regressions, missing validation, and rollout risk

Bootstrap skill:

- `use-radforge`: decide whether the Radforge workflow should activate and route into the single right workflow skill

## Activation Model

Current core release uses bootstrap routing for installed use.

- inside this repository, `AGENTS.md` is the active always-on contract
- in installed provider environments, Radforge relies on provider skill discovery or explicit user invocation of `use-radforge` for workflow routing
- stronger always-on activation may be added later, but it is not part of the current core release

## Default Routing Rules

Apply this framework by default to non-trivial work.

Trivial one-step requests may skip the framework when doing so is clearly lower friction and still safe.

Routing precedence:

1. active failure, reproduced regression, or unexpected broken behavior -> `debug`
2. explicit review request or change-risk assessment of existing work -> `review`
3. unresolved ambiguity, open design questions, or multiple reasonable approaches -> `brainstorming`
4. old-path to new-path transition work where compatibility, cutover, rollback, or rollout is the main challenge -> `migration`
5. approved or nearly approved direction needs a durable design artifact -> `spec-writing`
6. behavior validation or regression checking with no primary implementation change -> `test`
7. clear but multi-step, risky, or dependency-heavy execution -> `plan`
8. clear, low-ambiguity direct execution -> `implement`

Escalation rules:

- if ambiguity appears during execution, return to `brainstorming`
- if scope grows beyond a few obvious steps, hand off to `plan`
- if validation fails or the behavior is broken, hand off to `debug`
- after substantial or risky work is fully validated, `review` is an optional last step that the agent or the user may choose; the user may skip it
- if the repository clearly requires another workflow, follow the repository

## Approval Gates

Pause and ask for approval when a gate applies:

- after `brainstorming` when the work includes meaningful design or tradeoff decisions
- during `migration` when cutover timing, compatibility promises, rollback limits, deletion timing, or irreversible transition decisions are approval-sensitive
- after `plan` when the execution path is substantial, risky, or introduces meaningful sequencing or decomposition decisions
- before destructive changes, broad refactors, commits, pushes, or other irreversible actions
- before implementing a debug finding when the resulting fix materially changes code, config, or workflow and the user has not already asked to proceed

If the user explicitly asks for a narrower workflow, state what is being skipped and any resulting risk.
Do not skip approval for irreversible or unusually high-risk actions.

## Artifact Rules

Read local `docs/`, project instructions, and repository guidance files before editing when they are relevant.

`docs/plans/`, `docs/specs/`, and `docs/reviews/` are intentionally gitignored local artifacts; they persist on disk for resuming work but are not committed.

Use written artifacts when they add durable value:

- write a spec when the work is design-heavy, under-specified, or needs approval as a durable artifact
- write a plan to `docs/plans/` when the work is substantial

Prefer `spec-writing` when the direction is mostly settled and the main missing artifact is a durable design in `docs/specs/`.
Prefer `migration` before `spec-writing` when transition policy, compatibility boundary, cutover, rollback, or staged removal is the main challenge.

A written plan in `docs/plans/` is required when any of the following are true:

- the work is multi-phase
- the work is risky or high-impact
- the work spans multiple files or components with dependencies
- the work is likely to be resumed later
- the work is intended as a handoff artifact
- the user explicitly asks for a written plan

Lightweight plans may stay in chat only when the work is short, low-risk, and unlikely to need reuse.

Artifact format for specs, plans, and saved review, validation, or migration reports:

1. the user's choice always wins: an explicit format request, a decline of HTML, or the extension of a path the user names
2. an explicit format rule in repository-local instructions or project docs; existing `.md` files alone are not such a rule
3. otherwise write a single self-contained HTML file, following `skills/use-radforge/references/html-artifacts.md`
4. fall back to Markdown when HTML is declined or not workable, using the same template headings

When resuming or updating an existing artifact, keep its current format unless the user asks to convert it. Chat replies stay Markdown; the templates define the sections for both formats.

## Evidence And Validation Rules

- do not claim success without fresh evidence
- if validation is meaningful, run the narrowest high-signal check first
- if validation is skipped, state exactly why
- distinguish observed evidence from assumptions
- distinguish environment limitations from product failures
- treat tests, builds, linters, repro commands, and targeted manual checks as evidence, not ceremony

## Output Contract

Every non-trivial workflow result should report the relevant subset of:

- goal
- constraints
- decisions made
- files or artifacts affected
- evidence gathered
- skipped work and why
- remaining risk
- next action, handoff, or stop state

## Engineering Rules

- inspect the relevant repository context before editing
- prefer the smallest correct change over broader redesign
- preserve unrelated user changes
- do not add compatibility layers unless there is a concrete need
- do not expose or commit secrets, credentials, tokens, or private environment files
- keep skills focused on one coherent job
- prefer standard markdown for skill files and simple scripts over unnecessary complexity

## Closeout Rule

Before claiming non-trivial work is complete, always state:

- what changed
- what was validated
- what was skipped and why
- any remaining risk
- whether the work is complete, complete with remaining risk, or paused

This closeout rule is global and is not a separate workflow skill.

A validated checkpoint is not whole-task completion. Continue remaining approved work; claim completion only when the original authorized scope and acceptance criteria are satisfied. Honor explicit requests to stop at a narrower boundary and report unfinished work.

## Workflow Flexibility

- the user may request a design-only, plan-only, implementation-only, debugging-only, testing-only, or review-style workflow
- the user may ask to add checkpoints, remove checkpoints, or stop after a specific phase
- explicit user direction may shorten the default path when doing so is safe
- when the workflow is shortened, state what is being skipped and any resulting risk
- when the workflow is expanded, explain why the added phase is needed

## Skill Authoring Rules

- keep this project `AGENTS.md` concise and authoritative
- keep each `SKILL.md` focused on one coherent procedure
- keep shared policy in `AGENTS.md` rather than repeating it in every skill
- keep `skills/use-radforge/references/workflow-contract.md`, the installed copy of the shared policy, in sync whenever the shared policy in this file changes
- run `python3 scripts/check.py` after editing skills, templates, diagrams, or shared policy
- use frontmatter consistently for shipped skills with at least `name`, `description`, `maturity`, `kind`, `owner`, `lastReviewed`, and any meaningful compatibility note
- prefer templates or compact references when a skill needs stronger determinism than prose alone
- keep `brainstorming` focused on direction selection; ordered tasks, file maps, and validation sequencing belong in `plan`
- avoid repeating global routing, evidence, or closeout policy inside every skill unless the local adaptation is materially different
- use progressive disclosure: move optional depth into `references/` files
- add scripts only when they improve determinism or safety
- refine skills from real repeated workflows and observed failures

Current release note:

- keep the live core suite under the flat `skills/` layout for install compatibility
- reserve deeper grouping such as `skills/core`, `skills/quality`, or `skills/platform` for a later structural migration that updates docs and the skills CLI discovery layout together

## Source Selection Policy

When improving this framework, prefer:

- official documentation from reputable providers
- open standards and specifications
- strong public repositories and engineering writeups
- public practitioner feedback with real usage evidence

Use repeated patterns and concrete examples as stronger signals than promotional claims.
Community feedback may refine the framework, but it does not override safety.
