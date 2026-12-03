# 09 — Design tokens and a living style guide

**Goal:** colours, type, spacing, radii and shadows pulled from a Figma file into tokens that code uses, and a style
guide doc generated from them, so design and prototypes stay in step.

**When:** after 07 and 08.

## Prompt

```text
Turn my Figma design system into tokens and a living style guide. Ask me for the Figma file link.

1. Read the file's variables and styles through the Figma connector: colours (with light/dark modes if there are
   any), type styles, spacing, radii, shadows, breakpoints. Tell me what's there and what looks inconsistent
   (near-duplicate colours, one-off sizes, names that don't follow the pattern), before writing anything.
2. Write the tokens in the playground repo's styles/ folder as a tokens.json (in the W3C design tokens format) and
   generate tokens.css (CSS variables) from it with a small script, so tokens.json is the one source.
3. Make a style guide doc: every token shown visually (swatches with names and contrast ratios against the
   background, the type scale as real text, spacing as bars, radii and shadows on sample cards), light and dark mode,
   generated from tokens.json so it can be rebuilt. Add it to the playground's index.
4. Run the design-system audit skill on it and add its findings to the top of the doc.
5. Update the playground's CLAUDE.md: prototypes use these tokens, never hard-coded values; when tokens change in
   Figma, re-run step 1-3 and show me what changed.

Commit and merge through the repo's PR flow. Finish with the style guide open.
```

## You should end up with

- `tokens.json` (one source) and generated `tokens.css` in the playground.
- A style guide doc with contrast ratios, light and dark, and an audit of inconsistencies.

## Notes for refining

- If the team already uses Tokens Studio or Style Dictionary, tell Claude to fit into that instead.
- "Re-sync tokens from Figma" is a good candidate for a personal skill in prompt 10.
