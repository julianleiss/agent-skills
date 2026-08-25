# AGENTS.md

This repository publishes Agent Skills for https://julianleiss.com. It contains no application code.

- The canonical copy of `skills/julianleiss-portfolio/SKILL.md` lives in the (private) site repo and is mirrored here and at `https://julianleiss.com/.well-known/agent-skills/julianleiss-portfolio/SKILL.md`. Keep the three identical; the published index carries a sha256 digest of the file.
- `plugin.json` must keep the `$schema` of Agent Plugins 1.0.0 and a lowercase, hyphenated `name`.
- Do not add MCP configuration inline in `plugin.json` (the spec forbids it); the MCP servers are hosted, see README.
- When endpoints on the site change, update the SKILL.md "How to read the site" section and the README table together.
