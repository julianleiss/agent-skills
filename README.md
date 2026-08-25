# julianleiss/agent-skills

Agent Skills and an [Agent Plugins](https://agent-plugins.org) manifest for **julianleiss.com** — the portfolio of Julián Leiss, independent designer (Buenos Aires). They teach AI agents how to read the site (markdown twins, MCP servers, NLWeb `/ask`, A2A) and how to check availability, pricing and contact.

## Install

```sh
npx skills add julianleiss/agent-skills
```

or point your agent at the live index: `https://julianleiss.com/.well-known/agent-skills/index.json`.

## Contents

- `skills/julianleiss-portfolio/SKILL.md` — when to use the site and how to read it.
- `skills/julianleiss-hiring/SKILL.md` — availability, rates (USD 50–100/h), engagement formats, how to prepare a brief.
- `skills/julianleiss-agent-api/SKILL.md` — MCP servers, NLWeb `/ask`, A2A, OpenAPI: calling the site from code.
- `plugin.json` — Agent Plugins 1.0.0 manifest (`$schema: https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`).
- `AGENTS.md` — instructions for coding agents working in this repo.

## Live surfaces (no authentication)

| Surface | URL |
|---|---|
| Overview | https://julianleiss.com/llms.txt |
| Agent view | https://julianleiss.com/agent.md |
| MCP (portfolio tools) | `POST https://julianleiss.com/mcp` — card: `/.well-known/mcp/server-card.json` |
| MCP (docs) | `POST https://julianleiss.com/mcp/docs` — card: `/.well-known/mcp/docs/server-card.json` |
| NLWeb ask | `GET/POST https://julianleiss.com/ask` |
| A2A | `POST https://julianleiss.com/a2a` — card: `/.well-known/agent-card.json` |

## License

The skill text and manifest in this repository are MIT-licensed. The content of julianleiss.com (text, images, case studies) is **not** — it may be read and cited, not reused.
