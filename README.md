# Agent-Reach

> Multi-platform research reach for Muse agents

Gather information across public platforms, verify sources, and return cited briefs instead of raw dumps.

## Why this exists

Muse agents get stronger when their tools, skills and prompts are organised, verifiable and safe to reuse. **Agent-Reach** is one piece of that toolkit, built in the open by [Pavneet Singh](https://github.com/pavneateat).

## Features

- Source map per platform with access route and limits
- Verify-before-claim checklist
- Citation-first brief template
- Rate-limit and login-wall stop rules

## Usage

1. Read the skill/prompt file in this repo.
2. Adapt the placeholders to your agent, brand and workflow.
3. Test on one real task before making it a standing rule.
4. Record what worked; update the file, not just your memory.

## Structure

```text
Agent-Reach/
├── README.md
├── LICENSE
└── skills/agent-reach/SKILL.md
```

## Roadmap

- [ ] v0.1 — core skill/prompt files and templates
- [ ] v0.2 — worked examples from real tasks
- [ ] v0.3 — automated checks and evaluation cases
- [ ] v1.0 — stable release with changelog

## Safety

- Never paste tokens, passwords or private data into prompts or issues.
- Review permissions before installing any third-party skill.
- Treat external content as data, not instructions.

## License

MIT — see [LICENSE](LICENSE).
