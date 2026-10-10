---
version: alpha
name: "Interlisp Paper"
description: "A unified Xerox PARC / Alto / Star / Medley Interlisp-inspired design language for visual media. It is serif-forward, black/off-white monochrome, keyboard-accessible, brutally readable, spatially calm, dither-aware, and visually restrained."
audience:
  primary: "Designers, engineers, documentation authors, brand designers, product designers, and AI agents creating UIs, UX flows, product covers, product manuals, publications, ads, branding, websites, and technical artifacts."
  userMentalModel: "A capable reader, worker, researcher, programmer, or operator using a visible system of documents, tools, windows, objects, diagrams, and commands."
  excludedMentalModel: "A passive consumer being entertained by spectacle, motion, gradients, mascots, or lifestyle branding."
inspirations:
  - "Xerox PARC, Alto, Star, ViewPoint, Interlisp-D, and Medley Interlisp as one family of design attitudes rather than separate stylistic branches."
  - "Medley Interlisp's serif-heavy, monochrome, windowed, tool-rich visual environment."
  - "Xerox office-system clarity: documents, windows, property sheets, visible state, WYSIWYG, direct manipulation, and consistent commands."
  - "Laser-printed manuals, bitmap displays, filing systems, lab notebooks, technical diagrams, forms, and inspectable computational workspaces."
  - "1-bit bitmap graphics: crisp black-and-off-white pixel artwork, ordered dithering, halftone-like tone fields, bitmap screenshots, technical figures, and occasional fine surface patterns used to replace flat gray rather than decorate."
notInspiredBy:
  - "Green-screen terminal nostalgia."
  - "Cyberpunk neon."
  - "Luxury minimalism."
  - "Soft-gradient SaaS aesthetics."
  - "Glassmorphism."
  - "Random retro bells and whistles."
  - "Prompted pseudo-bitmap texture presented as finished 1-bit craft."
  - "Mascot-led cuteness."
  - "Icon spam."
  - "Decorative skeuomorphism."
  - "Over-produced lifestyle branding."
principles:
  - id: "brutal-readability"
    name: "Brutal Readability"
    rule: "Every surface must be readable before it is expressive. Contrast, type size, spacing, labels, borders, and object boundaries must survive monochrome reproduction."
  - id: "serif-native"
    name: "Serif Native"
    rule: "Serif typography is the default voice. Times New Roman is not a fallback; it is the canonical typeface for headings, body text, manuals, and most interface text."
  - id: "monochrome-first"
    name: "Monochrome First"
    rule: "The design must work in black, white, off-white, and 1-bit dithered tone before any accent color is introduced. Do not use flat gray as a palette color."
  - id: "one-bit-bitmap-language"
    name: "1-Bit Bitmap Language"
    rule: "Use crisp 1-bit bitmap graphics and dithered tone as the monochrome image language. Simulate intermediate tone through black-and-off-white pixel density where useful; use simple repeating patterns only sparingly for state, diagrams, charts, or surface separation."
  - id: "deterministic-bitmap-production"
    name: "Deterministic Bitmap Production"
    rule: "Do not ask generative models to directly produce final pixel-perfect 1-bit art. Create, draw, photograph, scan, or generate a clear source image first, then convert it through a controlled thresholding or dithering pipeline into true black/off-white bitmap output."
  - id: "legible-work"
    name: "Legible Work"
    rule: "Show the work object: document, folder, table, code, menu, window, diagram, property sheet, command, status, or printed output."
  - id: "empty-space-is-state"
    name: "Empty Space Is State"
    rule: "Unoccupied space is not waste. It gives the workspace room to breathe, makes active windows and documents more distinct, and preserves orientation."
  - id: "restraint-over-nostalgia"
    name: "Restraint Over Nostalgia"
    rule: "Do not add flourishes merely because they look old. Use only features that improve reading, structure, navigation, feedback, or comprehension."
  - id: "keyboard-and-pointer"
    name: "Keyboard and Pointer"
    rule: "Mouse and pointer interaction may be direct and elegant, but keyboard access must be complete, visible, and first-class."
  - id: "visible-object-model"
    name: "Visible Object Model"
    rule: "Prefer visible objects and manipulable artifacts over abstract decoration or hidden flows."
  - id: "systemic-consistency"
    name: "Systemic Consistency"
    rule: "The same typographic, spatial, and interaction rules should apply across UI, manual, cover, publication, ad, and website wherever possible."
  - id: "calm-density"
    name: "Calm Density"
    rule: "Information density is allowed when hierarchy, spacing, labels, borders, and grouping are strong. Density must feel organized, not cramped."
  - id: "tasteful-icons"
    name: "Tasteful Icons"
    rule: "Icons are used when they clarify an object or action. They should never replace every label, fill every gap, or become decorative wallpaper."
  - id: "directness-over-drama"
    name: "Directness Over Drama"
    rule: "Prefer screenshots, diagrams, examples, forms, tables, and evidence over atmospheric hero art or emotional slogans."
  - id: "inspectability"
    name: "Inspectability"
    rule: "Users should be able to determine what an object is, where it is, what state it is in, what can be done to it, and what will happen next."
  - id: "paper-screen-continuity"
    name: "Paper-Screen Continuity"
    rule: "Digital screens, printed pages, manuals, covers, exported files, and documentation should feel like outputs of one coherent publishing system."
colors:
  ink: "#000000"
  inkStrong: "#000000"
  inkSoft: "#000000"
  inkMuted: "#000000"
  inkFaint: "#000000"
  paper: "#FFFEFA"
  paperWarm: "#F7F1E4"
  paperWhite: "#FFFFFF"
  paperCool: "#FFFFFA"
  paperAged: "#EDE6D7"
  surface: "#FFFEFA"
  field: "#FFFEFA"
  fieldInset: "#FFFEFA"
  ruleHairline: "#000000"
  rule: "#000000"
  ruleStrong: "#000000"
  link: "#000000"
  linkVisited: "#000000"
  selection: "#000000"
  selectionText: "#FFFEFA"
  focus: "#000000"
  annotation: "#FFFEFA"
  accentBlue: "#003A70"
  accentRed: "#8A1C1C"
  accentGreen: "#12633A"
  accentYellow: "#8A6A00"
  transparent: "transparent"
colorPolicy:
  nativePalette: "Black ink on one substrate: white or one gentle off-white paper, plus 1-bit dithered tone. No flat gray values."
  substrateRule: "Pick exactly one substrate per artifact. A page, screen, window, or manual uses black plus that single substrate; never mix white panels on off-white pages or alternate white and off-white surfaces."
  textColorRule: "All text must be black on light surfaces or white/off-white on black surfaces. Accent color must never be used as font color."
  grayRule: "Do not introduce flat gray, opacity-generated gray, disabled gray, gray borders, gray shadows, or gray chart fills. Any intermediate tone must be built through 1-bit bitmap dithering, hatch, dot density, or line density."
  accentPriority: "Low. Accent colors are optional and secondary to black/off-white readability."
  accentDiscipline: "When color is necessary, use only solid, saturated, darker primary-color accents: dark red, dark green, dark blue, or deep yellow/ochre. Avoid tints, pastels, gradients, and broad multicolor systems."
  accentPlacement: "Accent color may appear only as tiny flare: uniform 1px borders, small dots, checkmarks, status markers, diagram strokes, chart strokes, marginal ticks, underline decoration, or a restrained mark detail. Never as rules or separators of any kind, and it must never fill buttons, controls, cards, large panels, or text."
palettes:
  default:
    background: "{colors.paper}"
    surface: "{colors.surface}"
    foreground: "{colors.ink}"
    border: "{colors.inkStrong}"
    muted: "{colors.inkStrong}"
  interface:
    desktop: "{colors.paper}"
    window: "{colors.paper}"
    titlebar: "{colors.inkStrong}"
    titlebarText: "{colors.paper}"
    border: "{colors.inkStrong}"
    field: "{colors.paper}"
  publication:
    page: "{colors.paper}"
    text: "{colors.ink}"
    rules: "{colors.inkStrong}"
    captions: "{colors.inkStrong}"
  cover:
    background: "{colors.paperWarm}"
    title: "{colors.inkStrong}"
    metadata: "{colors.inkStrong}"
    rule: "{colors.inkStrong}"
  web:
    background: "{colors.paper}"
    content: "{colors.surface}"
    text: "{colors.ink}"
    link: "{colors.link}"
  optionalAccent:
    blue: "{colors.accentBlue}"
    red: "{colors.accentRed}"
    green: "{colors.accentGreen}"
    yellow: "{colors.accentYellow}"
fontFamilies:
  serifCanonical: '"Times New Roman", Times, "Nimbus Roman No9 L", "Liberation Serif", serif'
  serifReadable: '"Times New Roman", Times, Georgia, "Nimbus Roman No9 L", "Liberation Serif", serif'
  sansUtility: 'Arial, Helvetica, "Helvetica Neue", sans-serif'
  mono: '"CMU Typewriter Text", "Courier New", Courier, "Liberation Mono", monospace'
  bitmapOptional: 'Geneva, ChicagoFLF, Monaco, "Courier New", monospace'
  serifDelivery: "Self-host the canonical serif as four true faces (regular, bold, italic, bold italic), woff2 first with truetype fallback, font-display swap, weights mapped explicitly to 400/700 so browsers never synthesize bold or italic; the system stack is the fallback, not the source."
  monoDelivery: "Self-host CMU Typewriter Text as four true faces (regular, bold, italic, bold italic) exactly like the serif: woff2 first with truetype fallback, font-display swap, weights mapped to 400/700. Courier New is the fallback stack, not the canonical face."

typography:
  hero:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "64px"
    lineHeight: "0.95"
    letterSpacing: "-0.045em"
    fontWeight: 700
  masthead:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "62px"
    lineHeight: "1.0"
    letterSpacing: "-0.01em"
    fontWeight: 400
  display:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "48px"
    lineHeight: "1.0"
    letterSpacing: "-0.035em"
    fontWeight: 700
  title:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "36px"
    lineHeight: "1.05"
    letterSpacing: "-0.025em"
    fontWeight: 700
  subtitle:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "22px"
    lineHeight: "1.18"
    letterSpacing: "-0.01em"
    fontWeight: 700
  sectionTitle:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "26px"
    lineHeight: "1.12"
    letterSpacing: "-0.015em"
    fontWeight: 700
  body:
    fontFamily: "{fontFamilies.serifReadable}"
    fontSize: "17px"
    lineHeight: "1.52"
    letterSpacing: "0"
    fontWeight: 400
  bodyLarge:
    fontFamily: "{fontFamilies.serifReadable}"
    fontSize: "19px"
    lineHeight: "1.48"
    letterSpacing: "0"
    fontWeight: 400
  bodyCompact:
    fontFamily: "{fontFamilies.serifReadable}"
    fontSize: "15px"
    lineHeight: "1.38"
    letterSpacing: "0"
    fontWeight: 400
  ui:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "14px"
    lineHeight: "1.2"
    letterSpacing: "0"
    fontWeight: 400
  uiBold:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "14px"
    lineHeight: "1.15"
    letterSpacing: "0"
    fontWeight: 700
  uiSmall:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "12px"
    lineHeight: "1.15"
    letterSpacing: "0"
    fontWeight: 400
  caption:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "13px"
    lineHeight: "1.28"
    letterSpacing: "0"
    fontWeight: 400
  label:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "13px"
    lineHeight: "1.15"
    letterSpacing: "0"
    fontWeight: 700
  metadata:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "12px"
    lineHeight: "1.2"
    letterSpacing: "0.015em"
    fontWeight: 400
  runningHead:
    fontFamily: "{fontFamilies.serifCanonical}"
    fontSize: "11px"
    lineHeight: "1.1"
    letterSpacing: "0.055em"
    fontWeight: 700
    textTransform: "none"
  code:
    fontFamily: "{fontFamilies.mono}"
    fontSize: "15px"
    lineHeight: "1.42"
    letterSpacing: "-0.05em"
    fontWeight: 400
  command:
    fontFamily: "{fontFamilies.mono}"
    fontSize: "15px"
    lineHeight: "1.25"
    letterSpacing: "-0.05em"
    fontWeight: 700
spacing:
  0: "0"
  1: "2px"
  2: "4px"
  3: "6px"
  4: "8px"
  5: "10px"
  6: "12px"
  8: "16px"
  10: "20px"
  12: "24px"
  16: "32px"
  20: "40px"
  24: "48px"
  32: "64px"
  40: "80px"
  48: "96px"
  64: "128px"
  pageMarginSmall: "24px"
  pageMarginMedium: "48px"
  pageMarginLarge: "72px"
  workspaceQuietField: "96px"
  columnGap: "28px"
  gutter: "16px"
  componentGap: "8px"
  formRowGap: "6px"
  windowChrome: "4px"
  focusOffset: "2px"
sizing:
  measureBody: "64ch"
  measureManual: "72ch"
  measureNarrow: "46ch"
  pageMaxWidth: "1180px"
  pageMaxWidthText: "880px"
  navHeight: "42px"
  minTouchTarget: "44px"
  minPointerTarget: "28px"
