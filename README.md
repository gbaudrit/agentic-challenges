# KIS Agentic — Epic Delivery challenges

A companion repository for [KIS Agentic Epic Delivery](https://github.com/gbaudrit/template-kis-agentic-epic-delivery). Observe humans and coding agents coordinate real software delivery by assembling complex connected SVG figures.

**Keep It Simple:** use the smallest useful delivery structure. Every visible subsystem is a real, independently qualifiable Feature, composed of one or more unitary SVG contributions; the common architecture and actual delivery gates remain essential. The demonstration is about the engineering process, not a puzzle game. The connected figure grows from one structural seed: each new visual contribution attaches directly to a piece already assembled, while independent ready branches progress in parallel. Each visual Task has its own SVG, producing branch and dedicated implementation PR; the shared requirements define auditable execution and visual constraints.

## Challenges

| Challenge | Main coordination difficulty |
| --- | --- |
| [Orbital Research Station](challenges/05-orbital-station/BRIEF.md) | Connected modular subsystems, cross-Feature handoffs and parallel delegation |
| [Green Modular Campus](challenges/06-green-modular-campus/BRIEF.md) | Interconnected architectural volumes, multiple supporting interfaces, layered construction and extensive parallel delivery |

Read the [shared challenge requirements](challenges/README.md) with the selected brief. The target PNGs are original illustrative references, not implementation assets.

## Run an experiment

1. Create a separate, empty or MIT-initialized repository per challenge and agent environment (e.g. `demo-kis-agentic-green-modular-campus-codex`).
2. Follow [experiment setup](docs/experiment-setup.md), using the explicit template revision until the template is approved.
3. Give the agent the [bootstrap prompt](prompts/bootstrap-experiment.md). Then use the [reusable prompts](prompts/README.md) to plan, execute, review and deliver.
4. Observe actual worktree changes and integrated results with a separate read-only live viewer, when available. Do not make the viewer a dependency of the application.

This repository contains the challenge definitions and reusable prompts, not the Epic Delivery policy, its GitHub forms, a completed application, or synthetic progress. All authoritative workflow files are obtained directly from the selected template revision. No release milestone is necessary solely to run a challenge.

## License

MIT — [LICENSE](LICENSE).
