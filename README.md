# KIS Agentic — Epic Delivery demo

A live companion repository for [template-kis-agentic-epic-delivery](https://github.com/gbaudrit/template-kis-agentic-epic-delivery). The goal is to demonstrate how humans and agents coordinate real software delivery through native GitHub issues, independent review and verified integration. **Keep It Simple (KIS)** means using only the structure and coordination justified by the delivery scope while preserving required review and evidence.

## Demonstration: Bookmark collections

A proposed small application for personal bookmark collections. A user can organize bookmarks, edit them and retrieve them with simple filters. This is intentionally small enough for a video, but includes UI, persistence, independent implementation tasks, security and UX review, and integrated delivery.

The product is not yet implemented. No issue status, test run, review result or approval is simulated in this repository. The demo begins from the product brief and an agent-led architecture/planning Stage.

- [Product brief](demo/product-brief.md)
- [Walkthrough and recording plan](demo/walkthrough.md)
- [Copyable agent handoff prompts](demo/agent-prompts.md)

## Setup

Merge this bootstrap branch, verify the [GitHub configuration](.agentic/epic-delivery/github-configuration.md), and check the native issue types and statuses before creating work. Follow [AGENTS.md](AGENTS.md), the [Epic Delivery workflow](.agentic/epic-delivery/INSTRUCTIONS.md) and the versioned forms. No release milestone is needed until a real release is planned.

The initial plan, technology choices and delivery branch must be approved by the maintainer. The expected hierarchy in the walkthrough is an illustrative candidate, not an already created set of GitHub issues or a mandatory implementation design.

## Agent compatibility

The repository has one shared entry point, `AGENTS.md`. The Epic Delivery policy lives in [`.agentic/epic-delivery/INSTRUCTIONS.md`](.agentic/epic-delivery/INSTRUCTIONS.md), not in vendor-specific instruction files. An agent must explicitly open it and the referenced documents before executing relevant work.

| Environment | How to load the shared entry point |
| --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | Reads repository `AGENTS.md` through its instruction discovery. |
| [Claude Code](https://code.claude.com/docs/en/memory) | Current versions support `AGENTS.md` when project instruction settings allow it. If an existing `CLAUDE.md` takes precedence or an older version does not load it, import `@AGENTS.md` in that file or enable both instruction types in your client. |
| [GitHub Copilot](https://docs.github.com/en/copilot/reference/custom-instructions-support) | Supported agent modes, including Copilot CLI and cloud agent, can load `AGENTS.md`. Check the particular IDE or feature: some modes use `.github/copilot-instructions.md` and do not automatically load the shared file. For those modes, configure a small local adapter where supported, or explicitly supply the required instructions. |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | Add `AGENTS.md` to the configured context filenames if it is not already discovered. |

For Gemini CLI, merge the relevant setting into an existing user or project settings file (preserve other configured filenames and settings):

```json
{
  "context": {
    "fileName": ["AGENTS.md", "GEMINI.md"]
  }
}
```

No vendor-specific instruction files or settings are installed by this template. Verify the shared instructions are active in your session (for example via the agent's instruction/context inspection feature), then confirm the agent can open the active workflow and its references. Compatibility with a file name does not guarantee compliance or GitHub mutation capabilities.

## License

MIT — see [LICENSE](LICENSE).
