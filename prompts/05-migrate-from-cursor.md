# 05 — Leave Cursor

**Goal:** everything worth keeping from Cursor is saved or moved into Claude, then Cursor is uninstalled cleanly.

**When:** after 04, once the system repo exists to hold what's saved.

## Prompt

```text
I'm moving from Cursor to Claude. Find everything useful Cursor has on this computer, move it across, then uninstall
Cursor. Detect my OS and look in Cursor's usual places (its app data / Application Support folder, ~/.cursor, and
.cursor folders or .cursorrules files in my projects).

Step 1, inventory (read only, change nothing). Show me a table of what you found and what you propose for each:
- Rules and instructions: global "Rules for AI", .cursorrules and .cursor/rules/*.mdc in my projects. Proposal:
  rewrite into CLAUDE.md files (global ones into my global CLAUDE.md, project ones into that project's CLAUDE.md).
- MCP servers in Cursor's mcp.json. Proposal: add the same servers to Claude Code. Never copy secrets into the repo.
- Editor settings, keybindings, snippets and the extension list. Proposal: if I kept an editor in prompt 02, move
  them to it; otherwise save them in my system repo under cursor-archive/ in case I want them later.
- Chat history and notepads: list my projects with history and how much. Proposal: pull out anything that looks like
  reusable prompts, decisions or research into Markdown in cursor-archive/, not the whole history.
- Anything else you find that I might miss.

Step 2, wait for my OK on the table, then do it, through my system repo's PR flow, and log it in log.md.

Step 3, uninstall Cursor: quit it, uninstall the app the normal way for my OS, then list the leftover folders and
their sizes and ask me before deleting them. Check that the `cursor` command and any shell or PATH entries are gone.
Don't remove anything shared with VS Code.

Finish with: what was moved where, what was archived, what was deleted, and the PR link.
```

## You should end up with

- Cursor rules rewritten as `CLAUDE.md`; MCP servers re-added to Claude Code.
- A `cursor-archive/` folder in the system repo with settings and useful bits of chat history.
- Cursor uninstalled, leftovers removed only after you said yes.

## Notes for refining

- Cursor stores chat history in a SQLite database. Claude can read it, but only extract what's worth keeping.
- If the designer has client projects with `.cursorrules`, those `CLAUDE.md` changes belong in each project's own
  repo, not the system repo.