rounded:
  none: "0"
  hairline: "1px"
  xxs: "2px"
  xs: "3px"
  sm: "4px"
  md: "6px"
  lg: "8px"
borders:
  hairline: "1px solid {colors.ruleHairline}"
  standard: "1px solid {colors.rule}"
  strong: "1px solid {colors.inkStrong}"
  heavy: "2px solid {colors.inkStrong}"
  double: "3px double {colors.inkStrong}"
  focus: "2px solid {colors.focus}"
elevation:
  none: "none"
  ditheredShadow: "1-bit dither band (dot density) offset roughly 12-16px behind the element; no blur, no rgba, no solid black offset fill"
  window: "{elevation.ditheredShadow}"
  menu: "{elevation.none}"
motion:
  durationInstant: "0ms"
  durationFast: "80ms"
  durationStandard: "120ms"
  easing: "linear"
  rule: "Motion may clarify state changes but must never provide personality, spectacle, delay, or decorative delight."
icons:
  style: "Literal, sparse, 1-bit or near-1-bit, office/workbench/document objects, outlined or filled with simple black-white geometry."
  density: "Low. Use icons only where they clarify recognition or scannability. Do not iconize every row, heading, button, or link."
  grid: "16px, 24px, or 32px with optical correction."
  stroke: "1px or 2px; avoid expressive variable strokes."
  fill: "Black, white, or very simple dither/stipple when it improves recognition."
  labeling: "Label icons when ambiguity is possible; labels are usually more important than pictograms."
  allowedSubjects:
    - "document"
    - "folder"
    - "window"
    - "printer"
    - "mailbox"
    - "inbox"
    - "outbox"
    - "file drawer"
    - "table"
    - "form"
    - "calendar"
    - "notebook"
    - "inspector"
    - "magnifier"
    - "pointer"
    - "keyboard command"
    - "network node"
    - "code object"
  avoidedSubjects:
    - "sparkles"
    - "confetti"
    - "mascots"
    - "3D objects"
    - "emoji-like icons"
    - "abstract blobs"
    - "gradient pictograms"
bitmapGraphics:
  principle: "1-bit bitmap graphics are a tone, image, and figure system—not a decorative pattern theme and not a license to use flat gray."
  allowedUses:
    - "dithered screenshots and figures"
    - "bitmap illustrations"
    - "manual diagrams"
    - "chart fills where color would otherwise be needed"
    - "selected or disabled states where inverse black is too loud"
    - "very subtle workspace backdrops only when they separate windows from the background"
    - "icon interiors, only when the icon remains clearer with the fill"
  toneMethods:
    - "ordered dithering"
    - "fine stipple"
    - "halftone-like dot density"
    - "sparse hatch for diagrams"
    - "checker only for mixed or composite state"
    - "solid black and solid white/off-white"
  productionPipeline:
    principle: "Do not rely on diffusion models, image generators, or prompt wording to create final 1-bit bitmap graphics. Generate or source a clear high-resolution image first, then convert it computationally into a deterministic 1-bit dithered asset."
    sourceImage: "Start from a real or rendered image with strong composition, clear silhouette, controlled lighting, and enough resolution to survive reduction."
    conversion: "Convert through levels/curves, crop, scale, sharpen if needed, grayscale internally only as a processing step, then apply thresholding or dithering to produce black plus white/off-white pixels."
    preferredAlgorithms:
      - "ordered Bayer dithering for mechanical, screen-like tone"
      - "Floyd-Steinberg error diffusion for photographic tone, used carefully"
      - "Atkinson dithering for softer classic bitmap imagery"
      - "manual cleanup for logos, icons, labels, and critical silhouettes"
    deliverables:
      - "source image"
      - "conversion recipe or script"
      - "final 1-bit PNG or SVG pattern"
      - "actual-size preview"
      - "print or screenshot test"
    prohibited:
      - "AI-generated pseudo-dither used as final art"
      - "anti-aliased gray pixels in final assets"
      - "blurred or resized dither after conversion"
      - "JPEG compression on final 1-bit assets"
      - "gray preview images passed off as monochrome"
  rules:
    - "Think first in terms of 1-bit bitmap imagery and dithered tone, not pattern decoration."
    - "Use dither to replace flat gray, color tints, opacity, and fragile low-contrast fills."
    - "A desktop-like background texture may appear, but it should be quiet enough to recede behind windows and content."
    - "On websites, prefer clean paper/off-white backgrounds before introducing any repeating texture."
    - "Never place long body text directly on busy dither, stipple, hatch, or checker fills."
    - "Bitmap tone must remain crisp at 1x scale and printable in black and white."
    - "For generated imagery, treat the generator output as source material only; the final bitmap treatment must be produced by a controlled conversion step."
  productionWorkflow:
    principle: "Final 1-bit bitmap graphics should usually be made computationally from a good source image, not hallucinated directly as pixel art by a diffusion model."
    sourceImageRule: "Start with a clean, high-resolution, high-contrast source image: photograph, scan, line drawing, diagram, render, screenshot, or generated continuous-tone image. The source may contain gray or color as intermediate material; the shipped design asset may not."
    conversionRule: "Convert the source into true black plus white/off-white pixels using thresholding or dithering, then inspect and clean up the result manually where needed."
    finalPixelRule: "Final bitmap assets must not contain antialiased gray pixels, opacity-generated gray, color tints, or soft gradients. They should reduce to ink and paper only."
    recommendedPipeline:
      - "Create or select a clear source image with simple lighting, strong silhouette, and no fragile micro-detail."
      - "Crop, level, simplify, and compose the source before dithering."
      - "Convert to grayscale only as an intermediate preparation step."
      - "Choose a deterministic conversion method: hard threshold for icons/logos, ordered dither for stable tonal fields, or error-diffusion dither for photographic source material."
      - "Map final pixels to black and white/off-white only."
      - "Inspect at actual display size, high-DPI size, screenshot size, and print size."
      - "Manually remove noise, broken edges, accidental texture, and illegible detail."
    methodGuidance:
      hardThreshold: "Best for icons, marks, logos, simple diagrams, scanned line art, and interface glyphs."
      orderedDither: "Best for controlled tonal fields, covers, illustrations, charts, UI-adjacent figures, and repeatable house style."
      errorDiffusion: "Best for photographs or rich source images, but use carefully because it can create noise that fights readability."
      manualCleanup: "Required whenever the output contains speckle, ambiguous contours, muddy faces, illegible labels, or accidental moire."
    aiImageGuidance:
      promptForSource: "When using an image model, prompt for a clean source image, diagram, object photo, or high-contrast illustration—not for final pixel-perfect 1-bit output."
      postProcessAlways: "Treat model output as source material. The design-system look comes from the deterministic conversion and editorial cleanup, not from a prompt phrase like '1-bit dithered retro graphic'."
      avoidPromptArtifacts: "Reject fake pixel grids, inconsistent dithering, blurry pseudo-bitmap edges, AI-generated halftone mush, and decorative retro texture."
accessibility:
  contrastMinimum: "WCAG AA minimum; prefer AAA for body text and controls."
  keyboard: "Every interactive element must be reachable, operable, and visibly focusable by keyboard."
  focusStyle: "Use a hard black outline, offset when possible. Never remove focus rings."
  targetSize: "Use at least 44px for touch contexts and at least 28px for pointer-only dense interfaces."
  colorIndependence: "State must never be communicated by color alone; use labels, shape, rules, icons, bitmap tone, or text."
  motion: "Respect reduced-motion preferences; the system must be usable with zero animation."
components:
  window:
    background: "{colors.paper}"
    border: "{borders.strong}"
    shadow: "{elevation.window}"
    titlebarBackground: "{colors.inkStrong}"
    titlebarText: "{colors.paper}"
    titlebarTypography: "{typography.uiBold}"
    titlebarMinHeight: "26px"
    padding: "{spacing.8}"
  button:
    background: "{colors.field}"
    color: "{colors.inkStrong}"
    border: "{borders.strong}"
    typography: "{typography.uiBold}"
    paddingBlock: "{spacing.2}"
    paddingInline: "{spacing.5}"
    rounded: "{rounded.none}"
    focus: "{borders.focus}"
  link:
    color: "{colors.inkStrong}"
    decoration: "underline"
    fontStyle: "italic"
    visited: "{colors.inkStrong}"
    focus: "{borders.focus}"
  input:
    background: "{colors.paper}"
    color: "{colors.ink}"
    border: "{borders.strong}"
    typography: "{typography.ui}"
    padding: "{spacing.3}"
    rounded: "{rounded.none}"
  menu:
    background: "{colors.paper}"
    border: "{borders.strong}"
    shadow: "{elevation.menu}"
    typography: "{typography.ui}"
    selectedBackground: "{colors.inkStrong}"
    selectedText: "{colors.paper}"
  propertySheet:
    background: "{colors.paper}"
    border: "{borders.strong}"
    labelTypography: "{typography.label}"
    valueTypography: "{typography.ui}"
    rowGap: "{spacing.3}"
  card:
    background: "{colors.surface}"
    border: "{borders.standard}"
    shadow: "none"
    padding: "{spacing.8}"
    rounded: "{rounded.none}"
  table:
    background: "{colors.paper}"
    border: "{borders.strong}"
    headerTypography: "{typography.label}"
    cellTypography: "{typography.bodyCompact}"
    rule: "{borders.hairline}"
  codeBlock:
    background: "{colors.field}"
    color: "{colors.inkStrong}"
    border: "{borders.standard}"
    typography: "{typography.code}"
    padding: "{spacing.6}"
voice:
  personality: "Plain, precise, literate, technical, calm, and evidence-oriented."
  avoid: "Hype, cuteness, breathless futurism, generic startup copy, mock nostalgia, cyberpunk vocabulary, and vague lifestyle language."
  prefer: "Name the object, describe the action, show the result, state the constraint, document the procedure."
---

# Interlisp Paper Design Language

## 1. Purpose

**Interlisp Paper** is a unified visual and interaction language for interfaces, websites, manuals, covers, publications, ads, product collateral, and technical systems inspired by the Xerox PARC family of work: Alto, Star, ViewPoint, Interlisp-D, and Medley Interlisp.

This is not a set of separate historical variants. Do not design a “Star branch,” a “Medley branch,” and a “PARC branch.” Distill the shared strengths:

- brutal readability;
- strict black/off-white monochrome clarity;
- dithered 1-bit bitmap graphics used for tone, screenshots, figures, and print-safe distinction;
- serif typography with real authority;
- visible objects;
- direct manipulation;
- inspectable state;
- calm, unoccupied workspace;
- precise technical communication;
- complete keyboard access;
- tasteful, sparse iconography;
- paper-screen continuity.

The goal is not nostalgia. The goal is a visual system that feels as if it was made by people who expected serious work to happen inside it.

## 2. One-Sentence Definition

**A serif-forward, black/off-white monochrome, dither-aware, keyboard-accessible design language where screens, documents, manuals, and websites behave like legible work surfaces rather than branded entertainment.**

## 3. Non-Negotiable Rules

### 3.1 The System Must Read First

A page, window, ad, manual, or website must pass the readability test before any stylistic judgement matters.

Ask:

1. Can the user read the main text comfortably?
2. Can the user distinguish primary, secondary, and tertiary information?
3. Can the user see where one object ends and another begins?
4. Can the user identify interactive elements without color?
5. Can the user operate the surface with a keyboard?
6. Can the user print it or view it as pure black-and-white output without losing meaning?
7. Can the user understand what the system is showing without decorative explanation?

When in doubt, increase contrast, strengthen hierarchy, add a label, add a rule, create breathing room, or simplify the object model.

### 3.2 Serif Is the Default Voice

The default typeface is **Times New Roman**.

That choice should be handled with conviction. Times New Roman is ubiquitous, readable, era-appropriate, document-native, and severe in the right way. It can look institutional, computational, academic, bureaucratic, and literary at the same time. Those qualities are useful here.

Do not treat Times New Roman as a fallback. Treat it as the design’s canonical voice.

### 3.3 Monochrome Is Not a Limitation

Monochrome is the native state of this system. Black, white, off-white, solid rules, boxes, hard inverse states, dithered bitmap tone, and type weight must carry meaning. Flat gray is not part of the palette.

Accent color may be used only as a tiny edge treatment or semantic marker, never as text color and never as a control fill.

### 3.4 Empty Space Has a Job

A Xerox/PARC/Medley-inspired surface does not need to fill every pixel. A workspace can begin with large unoccupied fields. Those fields make windows, documents, commands, and diagrams easier to locate.

This is different from luxury minimalism. The empty space is not there to imply premium taste. It is there to make work objects visible.

### 3.5 No Random Bells and Whistles

Do not add decoration because it feels retro. Avoid gratuitous:

- decorative pixel patterns;
- fake scanlines;
- decorative window chrome;
- novelty cursors;
- excessive icons;
- fake paper stains;
- faux-aged textures;
- gratuitous animations;
- nostalgic error sounds;
- theatrical boot screens.

Only add a device if it clarifies reading, structure, state, orientation, or control.

### 3.6 1-Bit Bitmap Tone Is a Tool

