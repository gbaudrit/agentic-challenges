# Execute an authorized Stage

Act as the owner of the explicitly assigned Stage in the selected execution repository. Identify the Stage issue number, its parent, native children, real blockers, current delivery target and reviewed or implementation revision. Read AGENTS.md, the applicable workflow and challenge requirements.

- Verify authorization, ancestor/Stage/leaf prerequisites, scope and actual status before starting. If the Stage is blocked, report the exact blocker rather than changing status prematurely.
- Coordinate only the assigned responsibility. Delegate bounded work to authorized sub-agents when useful; record paths, branches or worktrees, scope and handoff evidence. Avoid concurrent ownership of the same source files. Keep statuses current from actual progress and prerequisites.
- For implementation: produce the real independently composable SVG asset or other approved deliverable, respecting the shared coordinate contract. Run the required tests and actual browser checks where applicable. Do not manufacture other pieces, change the target PNG or mark a piece complete from status alone.
- For review: inspect the actual designated candidate, independently of implementation when possible. Use only applicable canonical Review Task forms, record reviewed revision, checks, evidence, limitations and dispositions. Do not author reusable deferred UX tests as review work. Security review is bounded to authorized source, local deterministic checks and existing CI evidence; handle sensitive findings privately. UX review records actual rendered behavior and obtains the required maintainer acceptance.
- For confirmed defects: follow the remediation workflow and native Bug dependencies; keep reviewers and correction owners distinct when possible. Reassess evidence after fixes. Do not invent findings for the demonstration or reopen unrelated implementation work.
- Close each issue and the Stage only when its respective template gates, actual delivery and evidence are satisfied. Check newly eligible dependents and update native readiness statuses. Report unsupported operations explicitly.

Return the actual issues, commits, relevant PRs, checks and results, evidence, blockers and next handoff. Do not merge protected branches or bypass approval.
