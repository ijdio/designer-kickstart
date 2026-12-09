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
| 03 | [Git on autopilot](03-git-autopilot.md) | Standing rules: Claude branches, commits, opens PRs and merges your own repos; you learn by watching |
| 04 | [Your system repo](04-system-repo.md) | One private repo that holds your Claude config, setup, projects list and research, committed automatically |
| 05 | [How I like to work](05-working-preferences.md) | "doc" vs "artifact", keep research, links to files at the end of every answer |
| 06 | [Leave Cursor](06-migrate-from-cursor.md) | Save what's worth keeping from Cursor, then uninstall it |
| 07 | [Health check](07-health-check.md) | Memory hogs, leaks, startup clutter, disk; fixes only with your OK |
| 08 | [Design plugin and Figma loop](08-figma-loop.md) | Critique, accessibility, handoff; Figma frame → built page → compare |
| 09 | [Get-repo skill](09-get-repo-skill.md) | "Get me that repo" / "find a library that does X": found, vetted, running, recorded |
| 10 | [Claude Code for Cursor users](10-claude-code-tour.md) | A hands-on 20-minute tour in a throwaway repo |

## Rasa, the Kindle

Two prompts for co-managing and developing for Rasa, a friend's jailbroken Kindle, after 01-03 above:

| # | Prompt | What it does |
|---|---|---|
| R1 | [Ask for SSH access](../rasa/01-ssh-access.md) | A key for this computer, and the message to send so it's added to the device |
| R2 | [The device and how to build for it](../rasa/02-device-and-development.md) | Claude reads the repo, looks at the device, explains the rules and the development loop |

## How to talk to it

- Say what you want, not how. "Make the hero feel calmer" works; Claude will ask if it needs more.
- Paste screenshots straight into the message box. Drag in files and Figma links.
- If it's about to do something you don't like, press **Esc** and say so. Every change can be rewound.
- You never need to type a Git command. Say "what's open?" to see where your work stands.
- Prompts 01-07 set things up once. 08-10 are the start of habits.