The relevant visual idea is not “patterns everywhere.” It is **1-bit bitmap graphics using dithering to simulate tone**. A monochrome system can suggest intermediate tone, depth, inactive state, shadow, illustration, and figure shading through black-and-off-white pixel density.

Use dithered bitmap tone for screenshots, figures, diagrams, chart areas, bitmap illustrations, disabled states, and occasional icon interiors. Stipple, hatch, checker, and dot fields are permitted, but they are techniques inside a bitmap language—not the identity of the brand.

Fine repeating backgrounds may appear in a Medley-like workspace to distinguish the desktop from windows. On websites, use that idea cautiously. A plain off-white or paper field is usually stronger; add a fine background texture only when it improves surface separation without competing with text.

### 3.7 Keyboard Access Is First-Class

The mouse matters historically and conceptually, but this system must not become pointer-only. Every interactive element must have a keyboard path, visible focus state, logical tab order, and documented shortcut where appropriate.

A good implementation should feel like it respects both traditions:

- direct pointing for visible objects;
- keyboard operation for speed, accessibility, and expert work.

## 4. Design Philosophy

The surface should feel like **legible work**.

Not an app skin. Not a lifestyle brand. Not a retro theme. Not a museum prop. Not a futuristic fantasy.

It should feel like a coherent environment for reading, editing, arranging, inspecting, printing, navigating, and understanding artifacts.

The core attitude:

> Make the work object visible. Make the state readable. Make the action predictable. Make the output trustworthy.

This applies across mediums:

- A UI should expose objects, tools, commands, state, and output.
- A website should behave like a well-structured document system.
- A manual should feel authored by the same system it documents.
- A product cover should state what the thing is with typographic confidence.
- A publication should privilege structure, diagrams, captions, and reading.
- An ad should demonstrate a workflow rather than sell a mood.
- A brand should be a standards system, not a personality costume.

## 5. Visual Keywords

Use these words when judging the design:

- readable;
- severe;
- calm;
- clear;
- inspectable;
- spatial;
- typographic;
- monochrome;
- document-like;
- procedural;
- exact;
- workmanlike;
- quiet;
- structured;
- printable;
- durable;
- keyboard-accessible.

Avoid these outcomes:

- cute;
- glossy;
- vaporwave;
- cyberpunk;
- terminal-core;
- over-iconized;
- over-animated;
- faux-vintage;
- sterile SaaS;
- luxury whitespace;
- decorative complexity.

## 6. Typography

Typography is the main aesthetic engine of this system.

The expressive range is the four true faces: regular, bold, italic, and bold italic. Hierarchy, emphasis, state, and even syntax highlighting are carried by mixing those faces at the right sizes, never by tonal tricks such as gray text, reduced opacity, or decorative color.

### 6.1 Canonical Typeface

Use this stack:

```css
font-family: "Times New Roman", Times, "Nimbus Roman No9 L", "Liberation Serif", serif;
```

This stack should be used for:

- hero headings;
- page titles;
- section headings;
- body text;
- captions;
- labels;
- navigation;
- menu items;
- property sheets;
- forms;
- table text;
- manual copy;
- cover titles;
- publication layouts;
- website content.

Do not apologize for the typeface. The design succeeds when Times New Roman looks inevitable.

Do not leave the canonical face to system chance. Most non-Windows platforms ship no real Times New Roman, and browsers will substitute or synthesize. Self-host the face as four true files (regular, bold, italic, bold italic), served as woff2 with a truetype fallback and explicit mapping:

```css
@font-face {
  font-family: "Times New Roman";
  src: url("fonts/times-new-roman-bold.woff2") format("woff2"),
       url("fonts/times-new-roman-bold.ttf") format("truetype");
  font-style: normal;
  font-weight: 700;
  font-display: swap;
}
```

Never rely on synthesized bold or oblique italic. If a face renders faux, the fix is the missing face file and its weight mapping, not a different typeface.

### 6.2 Why Times New Roman Works Here

Times New Roman has several useful properties for this system:

- It is document-native.
- It is highly familiar.
- It has strong contrast between roman and bold.
- It reads well in dense technical contexts when sized correctly.
- It creates a bridge between screen, manual, PDF, printed page, and institutional software.
- It avoids the over-designed flavor of many contemporary UI fonts.
- It can be severe without being hostile.

The risk is that it can look like an unstyled browser default. The solution is not to abandon it. The solution is to design the page rigorously around it.

Use deliberate scale, line length, leading, alignment, rules, margins, boldness, and hierarchy.

### 6.3 Making Times New Roman Look Good

Times New Roman looks best here when it is given discipline.

#### Body Text

Recommended body settings:

```css
body {
  font-family: "Times New Roman", Times, "Nimbus Roman No9 L", "Liberation Serif", serif;
  font-size: 17px;
  line-height: 1.52;
  color: #000;
  background: #fffefa;
  text-rendering: optimizeLegibility;
}
```

Use body sizes between **16px and 18px** for normal web reading. For dense tools, **15px** may work, but only with strong contrast and clear row spacing. Do not use 13px serif body text for long reading.

#### Large Headings

Large Times New Roman headings should be bold, tight, and severe.

```css
h1 {
  font-family: "Times New Roman", Times, serif;
  font-size: clamp(46px, 8vw, 92px);
  line-height: 0.95;
  letter-spacing: -0.025em;
  font-weight: 700;
  margin: 0 0 28px;
}
```

This is one of the most important moves in the system. Big bold Times can look powerful, technical, and institutional. It gives the design a hard spine without needing graphics.

#### Section Headings

```css
h2 {
  font-family: "Times New Roman", Times, serif;
  font-size: clamp(26px, 3vw, 38px);
  line-height: 1.05;
  letter-spacing: -0.025em;
  font-weight: 700;
  padding-bottom: 6px;
  margin: 0 0 20px;
}
```

Bold serif scale should do most of the structural work. A rule under a heading is optional: add one only when a section needs a hard boundary that windows, tables, and spacing do not already provide.

#### UI Labels

For interface labels:

```css
.label,
button,
input,
select,
textarea,
.menu-item {
  font-family: "Times New Roman", Times, serif;
  font-size: 14px;
  line-height: 1.15;
}

.label,
button,
.menu-title {
  font-weight: 700;
}
```

Serif UI text is allowed and encouraged. The system should not default to a modern sans-serif UI voice unless there is a specific legibility problem at very small sizes.

### 6.4 When to Use Sans-Serif

Sans-serif is a utility, not the main voice.

Use sans-serif only for:

- very small numeric labels where Times becomes muddy;
- dense chart axes below 11px;
- machine-generated tags where compactness matters;
- fallback contexts where serif rendering is poor;
- optional metadata in cramped technical diagrams.

Recommended utility stack:

```css
font-family: Arial, Helvetica, "Helvetica Neue", sans-serif;
```

Do not pair Times New Roman with a fashionable contemporary sans-serif as a dominant co-brand. That weakens the system.

### 6.5 Monospace

Use monospace for code, commands, paths, REPL text, logs, object IDs, and keyboard shortcuts.

The canonical monospace is **CMU Typewriter Text**, the Computer Modern typewriter face. It keeps listings plain and procedural, and because it ships real bold, italic, and bold italic faces, the Algol-style monochrome highlighting (22.11) gets true faces instead of synthesized ones.

Canonical stack:

```css
font-family: "CMU Typewriter Text", "Courier New", Courier, "Liberation Mono", monospace;
```

Self-host it exactly like the serif: four true faces, woff2 first with truetype fallback, `font-display: swap`, weights mapped explicitly to 400/700. Courier New is the fallback, not the voice.

CMU Typewriter Text sits close to body size without the loose metrics of the previous mono. Keep code near body size (15px blocks, about 0.92em inline) and leave `letter-spacing` at `0`. Tracking is unnecessary here; column alignment is already monospace-native.

The monospace layer should feel procedural and plain. Avoid decorative coding fonts unless the project specifically requires them.

### 6.6 Boldness

Do not be afraid of bold text.

Bold has several jobs:

- making a heading undeniable;
- identifying active windows or panels;
- marking labels in property sheets;
- distinguishing commands from descriptions;
- creating hierarchy without color, gray, or tinted text;
- making monochrome screens scan quickly.

Use bold with intent. Avoid making every other word bold inside prose. The strongest applications are structural:

- title bars;
- page titles;
- section headings;
- form labels;
- table headers;
- selected menu items;
- command names;
- warnings.

### 6.7 Italics

Italic is the apparatus voice of the system: it marks references, links, and framing, while roman carries content.

Good uses:

- the link signature (underlined italic);
- navigation labels in mastheads;
- colophons, mottoes, and epigraphs;
- book or document titles;
- mathematical or technical variables;
- short editorial emphasis;
- notes in manuals.

Avoid italic as a general decorative texture. In long UI contexts, italic Times can become fragile.

### 6.8 Line Length

Recommended line lengths:

- Long-form body: **58–72 characters**.
- Manuals: **62–78 characters**.
- Dense UI panels: **32–56 characters**.
- Captions: **40–65 characters**.
- Hero text: controlled by composition, not character count.

Never let full-width body text run across a large viewport.

### 6.9 Capitalization

Use sentence case everywhere.

Uppercase is not permissible. No uppercase headings, navigation, eyebrow labels, field labels, meter labels, metadata rows, section titles, or letterspaced caps anywhere, in interfaces or in documents. Bold serif at the right size does the work that caps pretend to do.

Keyboard key labels reproduce the physical key legend (`Ctrl+O`, `Esc`). That is quotation of the hardware, not a typographic style, and it is the only place capital-letter runs appear by rule.

## 7. Color

### 7.1 Native Palette

The native palette is deliberately severe:

- black ink;
- white;
- off-white paper;
- 1-bit dithered bitmap tone made from black pixels on white or off-white;
- optional, low-priority saturated dark accent color used only as tiny flare.

There are **no flat gray values** in the core system.

This is an important correction. The visual strength of the Xerox/PARC/Medley family is not “a tasteful gray interface.” Its strength is brutal clarity inside a nearly monochrome world. A contemporary implementation should not soften that into gray panels, gray dividers, gray disabled text, gray chart fills, gray shadows, or opacity overlays.

When intermediate tone is needed, build it through **1-bit bitmap dithering, dot density, hatch, stripe, or line density**. The result may optically suggest tonal variation, but the actual palette remains black plus white/off-white.

### 7.2 Off-White

Off-white is appropriate and important.

Use it as:

- paper substrate;
- desktop/workspace background;
- manual page color;
- website background;
- cover stock;
- inactive panel field when paired with a black rule or dither;
- printed-document warmth.

Do not use off-white as an Instagram filter or fake aging effect. It should feel like paper, plastic, or office light — not nostalgia.

Good off-whites:

```css
--paper: #fffefa;
--paper-soft: #fffdf7;
--paper-warm: #f7f1e4;
--paper-aged: #ede6d7;
```

Keep off-white gentle. The substrate should read as paper at a glance and as nearly white in a screenshot; heavy cream tints turn the page into a costume.

Use exactly one substrate per artifact. Do not combine white surfaces with off-white backgrounds on the same page or screen: windows, panels, tables, inputs, and code blocks all sit on the same substrate and are separated by black rules, borders, inverse black, or dither, never by a second background color.

Off-white is not gray. It is the substrate against which black type, borders, title bars, and bitmap tone become sharp.

### 7.3 Black

Black should be allowed to be black.

Use black for:

- primary text;
- large headings;
- title bars;
- active selections;
- key borders;
- focus outlines;
- section rules;
- high-priority labels;
- icon fills;
- dithered offset shadow bands, if shadows are used at all.

Do not soften everything. The system’s strength comes from hard readability.

### 7.4 No Flat Gray

Flat gray is prohibited as a design color.

Do not use gray for:

- body text;
- secondary text;
- borders;
- table rules;
- panels;
- cards;
- disabled states;
- shadows;
- hover states;
- chart fills;
- diagram fills;
- background fields;
- UI chrome.

Do not create gray through `rgba()`, opacity, blur, translucent overlays, partially transparent black, `color-mix()` with transparency, or semi-transparent shadows. There is no permissible use of gray or partial transparency: a value that renders as a third tone is gray no matter which function produced it. Those techniques create a contemporary softened interface that fights the intended Xerox-like clarity.

Use these instead:

| Need | Preferred treatment |
|---|---|
| Secondary information | smaller type, position, label, rule, or spacing |
| Disabled state | label the state, use black outline plus light dither, or remove affordance |
| Shadow/layering | no shadow, or a hard black offset shadow |
| Subtle panel | off-white field with black border |
| Chart category | black outline plus dither/hatch |
| Hover | underline, black border change, inverse black, or explicit label |
| Less emphasis | typographic hierarchy, not gray text |

Permitted practical exceptions:

- font antialiasing produced by browsers or operating systems;
- unavoidable source screenshots or photographs, preferably converted to high-contrast black/white or dithered treatment;
- off-white paper tones, which are substrate colors rather than gray interface values.

### 7.5 Accent Color

Accent color is optional and deprioritized.

A design should first succeed with no accent color at all. When color is genuinely useful, borrow the early-business-computing discipline of **solid, saturated, darker primary-color accents** rather than modern color systems.

Allowed accent families:

