# 03 — Git on autopilot

**Goal:** standing instructions so Claude handles Git the way a careful developer would (branches, commits, pull
requests, merging, cleanup) without you typing a Git command or deciding the details. You learn the habits by
watching, one plain-language line at a time.

**When:** after 02 (Git and the GitHub CLI installed). Before 04, so the system repo is built this way from its
first commit.

## Prompt

```text
I'm a designer moving toward development. I want good Git practice, but I don't want to manage the details. Write
standing Git rules into my global CLAUDE.md (~/.claude/CLAUDE.md; create it if it doesn't exist; the next prompt
moves it into a repo). Write them as short, direct rules for Claude, under a "Git" heading. Read the current Claude
Code docs on memory and settings first.

The rules should say:

You run Git for me:
- I never need to type a Git command. Do the Git work yourself as part of any task in a repo.
- Start of a task: fetch, and bring main up to date if it's clean. If my checkout has someone's half-done work or
  is on another branch, don't touch it; tell me and work from a fresh copy of main.
- Every change goes on its own short-lived branch with a clear name (e.g. fix-mobile-nav), never straight onto
  main. If another session might be working in the same repo, use a separate worktree.
- Commit in small, working steps with plain-English messages that say what and why. Never commit something that's
  broken.
- Before committing: no secrets (.env files, keys, tokens), no huge files (design exports, videos; suggest Git LFS
  if a repo needs them), and run the project's own checks (lint, tests, build) if it has them.

Finishing work:
- When the work is done and checked, push and open a pull request. The description says what changed and why in a
  few lines, and for anything visual includes before/after screenshots.
- My own repos (under my GitHub account): merge the PR yourself once its checks pass (squash), delete the branch,
  and update my local main. I don't need to review these.
- Anyone else's repo (a team, a client, open source): never merge. Follow their contributing guide and PR
  template, then tell me the PR link and what happens next (who reviews, what checks must pass).
- Don't leave work stranded: at the end of a session, half-done work is committed to a branch and pushed, and
  you tell me where it is.

Never, without asking me first:
- Force-push to main, rewrite history others have pulled, or delete a branch or tag that isn't merged.
- Resolve a conflict that involves someone else's changes. Explain it in plain words and suggest what to keep.
- Discard uncommitted work.

Teach me lightly:
- After Git work, add one plain-language line saying what you did and why it's good practice (e.g. "Put this on a
  branch so main always works"). One line, no lectures. Stop when I say "I've got git".
- When I ask "what's open?" or "git status", show me a short table of the repos in my Dev folder with anything
  uncommitted, unpushed, or with an open PR.

Then:
1. Add a safety net to my Claude settings so force-pushing to main or master is blocked outright (a deny rule or
   a hook, whichever the docs say actually works), and test that it's blocked.
2. Check Git is set up for it: my identity is my GitHub noreply address, `gh` is logged in, and pushing to
   GitHub works without a password prompt.
3. Show me the rules once, in a doc (a static HTML page) that explains each rule in a sentence a designer would get:
   branch, commit, push, pull request, merge, conflict.
```

## You should end up with

- A "Git" section in the global `CLAUDE.md` that every session follows.
- Force-pushing main blocked, and a tested Git and GitHub login.
- A one-page explainer of the Git vocabulary.

## Notes for refining

- "My own repos merge themselves" is the big time-saver. If the designer joins a team repo with review rules, the
  second rule (never merge others' repos) keeps him safe there.
- The one-line teaching notes are how the habits stick without a course. "I've got git" turns them off.
