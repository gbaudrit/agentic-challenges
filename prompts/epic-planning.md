# Frame and plan the Epic

Act as the Epic owner for the selected challenge in the current execution repository. Read the imported AGENTS.md and all required Epic Delivery instructions, `challenge/BRIEF.md`, `challenge/REQUIREMENTS.md` and the target PNG before acting.

- Verify experiment source revisions and the actual GitHub configuration. Establish or reuse the one root Epic and its required architecture and planning, integration preparation and final delivery validation issues, following the canonical forms and native types.
- Propose a simple technical architecture, Feature boundaries around the independently qualifiable visual subsystems and their unitary SVG contributions, shared coordinate/viewBox contract, stable piece identifiers and paths, attachment points, stacking order, composition strategy and the Live Viewer manifest defined below. Plan the initial integration shell without pre-rendering future pieces. Specify the actual integration and Feature delivery targets.
- Use the minimum structure that preserves all mandatory gates: one implementation Stage per implementation Feature, security review and applicable UX review Stages, direct delivery validation, real Tasks and optional Task Groups only when justified. Represent genuine dependencies with native relationships on the smallest appropriate prerequisite. Keep deferred reusable UX scenarios separate according to the template.
- Plan multiple meaningful implementation Tasks within complex Features, with exactly one unitary visual SVG per visual Task, a dedicated Task branch and one required piece PR to its approved target. Record Task-to-asset ownership, actual planned worktree branch names, interfaces and dependencies; use optional Task Groups only for cohesive delegated outcomes. Non-visual Tasks need not own SVG files. Do not collapse a complex Feature into one monolithic asset or generate artificial Tasks.
- Explicitly plan authorized multi-agent execution: one responsible owner per Stage, with actual delegation of bounded ready Tasks or Task Groups to sub-agents when available. Identify work that can proceed in parallel, exclusive file ownership, worktree/branch strategy, shared contract and handoffs. Inspect actual native agent/worktree availability. Plan work-conserving dispatch of all independently eligible Tasks using all actual available capacity; do not define a numerical concurrency cap or a single-file queue. Apply any explicit challenge-specific ordering gate. The Stage owner verifies results. If sub-agent spawning is unavailable or requires further authorization, document the limitation and ask when needed; never imply that issue assignment alone starts a sub-agent.
- Make connected assembly a mandatory planning gate. Follow the shared challenge requirements: one structural seed, every subsequent visual contribution directly attaches to an already assembled piece, no detached clusters, and parallelism only after the actual common attachment exists. Preserve the reference geometry. Model real piece-level prerequisites between the smallest owning Tasks; do not force a linear sequence or wait for whole Feature delivery when a Task output suffices.
- Document allocation, independent qualification, integration strategy, test expectations and how the external viewer can observe real assets. Do not require a fixed worktree path or modify the viewer. Do not generate artificial Features, duplicate review forms mechanically or invent a milestone.
- Check every proposed issue title, native type, label, parent, dependency and status. Follow the template's approval and readiness rules; create or update only issues within the authorized planning scope.

## Mandatory planning deliverable: Live Viewer manifest

Produce the actual manifest as a versioned UTF-8 JSON file at the root of the execution repository (for example, `house-puzzle.json` for House, `rocket-puzzle.json` for Rocket). Use the challenge's identifier in the filename and record its path in the architecture and planning Stage. This is a required deliverable of that Stage, not a task deferred to implementation or the Live Viewer. Generate it once the architecture, piece ownership, coordinate system and branch plan are established; reconcile it with the maintainer-approved plan before implementation starts. Commit it to the agreed planning/delivery branch so it can be used to configure the viewer. Do not merge without authorization.