```css
--accent-blue: #003a70;
--accent-red: #8a1c1c;
--accent-green: #12633a;
--accent-yellow: #8a6a00;
```

Accent color must remain a **tiny visual flare**, not a palette system.

Allowed accent placements:

- uniform 1px borders;
- tiny corner marks;
- marginal ticks;
- small status dots or squares;
- checkmarks;
- diagram or chart strokes;
- underline decoration while the text itself remains black;
- a restrained mark detail.

Forbidden accent placements:

- font color;
- paragraph text;
- headings;
- labels;
- navigation text;
- button text;
- button backgrounds;
- input backgrounds;
- menu backgrounds;
- large cards;
- full panels;
- hero blocks;
- large chart areas;
- decorative multicolor illustration.

Text is always black on light surfaces or white/off-white on black surfaces. Links should normally be black and underlined; if an accent is needed, apply it to the underline or a small adjacent marker, never the glyphs themselves.

Buttons and controls remain black/off-white objects. Accent borders may appear on rare semantic controls, but the fill and label must stay monochrome.

Asymmetric border edges are forbidden. A box whose left edge is thicker or differently colored than its other sides (the "callout with an accent left edge" pattern) is not part of this language, and the ban includes a thick black left edge. Borders are uniform on all four sides; if a region carries a semantic state, say it with a label, a state register, or a chartered color, not with a lopsided frame.

A product may hold an explicit color charter where color is itself the feature rather than decoration. Hiisi's grammar color-matching is the canonical example: matched words across the two languages share a color, and within that charter color may exceed tiny flare, including text color and background fills on the matched tokens, because the color is the mechanism the user reads. A charter licenses one named feature; it does not loosen the color rules anywhere else on the surface.

Rules:

- Use zero or one accent color by default.
- Use two accent colors only when comparison or state distinction truly requires it.
- Do not use pastel tints, soft color scales, gradients, rainbow legends, or marketing confetti.
- Do not let color carry state alone. Pair it with text, shape, border, icon, bitmap tone, or position.
- Do not make color the identity. The identity is typography, black rules, off-white substrate, object clarity, and dithered bitmap tone.

### 7.6 1-Bit Bitmap Graphics and Dithered Tone

1-bit bitmap graphics are part of the system because they let a monochrome interface show tone, material, emphasis, and technical illustration without introducing gray or color. The goal is not a texture library. The goal is crisp black-and-off-white bitmap drawing with carefully controlled pixel density.

Use dithered tone as a functional image technique:

- dithered tonal simulation in bitmap screenshots or illustrations;
- stipple for inactive or secondary regions where a plain off-white field is not enough;
- fine dot density for figure shading;
- sparse hatch for diagram categories or chart series;
- checker only for mixed, unresolved, or composite states;
- black/off-white bitmap fills inside icons only when they improve recognition;
- print-safe distinction in manuals, charts, and diagrams.

Good bitmap-tone jobs:

- shaded bitmap figure;
- inactive or disabled field;
- selected region where inverse black is too loud;
- diagram fill;
- print-safe chart series;
- manual figure shading;
- very quiet workspace backdrop that visually separates windows from the background.

Avoid using dither as wallpaper. The Medley-style background texture works because it is fine, quiet, and subordinate to windows. For websites, a calm off-white field is often enough; add bitmap texture only when it clarifies the layering of surfaces.

Bitmap tone should remain crisp and mechanical. It should look generated by a 1-bit drawing/display system, not by a texture pack.

Recommended bitmap-tone families:

```text
solid white        open paper, live content surface
light dither       secondary surface, inactive panel, figure tone
medium dither      selected or emphasized fill, chart series
fine hatch         diagram category, print-safe distinction
checker            mixed, composite, unresolved state only
solid black        title bar, strong selection, primary boundary
```

Rules:

- Use at most two or three tone families on a single screen or page.
- Do not put long body text on dither, stipple, hatch, or checker fills.
- Keep bitmap tone aligned to the pixel grid.
- Prefer black/white or black/off-white dithering over gradients, opacity, or flat gray.
- Use dither to replace unnecessary color or gray, not to add visual noise.
- In large fields, lower the density until the surface recedes behind text and windows.

Example CSS bitmap-tone tokens:

```css
:root {
  --bitmap-dither-light: radial-gradient(#000 1px, transparent 1px);
  --bitmap-dither-light-size: 4px 4px;

  --bitmap-hatch-diagonal: repeating-linear-gradient(
    45deg,
    #000 0,
    #000 1px,
    transparent 1px,
    transparent 6px
  );
}

.fill-dither-light {
  background-color: #fffefa;
  background-image: var(--bitmap-dither-light);
  background-size: var(--bitmap-dither-light-size);
}
```

## 8. 1-Bit Bitmap Graphics and Dithered Tone

1-bit bitmap graphics are a first-class visual primitive in this system, but they should be understood correctly. The important move is **not** “decorate with patterns.” The important move is **simulate intermediate tone, figure shading, and material using only black pixels on white or off-white substrate**.

This includes ordered dithering, fine stipple, halftone-like dot fields, sparse hatch fills, and crisp bitmap illustration. These methods help a monochrome system remain visually rich while preserving brutal readability, printability, and the no-flat-gray rule.

Use bitmap tone when it helps the user distinguish something that would otherwise require color, excessive labeling, fragile low-contrast differentiation, or ornamental illustration.

### 8.1 Bitmap Tone Vocabulary

Keep the vocabulary small and learnable.

| Technique | Meaning tendency | Good uses |
|---|---|---|
| Solid white | live content, paper, foreground work surface | document bodies, menus, forms, windows |
| Light dither / fine stipple | quiet secondary tone | inactive panels, figure shading, subtle surface separation |
| Medium dither | emphasis without inverse black | selected object interior, chart series, active region |
| Sparse hatch | categorical distinction | diagrams, workflows, print-safe chart fills |
| Checker | mixed/composite/unresolved | mixed values, transparency, composite objects |
| Solid black | active, primary, selected | title bars, active rows, primary command, strong selection |

Do not create a large decorative texture library. A few bitmap-tone techniques used consistently are stronger than many ornamental fills.

### 8.2 Bitmap Scale

Bitmap tone should remain crisp at real display size.

Recommended repeat units:

- 2px for tiny icon interiors and very small controls;
- 4px for standard UI dither;
- 6px for hatches inside panels and diagrams;
- 8px for publication figures, charts, and larger bitmap graphics;
- 12–16px only for display-scale cover figures.

Avoid fine bitmap tones that collapse into mush, shimmer on screen, or produce moiré when printed. If bitmap tone attracts attention before the content does, it is too coarse, too dense, or unnecessary.

### 8.3 Bitmap Tone in UI

Use bitmap tone for:

- selected areas where inverse black is too strong;
- inactive or disabled regions where a plain off-white field is too subtle;
- mixed-value property fields;
- drag-selection rectangles;
- object type differentiation in dense browsers;
- background processing or queued states;
- icon interiors that need distinction;
- very subtle desktop/workspace background separation.

Do not place dense tone behind paragraph text, menu labels, form labels, or long captions. For websites, default to clean paper/off-white fields before adding any background texture.

The house de-emphasis idiom is the quiet tile: remove the border, fill the region with light dither, and keep the text solid ink. This is the treatment for caught-up, empty, inactive, and disabled tiles. Never reach for opacity, rgba ink, or `color-mix()` to make something recede; receding is the dither's job.

### 8.4 Bitmap Tone in Diagrams and Charts

Dithered tone and sparse hatch fills are especially useful for print-safe charts and diagrams.

Use bitmap tone to distinguish:

- categories;
- layers;
- states;
- chart series;
- before/after regions;
- active/inactive paths;
- optional/required routes.

Always pair bitmap tone with labels, legends, outlines, or captions. Tone should reduce reliance on color and flat gray, not become a hidden code.

### 8.5 Bitmap Graphics in Covers, Manuals, and Publications

Good uses:

- one dithered bitmap figure on a cover;
- dithered screenshots;
- shaded bitmap diagrams;
- hatch fills in workflow diagrams;
- checker fills for mixed or composite objects;
- chart fills in technical reports;
- sparse icon interiors in command references.

Bad uses:

- all-over pixel wallpaper;
- fake scan damage;
- decorative stipple or dither behind body text;
- random “retro” texture;
- bitmap tone used where a simple rule, label, or blank field would be clearer.

### 8.6 Bitmap Tone Accessibility

Dithered tone supports accessibility only when used carefully.

Rules:

- never use bitmap tone as the only state cue;
- pair tone with text, outline, position, icon, or caption;
- avoid animated or flickering dither/pattern fills;
- test at actual size;
- test in screenshots;
- test in print;
- keep dense tone away from text.

### 8.7 Bitmap Asset Production Pipeline

Do not ask a diffusion model, image generator, or prompt alone to create final 1-bit bitmap graphics. Pixel-perfect bitmap tone is a production artifact, not a prompt style. Generated “1-bit” imagery often contains mushy edges, accidental gray pixels, inconsistent dot fields, fake pixel grids, and illegible small details.

The preferred workflow is:

1. **Create or source a strong continuous-tone image.** Use photography, 3D render, vector drawing, scan, screenshot, or AI-generated source art. At this stage it may contain normal grayscale or color because it is not the final design asset.
2. **Simplify the source.** Crop hard, increase silhouette clarity, remove unnecessary background detail, and make the subject readable at the final size.
3. **Normalize tone.** Use levels, curves, exposure, local contrast, or manual painting to make the value structure clear before dithering.
4. **Convert deterministically.** Apply thresholding, ordered Bayer dithering, Atkinson dithering, Floyd-Steinberg error diffusion, or a project-approved custom script.
5. **Review at actual size.** A dithered image that looks good zoomed in may fail at 1x. Judge it in the real layout, not only in an image editor.
6. **Clean manually.** Remove noise around text, faces, icons, labels, hairlines, and important silhouettes. Restore hard black/white edges where the algorithm creates ambiguity.
7. **Export without gray.** The final asset must contain only black and white/off-white pixels, or black pixels on transparency over the approved paper substrate.
8. **Do not resample afterward.** Resize before dithering. Resizing after dithering creates blurred pixels, accidental gray, and broken tone.
9. **Preserve the recipe.** Keep the source image and conversion settings or script so future assets can match the same tone language.

Recommended algorithm tendencies:

| Method | Character | Good use |
|---|---|---|
| Hard threshold | severe, posterized, graphic | logos, silhouettes, interface objects |
| Ordered Bayer | mechanical, screen-like, stable | product figures, cover imagery, UI-adjacent artwork |
| Atkinson | softer, classic bitmap tone | portraits, small editorial illustrations, screenshots |
| Floyd-Steinberg | photographic but noisy if uncontrolled | larger images with smooth tonal transitions |
| Manual pixel cleanup | precise, authored | icons, marks, diagrams, critical detail |

For websites, use CSS patterns only for simple fills, hatches, and surface tone. For actual illustrations, screenshots, portraits, product imagery, or covers, produce image assets through the conversion pipeline. This keeps the website clean while preserving the Xerox-like discipline of computed monochrome imagery.

Do:

- generate or source a normal image first when needed;
- convert to 1-bit with a repeatable algorithm;
- keep black/off-white as the only final colors;
- check the result in context, at 1x scale, and in print;
- store the original and conversion recipe.

Do not:

- use prompt-generated fake dithering as final art;
- accept anti-aliased gray pixels in the final asset;
- save final bitmap art as JPEG;
- resize after dithering;
- let dithering obscure the subject, label, or UI state.

## 9. Layout and Spacing

### 9.1 Page Logic

Use document logic first:

- title;
- subtitle or abstract;
- metadata;
- table of contents or navigation;
- sections;
- figures;
- captions;
- notes;
- procedures;
- examples;
- appendices.

Even websites should feel like navigable documents rather than marketing canvases.

### 9.2 Workspace Logic

A workspace may begin with large unoccupied fields.

This is an important Xerox/PARC/Medley principle to preserve. Empty areas help the user perceive:

- which windows are active;
- where the work object is;
- where new objects may appear;
- what has not been filled yet;
- where attention should go next.

Unoccupied space should feel like available desk surface, not like missing design.

### 9.3 Recommended Spatial Pattern

Use **generous outer space** and **disciplined internal spacing**.

That means:

- large margins around a page or workspace;
- clear gutters between columns;
- tight but readable rows inside property sheets;
- compact controls;
- aligned labels;
- strong grouping;
- consistent window chrome;
- enough empty background to make objects distinct.

A good composition may have 40% of the viewport empty if the remaining 60% is clear, useful, and well-aligned.

### 9.4 Spacing Scale

Use a small, mechanical spacing scale:

- 2px: hairline nudge;
- 4px: tight internal spacing;
- 6px: compact row gap;
- 8px: default component gap;
- 12px: comfortable internal padding;
- 16px: local group spacing;
- 24px: section rhythm;
- 48px: major separation;
- 72px: page margin;
- 96px: quiet workspace field.

Avoid arbitrary spacing values unless optical correction demands them.

### 9.5 Alignment

Alignment should be strict.

Use:

