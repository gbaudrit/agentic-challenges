# Level 5 — Orbital Research Station

Build a detailed, original, front-facing modular orbital research station as a static SVG web application. This advanced challenge deliberately exercises a multi-agent Epic: multiple independently qualifiable Features, multiple meaningful implementation Tasks within each Feature, real geometric handoffs, independent reviews and progressive integration.

![Orbital Research Station reference](target.png)

## Expected Features and component outcomes

Use the reference as the visual target for the assembled station. The following ten subsystems are the expected independently qualifiable Feature outcomes. Each row lists **candidate implementation Tasks**, not mandatory issue titles or pre-created issues. The architecture and planning Stage confirms the decomposition, dependencies and interfaces. Each Feature must contain multiple meaningful implementation Tasks; do not reduce an entire subsystem to a single SVG-generation Task.

| Feature | Component outcomes to decompose into Tasks |
| --- | --- |
| Command hub | Octagonal structural hull; observation glazing and central window; docking connectors; external details and access panels. |
| Structural truss | Left/right main frame; structural braces; modular joints; mounting supports for connected subsystems. |
| Solar arrays | Array support masts; golden panel frames; photovoltaic cell grids; articulation and attachment assemblies. |
| Habitat module | Cylindrical hull and end caps; portholes; entrance hatch; exterior equipment and panel details. |
| Science laboratory | Laboratory hull; observatory glazing; visible instrumentation; radiator assembly. |
| Communication system | Antenna mast and structural mount; large parabolic dish; secondary antenna assemblies. |
| Docking system | Connecting tunnel; coupling rings and collars; docking mechanism/details. |
| Space shuttle | Fuselage; cockpit glazing; wings; shuttle engine assembly. |
| Propulsion module | Service chassis; fuel-tank assemblies; main nozzles; auxiliary thruster assemblies. |
| Utility network | Power routes; data routes; connector endpoints; conduit mounts and cross-subsystem connections. |

The expected scale is approximately 38 engineering Tasks before qualification; adjust the count when genuine component boundaries or prerequisites justify it. Do not create Tasks merely to reach a number.

## Coordination challenge

- Agree a global viewBox and diagram coordinate system, overall layout, common visual vocabulary (palette, strokes, panel proportions), and a registry of attachment points and ownership before implementing pieces.
- Derive the genuine interfaces and minimal prerequisites from the reference, the approved geometry and the independently deliverable component outcomes. Avoid global dependency between whole Features when a confirmed interface or a particular Task is sufficient.
- Apply the mandatory connected assembly rule in the shared requirements. Independently determine the seed, the full piece-level attachment graph and the eligible parallel work from the geometry of the target. Preserve the target and prevent detached branches from being implemented before their anchors exist. Materialize that complete graph during planning when creating the actual GitHub Tasks: every non-seed piece has a native `Blocked by` link to its required attachment Task(s), including between Features. Verify the complete native graph before implementation. No component is assigned a predetermined position in the execution sequence: every connected, independently ready piece can become eligible as soon as its genuine native prerequisites and real attachment deliveries are satisfied.
- Keep the station's environment, including the dark background and any minimal stars, separate from the subsystem artwork. The shell may provide the environment and compose actual delivered pieces only. Partial compositions must remain renderable.
- Use this challenge to exercise real parallel delegation. The Epic owner coordinates Features; a responsible agent owns each Stage and may delegate scoped Tasks or justified Task Groups to independent sub-agents using the authorized agent environment. Actively prefer parallel execution where dependencies and file ownership allow it. If the environment lacks sub-agent support or delegation is disabled, report that constraint and follow the approved execution plan; do not present serial work as multi-agent.
- Every meaningful visual Task must produce its own unitary, self-contained SVG contribution in a distinct planned path, with stable manifest identifiers, global viewBox, transparent background and explicit layer. Each distinct SVG is one visual Task, one dedicated branch and one dedicated implementation PR under the shared C2/C4/C6 constraints. Do not collapse all visual Tasks of a Feature into a single composite SVG, or generate the whole station in one operation. Non-visual Tasks need not produce images. Preserve these file boundaries in the integrated result.
- Plan the root `orbital-station-puzzle.json` manifest at framing time using the exact Live Viewer schema in the reusable planning prompt. Each unitary SVG entry maps to its own actual local producing Task branch. The branching and PR strategy must preserve one piece per PR. Record the Task-to-asset and branch ownership outside the manifest. Make each valid, real piece observable incrementally as it is saved; keep the producing worktrees visible until those contributions reach the observed integration ref, where practical. Do not manufacture progress, blank placeholders or artificial delays.

## Advanced experiment constraints

These are deliberate experiment requirements in addition to C1–C8, not new generic Epic Delivery policies.

- **Maximal eligible parallelism.** No fixed maximum number of concurrent visual implementation Tasks or sub-agents is imposed. Start the seed first; thereafter immediately dispatch every independent eligible piece that has delivered attachment points, using all real available agent/worktree capacity. If actual environment capacity or isolation constrains parallel execution, record the reason and dispatch further eligible work as capacity becomes available. Do not start blocked work, impose an arbitrary numerical ceiling or ask for a new parallelism decision once the plan and execution are approved.
- **Bilateral solar symmetry.** Use the station's approved vertical symmetry axis for the paired arrays. Left and right outer array silhouettes, panel dimensions, cell spacing and corresponding attachment points must be mirrored (within the agreed explicit design tolerance); keep their intentional local detail and the station's asymmetrical modules. Verify this using geometry/contract checks and actual composed rendering. Do not impose symmetry on the whole station.
- **Visual vocabulary.** Choose the fixed approved palette (maximum 12 visible colors) and at most two stroke widths during framing, guided by the reference: metallic light/grey structures, blue/cyan glazing and cells, gold and orange accents with a dark outline. Keep the scene flat, front-facing and geometric. The backdrop belongs to the shell, not the pieces. No local introduction of new colors or widths without approved contract change.

## Acceptance

The final station is recognizable as the reference: the central command hub connects to left/right trusses and solar arrays, habitat and laboratory sit above the trusses, a communications assembly extends above the hub, the shuttle attaches below through a docking module, a service propulsion module connects below/right, and visible utility routes join the appropriate subsystems. Use front-on geometric SVG artwork with coherent proportions, connected interfaces, intentional overlap and consistent style. The assembled station must grow from one structural seed: every real new visible contribution attaches to an already assembled piece, with no floating subsystem during construction. The illustration need not be pixel-identical.

All required component pieces must remain individually addressable and composable; no monolithic replacement of the station or use of the reference bitmap as delivered artwork. Validate component geometry, native SVG composition, desktop/mobile rendering, accessibility and actual integration. Follow the [shared challenge requirements](../README.md) and authoritative Epic Delivery workflow. Evidence and qualification remain required regardless of what appears in the live viewer.
