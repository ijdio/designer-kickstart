# 02 — Development tools

**Goal:** the basic toolchain installed the same way, kept up to date with one command, and checked: Node, Git,
GitHub CLI, Python, Playwright, Chrome with Claude in Chrome, and Figma connected to Claude.

**When:** after 01. Prompts 03 and 04 need Git and the GitHub CLI.

## Prompt

```text
Install and configure my basic development tools. Detect my OS and use its usual package manager (Homebrew on Mac,
winget on Windows), and a version manager for languages (mise, unless you find a good reason for another) so I can
upgrade everything later with one command. Keep a list of everything you install and how; we'll put it in a repo next.
Check what's already installed first and don't reinstall it.

1. Git: install, set my name, and set my email to my GitHub "noreply" address (ask me for my GitHub username).
   Default branch "main". Sensible defaults for pull (rebase) and line endings for my OS.
2. GitHub CLI (gh): install, log me in through the browser, and set it up as Git's credential helper. Check
   `gh auth status`.
3. Node: current LTS through the version manager, plus pnpm.
4. Python: current stable through uv (install uv; Python projects use `uv`, not bare pip).
5. Playwright: install it with its Chromium so you can take screenshots of pages at different screen sizes. Prove it
   by screenshotting https://example.com at 1440px and 390px wide and showing me both.
6. Chrome and Claude in Chrome: install Chrome if it's missing. Then read the current docs for Claude in Chrome
   and walk me through installing the extension and connecting it to Claude Code. I'll do the clicking; you tell me
   what to click. Test it by reading the title of a tab I have open.
7. Figma: read Figma's and Claude's current docs on the Figma MCP server (the remote server and the Figma desktop
   app's Dev Mode server), tell me which fits my Figma plan, and set it up. I'll do any sign-in. Test it by asking me
   for a Figma frame link and describing the frame's layers and styles back to me.
8. A code editor for looking at files: ask me whether I want one. If yes, VS Code with the Claude Code extension.

Finish with a table: tool, version, how it was installed, how to update it, and a pass/fail check you actually ran.
Anything that failed or needs me, list separately.
```

## You should end up with

- A table of tools with versions and a check that passed for each.
- Two Playwright screenshots, a working Claude in Chrome test, and Figma answering about a real frame.
- A list of install commands, ready for the repo in 04.

## Notes for refining

- Figma's Dev Mode server needs a paid seat with Dev Mode; the remote server works more widely. Let Claude check.
- The `design` plugin (critique, accessibility, handoff, Figma) comes in prompt 08.
