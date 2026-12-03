# Designer kickstart: Cursor → Claude

A series of prompts that set up a designer's computer for working with Claude, then get them into a design workflow.
Paste each prompt into a new session in the **Claude desktop app → Code tab**, one at a time, in order. Each prompt
says what you should have when it's done. If something goes wrong, tell Claude what you see; you don't need to fix it yourself.

## Before the first prompt (by hand, ~10 minutes)

1. Install the **Claude desktop app** and sign in (a Pro or Max plan; Max if you'll use it all day).
2. Windows only: install **Git for Windows** (git-scm.com). Claude Code needs its Bash. Mac: nothing extra.
3. Have a **GitHub account** and know its username.
4. Install the **Claude** app on your phone and sign in with the same account.
5. In the Code tab, pick a folder to start in. Your home folder is fine for the first few prompts.

## The series

| # | Prompt | What it does |
|---|---|---|
| 01 | [Permissions and Remote Control](01-permissions-and-remote-control.md) | Claude stops asking before every command; you can drive it from your phone |
| 02 | [Development tools](02-dev-tools.md) | Node, Git, GitHub CLI, Python, Playwright, Claude in Chrome, Figma |
| 03 | [Your system repo](03-system-repo.md) | One private repo that holds your Claude config, setup and research, committed automatically |
| 04 | [How I like to work](04-working-preferences.md) | "doc" vs "artifact", keep research, links to files at the end of every answer |
| 05 | [Leave Cursor](05-migrate-from-cursor.md) | Save what's worth keeping from Cursor, then uninstall it |
| 06 | [Health check](06-health-check.md) | Memory hogs, leaks, startup clutter, disk; fixes only with your OK |
| 07 | [Design plugin and Figma loop](07-figma-loop.md) | Critique, accessibility, handoff; Figma frame → built page → compare |
| 08 | [Prototype playground](08-prototype-playground.md) | A sandbox with live preview inside the Claude app |
| 09 | [Design tokens and style guide](09-design-tokens.md) | Figma variables → tokens → a living style guide doc |
| 10 | [Your own skills](10-personal-skills.md) | Turn things you repeat into one-word commands |
| 11 | [Claude Code for Cursor users](11-claude-code-tour.md) | A hands-on 20-minute tour, in your own repo |

## How to talk to it

- Say what you want, not how. "Make the hero feel calmer" works; Claude will ask if it needs more.
- Paste screenshots straight into the message box. Drag in files and Figma links.
- If it's about to do something you don't like, press **Esc** and say so. Every change can be rewound.
- Prompts 01-06 are one-offs. 07-11 are the start of habits.
