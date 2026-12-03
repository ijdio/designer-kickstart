# 10 — Claude Code for Cursor users

**Goal:** a hands-on tour of the things that work differently from Cursor, done in a throwaway repo so it sticks.
About 20 minutes.

**When:** any time; good right after 08, or earlier if things feel unfamiliar.

## Prompt

```text
I'm coming from Cursor. Give me a hands-on tour of Claude Code in the Claude desktop app. Use a throwaway Git repo
in my Dev folder as the sandbox (create it now with a small HTML page in it; delete it at the end). Read the current docs first so everything you show me exists in my version. One thing at a time:
explain it in two sentences, have me try it, wait for me, then move on. Compare to Cursor where it helps.

Cover:
1. The basic loop: ask, watch it work, interrupt with Esc, and rewind (undo a change and the conversation with it).
2. Plan mode: ask for a plan before a bigger change, edit the plan, then let it go.
3. Giving context: pasting screenshots, dragging files in, @-mentioning files, pasting a Figma link.
4. The preview and the in-app browser: seeing the page live, and asking Claude to click through it.
5. The diff view and my Git rules: review a change, then watch it go onto a branch, into a PR and get merged.
6. Sessions: several at once on different things, each in its own worktree, and picking them up from my phone.
7. CLAUDE.md and skills: where my preferences live and how to change them by just asking.
8. Models and effort: when a faster model is fine and when to ask for more thinking.
9. Scheduled tasks: asking Claude to do something every morning or every week.
10. When it goes wrong: how to tell it, how to rewind, and how to start fresh.

At the end, make me a one-page cheat sheet doc of everything we covered (shortcuts and phrases, not prose), save it
in my system repo's docs/, and open it.
```

## You should end up with

- Having tried each feature once, in a repo where nothing can break.
- A one-page cheat sheet doc in the system repo.

## Notes for refining

- Biggest mindset shift from Cursor: less "edit this file with me", more "here's the outcome, show me when it's done".
  The tour should make that point with an example.