The Live Viewer expects exactly this JSON structure (illustrative House example; use the actual approved plan rather than copying the example's branch names or coordinates blindly):

```json
{
  "name": "House Puzzle",
  "viewBox": "0 0 400 320",
  "integrationRef": "refs/heads/integration/house-puzzle",
  "pieces": [
    { "id": "walls", "name": "Walls", "branch": "task/walls", "path": "src/pieces/walls.svg", "layer": 0 },
    { "id": "roof", "name": "Roof", "branch": "task/roof", "path": "src/pieces/roof.svg", "layer": 1 },
    { "id": "door", "name": "Door", "branch": "task/door", "path": "src/pieces/door.svg", "layer": 2 },
    { "id": "window", "name": "Window", "branch": "task/window", "path": "src/pieces/window.svg", "layer": 3 }
  ]
}
```

- `name`: human-readable composition name.
- `viewBox`: the shared SVG viewBox string, four finite numbers with positive width and height. Every piece must use the same coordinate system.
- `integrationRef`: exact planned Git integration ref, fully qualified as `refs/heads/<branch>`.
- `pieces`: inventory of the real expected SVG assets. Each entry has a stable unique `id`, a human-readable `name`, the producing Task's exact dedicated local branch name in `branch` (without the `refs/heads/` prefix), a unique repository-relative SVG `path` using forward slashes, and an integer `layer`. Use unique layer values; lower layers are drawn first and higher layers appear in front. Use a separate producing Task branch for each distinct SVG and its individual implementation PR. A Feature can own many entries, but each branch and path is unique. Include one entry per distinct visual SVG file, not just one per Feature. Keep the Task/Feature-to-piece mapping in the planning evidence outside the JSON so the viewer schema remains unchanged.
- Use only these fields. No comments, status fields, absolute worktree paths, image data, synthetic progress or vendor-specific metadata. The viewer discovers existing worktrees; it does not depend on knowing where an agent will create them.

Validate that the file parses as JSON, uses the required field names and types, contains the complete approved piece inventory without duplicates, and matches the actual Feature/Task/branch/path/geometry and integration plan. Branches or SVG files that are planned but not yet created are expected during framing; do not generate placeholder SVGs or fabricate availability. If some branches already exist, reconcile their actual names and paths. Preserve existing issue structure and ownership rather than inventing additional pieces to fit an example.

The Epic owner owns and maintains this manifest. Agree how individual contributions become visible as soon as the producing agent saves each valid file, without waiting for all sibling Tasks or a Feature-wide commit. Retain accessible dedicated producing branches/worktrees until their pieces are visible in the monitored integration ref where practicable; do not collapse manifest branch mappings to a shared Feature branch when piece PRs merge. Coordinate an accurate unique replacement branch if ownership genuinely changes. Never preserve a stale branch mapping, invent progress or delay real work for the recording. Coordinate and record revisions if a genuine approved change to the Feature plan, branches, paths or composition contract affects it. Do not modify the Live Viewer, add it as an application dependency, or use the manifest as delivery evidence. The viewer renders actual worktree and integration files independently of issue status.

## Mandatory planning deliverable: connected assembly plan

Version the connected assembly plan described in `challenge/REQUIREMENTS.md` alongside the manifest. Use an existing architecture/planning document, or `assembly-plan.md` if none exists. Include a table mapping **every** planned manifest piece ID to its owning Feature, Task, concrete existing attachment prerequisite piece ID(s), geometric interface, and other genuine prerequisites. The single seed has no structural attachment prerequisite. A piece can attach to any already assembled piece; it does not have to touch the immediately preceding contribution. The background is not a seed or attachment.

Verify all non-seed pieces are reachable from the seed and the native Task dependency graph is acyclic, with at least one feasible connected assembly order. Confirm that each external attachment is represented by the real smallest native issue dependency, not just text. Map each piece to one visual Task, unique producing branch and dedicated PR target. Include any brief-specific experiment ordering gates separately from geometric dependencies and check they are feasible together. Identify the initially eligible visual Task and subsequent parallel-ready sets. The order of `layer` values in the manifest is only draw order. Do not add fields to the viewer schema or distort the target to force a linear chain.

Make verified physical/visual attachment availability an explicit implementation Task readiness and acceptance criterion. Before starting or delegating each visual Task, require the applicable native issue prerequisites and actual required SVG(s) already connected to the seed in the observed worktrees or integration ref. Planning, issue assignment and specification of coordinates are not permission to generate a detached piece. Non-visual preparatory work may continue under its own gates.

## Mandatory experiment protocol

Apply C1–C8 in `challenge/REQUIREMENTS.md` and the selected brief. Plan one implementation PR per visual piece, exact file scope and merge target; no Feature-wide PR can replace these. Prepare the separate non-piece CI/shell/contract setup Task before visual implementation. Pin palette, stroke widths, attachment coordinates/tolerances and the actual environment capabilities and isolation constraints (no prescribed concurrency ceiling). Identify actual branch/worktree ownership, piece-level checks, approvals, merge queue and the evidence required before dependents start. Apply the specified ready-queue priority and stable tie-break when capacity is scarce.

For advanced challenges, explicitly list permitted parallel-ready sets and any non-geometric experiment ordering gate, including the final frame/cell waves for Orbital Research Station. Do not wait for individual authorization of parallel dispatch after the approved execution authorization. Document how readiness responds to each successful piece merge rather than precomputing a rigid serial order. Verify the plan is satisfiable without violating target geometry, the canonical workflow, or the viewer schema; escalate any conflict before coding.

## Planning handoff

Present the proposed architecture and hierarchy, actual issue links, genuine dependency graph, delivery targets, risks and decisions requiring maintainer approval. Include the manifest file path, commit/revision, validation results, integration ref and piece-to-Feature/Task/branch mapping, connected assembly plan, root seed, native attachment dependencies, initially eligible work, delegation plan and actual execution capacity, one-piece/one-PR mapping, approved visual contract, experiment-ordering gates and planned CI checks (C1–C8). Do not begin product implementation or silently assume planning approval. Once approved, maintain native readiness statuses based on verified prerequisites. Do not close the architecture and planning Stage without its required approved deliverables, including the manifest and connected assembly plan.
