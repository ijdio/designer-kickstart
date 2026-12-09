# Rasa 02 — Get to know the device and how to build for it

**Goal:** Claude reads the Rasa repo, looks at the device without changing anything, and explains to you what Rasa
is, what runs on it, what must never be touched, and how a change goes from your computer to the screen. You end
with a short guide in your own words and a first small change to try.

**When:** after [01](01-ssh-access.md), once `ssh rasa true` works.

## What to know before you start

- **Rasa** is a Kindle (11th generation, the basic 2022 model): a 6" greyscale e-ink screen, 1072 × 1448 pixels
  at 300 ppi, 16 shades of grey, touch, a small ARM processor and very little memory. It's **jailbroken**, so we
  can run our own software on it.
- **Two apps share the screen.** Amazon's own Kindle interface is still there. The one we use and build for is
  **KOReader**, an open-source reading app, started from the "KOReader" item in the Kindle library. A plugin
  called **Simple UI** gives KOReader its home screen and bottom bar.
- **What we build** are KOReader plugins, written in Lua, kept in the `ijdio/rasa` repo under `koreader/plugins/`:
  the offline library and its search, a lights remote and an Apple TV remote, drawn with a shared look
  (`kindlekit/`). Some of them talk to a server on Rasa's home network, where Rasa lives. That's also the only
  place you can reach it over SSH from.
- **Never let it update.** A Kindle software update would undo the jailbreak, so updates are blocked on purpose.
  Never choose "Update your Kindle" or "check for updates", and never undo the block.
- **E-ink design is its own thing:** no colour, no animation, slow full-screen refreshes that can leave faint
  ghosts, and fingers on a small screen. Big targets, strong contrast, few redraws, lists over grids.
- **Picta**, a colour Kindle, runs code from the same repo. A change to a shared plugin reaches it too.

## Prompt

```text
I co-manage and develop for Rasa, a friend's jailbroken Kindle 11 on their home network, which agents change over
SSH (`ssh rasa`, set up already). Help me
understand it and how to develop for it. Read first, look second, change nothing on the device in this session.

1. Get the latest ijdio/rasa: if it's in my Dev folder, `git -C <Dev folder>/rasa pull`; if not, check
   `gh auth status` (sign me in with `gh auth login` if needed), then `gh repo clone ijdio/rasa <Dev folder>/rasa`.
   If GitHub says the repo doesn't exist, I haven't accepted the invitation yet: send me to
   github.com/ijdio/rasa/invitations and wait.
   Then read its CLAUDE.md, README and docs/device.md (the device's own guide) first, then everything else in
   docs/ (skim docs/simpleui-research/ from its synthesis), library/README.md, and the plugins in koreader/plugins/
   (main.lua of each, and kindlekit/). The CLAUDE.md rules apply to everything you do on Rasa: follow them.
2. Look at the device, read-only:
   - `ssh rasa true` (a timeout means asleep: ask me to wake it, try once more, never loop).
   - What's installed: KOReader's version, the plugins in /mnt/us/koreader/plugins, free space on / and on /mnt/us,
     what's in /mnt/us/documents and /mnt/us/library.
   - Whether KOReader is open (`ps | grep [r]eader.lua`). If it is, I may be reading: don't touch the screen.
   - A screenshot of the screen, using the framebuffer dump and tools/fb2png.cjs as the repo describes. Show it to me.
3. Then explain it to me, as someone who designs interfaces but hasn't worked on a device like this:
   - The layers: Amazon's system, the jailbreak and its tools, KOReader, Simple UI, our plugins. What each does and
     which ones I can change.
   - The rules that protect the device, and why: updates stay blocked; write only under /mnt/us (the system drive is
     read-only and nearly full); KOReader rewrites its settings files when it quits, so settings are changed with
     KOReader stopped and from a snapshot; nothing is edited on the device itself, every change lives in the repo
     and is pushed; only one session changes the device at a time; no secrets on the device or in the repo.
   - What talks to the server on Rasa's home network (and what that server does), and what runs on Rasa alone.
   - The development loop, step by step: edit a plugin in the repo, push it to the device, restart KOReader (the
     exact command in the repo), drive it with tools/tap.lua, take a screenshot and look. Where Lua runs (on the
     device; I don't need Lua installed). How to see logs and errors when a plugin fails.
   - What designing for this screen means: greys only, refresh and ghosting, touch target size, the kindlekit look.
     Show me where the existing plugins do this well.
   - That the same plugins run on Picta, a colour Kindle, so device facts (screen size, input device) are never
     hard-coded.
4. Write it up as rasa-guide.md in my system repo (or in the Dev folder if I don't have one): one page, plain
   words, the rules first. Link to the rasa repo files rather than copying them.
5. Suggest three small first changes I could make, smallest first (for example: a label or spacing on one of the
   plugin screens, a new sleep-screen image, a home-screen tweak in Simple UI). For each: which files, how I'd see
   the result, and what could go wrong. Don't make any of them yet.

Changes to the rasa repo go through pull requests. Ask me before merging anything there, and before restarting
KOReader or doing anything that changes what's on the screen.
```

## You should end up with

- The `ijdio/rasa` repo on your computer, and a screenshot of Rasa's screen taken by Claude.
- A one-page `rasa-guide.md` that explains the device, the rules and the development loop in your words.
- Three first changes to choose from, none made yet.

## Notes for refining

- The device's facts and history (jailbreak, how SSH starts at boot, what was changed and when) are in the rasa
  repo's `docs/device.md`, a copy of Rasa's owner's private notes. If Claude keeps asking for something
  missing, add it to the rasa repo, not here: this repo is public.
- Picta lives in its own repo. If the co-maintainer shouldn't change shared plugins, say so in the rasa repo's
  CLAUDE.md.
