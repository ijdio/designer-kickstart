# 06 — Health check

**Goal:** find what's slowing the computer down (memory hogs, apps whose memory keeps growing, startup clutter, full
disk) and fix it, but only the fixes you approve.

**When:** any time after 03; worth repeating monthly.

## Prompt

```text
Do a health check on my computer. Detect my OS. Diagnose first and change nothing until I've approved the fixes.

1. Snapshot: OS version, uptime, CPU, RAM and how much is in use, swap/compressed memory, disk space per drive,
   battery health if it's a laptop, temperature or throttling if you can see it.
2. Memory: the top processes by memory and CPU, grouped by app (browsers and Electron apps have many processes).
3. Leaks: sample memory per process three times, five minutes apart (run it in the background and carry on), and
   flag anything that grows steadily while idle. Tell me which apps those are and the usual cause.
4. Startup and background: login items, launch agents/daemons or startup apps and services, scheduled tasks,
   menu-bar or tray apps. Flag what's unnecessary, abandoned (from uninstalled apps), or heavy.
5. Disk: biggest folders in my home folder, caches, old installers, Xcode/node_modules/Docker/browser caches,
   duplicate downloads, the trash. Estimate what's safe to reclaim.
6. Hygiene: pending OS updates, outdated apps from my package manager, browser extension count.

Write the result as a doc (a static HTML page) saved in health/<today's date>/ in my system repo: a summary at the
top in plain language (what's fine, what's not), then findings, then a numbered list of proposed fixes, each with
what it does, what it frees up, risk (low/medium/high) and how to undo it. Open it for me.

Then wait. I'll reply with the numbers I approve. Apply only those, measure again, add a "before/after" section to
the doc, log the changes in log.md and commit through the repo's PR flow. Never delete personal files, and never
remove an app without naming it to me first.
```

## You should end up with

- A dated health report doc in the system repo with a plain-language summary and numbered fixes.
- Only approved fixes applied, with before/after numbers.

## Notes for refining

- To make it monthly, ask Claude afterwards: "schedule this health check for the first Monday of each month and send
  me the summary".
- Designers' usual culprits: Figma desktop and Chrome tabs, Adobe background services (CCXProcess, Core Sync),
  font managers, old Sketch/XD plugins, huge Downloads folders.
