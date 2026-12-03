# 04 — Your system repo

**Goal:** one private GitHub repo for "my computer and my tooling". Changes to your setup and Claude config are made
there, research you do for your work is kept there, and Claude commits, pushes and merges on its own.

**When:** after 03 (Git rules in place, so this repo is built by them from the first commit).

## Prompt

```text
Create a private GitHub repo for my computer and my tooling, and make it the place every change to my setup goes
through. Suggest a name (something like "<my-username>-system"), then create it.

Layout (adjust if you have a better idea, but keep it simple and explain it in the README):
- README.md: what this repo is, the layout, how to set up a new computer from it.
- claude/: my global Claude instructions (CLAUDE.md), settings.json, and later my skills. Link these into ~/.claude
  so editing the repo is editing my live config (symlinks on Mac; on Windows use whatever works without admin rights
  and explain it). Move the settings.json and CLAUDE.md we made earlier in here.
- setup/: everything installed earlier (the dev tools) as a script I could re-run on a new machine (Brewfile on Mac,
  winget/mise files on Windows), plus an "update everything" script.
- projects.md: the repos I work on, one line each: name, link, where it is on this computer, how to run it.
  Start it with any repos already in my Dev folder.
- research/: research I do for my work, one folder per topic, Markdown, with a short summary at the top.
- docs/: static HTML pages ("docs") you make for me that are worth keeping.
- health/: dated health-check reports (we'll use it later).
- log.md: one line per change to my system, newest first: date, what, why.

Git for this repo follows the Git rules already in my global CLAUDE.md (it's my repo, so you merge your own PRs).
Add these rules to my global CLAUDE.md so every future session follows them:
- Any change to my computer's setup or Claude config is made in this repo, then applied, then logged in log.md.
- No AI attribution in commits or PRs.
- If something needs a secret, tell me where to put it (a password manager or a local .env), never the repo. Add a
  .gitignore here that keeps .env files, keys and credentials out.

Do the first change through those rules yourself (adding the README and layout) so I can see a PR open and merge.
Finish by showing me the repo URL, the merged PR link, and where my live Claude config now points.
```

## You should end up with

- A private repo on GitHub with the layout above and a first merged PR.
- `~/.claude/CLAUDE.md` and `settings.json` coming from the repo.
- A setup script that could rebuild this computer.

## Notes for refining

- Private repos on GitHub's free plan don't get auto-merge; Claude merges directly once it has checked the work.
- If the designer also wants this repo to hold Figma exports or screenshots, add an `assets/` folder and Git LFS here.
