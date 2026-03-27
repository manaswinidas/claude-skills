# claude-skills

Personal collection of **Claude / Cursor agent skills** — folders with `SKILL.md` that teach the agent how to run a workflow. Same idea across products; only the install paths differ. Cursor documents theirs [here](https://cursor.com/docs).

## Using a skill from this repo

1. **Install the skill** where your client loads skills from:

   | Client | Typical personal skills directory |
   |--------|-----------------------------------|
   | **Cursor** | `~/.cursor/skills/<skill-name>/` |
   | **Claude Code** | `~/.claude/skills/<skill-name>/` |

   **Symlink (recommended)** — Edits in this repo stay in sync with what the agent sees; no duplicate copies.

   From the **root of this repository** (`claude-skills`), pick the directory that matches the tool you use (or both):

   ```bash
   # Cursor
   mkdir -p ~/.cursor/skills
   ln -s "$(pwd)/capture-route-screenshot" ~/.cursor/skills/capture-route-screenshot

   # Claude Code
   mkdir -p ~/.claude/skills
   ln -s "$(pwd)/capture-route-screenshot" ~/.claude/skills/capture-route-screenshot
   ```

   `$(pwd)` expands to an absolute path, which `ln -s` expects for the target. To change or redo a link, remove it first (e.g. `rm ~/.cursor/skills/capture-route-screenshot`).

   **Copy instead** — If you prefer not to use symlinks (e.g. a frozen snapshot), use `cp -R capture-route-screenshot ~/.cursor/skills/` and/or `~/.claude/skills/` after `mkdir -p`.

   **Project-local (Cursor):** You can mirror skills under this repo’s `.cursor/skills/` for workspace-scoped loading (behavior depends on your Cursor version). Claude Code may pick up project skills under `.claude/skills/` — check your version’s docs.

2. **Depend on the right tools** — Each skill’s `SKILL.md` lists prerequisites (for example, a Browser MCP for screenshots). See the skill folder’s README for details.

3. **Invoke it** — Use the skill name in a slash command if your setup supports it, or describe what you want in natural language; the agent matches the skill from its description.

### capture-route-screenshot

Captures screenshots of a URL or page region via browser automation MCP, with optional saves under `~/Desktop/Test-screenshots/`.

- **Folder:** [capture-route-screenshot/](capture-route-screenshot/)
- **Full usage:** [capture-route-screenshot/README.md](capture-route-screenshot/README.md)

## More skills to come

Additional skills will land in this repository over time; each will live in its own directory next to `capture-route-screenshot/`.
