# KIS Agentic — Epic Delivery challenges

A companion repository for [KIS Agentic Epic Delivery](https://github.com/gbaudrit/template-kis-agentic-epic-delivery). Observe humans and coding agents coordinate real software delivery by assembling progressively more complex SVG figures.

**Keep It Simple:** use the smallest useful delivery structure. Every visible subsystem is a real, independently qualifiable Feature, composed of one or more unitary SVG contributions; the common architecture and actual delivery gates remain essential. The demonstration is about the engineering process, not a puzzle game. The connected figure grows from one structural seed: each new visual contribution attaches directly to a piece already assembled, while independent ready branches progress in parallel. Each visual Task has its own SVG, producing branch and dedicated implementation PR; the shared requirements define auditable execution and visual constraints.

## Challenges

| Level | Challenge | Main coordination difficulty |
| --- | --- | --- |
| 1 | [House](challenges/01-house/BRIEF.md) | Four simple pieces sharing a coordinate system |
| 2 | [Rocket](challenges/02-rocket/BRIEF.md) | Alignment, symmetry and layering |
| 3 | [Robot](challenges/03-robot/BRIEF.md) | Articulated-looking static subassemblies and interfaces |
| 4 | [Castle](challenges/04-castle/BRIEF.md) | Multiple independently delivered structures and integration dependencies |
| 5 | [Orbital Research Station](challenges/05-orbital-station/BRIEF.md) | Ten modular Features, multiple Tasks per Feature, cross-Feature handoffs and parallel delegation |

Read the [shared challenge requirements](challenges/README.md) with the selected brief. The target PNGs are original illustrative references, not implementation assets.

## Run an experiment

1. Create a separate, empty or MIT-initialized repository per challenge and agent environment (e.g. `demo-kis-agentic-house-codex`).
2. Follow [experiment setup](docs/experiment-setup.md), using the explicit template revision until the template is approved.
3. Give the agent the [bootstrap prompt](prompts/bootstrap-experiment.md). Then use the [reusable prompts](prompts/README.md) to plan, execute, review and deliver.
4. Observe actual worktree changes and integrated results with a separate read-only live viewer, when available. Do not make the viewer a dependency of the application.

This repository contains the challenge definitions and reusable prompts, not the Epic Delivery policy, its GitHub forms, a completed application, or synthetic progress. All authoritative workflow files are obtained directly from the selected template revision. No release milestone is necessary solely to run a challenge.

## License

MIT — [LICENSE](LICENSE).
