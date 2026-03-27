# Reference: browser MCPs for screenshots

Use this file when the user needs a concrete **browser-based MCP** to install or when comparing options.

## Browser MCPs you can enable

### 1. Browser MCP (real Chrome profile)

- **What it is:** MCP server + Chrome extension; automates **your** browser with your existing logins and cookies (good for SSO and sites that block headless automation).
- **Repo:** [github.com/BrowserMCP/mcp](https://github.com/BrowserMCP/mcp)
- **Site / docs:** [browsermcp.io](https://browsermcp.io)
- **Cursor config:** In `~/.cursor/mcp.json`, the server key is often `browsermcp`, for example:
  ```json
  "browsermcp": {
    "command": "npx",
    "args": ["-y", "@browsermcp/mcp@latest"]
  }
  ```
  The skill tells the agent to **prefer tools from `browsermcp`** when that server is connected.
- **Tradeoff:** You install both server (in Cursor MCP config) and the extension; keep the browser connected when capturing.

### 2. Playwright MCP (programmatic browser)

- **What it is:** Drives a browser via Playwright (often a separate browser instance); strong fit for **navigate + screenshot** without tying to your daily Chrome profile.
- **Examples:** Community packages such as `@playwright/mcp` or Microsoft’s Playwright MCP variants—use the README of the package you pick for the exact **Cursor MCP** JSON snippet (command + args).

### 3. Other IDE/browser integrations

- Cursor may expose **built-in** browser or automation tools depending on version and settings. Prefer whatever appears under your MCP servers list with **navigate** and **screenshot** tools.

## Cypress vs browser MCP for screenshots

- **Cypress Cloud MCP** ([Cypress docs](https://docs.cypress.io/cloud/integrations/cloud-mcp)) is aimed at **cloud run results** (failures, flakiness), not general “open URL and PNG.”
- For **repeatable** screenshots tied to tests, running Cypress with `cy.screenshot()` is valid but is a **test run**, not a generic MCP browser—keep that separate from this skill.

## Cursor configuration (high level)

1. Open **Cursor Settings → MCP** (or edit the MCP config file Cursor documents for your OS).
2. Add a server entry with the **command** and **args** from the chosen MCP’s README (often `npx` + package name, or a global binary).
3. Reload MCP / restart Cursor if tools do not appear.
4. Confirm the browser MCP exposes tools you need: at minimum **open URL** and **screenshot** (or snapshot + screenshot).

## Capability notes for agents

- Always **read the tool schema** before calling; different MCPs use different names for full-page vs viewport vs element capture.
- **Browser MCP** excels when the user must already be **logged in**.
- **Playwright MCP** excels when you want **clean, repeatable** sessions without relying on the user’s Chrome profile.