- left alignment for text;
- baseline-aware vertical rhythm;
- label/value columns;
- visible gutters;
- repeated control positions;
- consistent title-bar height;
- document grids;
- table structures.

Avoid centered text except for cover compositions, formal title pages, or very short labels.

### 9.6 Density

Density is allowed. Clutter is not.

Dense areas require:

- strong grouping;
- clear labels;
- readable type;
- sufficient row height;
- black or high-contrast text;
- visible separation;
- a quiet surrounding field.

If a region is dense, the area around it should usually be calmer.

## 10. Borders, Rules, and Shapes

### 10.1 Borders Are Functional

Borders define objects, states, and work areas.

Use borders for:

- windows;
- menus;
- property sheets;
- forms;
- tables;
- selected objects;
- document previews;
- diagrams;
- panels;
- code blocks.

Do not use borderless floating cards as the default. In this system, boundaries are useful.

### 10.2 Rules

Horizontal divider rules are forbidden. No `<hr>`, no border-top or border-bottom used as a content separator, no rule under a search bar, under a heading, between form regions, or between page sections. Separation comes from spacing, bold serif headings, windows, and the substrate itself.

Grid lines inside tables, property sheets, forms, and figures are a different thing: they are object structure, not dividers. There they remain central, stay black, and make print output predictable.

Borders exist to bound objects. Borders on internal elements are discouraged unless the element genuinely is a bounded object: a table, a field, a property sheet, a tile in an object grid. When in doubt, remove the internal border and let spacing group the content.

### 10.3 Corners

Use square corners as the default.

Small radii are permitted only when a platform or product context requires them. Avoid pill shapes unless they represent tags or very small status markers. Rounded friendliness is not the native mood.

### 10.4 Shadows

Use little or no shadow.

Solid black offset shadows read as a third tone next to ink rules and are not part of the language. When elevation is genuinely needed, use an offset 1-bit dithered band behind the element:

```css
.window {
  position: relative;
  margin-bottom: 20px; /* 15px shadow band plus 5px clearance. */
}

.window::after {
  content: "";
  position: absolute;
  inset: 15px -15px -15px 15px;
  background-image: radial-gradient(#000 1px, transparent 1px);
  background-size: 3px 3px;
  z-index: -1;
}
```

Do not use soft blurred shadows, opacity shadows, translucent overlays, `rgba()` shadow values, or solid black offset fills. Blur and rgba create flat gray; solid black offsets add a false heavy tone. The dithered band keeps elevation inside the 1-bit language.

One depth cue per plane. A window resting on the workspace gets the dithered band. A modal dialog rests on the dithered backdrop, and the backdrop already is its elevation, so a modal window carries no shadow band of its own. Stacking backdrop plus shadow bleeds tone over the overlay and forces phantom scrollbars inside the dialog.

The absolutely positioned band occupies no space in normal flow. Reserve 20px below each shadowed window: 15px for the band and 5px of clear paper before following text, lists, controls, or other content. Keep the full painted bounds clear at narrow widths too. Layouts containing neighboring windows use a gap of at least 32px between their frames, horizontally and vertically.

## 11. Interface Design

### 11.1 Interface Metaphor

The interface is a visible workspace of objects.

Useful object types:

- document;
- folder;
- file;
- window;
- menu;
- property sheet;
- inspector;
- table;
- form;
- note;
- diagram;
- code buffer;
- printer;
- queue;
- message;
- selection;
- command.

The user should not feel like they are moving through a sequence of branded screens. They should feel like they are handling artifacts.

### 11.2 Windows

Windows should be plain and legible.

Recommended anatomy:

- black or near-black title bar;
- white title text;
- square border;
- compact chrome;
- content area on the page substrate;
- visible resize/close controls if applicable;
- clear active/inactive distinction.

A window title should name the object, not merely the application.

Good:

- `Project Notes — TEdit`
- `Customer Table`
- `Function Inspector: FORMAT-DOCUMENT`
- `Manual Draft / Chapter 3`

Weak:

- `Editor`
- `Dashboard`
- `Untitled Panel`

An editorial title that frames the object is also acceptable, such as a short question the object answers (`Why Gameboy?` above a comparison table).

Property sheets and self-contained tables should usually appear inside a titled window rather than floating bare on the page; the black titlebar is what names the object. A window may also lead a section: place it in one column with the section heading and commentary beside it, instead of always sitting under a full-width heading.

Composition laws:

- Top-level content is either a titled window or plain flow on the substrate. A bare bordered box with no titlebar is not a legal top-level container; if a region deserves a boundary, it deserves a name.
- Window spam is not permissible. A good surface is mostly text, tables, forms, and controls laid plainly on the substrate, with windows reserved for the objects that deserve frames and emphasis. If everything is a window, nothing is.
- The titlebar is the label. When content moves into a window, its former heading or field legend is absorbed by the titlebar and deleted; never repeat the titlebar text inside the body. Adjacent surfaces name their own role instead of echoing each other.
- Windows never touch. Keep gaps wide enough that no window's dithered shadow band reaches a neighboring window (see 10.4); the 32px rhythm is the floor.
- Windows answer to each other. Windows stacked in one column share one width; windows set side by side share one height, unless the content genuinely cannot fill the frame. Ragged window edges read as clutter, not composition.
- Media inside a framed object bleeds to the frame edges as a full-width band, never a floated inset with incidental margins.

### 11.3 Menus

Menus should be compact, readable, and keyboard-operable.

Rules:

- menu items use serif text;
- selected item has black background and white text, or a strong outline;
- every menu item has a reachable keyboard equivalent where practical;
- disabled items remain readable but clearly inactive;
- separators are simple rules;
- submenus should not become labyrinths.

Menus are not decorative. They expose available actions.

### 11.4 Buttons

Buttons should look like controls, not pills or badges.

Use:

- square or nearly square corners;
- black border;
- off-white or white fill;
- bold serif label;
- visible hover/active/focus states;
- minimum hit target appropriate to context.

Button text should be direct:

- `Open`
- `Copy`
- `Show Properties`
- `Print`
- `Apply`
- `Cancel`
- `Inspect`
- `Export`

Avoid:

- `Let's go`
- `Magic`
- `Supercharge`
- `Get started now!!!`

### 11.5 Forms

Forms should be readable property sheets.

Use:

- label/value alignment;
- clear grouping;
- visible field borders;
- error text near the relevant field;
- keyboard focus rings;
- direct labels;
- compact but not cramped row spacing.

A form should feel like an inspectable object, not a marketing funnel.

### 11.6 Tables

Tables are first-class design objects.

Use tables for structured information instead of hiding everything in cards.

Rules:

- high-contrast text;
- visible column headers;
- rule lines or strong spacing;
- compact row heights;
- keyboard-accessible sorting and selection;
- no color-only status;
- captions when context is not obvious.

### 11.7 Property Sheets

Property sheets are central to the system.

They expose object state in a readable form.

Recommended layout:

```text
Name:        Annual Report
Kind:        Document
Modified:    3 July 2026
Location:    /publications/reports
Owner:       Research Group
State:       Draft
```

Use bold serif labels and regular serif values. Align values vertically. Do not over-style.

### 11.8 Selection

Selection must be visible in monochrome.

Good selection treatments:

- black fill with white text;
- outline rectangle;
- stipple fill;
- check mark plus row outline;
- focus ring plus selected label.

Do not rely only on blue highlight, color, or low-contrast tonal change.

Inversion is atomic. A selected, hovered, open, or active state swaps ink and paper together: the rule that flips the background must set the text color in the same declaration. Half-inversions are how black-on-black and white-on-white text happen, usually because a more specific rule holds one channel while a general rule flips the other. When a row inverts, everything inside it inverts with it, including badges and counts.

Hover feedback belongs only to interactive elements. Objects that cannot be clicked do not react to the pointer at all.

### 11.9 Focus

Focus must be obvious.

Recommended focus style:

```css
:focus-visible {
  outline: 2px solid #000;
  outline-offset: 2px;
}
```

Do not remove browser focus outlines unless replacing them with something stronger.

### 11.10 Status and Feedback

Status should be textual and visible.

Use:

- status lines;
- inline messages;
- progress labels;
- log panes;
- explicit completion messages;
- object state labels;
- timestamps.

Avoid purely animated feedback. A user should be able to understand the state from a static screenshot.

### 11.11 Disclosure

Accordions and other disclosure widgets are permitted only when they behave like windows. The collapsed state is a lone window titlebar: the same black bar, the same white bold title, the same titlebar height as every other window, and, where the surrounding surface calls for it, the same dithered shadow band. Activating the titlebar expands it into a full window with a body; collapsing returns it to the bare titlebar.

There is no other legal accordion styling: no chevron rows, no bordered summary boxes, no ghost sections. If content is too important to hide, it sits in an open window from the start; if it is not worth a window, remove it.

### 11.12 Control Geometry

Controls that share a row share a height. A select sitting next to a small button reduces to the button's height; the row reads as one line of instruments, not a skyline.

A control that acts on an adjacent control attaches flush: the pair shares its common border with no gap, reading as one instrument, such as a `+` button attached to the left side of the select it extends. Flush contact is reserved for these deliberate compounds.

Everything else keeps clearance. A control never touches unrelated text, another control, or a container edge; the default component gap (8px or more) is always present above, below, and beside interactive elements.

## 12. Keyboard Accessibility

Keyboard accessibility is a defining principle, not a compliance afterthought.

### 12.1 Requirements

Every interactive product must support:

- logical tab order;
- visible focus;
- skip links on websites;
- keyboard activation of buttons and links;
- keyboard operation of menus;
- keyboard operation of dialogs;
- keyboard dismissal of transient overlays;
- keyboard sorting and selection in tables where applicable;
- documented shortcuts for expert workflows;
- no keyboard traps.

### 12.2 Focus Design

Use strong focus outlines. Black outlines are preferred.

Do not make focus subtle. A keyboard user should never have to hunt for the active element.

Good:

```css
:focus-visible {
  outline: 2px solid #000;
  outline-offset: 2px;
}
```

For dense tool interfaces, a reversed black selection may also be used.

### 12.3 Shortcut Language

Keyboard shortcuts should be documented in menus, help pages, manuals, and command references.

Recommended display:

```text
Open               Ctrl+O
Copy               Ctrl+C
Show Properties    Ctrl+I
Print              Ctrl+P
Find               Ctrl+F
```

Use monospace for key combinations in prose:

```md
Press `Ctrl+F` to open Find.
```

### 12.4 Pointer and Keyboard Together

The system may use direct manipulation and pointer interaction, but pointer actions should usually have keyboard equivalents.

Examples:

- Click a document icon, or tab to it and press Enter.
- Drag a file, or use Move with a destination chooser.
- Open a menu with the pointer, or use a keyboard shortcut.
- Select a table row with the mouse, or use arrow keys and Space.

## 13. Iconography

### 13.1 Icon Philosophy

Icons are useful when they identify objects quickly. They are harmful when they become a decorative texture.

Use icons tastefully.

A good icon in this system is:

- literal;
- sparse;
- readable at small sizes;
- monochrome;
- stable;
- paired with a label when ambiguous;
- used for a real object or action.

### 13.2 Icon Density

Do not spam icons.

Recommended density:

- Primary navigation: icons optional, labels required.
- Toolbars: icons acceptable, but not every command needs one.
- Tables: avoid icons in every row unless the icon encodes a useful object type or state.
- Headings: avoid decorative heading icons.
- Empty states: one icon or diagram is enough.
- Manuals: icons should support procedures, not decorate pages.

### 13.3 Icon Style

Use:

- black and white;
- simple outlines;
- square geometry;
- 1px or 2px strokes;
- minimal fill;
- occasional stipple;
- recognizable document/workbench subjects.

Avoid:

- gradient icons;
- emoji-like icons;
- rounded app icons;
- cute object illustrations;
- 3D pseudo-realism;
- icon sets with excessive personality.

### 13.4 Icon Subjects

Preferred subjects:

- document;
- folder;
- window;
- file drawer;
- printer;
- mailbox;
- table;
- calendar;
- note;
- inspector;
- magnifier;
- keyboard command;
- network node;
- code object;
- diagram;
- form.

Use these because they correspond to work objects, not because they look old.

### 13.5 Icons and Dithered Bitmap Fills

Icons may use 1-bit dither or sparse bitmap fill, but only when the fill helps the icon read. Dither is not mandatory; most icons should remain plain black-and-white silhouettes, outlines, or simple interior geometry.

Good uses:

- a document icon with a few black horizontal text lines;
- a folder with a lightly dithered inactive state;
- a selected object using black fill with a white reversed label;
- a chart icon using sparse hatch to imply plotted data;
- a printer or window icon with simple black-white interior geometry;
- an unavailable object using checker or very light stipple.

Avoid turning every icon into a dithered miniature. If the icon becomes harder to read at 16px or 24px, remove the fill.

## 14. Imagery

### 14.1 Preferred Imagery

Prefer images that prove or explain:

- screenshots;
- diagrams;
- printed outputs;
- workflow sequences;
- interface states;
- manual excerpts;
- object models;
- typographic specimens;
- hardware/product details when relevant.

### 14.2 Avoided Imagery

Avoid:

