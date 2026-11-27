---
name: Dru Connold GitHub Profile
description: The GitHub edition of the Rescue Poster, in ink navy, poster cream and signal lime.
colors:
  ink-navy: "#06004f"
  deep-navy: "#030030"
  surface-navy: "#110a62"
  signal-lime: "#f2ff26"
  poster-cream: "#f5f0e8"
  cream-surface: "#eae4d8"
  muted-ink: "#3a3578"
  muted-ink-dark: "#cccce0"
  link-blue: "#202d85"
  rule-dark: "rgb(245 240 232 / 0.22)"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "140px"
    fontWeight: 900
    lineHeight: 1
  title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "44px"
    fontWeight: 800
  label:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "24px"
    fontWeight: 700
    letterSpacing: "0.1em"
rounded:
  none: "0px"
spacing:
  banner-margin: "48px"
  banner-width: "1280px"
  banner-height: "360px"
  band-height: "88px"
components:
  banner-light:
    backgroundColor: "{colors.poster-cream}"
    textColor: "{colors.ink-navy}"
    width: "{spacing.banner-width}"
    height: "{spacing.banner-height}"
  banner-dark:
    backgroundColor: "{colors.ink-navy}"
    textColor: "{colors.poster-cream}"
    width: "{spacing.banner-width}"
    height: "{spacing.banner-height}"
  role-band:
    backgroundColor: "{colors.signal-lime}"
    textColor: "{colors.ink-navy}"
    typography: "{typography.title}"
    height: "{spacing.band-height}"
  name-mark:
    backgroundColor: "{colors.signal-lime}"
    textColor: "{colors.ink-navy}"
    typography: "{typography.display}"
  badge-label:
    backgroundColor: "{colors.signal-lime}"
    textColor: "{colors.ink-navy}"
    rounded: "{rounded.none}"
    height: "28px"
  badge-message:
    backgroundColor: "{colors.ink-navy}"
    textColor: "{colors.poster-cream}"
    rounded: "{rounded.none}"
    height: "28px"
---

# Design System: Dru Connold GitHub Profile

## Overview

**Creative North Star: "The Rescue Poster"**

The profile README is the GitHub edition of the Rescue Poster from flumpiey.github.io. A heavy grotesque name, a strict grid and flat fields of ink navy, poster cream and signal lime carry it. The banner is the poster, and each project card is a smaller poster in the same grammar. Everything else is plain text that states one fact at a time.

The system is flat and typographic. Hierarchy comes from scale, weight and field colour, never from shadow, gradient or rounded corners. GitHub controls the page around the README, so the authored images bring their own fields and work on both GitHub themes. Text carries every route and every project, so the page still works when an image service fails.

The source of the tokens is `src/app.css` in the flumpiey.github.io repository. That repository is read only from here.

**Key Characteristics:**

- Flat colour fields with square corners; no shadows, gradients or glass.
- One heavy grotesque family (Archivo, with Helvetica Neue and Arial as the image fallback).
- Light and dark variants for every themed image, with no pure white in either.
- Lime fields always carry navy text.
- Project cards are repo banners in the same Swiss grammar, with a plain text list under them as the fallback.

## Colors

A three-colour poster palette: ink navy, poster cream and one signal lime, with muted inks for secondary text.

### Primary

- **Ink Navy** (`ink-navy`): the ink on the light banner, the field of the dark banner and the message half of each badge.
- **Signal Lime** (`signal-lime`): the role band, the mark behind "CONNOLD." on the light banner, the label half of each badge, and "CONNOLD." on the dark banner.

### Neutral

- **Poster Cream** (`poster-cream`): the field of the light banner, and "DRU" on the dark banner (16.52:1 on navy).
- **Cream Surface** (`cream-surface`): the alternate light field from the site. No README element uses it yet.
- **Deep Navy** (`deep-navy`) and **Surface Navy** (`surface-navy`): the dark blocks and surfaces from the site. Reserve them for new dark fields.
- **Muted Ink** (`muted-ink`, 9.44:1 on cream) and **Muted Ink Dark** (`muted-ink-dark`, 11.85:1 on navy): the banner header labels.
- **Rule Dark** (`rule-dark`): the hairline under the banner header in the dark theme. The light theme uses a 2px Ink Navy rule.
- **Link Blue** (`link-blue`): link text on light fields, from the site. GitHub styles README links itself, so only an image can use it.

### Named Rules

**The Lime Carries Navy Rule.** A lime field carries Ink Navy text (17.05:1). Never put lime text on cream (1.03:1) or on GitHub's light page (1.10:1). Lime text appears only on navy (17.05:1) or on GitHub's dark page.

**The No White Rule.** Never use #FFFFFF in an authored image. The shields.io badges are the one exception: shields.io sets the message text to #FFFFFF (18.74:1 on navy) and the label text to #333333 (11.50:1 on lime), and no badge parameter changes either.

**The Both Themes Rule.** Every image with text either brings its own field (navy or lime) or ships as a light and dark pair in `<picture>`. Test each pair at 4.5:1 or better.

## Typography

**Display Font:** Archivo (with Helvetica Neue, Arial, sans-serif)
**Body Font:** GitHub's own system stack. The README cannot set it.

**Character:** One heavy grotesque shouts the name and the role. GitHub's body text carries the reading text quietly.

### Hierarchy

