# 10 — Your own skills

**Goal:** the things you ask for again and again become skills: saved instructions Claude follows when you name them
(`/critique`) or when the request matches. Kept in your system repo.

**When:** after a week or two of use, once you know what you repeat. Re-run whenever you notice a new habit.

## Prompt

```text
Help me turn the things I repeat into skills. Read the current Claude Code docs on skills first.

1. Look through my recent Claude Code sessions (the transcripts on this computer) and my system repo's log.md, and
   list the requests I've made more than once, with how often and an example. Suggest which would make good skills.
2. Unless I pick others, start with these, each as a skill in claude/skills/ in my system repo, linked so they're
   live everywhere:
   - "doc": make a static HTML page the way my CLAUDE.md describes, with a template that has my typography,
     light/dark mode and a header with date and title.
   - "shots": screenshot a page or prototype at 1440, 1024, 768 and 390px wide and show them in one comparison doc.
   - "match-figma": the build-compare-fix loop from prompt 07 for a given frame link and page.
   - "handoff": write a developer handoff spec for a frame or prototype (layout, tokens, states, responsive rules,
     edge cases) as a Markdown file next to it.
   - "tokens-sync": re-pull tokens from Figma and show what changed.
3. Keep each skill short and specific; reuse the design plugin's skills where they already do the job rather than
   copying them.
4. Test each skill once on something real and fix what doesn't work.

Commit and merge through the repo's PR flow. Finish with a one-line list of my skills and how to trigger each.
```

## You should end up with

- Five or so personal skills in the system repo, tested, live in every session.

## Notes for refining

- A skill is just a folder with a `SKILL.md`. The designer can edit them by hand or say "change my doc skill so...".
