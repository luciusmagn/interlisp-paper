---
name: interlisp-paper
description: Apply the Interlisp Paper design language when building, styling, or reviewing any web UI, page, mockup, email, document, or visual asset for Lambda Symbolics projects (Hiisi, ClankerMails, lambda-stock, ls-landing) or anything else that should look like it. Serif monochrome paper computing, Xerox PARC and Medley Interlisp lineage. Use before writing the first line of HTML or CSS, when choosing any color, and when judging whether existing UI conforms.
---

# Interlisp Paper

A serif-forward, black on off-white, dither-aware, keyboard-accessible design
language where screens behave like legible work surfaces. One substrate, black
ink, Times New Roman, 1-bit dither, windows with black titlebars.

This file is the working digest. The full canonical specification is
[DESIGN.md](DESIGN.md); the reference implementation is [paper.css](paper.css)
with the self-hosted faces in `fonts/`; a rendered inventory of nearly every
widget, with the open gaps recorded at its end, is
[examples/stress-test.html](examples/stress-test.html).

## The laws

These are the rules that get violated in practice. Hold all of them; when a
design decision is not covered here, read the matching DESIGN.md section
before inventing.

### Substrate and ink

1. Exactly one substrate per artifact: `#FFFEFA`. Ink is `#000000`. Never mix
   white panels onto the off-white page; windows, tables, inputs, and code
   blocks all sit on the same substrate, separated by black rules, inverse
   black, or dither.
2. Gray does not exist. No flat gray, and none of the ways of manufacturing
   it: no `rgba()` washes, no `opacity` on content, no `color-mix()` with
   transparency, no blur, no gradients, no translucent overlays, no gray
   borders. A value that renders as a third tone is gray no matter which
   function produced it.
3. The only intermediate tone is 1-bit dither: black dots on the substrate,
   `radial-gradient(var(--ink) 1px, transparent 1px)`. Grid sizes: 3px for
   shadows and medium fills, 4px to 5px for light de-emphasis fields. The
   de-emphasis idiom is the quiet tile: border removed, light dither fill,
   text solid ink, long labels on a clean paper strip.
4. Sharp corners everywhere. No border-radius, ever, including emails.

### Type

5. Times New Roman is the voice, self-hosted as four true faces (regular,
   bold, italic, bold italic), weights mapped to 400/700, never synthesized.
   Code is CMU Typewriter Text, same four true faces. Keep code near body
   size: code blocks 15px, inline code about 0.92em, `letter-spacing: 0`.
6. Emphasis is typographic, never tonal: the four faces at the right sizes
   carry hierarchy, state, and syntax. Gray text and colored text are both
   forbidden ways to de-emphasize or emphasize.
7. Uppercase is not permissible. No caps headings, navigation, eyebrow
   labels, field labels, meter labels, or letterspaced caps. Sentence case
   everywhere. Keyboard key labels (`Ctrl+O`, `Esc`) quote the hardware and
   are the only capital runs by rule.
8. Code must be syntax highlighted, monochrome, Algol style: keywords bold,
   comments italic, placeholders (`<var>`) bold italic, everything else
   roman. A flat roman code block is a violation.

### Composition

9. Top-level content is either a titled window or plain flow on the
   substrate. A bare bordered box with no titlebar is not a legal top-level
   container. Window anatomy: 1px ink border, black titlebar (26px min,
    white bold 14px text), body on the substrate, dithered shadow band
    offset 15px (`.window::after`), and `margin-bottom: 20px`. The absolute
    shadow occupies no layout space; reserve its 15px band plus 5px clearance
    before following text, lists, controls, or other content.
10. Window spam is not permissible. A good surface is mostly plain text,
    tables, and controls, with windows reserved for the objects that deserve
    frames. If everything is a window, nothing is.
11. The titlebar is the label. Never repeat the titlebar text inside the
    body; adjacent surfaces name their own role instead of echoing.
12. Windows never touch. Gaps between window frames must clear the 15px
    shadow band; 32px is the floor. Check window-to-content clearance as well
    as window-to-window clearance at desktop and narrow widths. Windows
    stacked in a column share one width; windows side by side share one height
    unless content genuinely cannot fill the frame.
13. Horizontal divider rules are forbidden everywhere. No `<hr>`, no
    border-as-separator, no rule under a search bar or between sections.
    Grid lines inside tables, property sheets, forms, and figures are object
    structure and stay. Borders on internal elements are discouraged unless
    the element genuinely is a bounded object.
14. Media inside a framed object bleeds to the frame edges as a full-width
    band, never a floated inset.
15. Content is laid open. Accordions are legal only as windows: collapsed is
    a lone window titlebar, opening reveals the window body. No chevron
    rows, no ghost sections.

### Depth

