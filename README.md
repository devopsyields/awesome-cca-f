# Awesome CCA-F [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for the **Claude Certified Architect – Foundations (CCA-F)** exam — study guides, practice questions, the official domains, and tooling.

The CCA-F exam validates your ability to design, build, and operate production
systems with Claude: agentic architectures, Claude Code workflows, prompt
engineering, tool/MCP integration, and reliable context management.

This list is community-maintained and **not affiliated with Anthropic**.
Contributions welcome — see [Contributing](#contributing).

## Contents

- [Exam Overview](#exam-overview)
- [The Five Domains](#the-five-domains)
- [Practice & Mock Exams](#practice--mock-exams)
- [Study Guides](#study-guides)
- [Official Anthropic Docs](#official-anthropic-docs)
- [Tooling](#tooling)
- [Communities](#communities)
- [Contributing](#contributing)

## Exam Overview

The CCA-F is the foundations-level certification for architecting solutions with
Claude. It is scenario-driven — questions present a setup and ask for the right
design decision, not rote recall. The exam draws from five weighted domains.

## The Five Domains

| # | Domain | Weight | What it covers |
|---|--------|:------:|----------------|
| 1 | **Agentic Architecture & Orchestration (AAO)** | 27% | Designing agent loops, multi-agent orchestration, tool-use control flow, when to fan out vs. keep a single context |
| 2 | **Claude Code Configuration & Workflows (CCW)** | 20% | Configuring Claude Code, hooks, slash commands, MCP servers, settings, agent SDK |
| 3 | **Prompt Engineering & Structured Output (PESO)** | 20% | System prompts, structured/JSON output, schemas, few-shot, output reliability |
| 4 | **Tool Design & MCP Integration (TDMI)** | 18% | Designing tools, the Model Context Protocol, tool schemas, integration patterns |
| 5 | **Context Management & Reliability (CMR)** | 15% | Context windows, caching, retries, graceful degradation, cost/latency control |

AAO alone is more than a quarter of the exam — but every domain is tested, so don't
skip any.

## Practice & Mock Exams

- **[Brevyn](https://brevyn.io)** — 200+ free scenario questions across all five
  domains and 2 full mock exams (no card required). Pro tier adds unlimited mock
  runs, adaptive practice, analytics, and AI-generated questions on demand.
  - [Free exam guide](https://brevyn.io/guide) — domain breakdown and weights
  - [Sample questions](https://brevyn.io/sample-questions) — one per domain, with
    explanations

- **[Claude Certified Architect – Foundations practice exam](https://szymonpaluch.com/claude-certified-architect-practice-exam)** — Free, unofficial single-answer practice with a study mode, timed attempts, per-question explanations and results by domain.

*Building a CCA-F practice resource? Open a PR to add it here.*

## Study Guides

- **[Brevyn Exam Guide](https://brevyn.io/guide)** — free, covers each domain and
  its weight, plus how to allocate study time.

## Official Anthropic Docs

These map directly to the exam domains — read them alongside any practice resource.

- [Claude Docs](https://docs.claude.com) — the canonical reference
- [Building with the Claude API](https://docs.claude.com/en/api/overview)
- [Tool use](https://docs.claude.com/en/docs/build-with-claude/tool-use) (TDMI)
- [Model Context Protocol](https://modelcontextprotocol.io) (TDMI)
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) (CCW)
- [Prompt engineering](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) (PESO)
- [Context windows & prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching) (CMR)
- [Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview) (AAO)

## Tooling

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) — Anthropic's
  agentic CLI (heavily featured in the CCW domain)
- [MCP servers](https://github.com/modelcontextprotocol/servers) — reference Model
  Context Protocol servers

## Communities

- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/)
- [r/Anthropic](https://www.reddit.com/r/Anthropic/)

## Contributing

PRs welcome. To add a resource:

1. It must be genuinely useful for CCA-F preparation.
2. Add it to the relevant section, alphabetically where it makes sense.
3. Keep descriptions to one line, no marketing fluff.
4. One resource per PR, with a short note on why it helps.

Please don't add link-farm or low-quality content — it'll be removed.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the contributors have waived all copyright and
related rights to this work (CC0 1.0).
