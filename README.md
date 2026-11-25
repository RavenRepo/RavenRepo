# Amit Kumar · growthperclick

**AI engineer. I build what sits around coding agents: harnesses, evals, model routing and governance.**

I run Claude Code and Codex agents every day across several Linux machines, and most of my work is making that fleet trustworthy and cheap:
- deciding which model a task really needs;
- gating risky actions with calibrated thresholds instead of prompts;
- accepting "done" only with evidence;
- keeping one durable record of who ran what, where, and why.

Jaipur, India · open to AI-forward engineering roles · [growthperclick.com](https://growthperclick.com) · [LinkedIn](https://www.linkedin.com/in/growthperclick/) · [X @growthperclick](https://x.com/growthperclick) · hello@iamamitkumar.dev

## Selected work

| Project | What it does | Built with |
|---|---|---|
| [ladder](https://github.com/RavenRepo/ladder) | Finds the cheapest model that still passes for each recurring LLM task. It trials cheaper models on a fraction of runs and checks every result with a verifier from a different model family, so the run history decides instead of a guess. | Python, stdlib only |
| [Emocore](https://github.com/RavenRepo/Emocore) | A runtime governance layer that decides when an agent loop must stop, even if the agent wants to continue. The halt rules are deterministic and proven by tests. | Python |
| [Omikai-Bodhi](https://github.com/RavenRepo/Omikai-Bodhi) | An AI terminal with several LLM providers, MCP tools and multi-agent orchestration. | Rust |
| [cachyossystem](https://github.com/RavenRepo/cachyossystem) | A reproducible, security-conscious Linux workstation for running AI coding agents. Every setup phase is scripted and checkable. | Shell |

## Building now (private, opening when ready)

- **Agent Harness:** a control plane for agents running on many machines. It is built on Temporal, NATS JetStream and PostgreSQL, with a Rust backend.
  - Every task has one durable owner and a full record of which agent, model route and machine ran it.
  - Approvals are signed, single-use and tied to one exact request.
- **A native desktop console** for the harness, built in Rust (GPUI) on a fork of the MIT-licensed [Anywhere](https://github.com/mingo023/anywhere).
- **A risk gate for coding agents:** yes/no, routing and scoring calls go to a small decision model at about $0.0000123 each, and Claude Code hooks enforce the result. Its thresholds are fitted on labeled cases: 0 unsafe and 25 of 26 correct at the current setting.
- **Graph engineering:** many agents research a question, their work is checked, and the results are stored as a graph that improves on each run.
- **Canon:** evidence-oriented governance for coding agents. It runs offline preflight checks, records typed judgments, and works from both a CLI and MCP.

## Open source

- [openclaw-mission-control#259](https://github.com/abhi1693/openclaw-mission-control/pull/259): dark mode across every page and component (in review).

## Stack

**Agents and LLMs:**
- tools: Claude Code, Codex, MCP;
- practice: model routing, evals, multi-agent orchestration, calibrated decision gates.

**Languages:** Rust, TypeScript, Python.

**Infrastructure:** Temporal, NATS, PostgreSQL, Docker, Linux, Tailscale.

**Web:** Next.js, Remix, Astro, tRPC.

## Writing

- [growthperclick.com](https://growthperclick.com): field notes on building with agents.
- [playbook.growthperclick.com](https://playbook.growthperclick.com): the Hacker Playbooks field manual.

<details>
<summary>Earlier work</summary>

- Multi-tenant SaaS starter kits in Remix and Next.js.
- An 8-agent research system for Indian equities.
- A voice-driven desktop assistant on local LLMs.
- An AI interview-practice platform built with Spring Boot and React.

</details>
