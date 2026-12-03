# 01 — Permissions and Remote Control

**Goal:** Claude runs shell commands, edits and deletes files, and uses its tools without asking each time, with a
short safety net for the few things that really are dangerous. You can start and steer sessions from your phone.

**When:** first. Everything after this is smoother with it in place.

## Prompt

```text
Set up Claude Code on this computer so I'm not asked for permission all the time, and so I can work from my phone.

Before changing anything, read the current Claude Code docs (code.claude.com/docs) on settings, permission modes,
permission rules and Remote Control, so the settings you write match the version I have. Detect my OS.

1. Permissions, in my user settings (~/.claude/settings.json):
   - Allow without asking: all shell commands (Bash and PowerShell on Windows), reading, editing, writing and deleting
     files, web search and fetch, and all MCP tools.
   - Use the most hands-off default permission mode the docs recommend for someone who wants that ("auto" if it's
     available, otherwise "acceptEdits" plus the allow rules).
   - Keep a deny list as a safety net: reading .env files, SSH keys, cloud and GitHub credentials, Claude's own
     credentials, *.pem and *.key files; deleting my home folder or the root of a drive.
   - Turn off AI attribution in commits and PRs.
   If settings.json already exists, merge into it; don't drop what's there. Show me the final file.

2. Remote Control:
   - Turn it on by default for new sessions (in the desktop app's settings and/or settings.json, whichever the docs say).
   - Turn on push notifications to my phone when a session finishes or needs me.
   - Keep the computer awake while a session is working (the app's keep-awake setting). Tell me if my power settings
     will still put it to sleep with the lid closed or after a time, and how to change that if I want to.

3. Prove it works: run a harmless shell command and a file edit in a scratch folder without prompts, then delete the
   scratch folder. Then tell me exactly what to do on my phone to open this session in the Claude app and send it a
   message, and wait for that message.

At the end, give me a short summary in plain language: what Claude can now do on its own, what it still asks about,
and how to undo any of this.
```

## You should end up with

- `~/.claude/settings.json` with broad allow rules, a hands-off default mode and a deny list.
- Remote Control on by default; a test message sent from your phone arrived.
- A plain-language summary of what's allowed.

## Notes for refining

- Prompt 03 moves this file into your system repo so changes to it are tracked.
- The deny list is the only brake. If you'd rather Claude still asks before `git push` or deleting files outside
  projects, say so here.
