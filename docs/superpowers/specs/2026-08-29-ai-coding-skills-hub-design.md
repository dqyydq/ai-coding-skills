# AI Coding Skills Hub Design

## Goal

Create one lightweight public repository that serves as the single entry point for dqyydq's reusable AI coding skills. It should help a recruiter or developer understand the collection quickly, choose the relevant skill, and install it without duplicating the source code of individual projects.

## Audience

- Developers using Codex or Claude Code who need a focused engineering workflow.
- Recruiters and collaborators who need a concise view of the author's open-source Agent engineering work.

## Repository shape

```text
ai-coding-skills/
├── README.md
└── LICENSE
```

The repository is an index, not a monorepo. Each skill keeps its own release history, source code, and issue tracker.

## README information architecture

1. A concise, tool-neutral headline: `AI Coding Skills for Reliable Engineering`.
2. A short positioning statement: reusable workflows for environment reliability, codebase understanding, and Agent-backend engineering.
3. A three-row capability matrix. Each row contains the skill name, the engineering problem it addresses, supported coding-agent environments, its source repository, and a one-line installation path.
4. A `Choose a skill` section that maps a developer's problem to one entry without requiring them to read every repository.
5. A maintenance statement that source is maintained in individual repositories and this hub is intentionally dependency-free.

## Initial collection

| Domain | Skill | Source repository |
| --- | --- | --- |
| Environment reliability | Python Env Setup | `dqyydq/python-env-skills` |
| Codebase understanding | Codebase Data-Flow Explainer | `dqyydq/codebase-dataflow-explainer` |
| Agent-backend engineering | Agent Backend Learning | `dqyydq/agent-backend-learning-skills` |

## Compatibility presentation

The hub will be tool-neutral, but will not overclaim compatibility. Each entry will state the environment documented by its own source repository and provide the corresponding installation target. Where a skill can be used by another compatible agent, that will be framed as a supported adaptation rather than an unverified guarantee.

## Non-goals

- No source-code copy, git submodule, package manager, or automatic installer in the first version.
- No claims about star count, usage, benchmark results, or compatibility that are not evidenced by the source projects.
- No visual landing page, analytics, or external dependency.

## Validation

Before publishing, verify every source link, clone URL, installation destination, Markdown rendering, and license reference. The public repository must contain the README and license in its first pushed state; the local design record is not published as standalone public content.
