# capture-route-screenshot

Cursor **Agent Skill** for capturing screenshots of a URL or screen region using browser automation (prefer **Browser MCP** / `browsermcp`), with a default save location on disk.

## Contents

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Instructions the agent follows (`/capture-route-screenshot`, or natural requests for page screenshots). |
| [reference.md](reference.md) | Browser MCP options, Cursor MCP setup notes, Cypress vs browser MCP. |

## Use in Cursor

**Project (this repo):** Cursor loads skills from `.cursor/skills/` when that path is part of the workspace (behavior can vary by Cursor version; if the skill does not auto-load, use the personal copy below).

**Personal (all projects):** Copy or symlink this folder to:

```text
~/.cursor/skills/capture-route-screenshot/
```

Then the agent can apply it whenever you ask for route screenshots.

## Prerequisites

1. **Local app** — For `http://localhost:4010`, run the dashboard dev stack (`npm run dev`, etc.) so the URL responds.
2. **Browser MCP (recommended)** — Install [`@browsermcp/mcp`](https://www.npmjs.com/package/@browsermcp/mcp) and the [Browser MCP](https://browsermcp.io) Chrome extension; connect a tab before asking for captures. See [reference.md](reference.md).
3. **Fallback** — If Browser MCP is disconnected, the agent may use another browser MCP or a one-off Playwright CLI screenshot; that uses a separate browser context and may not match your logged-in Chrome session.

## Typical ask

```text
/capture-route-screenshot http://localhost:4010/projects
```

Or: “Screenshot the model registry settings page at …”

Default output (unless you say otherwise): image in chat when the MCP returns it, plus a PNG under `~/Desktop/Test-screenshots/`. Override the path in your message if needed.

## Scope

Written for **ODH Dashboard**-style local URLs (e.g. port `4010`) but **URL-agnostic**. App behavior (feature flags, auth) lives in the main repository docs, not in this folder.
