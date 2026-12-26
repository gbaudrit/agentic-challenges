# Experiment setup

Use one separate execution repository per challenge and agent environment. Example: `gbaudrit/demo-kis-agentic-house-codex`. Do not implement the challenge in the template or this catalog.

## Before the template is approved

The template's authoritative source is [feat/agentic-epic-delivery](https://github.com/gbaudrit/template-kis-agentic-epic-delivery/tree/feat/agentic-epic-delivery), currently available at commit `617f63f5ad8958346e01a6bd1875775133024047`. This is a **provisional, unapproved** revision; do not merge it into the upstream default branch to run an experiment.

Create an empty repository or initialize it with the MIT license. Give Codex (or another coding agent) the [bootstrap prompt](../prompts/bootstrap-experiment.md). The agent reads the selected template revision, imports the workflow files into the execution repository, copies only the chosen brief, common requirements and target PNG from this catalog, and verifies native issue configuration. Record the exact source commit SHAs in the execution repository. The provisional workflow is the baseline under test; do not quietly change it mid-experiment.

GitHub's [template creation documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) also offers **Include all branches**. That is not equivalent to selecting a single non-default branch: it creates independent branch histories in the new repository. If using that route, explicitly select/configure the copied provisional branch in the new repository, or intentionally import its tree into the new default branch; do not try to merge unrelated histories. The explicit import into a fresh execution repository is simpler for this first experiment.

## After template approval

Create the execution repository from the validated default branch of the template. Record its exact commit and import the selected challenge inputs. Use the same prompts and acceptance criteria.

## Repeatable experiment

Keep the initial inputs identical for comparison across agents: challenge revision, template revision, technical constraints and sequence of prompts. Record agent/environment, model if known, execution repository, relevant commits/PRs/issues and actual evidence. Never fabricate timing, token counts, status history, review findings or acceptance. Note limitations and any manual intervention. For the advanced Orbital Research Station challenge, verify before execution that the chosen environment supports native sub-agents and isolated parallel work. The approved Epic plan should identify which Tasks can be delegated; log actual handoffs and any unavailable capability, without manufacturing agent activity. Record actual available capacity, use of parallel agents (without an imposed numerical cap), manifest-to-piece/Task/branch/PR mapping, C1–C8 compliance and any authorized exceptions. The model must independently infer the seed and attachment dependencies and dynamically dispatch every eligible connected piece; no prescribed construction sequence, artificial ordering gate or fixed wave.

The separate live viewer is optional. Configure it to observe the execution repository's registered Git worktrees and the Epic integration ref without changing source files or issue statuses. Display actual unitary SVG contributions from the manifest, not inferred completed parts. Multiple visual Tasks under one Feature each have separately addressable asset paths and can have distinct producing branches. Keep producing worktrees observable as the real files are saved, where practical, until the corresponding files reach the integration ref. Do not assume a fixed vendor-specific worktree root; verify accessible worktree paths and report unavailable ones.