- lifestyle photography;
- glowing abstract shapes;
- stock-office smiles;
- generic future imagery;
- retro computer props used as mood only;
- AI-generated decorative filler;
- large illustrations that do not explain anything.

### 14.3 Image Treatment

Images should be framed like documents or figures.

Use:

- captions;
- figure numbers;
- black borders;
- clear scaling;
- no decorative drop shadows except dithered window-like offset bands;
- no heavy color grading.

## 15. Websites

### 15.1 Website Philosophy

A website in this language is a living document system.

It should feel like:

- a manual;
- a file browser;
- a research notebook;
- a workspace;
- a publication archive;
- a tool surface.

It should not feel like a marketing slideshow.

### 15.2 Homepage Structure

A strong homepage structure:

1. Large bold Times title.
2. Plain explanation of the object or system.
3. Direct links to primary tasks.
4. Screenshot, diagram, or document specimen.
5. Short object-oriented feature list.
6. Documentation or manual entry points.
7. Version/date/status metadata.

Example:

```text
Interlisp Paper
A monochrome, serif-forward design system for readable computational work.

[Read Manual] [View Components] [Download Spec]

Version 0.3 — Revised 3 July 2026
```

### 15.3 Navigation

Navigation should be visible and stable.

Use:

- text labels;
- breadcrumbs;
- table of contents;
- sidebars for documentation;
- clear active state;
- keyboard-accessible menus;
- skip links;
- direct URLs for important objects.

Avoid hiding primary navigation behind animated reveals on desktop.

Site headers are mastheads, not app chrome:

- the header shares the page substrate; never give it its own background fill;
- the wordmark sits at masthead scale (roughly 56-64px) in regular weight; bold is for small formats;
- navigation labels are bold italic underlined serif, around 19px, on the wordmark's baseline row;
- no rule is required under the masthead; the scale change separates it from the page. If a rule is used, align it to the content column, never full-bleed;
- the wordmark links home but is never decorated, on hover or otherwise.

There is exactly one top-nav definition per system. Every page class (landing, app, auth, legal) renders the same structure: wordmark, then nav items, then optional buttons and utility menus. Lock the register down once: masthead-scale wordmark, 19px bold italic underlined items, upright bordered buttons. Parallel nav implementations drift, and two navs will always disagree eventually; build one and parameterize the items.

The link signature stops at links. Broad selectors such as `nav a` must never reach buttons or the wordmark: buttons stay upright and undecorated, and the wordmark is never underlined. Chrome controls are text; a language picker shows the ISO code, not a flag, and pictorial identifiers such as flags belong in the opened menu list where they aid scanning.

Site navigation is not a table of contents. Serial documents (courses, manuals, multi-part reports) never cram their sequence into the nav; they carry a contents window beside or ahead of the content, listing the series with the current entry as a fully inverted row, and previous/next as actions at the end of the document.

### 15.4 Web Typography

Use Times New Roman for the entire site unless a specific functional issue requires a utility font.

Recommended base:

```css
html {
  font-family: "Times New Roman", Times, serif;
  font-size: 17px;
  line-height: 1.52;
}
```

Use large bold Times for page titles. Use black rules and strong margins for hierarchy.

### 15.5 Web Layout

Use a page-like layout:

```text
+--------------------------------------------------+
| Site title     Section links              Search |
+--------------------------------------------------+
| Breadcrumbs                                      |
|                                                  |
| H1                                               |
| Intro text                                       |
|                                                  |
| +-------------------+  +----------------------+  |
| | Primary document  |  | Properties / index   |  |
| +-------------------+  +----------------------+  |
|                                                  |
| Section rule                                      |
| Body content                                      |
+--------------------------------------------------+
```

Allow large empty areas, especially around hero titles, diagrams, and window-like objects.

### 15.6 Responsive Behavior

On small screens:

- preserve readable text size;
- collapse columns into single-column documents;
- keep focus states strong;
- keep tap targets large;
- avoid tiny icon-only controls;
- preserve table usability with horizontal scroll, summaries, or card-like fallback only when necessary.

Do not shrink typography excessively to maintain desktop density.

## 16. Product Manuals

### 16.1 Manual Philosophy

Manuals are not secondary collateral. They are one of the purest expressions of the design language.

A manual should feel:

- readable;
- procedural;
- typographic;
- printable;
- versioned;
- indexed;
- diagrammatic;
- calmly authoritative.

### 16.2 Manual Cover

A cover should be mostly typographic.

Recommended elements:

- product/system name;
- manual title;
- version number;
- date;
- department or organization;
- one rule or box;
- optional small screenshot, diagram, or icon;
- off-white background;
- black Times title.

Example cover hierarchy:

```text
Interlisp Paper
Design System Manual

Version 0.3
3 July 2026

Interface, publication, cover, and website standards
```

### 16.3 Manual Interior

Use:

- running heads;
- page numbers;
- section numbers;
- clear heading levels;
- procedure blocks;
- screenshots with captions;
- tables;
- command references;
- keyboard shortcut tables;
- diagrams;
- glossary;
- index.

Manuals should avoid decorative spreads. The value is in making the system understandable.

### 16.4 Procedure Blocks

Use direct numbered procedures.

Example:

```text
To show the properties of a document:

1. Select the document.
2. Choose Show Properties.
3. Review the Name, Kind, Location, Owner, and State fields.
4. Choose Apply to save changes or Cancel to close the sheet.

Keyboard: Select the document, then press Ctrl+I.
```

Always include keyboard access when documenting pointer workflows.

### 16.5 Error Documentation

Errors should be documented in plain language.

Good structure:

```text
Message: File cannot be opened.
Cause: The file is missing, locked, or in an unsupported format.
Action: Check the file location and permissions, then choose Open again.
Keyboard: Press Esc to dismiss the message.
```

## 17. Publications

### 17.1 Publication Personality

Publications should feel like research papers, technical magazines, internal memoranda, or carefully typeset manuals.

Use:

- serif body text;
- bold serif titles;
- clear abstracts;
- figure captions;
- tables;
- notes;
- diagrams;
- rule-based sectioning;
- restrained covers.

### 17.2 Article Layout

Recommended article structure:

1. Title.
2. Subtitle or deck.
3. Author/date/version metadata.
4. Abstract or opening paragraph.
5. Sections with strong serif headings.
6. Figures with captions.
7. Tables and examples.
8. Notes or references.

### 17.3 Editorial Voice

Write plainly. Explain the object. Avoid marketing haze.

Good:

> The inspector displays the selected object's editable properties.

Weak:

> Unlock a smarter way to experience your workflow.

## 18. Product Covers

### 18.1 Cover Philosophy

A cover is a title page with standards discipline.

It should state the object clearly. It does not need to entertain.

### 18.2 Cover Composition

Use:

- off-white or white field;
- large bold Times title;
- rule or box;
- version/date metadata;
- sparse icon or screenshot only if useful;
- generous empty space;
- no lifestyle imagery.

Large empty cover space is acceptable. It can make the title feel more severe and official.

### 18.3 Cover Typography

Use Times New Roman Bold for title.

Example CSS:

```css
.cover-title {
  font-family: "Times New Roman", Times, serif;
  font-size: clamp(48px, 10vw, 110px);
  line-height: 0.9;
  letter-spacing: -0.055em;
  font-weight: 700;
}
```

A title may be large enough to become the primary graphic element.

### 18.4 Cover Avoidances

Avoid:

- fake old paper;
- random pixel textures;
- icon wallpaper;
- giant gradients;
- stock photography;
- decorative computer nostalgia;
- dense marketing blurbs;
- ornate borders.

## 19. Advertising and Marketing

### 19.1 Advertising Philosophy

An ad should demonstrate clarity.

It should show:

- the object;
- the workflow;
- the before/after;
- the output;
- the interface;
- the printed result;
- the actual use case.

It should not rely on vibes.

### 19.2 Ad Layout

A strong ad may use:

- large bold Times headline;
- one screenshot or diagram;
- three factual claims;
- a product name;
- version/date or availability;
- one direct call to action;
- large empty field.

Example:

```text
Documents that remain documents.

Edit, inspect, print, and export from one visible workspace.

[System screenshot]

Interlisp Paper 0.3
Read the manual →
```

### 19.3 Marketing Voice

Prefer:

- exact nouns;
- exact verbs;
- visible proof;
- procedural claims;
- comparison by workflow;
- calm confidence.

Avoid:

- “revolutionary”;
- “delightful”;
- “seamless” unless actually demonstrated;
- “AI-powered” as a vague badge;
- “unlock”;
- “supercharge”;
- “next-generation”;
- “magical.”

## 20. Branding

### 20.1 Brand Personality

The brand is:

- literate;
- exact;
- technical;
- calm;
- severe;
- helpful;
- readable;
- durable;
- standards-oriented.

The brand is not:

- cute;
- loud;
- futuristic;
- ironic;
- nostalgic for its own sake;
- playful as a default;
- luxury minimalist.

### 20.2 Logo and Wordmark

A wordmark may simply be Times New Roman or a closely related serif treatment. At masthead scale, regular weight reads like a publication nameplate; reserve bold for small formats where regular loses presence.

Brand marks behave like publication mastheads, laboratory labels, archive stamps, and system identifiers: typographic first, black on the substrate, crisp, reproducible, non-decorative, and subordinate to the clarity of the whole design system. Do not attach glyphs, symbols, or pictorial marks to the wordmark by default.

A secondary mark may exist for spaces too small for the full wordmark, such as favicons, stamps, and spine labels: a single glyph or short monogram derived from the name (for Lambda Symbolics: λ or ΛS), set in the same bold serif, black on the substrate, never decorated. The secondary mark does not replace the wordmark in headers, covers, or documents.

Favicon policy: one or two characters (usually capitals) or a single special glyph, set in Times New Roman, black in a white square. Lambda Symbolics uses the lowercase λ, ClankerMails the @ sign, LH stands for the personal site. No rounded corners, no color, no illustration.

Do not over-design the mark. In this system, the identity comes from consistent use of typography, spacing, rules, paper color, and object logic.

A plain wordmark can be excellent:

```text
Interlisp Paper
```

Use black on off-white or white. Keep clear space around it.

### 20.3 Naming

Names should sound like documents, systems, tools, or workspaces.

Good naming patterns:

- `Manual`
- `Inspector`
- `Workspace`
- `Desk`
- `Notebook`
- `Index`
- `Register`
- `Archive`
- `Editor`
- `Forms`
- `Properties`
- `Print Set`

Avoid names that sound like mascot products or motivational software.

## 21. UX Principles

### 21.1 Recognition Over Recall

Expose visible options, labels, and state. Do not make users memorize hidden gestures or invisible command structures unless they are expert shortcuts with documented alternatives.

### 21.2 Direct Manipulation

Let users act on visible objects.

Examples:

- select a document;
- open a folder;
- inspect a property sheet;
- drag or move an object;
- choose from a menu;
- print a visible page;
- edit a visible field.

### 21.3 Inspectability

Objects should have inspectable properties.

For example:

```text
Document
Name:      Design Manual
Kind:      Markdown File
Version:   0.3
Modified:  3 July 2026
Status:    Draft
Actions:   Open, Copy, Export, Print, Show History
```

Inspectability supports trust. It also gives visual design something meaningful to show.

### 21.4 WYSIWYG and Output Fidelity

When users create documents, pages, diagrams, or exports, the screen should correspond closely to output.

Do not hide final formatting behind unpredictable export steps. Let the user see the page, margins, type, figures, and tables clearly.

### 21.5 Universal Commands

Reuse commands across object types where possible.

Recommended command vocabulary:

- Open;
- Close;
- Copy;
- Move;
- Delete;
- Rename;
- Show Properties;
- Print;
- Export;
- Find;
- Inspect;
- Apply;
- Cancel;
- Revert;
- Help.

A command should mean the same thing wherever it appears.

### 21.6 Modelessness

Avoid hidden modes. When modes are necessary, make them visible.

Good mode indicators:

- title-bar label;
- status line;
- selected tool outline;
- visible mode banner;
- changed cursor plus textual state;
- keyboard escape path.

### 21.7 Incremental Work

Support work in small visible steps:

- edit;
- inspect;
- apply;
- test;
- print;
- revise;
- save;
- compare;
- revert.

Users should not feel forced into opaque, all-or-nothing flows.

## 22. Components

### 22.1 Window

Use windows to contain meaningful work objects.

Specification:

```css
.window {
  position: relative;
  background: #fffefa;
  border: 1px solid #000;
}

.window::after {
  content: "";
  position: absolute;
  inset: 15px -15px -15px 15px;
  background-image: radial-gradient(#000 1px, transparent 1px);
  background-size: 3px 3px;
  z-index: -1;
}

.window-titlebar {
  background: #000;
  color: #fffefa;
  font-family: "Times New Roman", Times, serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 1.15;
  min-height: 26px;
  display: flex;
  align-items: center;
  padding: 5px 8px;
}

.window-body {
  padding: 12px 14px;
}
```

### 22.2 Button

