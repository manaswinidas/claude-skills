---
name: capture-route-screenshot
description: >-
  Captures screenshots of a specific URL/route or a screen region using a connected
  browser automation MCP (navigate, wait for load, full page or element capture).
  Use when the user asks for a screenshot of a page, route, path, modal, or UI region,
  or to visually capture localhost/staging/production after navigation.
---

# Capture route or region screenshots

## Goal

Produce a reliable image of what the user sees (or should see) at a given URL, optionally scoped to one part of the page.

## Preferred output (chat + Desktop)

Unless the user says otherwise, deliver every capture **both** ways:

1. **Chat:** Run the browser MCP **screenshot** step so the **tool result** includes the image. Cursor normally shows that in the thread. Do not replace this with “file only” unless the user asks.
2. **Disk:** Save the same image under **`~/Desktop/Test-screenshots/`** (expand `~` to the user’s home directory on macOS/Linux). Create `Test-screenshots` if it is missing. Default filename: `<short-slug>-<YYYYMMDD-HHMM>.png`; use the user’s name if they specify one (e.g. `login.png`).
3. If the MCP returns **base64 or raw bytes**, decode and write that file to the Desktop path (or use a tool parameter that writes to a path, if available).
4. If the MCP writes to a temp path only, **copy** the file into `~/Desktop/Test-screenshots/` with the naming above and still rely on the tool output for chat when possible.

## Prerequisites

1. **Inputs from the user** (ask only if missing):
   - Base URL (e.g. `http://localhost:4010`) or a full URL.
   - Path or route (e.g. `/projects`) if they gave base + path separately.
   - Optional: CSS selector, `data-testid`, accessible name, or description of the region for a partial capture.

2. **Browser MCP**: A browser automation MCP must be enabled in Cursor. If none is available, say so and point the user to [reference.md](reference.md) under "Browser MCPs you can enable."

3. **Before calling any MCP tool**: List available tools for the browser server and read each tool’s schema (parameters, return shape). Do not guess argument names.

## Workflow

### 1. Build the URL

- If the user gives a full URL, use it as-is.
- If they give `baseUrl` + `path`, join without duplicating slashes (normalize `baseUrl` without trailing `/` and ensure `path` starts with `/` when it is a path).
- Confirm any need for **local dev server** (e.g. "start the app first") or **auth**; use the user’s real profile if the MCP drives their normal browser (see Browser MCP in reference).

### 2. Discover and use browser tools

- Identify the MCP server that provides **navigate/open URL**, **wait** (optional), and **screenshot** (full page, viewport, or element).
- **If the user has Browser MCP configured:** prefer tools from the MCP server named **`browsermcp`** (package `@browsermcp/mcp`) when it appears in the tool list— it drives their real Chrome profile via the extension (see [reference.md](reference.md)). If `browsermcp` is absent, use any other browser automation MCP that exposes the same capabilities.
- Navigate to the target URL.
- Wait for a stable state when the MCP supports it:
  - Prefer waiting for a **specific selector** the user cares about, or for **network idle** / **load** if exposed.
  - For SPAs, avoid capturing on the first paint only if the page clearly hydrates later.

### 3. Capture

- **Full route**: Prefer full-page screenshot if the tool supports it; otherwise viewport and note the limitation.
- **Part of screen**: Use element/selector screenshot if available; if not, capture the full page and state that a crop was not supported.
- Apply **[Preferred output (chat + Desktop)](#preferred-output-chat--desktop)** for where to persist files; if the user overrides with another path, follow their path but still show the capture in chat when the MCP supports it.

### 4. Report

- URL visited, whether capture was full page or element (and which selector), **absolute path** under `~/Desktop/Test-screenshots/`, and confirm the image appeared via the MCP tool in chat when applicable.

## If no browser MCP is connected

Tell the user:

> No browser automation MCP is connected. Add one in **Cursor Settings → MCP** (see [reference.md](reference.md) for options such as Browser MCP or Playwright MCP), then retry.

Do not fabricate images; do not substitute unrelated tools unless the user explicitly agrees.

## Additional resources

- MCP installation and capability notes: [reference.md](reference.md)