16. One depth cue per plane. Windows resting on the workspace get the
    dithered band. A modal dialog rests on the dithered backdrop, which IS
    its elevation: `dialog.window` carries no shadow band (stacking both
    bleeds tone over the overlay and forces phantom scrollbars). Menus and
    tooltips carry no shadow at all.

### Interaction

17. Inversion is atomic. A hovered, selected, open, or active state swaps
    ink and paper together in the same declaration; half-inversions produce
    black-on-black and white-on-white text. When a row inverts, everything
    inside it inverts with it, including badges and chips.
18. Hover feedback belongs only to interactive elements. Static objects do
    not react to the pointer.
19. Controls in one row share one height. A control that acts on an adjacent
    control attaches flush, sharing the border (a `+` button on a select, a
    search input with its button, tab rows, steppers). Everything else keeps
    at least 8px clearance; controls never touch unrelated content.
20. Disabled is a dashed border (plus dithered fill where a knob or region
    needs it), never gray, never reduced opacity.
21. Focus is a hard 2px black outline, offset 2px, never removed.

### Links, chrome, navigation

22. The link signature is underlined italic, and it stops at links: buttons
    are upright, bold, bordered, and undecorated; the wordmark is never
    underlined. Broad selectors like `nav a` must not reach buttons or the
    brand.
23. One top-nav definition per system: masthead-scale wordmark (about 62px,
    regular weight), then 19px bold italic underlined items, then optional
    buttons and utility menus. Language pickers show the ISO code as text;
    flags belong inside the opened menu only.
24. Site navigation is not a table of contents. Serial documents (courses,
    manuals) carry a contents window beside the content with the current
    entry as a fully inverted row; previous and next are actions at the end.
25. The footer is a colophon: italic serif near body size, company left,
    links right, no rule above it.

### Color

26. Accent color is tiny, semantic, and optional: dark red `#8a1c1c`, dark
    green `#12633a`, dark yellow `#8a6a00`, dark blue `#003a70` (canon
    tokens `--accent-*`). Legal placements: small status squares and dots,
    checkmarks, chart and diagram strokes, marginal ticks, underline
    decoration, uniform 1px borders on rare semantic controls (a danger
    button, an errored field). Never font color, never fills, never rules or
    separators.
27. Asymmetric borders are forbidden. A box whose left edge is thicker or
    differently colored than its other sides (the "callout accent edge"
    pattern) is AI slop, and the ban includes thick black left edges. A
    callout is a uniform 1px ink border with a status square plus a bold
    lead word carrying the semantics.
28. A product may hold an explicit color charter where color is the feature
    (Hiisi grammar color-matching may even use background fills on matched
    tokens). A charter licenses one named feature and loosens nothing else.
29. State is never color alone: pair every colored mark with a word, shape,
    or position.

## Component inventory (paper.css)

Layout: `.shell` (1180px page), `.letterhead` + `.wordmark` + `.site-nav`,
`.hero`, `.duo` (32px 48px gaps), `.doc-section` (96px rhythm), `.colophon`.

Objects: `.window` / `.window-titlebar` / `.window-body` (620px max, use a
wide modifier for tables), `.property-sheet` (dl), `table`, `.button`,
code via `pre`/`code`/`kbd` with `.hl-keyword` / `.hl-comment` / `var`.

Fields: `input`/`select`/`textarea` base (42px, ink border, `accent-color:
var(--ink)`), `label` and `.field` / `.field--inline` / `.field--switch`
stacks, `.helper-note`, `.field--error` + `.error-note` (square + bold
lead), `::file-selector-button`, fully claimed `input[type="range"]` and
`progress` (no native gray), `input.switch` (rectangular track, square
knob, atomic inversion, dashed and dithered when disabled).

Proposed idioms not yet in the canon (see the stress test's gap list):
button variants, state chips, meters, toasts, tooltips, tabs, breadcrumbs,
pagination, steppers, blockquotes, tree views, sortable tables. Reuse the
stress-test specimens when you need one; do not invent a divergent look.

## Before shipping

Grep the diff for banned patterns; any hit is a violation unless it is a
sanctioned dither or charter:

```
rgba(   color-mix(   linear-gradient(   opacity: 0.
text-transform: uppercase   border-radius   box-shadow
<hr   border-left   border-top (as separator)
```

Then render the page and look at it at 1x: check for touching windows,
ragged window edges, half-inversions, gray leaking from native controls,
and anything a black-and-white screenshot would fail to explain.

## DESIGN.md map

Typography §6 (capitalization 6.9), color and gray §7 (accent 7.5), dither
§8 (production pipeline 8.7), layout §9, borders/rules/shadows §10 (shadow
band and gaps 10.4), interface §11 (windows and composition laws 11.2,
selection and inversion 11.8, disclosure 11.11, control geometry 11.12),
keyboard §12, websites and navigation §15.3, components §22 (dialog 22.9,
code 22.10 to 22.11, switch 22.12), agent guidance §26, do/don't §27,
checklist §28.