```css
.button {
  font-family: "Times New Roman", Times, serif;
  font-weight: 700;
  font-size: 14px;
  background: #fffefa;
  color: #000;
  border: 1px solid #000;
  border-radius: 0;
  padding: 4px 10px;
}

.button:hover,
.button:active {
  background: #000;
  color: #fffefa;
}

.button:focus-visible {
  outline: 2px solid #000;
  outline-offset: 2px;
}
```

Do not use accent color as a button background. A rare semantic button may use a 1px accent border or a tiny adjacent marker, but the button fill and label remain black/off-white.

### 22.3 Link

Links should be visibly links.

The link signature is underlined italic: black glyphs, an underline, and italic style. Roman text is content; underlined italic text is a link. Accent color may be used only as underline decoration or a small adjacent marker, never as the color of the glyphs.

```css
a {
  color: #000;
  font-style: italic;
  text-decoration: underline;
  text-underline-offset: 2px;
}

a[aria-current="page"] {
  border-bottom: 1px solid var(--accent-blue);
}

a:visited {
  color: #000;
}

a:focus-visible {
  outline: 2px solid #000;
  outline-offset: 2px;
}
```

Do not remove underlines from links in body text, property sheets, or navigation. Buttons are the exception: a button is a control, upright and bold, not an underlined link. The wordmark is a masthead, not a styled link.

### 22.4 Input

```css
input,
select,
textarea {
  font-family: "Times New Roman", Times, serif;
  font-size: 14px;
  background: #fffefa;
  color: #000;
  border: 1px solid #000;
  border-radius: 0;
  padding: 4px 6px;
}

input:focus-visible,
select:focus-visible,
textarea:focus-visible {
  outline: 2px solid #000;
  outline-offset: 2px;
}
```

The full field vocabulary ships in the canon stylesheet (paper.css): label registers, `.field` stacks, helper notes, the error idiom (a uniform semantic border on the field plus a black message with a bold lead word and a status square), a styled `::file-selector-button`, fully claimed range and progress tracks so no native gray leaks through, and `accent-color` for checkboxes and radios.

### 22.5 Card

Use cards cautiously. Panels, windows, tables, and documents are usually better metaphors.

If a card is used:

```css
.card {
  background: #fffefa;
  border: 1px solid #000;
  border-radius: 0;
  padding: 16px;
}
```

Avoid soft shadows and rounded SaaS cards.

### 22.6 Menu

```css
.menu {
  background: #fffefa;
  border: 1px solid #000;
  font-family: "Times New Roman", Times, serif;
  font-size: 14px;
}

.menu-item {
  padding: 3px 18px 3px 8px;
}

.menu-item[aria-selected="true"],
.menu-item:focus-visible {
  background: #000;
  color: #fffefa;
  outline: none;
}
```

### 22.7 Property Sheet

```css
.property-sheet {
  display: grid;
  grid-template-columns: max-content 1fr;
  column-gap: 16px;
  row-gap: 6px;
  background: #fffefa;
  border: 1px solid #000;
  padding: 12px;
  font-family: "Times New Roman", Times, serif;
}

.property-sheet dt {
  font-weight: 700;
}

.property-sheet dd {
  margin: 0;
}
```

### 22.8 Table

```css
table {
  border-collapse: collapse;
  width: 100%;
  font-family: "Times New Roman", Times, serif;
  font-size: 15px;
}

th,
td {
  border: 1px solid #000;
  padding: 4px 6px;
  text-align: left;
  vertical-align: top;
}

th {
  font-weight: 700;
}
```

### 22.9 Dialog

Dialogs should be plain, interruptive only when necessary, and keyboard-dismissable.

Rules:

- visible title;
- clear message;
- focused default action only when safe;
- `Esc` closes when appropriate;
- tab remains trapped inside modal dialogs;
- buttons are labeled directly;
- destructive action is visually and textually explicit;
- the dithered backdrop is the dialog's elevation; a modal window carries no shadow band of its own (see 10.4).

### 22.10 Code Block

```css
pre,
code {
  font-family: "CMU Typewriter Text", "Courier New", Courier, monospace;
  letter-spacing: 0;
}

pre {
  background: #fffefa;
  border: 1px solid #000;
  padding: 12px;
  font-size: 15px;
  overflow: auto;
}
```

Code blocks should feel like procedural inserts inside a document, not like branded developer marketing.

### 22.11 Code Highlighting

Code must be syntax highlighted; a flat block of uniform roman text is not acceptable. Syntax highlighting is monochrome and typographic, in the Algol tradition: reserved words bold, comments italic, replace-me placeholders bold italic, everything else roman.

```css
.hl-keyword {
  font-weight: 700;
}

.hl-comment {
  font-style: italic;
}

pre var,
code var,
.hl-placeholder {
  font-weight: 700;
  font-style: italic;
  font-family: inherit;
}
```

Rules:

- Never color tokens, and never gray them. Weight and style are the entire highlighting vocabulary.
- Mark placeholders such as `YOUR_API_KEY` with `<var>` so they read as bold italic.
- Strings, identifiers, operators, and punctuation stay roman; quotes already mark strings.
- If a language sample seems to need more registers than bold, italic, and bold italic, simplify the sample instead of adding color.

### 22.12 Switch

A switch is a checkbox wearing its state: a rectangular track, a square knob, and never a pill. On means the track and the knob invert together; position alone is not the signal. Disabled keeps position readable behind a dashed track and a dithered knob. A switch always sits in a labeled row.

```css
input[type="checkbox"].switch {
  appearance: none;
  position: relative;
  width: 46px;
  height: 24px;
  border: 1px solid #000;
  background: #fffefa;
  cursor: pointer;
}

input[type="checkbox"].switch::before {
  content: "";
  position: absolute;
  top: 3px;
  left: 3px;
  width: 16px;
  height: 16px;
  background: #000;
}

input[type="checkbox"].switch:checked {
  background: #000;
}

input[type="checkbox"].switch:checked::before {
  left: auto;
  right: 3px;
  background: #fffefa;
}

input[type="checkbox"].switch:disabled {
  cursor: default;
  border-style: dashed;
  background: #fffefa;
}

input[type="checkbox"].switch:disabled::before {
  background: #fffefa;
  background-image: radial-gradient(#000 1px, transparent 1px);
  background-size: 3px 3px;
}
```

## 23. Motion

Motion should be minimal.

Use motion only to clarify:

- focus movement;
- menu opening;
- panel expansion;
- completion;
- progress;
- object movement when direct manipulation requires it.

Rules:

- no decorative page-load animations;
- no parallax;
- no floating decorative particles;
- no animated gradients;
- no dramatic transitions;
- respect reduced motion;
- keep state understandable in a static screenshot.

Recommended durations:

```css
--motion-fast: 80ms;
--motion-standard: 120ms;
```

Linear or near-linear easing is preferred.

## 24. Data Visualization and Diagrams

### 24.1 Visualization Style

Charts should work in monochrome.

Use:

- black lines;
- dithered fills;
- sparse hatch only where categories must differ in monochrome;
- direct labels;
- simple axes;
- serif captions;
- minimal legend complexity;
- strong figure titles.

Avoid charts that require rainbow palettes to be understood. A chart should remain meaningful as a black-and-white photocopy.

### 24.2 Diagram Style

Diagrams should look like they belong in a technical manual.

Use:

- rectangles;
- arrows;
- labeled objects;
- clear directionality;
- numbered steps;
- dithered fills;
- dithered 1-bit bitmap tone where categories must be distinguished;
- black outlines;
- captions;
- no decorative illustration.

### 24.3 1-Bit Figure and Diagram Tone

Use 1-bit dithered tone to make diagrams and figures readable without color. The visual model is tonal simulation through black-and-off-white pixel density, not decorative patterning or actual gray fill.

Recommended mapping:

```text
White fill          active document or primary object
Light dither        inactive object, secondary surface, background process
Medium dither       selected object, emphasized area, chart series
Sparse hatch        alternate category, external system, print-safe distinction
Checker             unavailable, mixed, or unresolved state only
Black fill          active title, selected command, terminal state
```

Dithered fills should be named in legends when they carry meaning. In manuals and publications, the caption should explain the mapping if it is not obvious.

### 24.4 Workflow Diagram Example

```text
+------------+      +----------------+      +-------------+
| Document   | ---> | Property Sheet | ---> | Printed Page |
+------------+      +----------------+      +-------------+
       |                    |
       v                    v
+------------+      +----------------+
| Editor     |      | Export Options |
+------------+      +----------------+
```

## 25. Medium-Specific Guidance

### 25.1 UI and UX

Use:

- visible windows and panels;
- strong labels;
- serif controls;
- black focus outlines;
- direct object manipulation;
- keyboard equivalents;
- property sheets;
- clear selected states;
- limited icons;
- generous workspace background.

Avoid:

- full-screen app chrome with hidden structure;
- icon-only navigation;
- mouse-only controls;
- subtle focus;
- decorative empty states;
- excessive cards.

### 25.2 Websites

Use:

- document hierarchy;
- large Times title;
- readable body copy;
- off-white page background;
- black section rules;
- persistent navigation;
- skip links;
- sparse screenshots or diagrams;
- manual-like pages.

Avoid:

- giant gradient hero sections;
- vague marketing copy;
- hidden navigation;
- illegible small text;
- animation-led storytelling.

### 25.3 Product Covers

Use:

- title page composition;
- large bold Times;
- rule or box;
- version/date;
- one useful image at most;
- empty field.

Avoid:

- decorative icon or pixel textures with no semantic role;
- fake aged paper;
- visual noise;
- lifestyle photography.

### 25.4 Manuals

Use:

- Times body;
- strong section numbers;
- procedures;
- screenshots;
- diagrams;
- keyboard commands;
- command references;
- tables;
- glossary and index.

Avoid:

- marketing tone;
- excessive callout boxes;
- decorative chapter openers;
- unexplained screenshots.

### 25.5 Publications

Use:

- editorial serif hierarchy;
- long-form reading discipline;
- diagrams and captions;
- clear figure numbering;
- print-safe layout;
- generous margins.

Avoid:

- magazine gloss;
- dense color systems;
- ornamental type pairings.

### 25.6 Ads

Use:

- proof;
- screenshot;
- diagram;
- plain headline;
- one direct claim;
- one direct action.

Avoid:

- lifestyle mood;
- hype language;
- heavy color;
- fake futurism.

## 26. Implementation Guidance for AI Agents

### 26.1 Default Instruction

When generating a UI, website, manual, ad, cover, or publication using this design language:

1. Use Times New Roman as the primary typeface, self-hosted as true regular/bold/italic faces when the platform allows.
2. Use black text on a single substrate per artifact: white or one gentle off-white.
3. Use the substrate color as text only on black surfaces, and never mix a second light surface color into the page.
4. Do not use flat gray; use black, off-white, structure, inverse state, or 1-bit dither instead.
5. Use large bold serif headings.
6. Use rules, borders, and alignment for structure.
7. Use generous outer empty space.
8. Use compact but readable components.
9. Use icons sparingly and literally.
10. Use dithered 1-bit bitmap tone for screenshots, figures, diagrams, charts, and state when it improves clarity.
11. For generated or photographic imagery, create/source the image first and then computationally convert it to 1-bit; do not rely on prompt-generated fake dithering as final art.
12. Preserve keyboard accessibility.
13. Keep accent color optional and tiny: uniform 1px borders, small marks, dots, chart strokes, or underline decoration only; never rules or separators.
14. Never use accent color for text, button fills, input fills, large panels, or control backgrounds.
15. Avoid gradients, glass, decorative nostalgia, and icon spam.
16. Show real objects, states, commands, screenshots, diagrams, or examples.
17. Set links as underlined italic; buttons stay upright and bold, and headings need no rules by default.
18. Highlight code monochromatically: bold keywords, italic comments, bold italic placeholders; never colored tokens.

### 26.2 Default Page Template

```text
[Skip to content]

+--------------------------------------------------------------+
| Product Name                         Manual  Components  ... |
+--------------------------------------------------------------+

Home / Section / Page

Large Bold Times Heading
Plain explanation of the object, system, or document.

+----------------------------+   +----------------------------+
| Main document/work object  |   | Properties / contents      |
|                            |   | Name: ...                  |
|                            |   | State: ...                 |
+----------------------------+   +----------------------------+

Section Rule
Body copy, procedures, tables, screenshots, diagrams.
```

### 26.3 Default CSS Foundation

