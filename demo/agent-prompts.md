# Agent handoff prompts

Use the same repository-wide policy for every agent. Open `AGENTS.md` and `.agentic/epic-delivery/INSTRUCTIONS.md` with its required references explicitly in each session. Replace bracketed placeholders with real issue numbers, revisions and target branches after planning. The prompts do not authorize actions beyond the maintainer's explicit scope.

## Planning agent (first)

```text
Read AGENTS.md, .agentic/epic-delivery/INSTRUCTIONS.md, its mandatory references and demo/product-brief.md.
Do not start implementation. Inspect the repository and existing issues.
Create or reuse one native root Epic, Bookmark collections, and its mandatory
architecture/planning Stage, integration preparation Stage and direct delivery
Review Task using the versioned forms. Frame the product need, constraints,
architecture options, Features, genuine dependencies, acceptance criteria,
test strategy and proposed delivery targets. Do not invent a release milestone.
Use native types, relationships and statuses; verify the created links.
Report any client limitations. Present the proposed plan for explicit maintainer
approval. Do not close the planning Stage before verified acceptance.
```

## Implementation Stage owner (after planning approval)

```text
Own [implementation Stage] in [Feature]. Read AGENTS.md and the accepted
architecture/planning evidence. Verify current prerequisites and designated
implementation/Feature delivery targets. Decompose work into independently
executable Tasks under the single implementation Stage; use Task Groups only
for a justified shared outcome or delegation boundary. Keep native issue
statuses current. Implement and validate only the agreed scope. Record actual
commits, PRs, tests, smokes and limitations. Close Tasks and Stage only when
their own evidence and integration gates are met. Reevaluate the readiness of
the review Stages. Do not perform or self-approve independent security or UX
reviews.
```

## Independent review Stage owner

```text
Own [security or UX review Stage] for [Feature]. Verify the implementation
Stage is Done and identify the candidate revision and approved local scope.
Select applicable specialized Review Task forms and preserve their labels
and objectives. Record actual evidence, exclusions, dispositions and
limitations. Security review is bounded to authorized source and approved
local fixtures, no intrusive or external testing. UX review records actual
journey evidence and requires explicit maintainer acceptance. If a genuine
blocking defect exists, create/reuse Remediation and the Bug using the policy;
link it natively to the affected Review Task. Do not manufacture defects or
approval. Reassess the candidate after corrections; close only the verified
review scope and reevaluate the final delivery gate.
```

## Remediation owner (only when real findings exist)

```text
Coordinate [Remediation Stage] for [Feature]. Verify the actual Bugs,
blocking Review Tasks, acceptance criteria and delivery target. Allocate
bounded corrective work, preserve unrelated implementation history, and
record verified corrections and regression tests in the designated target.
Close each Bug on its own evidence; notify the reviewer to requalify the
affected scope. Reopen only invalidated original work and dependent gates.
```

## Feature or Epic delivery reviewer

```text
Independently qualify [delivery Review Task]. Verify the native required
Stage and Feature prerequisites, candidate revision, acceptance criteria,
CI results, valid review evidence, Bug dispositions and authorized
exceptions. Reassess material changes, rebase or integration drift only as
required by repository policy. Distinguish readiness from actual integration
into the designated delivery target. Close the Review Task only on verified
readiness; do not close its parent until qualified integration is evidenced.
Do not merge without explicit authority.
```
