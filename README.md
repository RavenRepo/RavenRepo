# Amit Kumar · growthperclick

**AI systems engineer. I build what sits around coding agents: harnesses, guardrails, evals, model routing, and runtime governance.**

I run multi-agent fleets (Claude Code, Codex, Gemini) daily across Linux machines. Most of my engineering work is making autonomous coding systems cheap, verifiable, and safe to operate:
- enforcing hard edit-time and CI guardrails so agents cannot fake green checks;
- routing recurring LLM work to the cheapest model that still passes a cross-family verifier;
- gating risky actions with calibrated decision models instead of prompt hopes;
- keeping durable, auditable records of who ran what, where, and why.

Jaipur, India · open to AI-forward engineering roles · [growthperclick.com](https://growthperclick.com) · [iamamitkumar.dev](https://iamamitkumar.dev) · [LinkedIn](https://www.linkedin.com/in/growthperclick/) · [X @growthperclick](https://x.com/growthperclick) · hello@iamamitkumar.dev

## Selected work

| Project | What it does | Stack & proof |
|---|---|---|
| [agent-guard](https://github.com/RavenRepo/agent-guard) | Edit-time and CI guardrails for Claude Code and Codex. Refuses shortcuts as agents try them (skipped tests, silenced type checks, masked exit codes, unverified "all tests pass" claims) and gates completion on real runs. | Python 3.10+, zero deps · Apache-2.0 · [docs](https://ravenrepo.github.io/agent-guard/) |
| [ladder](https://github.com/RavenRepo/ladder) | Empirical LLM cost routing. Trials cheaper models on a fraction of runs, checks results with an external verifier from a different model family, and promotes or demotes strictly on counted verdicts—never model self-confidence. | Python 3.11+, zero deps · MIT · [docs](https://ravenrepo.github.io/ladder/) |
| [Omikai-Bodhi](https://github.com/RavenRepo/Omikai-Bodhi) | AI-native terminal application with multi-provider LLM support, MCP integration, and multi-agent orchestration. | Rust · MIT |
| [Emocore](https://github.com/RavenRepo/Emocore) | Failure-first runtime governance layer that enforces deterministic behavioral bounds and halt rules on autonomous agent loops under sustained pressure. | Python · MIT |
| [notion-workx](https://github.com/RavenRepo/notion-workx) | CLI that compiles OpenAPI 3.x specs into deployable TypeScript Notion Worker projects with typed `worker.tool()` bindings. | TypeScript · MIT |
| [cachyossystem](https://github.com/RavenRepo/cachyossystem) | Reproducible, security-conscious Linux workstation setup (CachyOS + GNOME) for running coding agents, containers, and local databases—scripted and checkable phase by phase. | Shell · MIT |

## Building now (private, opening when ready)

- **Agent Harness:** multi-machine control plane for coding agents built on Temporal, NATS JetStream, PostgreSQL, and a Rust backend—single durable task ownership, full run provenance, and signed single-use approvals bound to exact requests.
- **Native desktop console:** Rust (GPUI) interface for the harness, built on a fork of MIT-licensed [Anywhere](https://github.com/mingo023/anywhere).
- **Calibrated risk gate:** routes yes/no, scoring, and risk-gate calls to a small decision model (~$0.0000123/call) enforced via Claude Code hooks; thresholds calibrated on labeled cases (0 unsafe, 25/26 accurate at current cut).
- **Graph engineering:** many agents research a question, their work is checked, and the results are stored as a graph that improves on each run.
- **Canon:** evidence-oriented governance for coding agents with offline preflight checks, typed judgments, and both CLI and MCP interfaces.
- **Multi-tenant SaaS delivery & security architecture:** modular monolith on NestJS/Fastify, TanStack Start, PostgreSQL 18 with strict RLS, self-hosted Keycloak, immutable digest-pinned AWS ECS deployments, and cross-model review gates.

## Open source

- [openclaw-mission-control#259](https://github.com/abhi1693/openclaw-mission-control/pull/259): dark mode across every page and component.

## Stack

- **Agent systems:** Claude Code, Codex, MCP, model routing, evals, multi-agent orchestration, calibrated decision gates.
- **Languages:** Rust, TypeScript, Python, SQL, Shell.
- **Infrastructure & reliability:** PostgreSQL (RLS, migrations, PITR), AWS (ECS Fargate, RDS, ECR, KMS, IAM/OIDC), Pulumi, Temporal, NATS JetStream, Docker/Podman, Linux, Tailscale.
- **Web:** TanStack Start, Next.js, NestJS/Fastify, Remix, Astro.

## Writing

- [growthperclick.com](https://growthperclick.com) — field notes on building and governing agent fleets.
- [playbook.growthperclick.com](https://playbook.growthperclick.com) — Hacker Playbooks field manual.

<details>
<summary>Earlier work</summary>

- [AgentsOps](https://github.com/RavenRepo/AgentsOps) — Goku multi-agent orchestration framework with schema-validated decision chains.
- [ai-interview-prep](https://github.com/RavenRepo/ai-interview-prep) — AI interview practice platform (Spring Boot, React, GPT-4, voice/avatar APIs).
- [nebulla-particle-library](https://github.com/RavenRepo/nebulla-particle-library) — Three.js + custom GLSL particle wave library (60k+ particles).
- Multi-tenant SaaS starter kits in Remix and Next.js.
- An 8-agent research system for Indian equities.
- A voice-driven desktop assistant on local LLMs.

</details>
