# 07 — Design plugin and the Figma loop

**Goal:** Claude's design skills installed (critique, accessibility review, handoff specs, UX copy, research
synthesis), and one full loop run: a Figma frame built as a real page, screenshotted, compared with the design, fixed.

**When:** after 02 (Figma and Playwright working).

## Prompt

```text
Set me up for design work with Claude, then run one full Figma-to-code loop with me.

Part 1, the design plugin: find Anthropic's "design" plugin in the plugin marketplace (read the current docs on
installing plugins), install it, and list its skills in one line each. If it brings its own Figma connector, tell me
whether it replaces or duplicates the one from prompt 02, and keep only one.

Part 2, the loop. Ask me for a Figma frame link. Then:
1. Read the frame through the Figma connector: layout, spacing, type styles, colours, components, and any variables.
2. Build it as a doc (one static HTML page) in a new folder loops/<frame-name>/ in my system repo. Use the real
   values from Figma, not guesses. Use CSS variables for colours and spacing.
3. Screenshot it with Playwright at the frame's width, and get an image of the Figma frame.
4. Put them side by side in a comparison doc and list every difference you can see: spacing, type, colour,
   alignment, missing elements. Fix them and repeat until the differences are below what I'd notice (max 3 rounds).
5. Also screenshot it at 390px wide and tell me what breaks on mobile.
6. Run the accessibility review skill on it and the design critique skill on the Figma frame, and summarise both
   in five bullets each.

Finish with the comparison doc open, and tell me where Claude was accurate and where it guessed, so I know how much
to trust it.
```

## You should end up with

- The design plugin installed, one Figma connector.
- A built page that matches a real frame, with a side-by-side comparison and an accessibility and critique summary.
- A feel for how close "Figma to code" gets on its own.

## Notes for refining

- Try a simple frame first (a card or a settings screen), then a full page.
- The design plugin's skills run when you ask naturally: "critique this", "is this accessible", "write the handoff spec".
