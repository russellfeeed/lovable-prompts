# Lovable Prompts

A curated collection of reusable, practical prompts for building, maintaining and collaborating on applications with [Lovable](https://lovable.dev).

The emphasis is on prompts that help turn AI-assisted development into a disciplined, repeatable process — from project documentation and collaboration to security, quality and ongoing maintenance.

## Start here

**[The hybrid Lovable development playbook](PLAYBOOK.md)** — a beginner-friendly guide to connecting your Lovable project to GitHub, preparing a developer handover, onboarding an external coding agent, making your first change and reviewing it before it returns to Lovable. Ideal for users looking to reduce Lovable credit consumption without abandoning the platform.

## Prompt catalogue

| Prompt | Category | When to use it |
| --- | --- | --- |
| [Developer handover & GitHub collaboration](prompts/developer-handover.md) | Development workflow | When opening an existing Lovable project to human developers and external AI coding agents, including Codex, Claude Code and GitHub Copilot. |

More prompts will be added as the collection grows.

## How to use these prompts

1. Open the prompt you need from the catalogue (or use the file's **Raw** view).
2. Copy the entire prompt into your target Lovable project's chat.
3. Adapt any assumptions to suit your project and team.
4. Review the proposed changes and outputs before approving or publishing them.

These prompts are starting points, not substitutes for engineering judgement. Verify project-specific assumptions, permissions, platform behaviour and security controls.

### Developer handover & GitHub collaboration

The first prompt asks Lovable to inspect an existing project and generate two documents in that project's repository:

- `DEVELOPER_HANDOVER.md` — project architecture, development setup, ownership boundaries, branching and pull requests, security, testing and deployment.
- `AGENTS.md` — a short entry point directing AI coding agents to follow the handover guide.

It establishes Lovable as the primary environment for backend, database and AI changes, while allowing external developers and agents to contribute frontend improvements, tests and documentation through GitHub branches and pull requests.

The prompt requests documentation only. It does not authorise changes to application code, infrastructure or repository settings. Its proposed ground rules are not technical enforcement; configure appropriate controls separately.

## Repository structure

```text
lovable-prompts/
├── README.md
├── PLAYBOOK.md
├── LICENSE
└── prompts/
    └── developer-handover.md
```

Each prompt lives in its own Markdown file so it can be shared, copied and versioned independently.

## Contributing

Suggestions for new prompts and improvements are welcome through GitHub issues and pull requests.

A good contribution should:

- Address a clear, repeatable Lovable development task.
- Be self-contained and ready to copy into a project.
- Explain the intended outcome, scope and relevant constraints.
- Avoid credentials, private customer information and project-specific secrets.
- Distinguish verified requirements from assumptions.
- Include a short entry in the prompt catalogue.

Where possible, describe how a prompt has been tested and any known limitations. Do not claim a prompt has been tested unless it has.

## Licence

See [LICENSE](LICENSE).

Maintained by [Feeed Professional](https://feeed.com). This is an independent prompt collection, not official Lovable documentation.
