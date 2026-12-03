# 08 — Prototype playground

**Goal:** a sandbox repo for quick interactive prototypes, with a live preview inside the Claude app, so you can say
"make the button bounce" and watch it change.

**When:** after 02 and 03.

## Prompt

```text
Make me a prototype playground: a place to build quick interactive prototypes and see them live while we talk.

1. Create a new private GitHub repo called "playground" in my Dev folder (ask where that is if I haven't got one).
   Vite with plain HTML/CSS/JS by default, and a ready-made option for React + TypeScript when a prototype needs
   components. Keep the setup as small as possible; explain it in the README in five lines.
2. Structure: one folder per prototype (prototypes/<name>/), an index page that lists them as a simple list with
   a date and one line each, and a shared styles/ folder for tokens we'll add later.
3. Set up the preview so it runs inside the Claude app: add a .claude/launch.json for the dev server and start it.
   Check the page loads and has no console errors.
4. Build a first prototype with me: ask me what. If I don't know, make a card with hover, press and loading states,
   and let me ask for changes and watch them appear.
5. Show me how to share a prototype: as an artifact (a link), and as a deployed preview if that's easy (for example
   GitHub Pages). Pick the simpler one and set it up.
6. Write the rules for this repo in its CLAUDE.md: new prototypes get their own folder; screenshot at desktop and
   mobile width before saying something is done; commit and merge through a PR the way my system repo does.

Finish with the preview open on my first prototype, and the repo link.
```

## You should end up with

- A `playground` repo with a live preview in the Claude app and a first prototype.
- A way to share a prototype by link.

## Notes for refining

- If the designer works in a team codebase (React, Tailwind, a component library), set the playground's defaults to
  match it so prototypes transfer.
- Register the playground in the system repo's README so future sessions know it exists.
