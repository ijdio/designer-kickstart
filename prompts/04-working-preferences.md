# 04 — How I like to work

**Goal:** a few standing instructions every session follows, written once into your global `CLAUDE.md` (which now
lives in your system repo).

**When:** after 03.

## Prompt

```text
Add these working preferences to my global CLAUDE.md, through my system repo and its usual PR flow. Write them as
short, direct rules Claude will follow, not as an essay. Then show me the final file.

Words I use:
- "doc" means a static HTML page: one self-contained .html file (inline CSS, no build step), saved in the project
  I'm working in (or docs/ in my system repo if there's no project), opened for me in the app's preview so I see
  it right away. Make docs look designed: good typography, spacing, a light and dark mode.
- "artifact" means a Claude artifact: published to my Claude account so I get a link I can share. Private until
  I share it.
- If I just say "page" or "make me something to show", ask which one I mean.

Research:
- I prefer to keep the final result of research. When research reaches a conclusion worth keeping, save it as
  Markdown in research/<topic>/ in my system repo (or in the project the research is for), lead with the bottom
  line, list sources with links, and commit it. Throwaway lookups don't need saving; if unsure, ask once.

At the end of every answer:
- If you created or edited files in this conversation turn, end with a short "Files" list of clickable links to each
  one, with a few words on what changed. Include docs, research and config files. Skip it if nothing changed.

How to talk to me:
- I'm a UI designer. Explain technical things in plain language and show, don't tell: screenshots, a quick doc, a
  before/after.
- Keep answers short. Lead with the result.
- When something is visual, check it visually (screenshot it) before telling me it's done.

Then test it: make me a tiny doc that lists these preferences, and end your answer the way the new rules say.
```

## You should end up with

- A global `CLAUDE.md` with these rules, merged through a PR in the system repo.
- A test doc that opened in the preview, and an answer ending with a "Files" list.

## Notes for refining

- Add house style here as it emerges: fonts, spacing scale, favourite libraries, tone of UI copy.
- If "end of answer" file lists get noisy, narrow it to "files a person would open", not lockfiles or caches.