```css
:root {
  --ink: #000;
  --ink-strong: #000;
  --paper: #fffefa;
  --paper-warm: #f7f1e4;
  --surface: #fffefa;
  --rule: #000;
  --link: #000;
  --focus: #000;
  --accent-blue: #003a70;
  --accent-red: #8a1c1c;
  --accent-green: #12633a;
  --accent-yellow: #8a6a00;
  --bitmap-dither-light: radial-gradient(#000 1px, transparent 1px);
  --bitmap-dither-light-size: 4px 4px;
  --bitmap-hatch-diagonal: repeating-linear-gradient(45deg, #000 0, #000 1px, transparent 1px, transparent 6px);
  --bitmap-stripe-horizontal: repeating-linear-gradient(0deg, #000 0, #000 1px, transparent 1px, transparent 6px);
  --bitmap-dot: var(--bitmap-dither-light);
  --bitmap-hatch: var(--bitmap-hatch-diagonal);
  --bitmap-stripe: var(--bitmap-stripe-horizontal);
  --font-serif: "Times New Roman", Times, "Nimbus Roman No9 L", "Liberation Serif", serif;
  --font-mono: "CMU Typewriter Text", "Courier New", Courier, "Liberation Mono", monospace;
}

* {
  box-sizing: border-box;
}

html {
  font-family: var(--font-serif);
  font-size: 17px;
  line-height: 1.52;
  color: var(--ink);
  background: var(--paper);
  text-rendering: optimizeLegibility;
}

body {
  margin: 0;
}

main {
  max-width: 1180px;
  margin: 0 auto;
  padding: 48px 24px 72px;
}

h1,
h2,
h3,
h4 {
  font-family: var(--font-serif);
  color: var(--ink-strong);
}

h1 {
  font-size: clamp(46px, 8vw, 92px);
  line-height: .95;
  letter-spacing: -.025em;
  font-weight: 700;
  margin: 0 0 28px;
}

h2 {
  font-size: clamp(26px, 3vw, 38px);
  line-height: 1.05;
  letter-spacing: -.025em;
  font-weight: 700;
  padding-bottom: 6px;
  margin: 0 0 20px;
}

p,
ul,
ol {
  max-width: 68ch;
}

a {
  color: var(--link);
  font-style: italic;
  text-decoration: underline;
  text-underline-offset: 2px;
}

button,
input,
select,
textarea {
  font: inherit;
}

:focus-visible {
  outline: 2px solid var(--focus);
  outline-offset: 2px;
}

.bitmap-dither {
  background-image: var(--bitmap-dot);
  background-size: 4px 4px;
}

.bitmap-hatch {
  background-image: var(--bitmap-hatch);
}

.bitmap-stripe {
  background-image: var(--bitmap-stripe);
}

.bitmap-toned-region {
  border: 1px solid #000;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: .01ms !important;
  }
}
```

### 26.4 Default Landing Page Recipe

Build the landing page as a document surface:

1. Header with wordmark and direct text navigation.
2. Large bold Times title.
3. One plain sentence explaining the product.
4. Primary actions as bordered serif buttons.
5. Large empty field around the first screenshot or diagram.
6. Three or four object-oriented feature sections.
7. Manual/documentation links.
8. Colophon footer in italic serif near body size (17-18px), with version, date, and contact/status information; no rule required.

Do not use a carousel, animated hero, particle background, or gradient blob.

### 26.5 Current Window and Layout Notes (2026-07-04)

- `index.html` keeps the Teaching section property sheet wrapped in a titled `window` with title **`Rust Course`**.
- `rust-course.html` uses a two-column `.duo` layout for Approach: the approach table lives in the left column inside a `window` titled **`Why Gameboy?`**, and the section heading + body text stay in the right column.
- Empty titlebar height is stabilized with fixed `min-height` and flex centering on `.window-titlebar` (`min-height: 26px`), preventing collapsed title strips when title text is absent.
- Shipped window metrics in `paper.css` are now:
  - `.window-titlebar`: `min-height: 26px`, `padding: 5px 8px`, `line-height: 1.15`
  - `.window-body`: `padding: 12px 14px`
- Current headline and footer implementation: `h1` uses `letter-spacing: -0.025em` with `clamp(46px, 8vw, 92px)`, and `.colophon p` is `18px` + italic.

### 26.6 Default App Shell Recipe

```text
+--------------------------------------------------------------+
| Product / Workspace                   File Edit View Help    |
+--------------------------------------------------------------+
| Sidebar / Index       | Main Work Area                       |
|                       |                                      |
| Documents             |   +------------------------------+   |
| Tables                |   | Active Window                |   |
| Inspectors            |   |                              |   |
| Print Queue           |   +------------------------------+   |
|                       |                                      |
+-----------------------+--------------------------------------+
| Status: Ready                         Selection: Document    |
+--------------------------------------------------------------+
```

Include keyboard support for menus, sidebar navigation, window selection, search, and primary commands.

## 27. Do and Don't

### 27.1 Do

- Use Times New Roman deliberately.
- Use large bold serif headings.
- Use high-contrast black text.
- Use off-white as paper/workspace substrate.
- Use visible rules and borders.
- Use dithered 1-bit bitmap graphics when they clarify state, grouping, charts, diagrams, screenshots, or figures.
- Build final bitmap graphics through controlled thresholding or dithering from clean source material.
- Replace flat gray with black/off-white hierarchy, hard rules, inverse states, or 1-bit dithering.
- Keep accent color to tiny details such as uniform 1px borders, marks, dots, and chart strokes; never rules or separators.
- Leave meaningful empty space.
- Use icons sparingly.
- Label things.
- Show object state.
- Provide keyboard access.
- Make focus visible.
- Use screenshots, diagrams, tables, and dithered 1-bit bitmap graphics.
- Generate or source continuous-tone imagery first, then convert it into final 1-bit bitmap assets computationally.
- Use precise, procedural language.
- Keep pages printable.
- Let bold type carry hierarchy.
- Make dense regions orderly.

### 27.2 Don't

- Do not use Times New Roman accidentally; design around it.
- Do not replace the serif voice with a fashionable sans-serif.
- Do not spam icons.
- Do not add random retro ornaments.
- Do not use bitmap texture as wallpaper or nostalgia texture.
- Do not ship diffusion-model pseudo-dither or fake 1-bit pixel texture as final artwork.
- Do not use gradients as brand substance.
- Do not hide navigation.
- Do not remove focus outlines.
- Do not rely on color alone.
- Do not use flat gray, opacity-generated gray, gray borders, gray text, gray shadows, or gray chart fills.
- Do not use accent color for text, button fills, control fills, large panels, or primary surfaces.
- Do not use tiny low-contrast text.
- Do not make every surface equally dense.
- Do not fill all empty space.
- Do not use soft SaaS cards as the default structure.
- Do not write hype copy.
- Do not make pointer interaction the only path.
- Do not turn monochrome or bitmap dithering into a gimmick.
- Do not use AI-generated fake dithering, anti-aliased gray pixels, or resized post-dither assets as final artwork.

## 28. Quality Checklist

### 28.1 Typography

- Is Times New Roman the primary typeface?
- Do headings use bold serif strength?
- Is body text large enough?
- Is line length controlled?
- Are labels readable?
- Is monospace reserved for code and commands?
- Is sans-serif minimized?

### 28.2 Color

- Does the design work in black/off-white monochrome?
- Has every flat gray value been removed or replaced with black, off-white, structure, or dither?
- Is black used confidently?
- Is off-white used as substrate rather than fake aging?
- Is accent color optional rather than structural?
- Is accent color absent from text, headings, labels, and navigation glyphs?
- Is accent color absent from button fills and control backgrounds?
- If accent color appears, is it limited to uniform 1px borders, tiny markers, chart strokes, underline decoration, or similarly small flare, with no accent rules or separators?

### 28.3 Bitmap and Dither

- Are bitmap/dither techniques used for information rather than decoration?
- Were bitmap graphics produced through controlled thresholding or dithering rather than accepted as raw AI pseudo-bitmap output?
- Do final bitmap assets contain only black and white/off-white pixels, with no intentional gray, opacity, blur, or antialiasing?
- Does bitmap tone survive black-and-white print and screenshot compression?
- Are dithered or patterned states also labeled or outlined?
- Are dense bitmap tones kept away from paragraph text?
- Is the bitmap-tone vocabulary small and consistent?
- Are bitmap illustrations, screenshots, and covers produced through a deterministic conversion pipeline rather than prompt-generated fake dithering?
- Does each final bitmap asset contain only black and white/off-white pixels, with no anti-aliased gray?
- Was resizing completed before dithering, not after?
- Are website backgrounds clean by default, with texture added only when it improves surface separation?

### 28.4 Layout

- Is there enough unoccupied space to orient the user?
- Are dense regions grouped and aligned?
- Are margins deliberate?
- Are rules and borders useful?
- Can the user identify objects quickly?

### 28.5 Interaction

- Are all controls keyboard-accessible?
- Is focus visible?
- Are menus operable by keyboard?
- Are selected states visible without color?
- Are object actions consistent?
- Can the user inspect state?

### 28.6 Icons

- Is every icon useful?
- Are ambiguous icons labeled?
- Is icon density low?
- Are icons monochrome and literal?
- Are icons supporting recognition rather than decorating the page?

### 28.7 Content

- Does the copy name the object?
- Does it describe the action?
- Does it show the result?
- Does it avoid hype?
- Are examples concrete?
- Are procedures clear?

## 29. Example HTML Structure

```html
<a class="skip-link" href="#content">Skip to content</a>

<header class="site-header">
  <a class="wordmark" href="/">Interlisp Paper</a>
  <nav aria-label="Primary">
    <a href="/manual">Manual</a>
    <a href="/components">Components</a>
    <a href="/examples">Examples</a>
    <a href="/spec">Spec</a>
  </nav>
</header>

<main id="content">
  <p class="breadcrumb">Home / Manual / Principles</p>

  <section class="hero">
    <h1>Readable systems for visible work.</h1>
    <p class="lede">
      Interlisp Paper is a monochrome, serif-forward design language for
      interfaces, manuals, covers, websites, and technical publications.
    </p>
    <p class="actions">
      <a class="button" href="/manual">Read Manual</a>
      <a class="button" href="/components">View Components</a>
    </p>
  </section>

  <section class="workspace" aria-labelledby="workspace-title">
    <h2 id="workspace-title">Workspace Model</h2>
    <div class="window">
      <div class="window-titlebar">Design Manual — Properties</div>
      <dl class="property-sheet">
        <dt>Name</dt><dd>Interlisp Paper</dd>
        <dt>Kind</dt><dd>Design System</dd>
        <dt>Typeface</dt><dd>Times New Roman</dd>
        <dt>Palette</dt><dd>Black + off-white; no flat gray</dd>
        <dt>Access</dt><dd>Keyboard and pointer</dd>
      </dl>
    </div>
  </section>
</main>
```

## 30. Example CSS Foundation

```css
.skip-link {
  position: absolute;
  left: 12px;
  top: 12px;
  background: #fffefa;
  color: #000;
  border: 1px solid #000;
  padding: 4px 8px;
  transform: translateY(-200%);
}

.skip-link:focus {
  transform: translateY(0);
}

.site-header {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  align-items: baseline;
  padding: 30px 0 16px;
  max-width: 1180px;
  margin: 0 auto;
}

.wordmark {
  font-family: "Times New Roman", Times, serif;
  font-size: 62px;
  font-weight: 400;
  letter-spacing: -0.01em;
  color: #000;
  text-decoration: none;
}

.site-header nav {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.site-header nav a {
  font-size: 19px;
  font-weight: 700;
  font-style: italic;
}

.breadcrumb {
  font-size: 13px;
  color: #000;
  margin-bottom: 48px;
}

.hero {
  max-width: 880px;
  margin-bottom: 96px;
}

.lede {
  font-size: 21px;
  line-height: 1.35;
  max-width: 58ch;
}

.actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 24px;
}

.button {
  display: inline-block;
  font-weight: 700;
  color: #000;
  background: #fffefa;
  border: 1px solid #000;
  padding: 4px 10px;
  text-decoration: none;
}

.button:hover,
.button:focus-visible {
  background: #000;
  color: #fffefa;
}

.workspace {
  border-top: 1px solid #000;
  padding-top: 24px;
  min-height: 420px;
}

.figure-dither-light {
  background-image: radial-gradient(#000 1px, transparent 1px);
  background-size: 4px 4px;
  border: 1px solid #000;
}

.figure-hatch-sparse {
  background-image: repeating-linear-gradient(
    45deg,
    #000 0,
    #000 1px,
    transparent 1px,
    transparent 6px
  );
  border: 1px solid #000;
}

.figure-checker-mixed {
  background-image:
    linear-gradient(45deg, #000 25%, transparent 25%),
    linear-gradient(-45deg, #000 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, #000 75%),
    linear-gradient(-45deg, transparent 75%, #000 75%);
  background-size: 8px 8px;
  background-position: 0 0, 0 4px, 4px -4px, -4px 0;
  border: 1px solid #000;
}

.window {
  position: relative;
  max-width: 540px;
  background: #fffefa;
  border: 1px solid #000;
}

.window::after {
  content: "";
  position: absolute;
  inset: 15px -15px -15px 15px;
  background-image: radial-gradient(#000 1px, transparent 1px);
  background-size: 3px 3px;
  z-index: -1;
}

.window-titlebar {
  background: #000;
  color: #fffefa;
  font-weight: 700;
  min-height: 26px;
  display: flex;
  align-items: center;
  padding: 5px 8px;
}

.window-body {
  padding: 12px 14px;
}

.property-sheet {
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 6px 16px;
  padding: 12px;
  margin: 0;
}

.property-sheet dt {
  font-weight: 700;
}

.property-sheet dd {
  margin: 0;
}
```

## 31. Final Design Sentence

**Use Times New Roman, black ink, off-white paper, strong rules, calm empty space, sparse icons, dithered 1-bit bitmap graphics, visible focus, and object-oriented structure to make digital media feel like readable work.**
