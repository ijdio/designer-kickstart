# 09 — A skill to find repos and bring them in

**Goal:** one skill for "get me that repo", "find something that does X", and "use this in my project". Claude
finds it, vets it, brings it onto your computer or into your project, gets it running, and records it, so you never
fiddle with cloning, installing or setup.

**When:** after 04 (the skill lives in your system repo) and 03 (it follows your Git rules).

## Prompt

```text
Create a skill called "get-repo" in claude/skills/ in my system repo, linked so it's live in every session. Read the
current Claude Code docs on skills first. It should trigger when I say things like "get me the repo for ...",
"find a repo / library that does ...", "bring in <GitHub link>", "set up <project>", or "use <library> in this
project". Keep SKILL.md short and specific. It should do this:

1. Find it.
   - If I give a link or a name, use that.
   - Otherwise search my own GitHub account and organisations first, then public GitHub (gh search). For public
     results, show me a shortlist of 3-5 as a simple list: what it does, stars, last commit, license, and whether
     it looks maintained (open issues, recent releases). Recommend one, and wait for me to pick.
2. Decide how to bring it in, and say which in one line:
   - "Work on it": clone it into my Dev folder (one level deep). If it isn't mine and I want to change it, fork it
     first and keep the original as "upstream".
   - "Use it in this project": add it as a dependency with the project's own package manager, rather than copying
     code. If I only want one component from it, copy just that, keep its license notice, and note where it came from.
3. Be careful with code that isn't mine: before installing anything from a public repo, read its install scripts
   (package.json scripts, postinstall, setup files) and tell me if anything looks off. Never run a script that
   downloads and executes something else without asking.
4. Get it running: read the README and contributing guide, use the versions it asks for (.nvmrc, .tool-versions,
   pyproject), install dependencies, copy .env.example to .env and ask me for any values (never commit .env), then
   run it (dev server with the app's preview, or its tests) and show me a screenshot or the test result.
5. Give it instructions: if it's my repo and has no CLAUDE.md, write a short one (what it is, how to run, how to
   check it). If it's someone else's, keep my notes private and uncommitted, the way the docs recommend.
6. Record it: add it to a projects list in my system repo (name, link, local path, what it is, how to run it) and
   a line in log.md, through the usual PR flow.
7. Report in five lines: where it is, how to run it, what I can try first, anything that needs me.

Then test the skill twice: once with one of my own repos (ask me which), and once with a search ("a React
component for drag-and-drop lists"; stop after the shortlist unless I pick one). Fix whatever didn't work.
```

## You should end up with

- A tested `get-repo` skill in the system repo, live in every session.
- A projects list in the system repo that grows each time it's used.

## Notes for refining

- The projects list is what lets a future session (or another computer) know what's on this one. Prompt 04 starts
  it; this skill appends to it.
- If the designer works in a team org on GitHub, name the org in the skill so it searches there first.
