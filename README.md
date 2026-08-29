# AI Coding Skills for Reliable Engineering

Reusable AI coding workflows for the engineering work that is usually harder than it looks: keeping Python and GPU environments correct, understanding an unfamiliar codebase, and building reliable Agent backends.

This repository is the single entry point for a small collection of focused Skills. Each Skill has its own source repository, release history, and documentation; this hub helps you choose and install the right one.

## Skills

| Engineering need | Skill | Documented environment | What it helps with |
| --- | --- | --- | --- |
| Keep local Python and GPU environments reliable | [Python Env Setup](https://github.com/dqyydq/python-env-skills) | Codex / OpenAI Agents | `uv` workflows, PyTorch CUDA selection, CPU/GPU mismatch, dependency drift, and NumPy/Torch compatibility. |
| Understand an unfamiliar codebase from real execution paths | [Codebase Data-Flow Explainer](https://github.com/dqyydq/codebase-dataflow-explainer) | Claude Code | Follows one concrete piece of data from entry point to output, showing transformations and design choices. |
| Learn backend and Agent engineering from the project in front of you | [Agent Backend Learning](https://github.com/dqyydq/agent-backend-learning-skills) | Codex | Turns real FastAPI, database, async, Worker, retrieval, and Agent tasks into evidence-based learning loops. |

## Choose a Skill

**Is your Python or PyTorch environment behaving unexpectedly?**

Start with [Python Env Setup](https://github.com/dqyydq/python-env-skills). It is designed for the failure modes that waste the most setup time: CUDA-capable machines running CPU-only Torch, version conflicts, and later dependency operations replacing a known-good accelerator build.

**Can you see the code files but not the system behavior?**

Use [Codebase Data-Flow Explainer](https://github.com/dqyydq/codebase-dataflow-explainer). It explains a codebase through a concrete input flowing through real functions, rather than a disconnected inventory of classes and files.

**Are you building an Agent backend and want to understand the engineering decisions as you work?**

Use [Agent Backend Learning](https://github.com/dqyydq/agent-backend-learning-skills). It focuses on the current task, then teaches only the relevant mechanism—such as transactions, idempotency, retries, cancellation, tool side effects, or observability—and asks for evidence through tests or experiments.

## Install

Install each Skill from its own repository. The commands below use the environment documented by that project.

### Python Env Setup — Codex / OpenAI Agents

```powershell
git clone https://github.com/dqyydq/python-env-skills.git $env:USERPROFILE\.codex\skills\python-env-setup
```

### Codebase Data-Flow Explainer — Claude Code

```bash
git clone https://github.com/dqyydq/codebase-dataflow-explainer.git \
  ~/.claude/skills/codebase-dataflow-explainer
```

### Agent Backend Learning — Codex

```powershell
git clone https://github.com/dqyydq/agent-backend-learning-skills.git $env:USERPROFILE\.codex\skills\agent-backend-learning
```

Restart or start a new turn in the relevant coding agent after installation. See each source repository for its full usage examples and compatibility notes.

## Design principles

- **Focused workflows over prompt collections.** Every Skill addresses a recurring engineering situation with clear boundaries.
- **Evidence before confidence.** Prefer tests, reproducible observations, traces, or environment reports over a plausible but unverified explanation.
- **Minimal architectural pressure.** A Skill should improve the current task without forcing a new framework, database, queue, or service onto the project.
- **Source stays close to maintenance.** This hub does not copy Skill code; fixes and updates live in the original repositories.

## Collection

The collection is maintained by [dqyydq](https://github.com/dqyydq). Suggestions and issues belong in the repository of the relevant Skill.

## License

MIT. See [LICENSE](LICENSE).