- **Display** (900, 140px, uppercase): the name in the banner. `textLength` with `lengthAdjust="spacingAndGlyphs"` fixes the width of "DRU" (250px) and "CONNOLD." (668px), so the layout holds when the font falls back.
- **Title** (800, 44px, uppercase): the role line on the lime band, with a fixed `textLength` of 900px. It renders at about 10.5px in a 308px phone column.
- **Label** (700, 24px, 0.1em tracking, uppercase): the banner header labels. They are desktop detail; the alt text and the README text carry the same facts.
- **Typing** (800, 24px, Archivo): the readme-typing-svg line under the banner. The service embeds Archivo itself.
- **Card** (900, 84px name; 700, 26px band line; 700, 16px label): the project card banners, 1280 x 240, shown at 49% width.

### Named Rules

**The Fallback Rule.** SVG images on GitHub cannot load web fonts. Give every SVG text the full stack and a fixed `textLength` where the width matters.

**The Phone Floor Rule.** The banner renders at 0.24 scale in a 308px phone column. Text that must be read is 44px or larger in source units; smaller text is detail that also appears elsewhere on the page.

**The No Kicker Rule.** No eyebrow labels above headings and no decorative numbers. Headings are plain Markdown `##`.

## Layout

The banner is 1280 x 360 and scales to 100% of the README column. It has a 48px margin, a header row at y=54 with a rule at y=72, the name on a baseline at y=230, and an 88px lime band across the full width at the bottom.

The README order is fixed: banner, typing line, badge row, intro (two short paragraphs), What I'm building (cards in a 2 x 3 grid, then the text list), Tools, the blog markers, Work with me.

Cards sit two to a source line, each at `width="49%"`. Keep each pair on one line: a line break between two cards can render as a hard break and stack them. The blog section has no heading until a feed exists. The page ends on text routes, not on images.

Tool icons are one skillicons image with `perline=12`, so every row has the same icon size.

## Elevation & Depth

The system is flat. No image uses shadows, gradients, blur or glass. Depth comes from the change of field: the banner against GitHub's page, and the lime band against the banner field.

### Named Rules

**The Flat Field Rule.** A block changes colour. It never floats.

## Shapes

Every corner is square (0px). Badges use `style=for-the-badge`, which is square. Rules are 2px on the light banner and a 22% cream hairline on the dark banner.

## Components

Flat and declarative: each component states one fact.

### Banner

- **Light:** Poster Cream field, Ink Navy name, a Signal Lime mark behind "CONNOLD.", Muted Ink header labels ("MCP / AGENTS / RESCUES", "SOUTH AFRICA").
- **Dark:** Ink Navy field, Poster Cream "DRU", Signal Lime "CONNOLD.", Muted Ink Dark header labels.
- **Both:** a full-width Signal Lime band with "SENIOR FULL-STACK AND AI ENGINEER" in Ink Navy title type.
- **Files:** `assets/banner-light.svg` and `assets/banner-dark.svg`, served with `<picture>` and `<source media="(prefers-color-scheme: dark)">`.

### Badges

shields.io with `style=for-the-badge`, `labelColor=f2ff26` and `color=06004f`. The label is uppercase (SITE, COMPANY, CV, LINKEDIN). Escape a dash in a message as `--`, and a space as `_`. Logos use `logoColor=06004f`. Alt text states the label and the message.

### Typing Line

readme-typing-svg with `font=Archivo&weight=800` and `repeat=false`, so it types four lines once and freezes on the last: "Rescuing unstable systems to production quality". The text is Signal Lime on the dark theme and Ink Navy on the light theme, as a `<picture>` pair. The alt text carries all four lines.

### Project Cards

Each card is the repo's own banner pair (`assets/banner-light.svg`, `assets/banner-dark.svg`): cream or navy field, a 64px logo square at the top right, a muted label row, the name at 84px and a lime band with one line in navy.

- **Public repos** link to the repo. Their banners load from `assets/cards/` in this repo when a newer local copy exists (manager-mcp, linkwarden-mcp), otherwise from the repo itself (`https://github.com/flumpiey/<repo>/raw/main/assets/...`).
- **Private repos** use copies in `assets/cards/` in this repo, with no link, and say "(private)" in the alt text and the text list. A README cannot load images from a private repo.

### Project List

A Markdown list under the cards: the repo name as a bold link (plain bold for a private repo), then one plain sentence. It never depends on an image, so it survives a broken card.

### Tool Icons

One skillicons.dev image with `perline=12`, as a `<picture>` pair: `theme=light` on the light theme and `theme=dark` on the dark theme. Encode every comma in a `srcset` URL as `%2C`, because GitHub splits `srcset` at commas. The alt text lists every tool by group.

## Do's and Don'ts

### Do:

- **Do** use the hex values from the frontmatter, which match `src/app.css` in flumpiey.github.io.
- **Do** ship a light and dark pair for every themed image with text.
- **Do** keep lime fields with Ink Navy text.
- **Do** keep every corner square.
- **Do** give every image alt text that states its content.
- **Do** encode commas in `srcset` URLs as `%2C`.
- **Do** carry routes and projects in text, so the page survives an image service outage.

### Don't:

- **Don't** put lime text on cream or on GitHub's light page.
- **Don't** use #FFFFFF in an authored SVG.
- **Don't** add shadows, gradients, glass or rounded corners.
- **Don't** add emojis, eyebrow labels or decorative numbers.
- **Don't** loop animation. The typing line plays once (`repeat=false`). It still runs about 17 s with no pause control, which fails WCAG 2.2.2; the owner accepted this exception on 2026-11-27. Add no other animation.
- **Don't** add stats cards, grade rings or view counters.
- **Don't** use the sunburst or rising sun motifs.
