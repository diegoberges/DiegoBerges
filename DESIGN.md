---
name: Diego Berges
description: Portfolio personal de un desarrollador web sénior: un expediente limpio en blanco y grises, con un único acento cobalto.
colors:
  paper: "#ffffff"
  ink: "#000000"
  ink-heading: "#101828"
  slate-strong: "#364153"
  slate: "#4a5565"
  slate-muted: "#6a7282"
  slate-faint: "#99a1af"
  mist-border: "#e5e7eb"
  mist: "#f3f4f6"
  accent: "#2347b5"
  accent-soft: "#cdd9f7"
typography:
  display:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "clamp(2.5rem, 1.6rem + 3.6vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.33
  lead:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.6
  title:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.55
  body:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.43
  tag:
    fontFamily: "Onest Variable, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.33
rounded:
  full: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "20px"
  xl: "40px"
components:
  social-link:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
  home-pill:
    backgroundColor: "rgb(0 0 0 / 0.05)"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "8px 16px"
  home-pill-hover:
    backgroundColor: "rgb(0 0 0 / 0.10)"
  tech-tag:
    backgroundColor: "{colors.mist}"
    textColor: "{colors.slate}"
    typography: "{typography.tag}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  timeline-dot:
    backgroundColor: "{colors.slate-strong}"
    rounded: "{rounded.full}"
    size: "12px"
---

# Design System: Diego Berges

## Overview

**Creative North Star: "El Expediente Limpio"**

The site reads like a well-typeset CV on a white page. The content is the design: name, bio and career history, laid out with order and no ornament. Hierarchy comes from type weight and grey values, not from colour, illustrations or containers. The page is a single narrow column centred on screen, read top to bottom, with the experience timeline as its spine.

The base is deliberately monochrome: white, black and a cool grey scale. The one brand colour is **cobalt** (`#2347b5`), and it marks only the present and the interaction layer: the current role, the leadership phrase in each role summary, focus rings and text selection. Technology tags are text-only, so cobalt is the only colour on the page.

Density is moderate. Text is generous (the base size is 1.25rem with line height 1.6) and the space between career entries is wide, so each role can be scanned as its own block.

**Key Characteristics:**

- A white page with a monochrome cool-grey scale and a single cobalt accent used sparingly.
- A single variable sans-serif (Onest) at every level.
- An 800px centred column with a 1rem side gutter on narrow screens.
- A vertical timeline: a thin line, round markers, and a pulsing marker on the current role.
- Fully rounded pills (9999px) for technology tags and the 404's home button.
- Flat: no shadows, no cards, no layered surfaces.

## Colors

A neutral palette with a slight blue tint (Tailwind 4's cool `gray` scale) on pure white. Black is kept for the most important text.

### Neutral

- **Papel** (paper): the background of the whole page. It is the only surface; no layer sits above it.
- **Tinta** (ink): the main text, covering the h1, section headings, role titles and the social links. The bio uses the same ink at 80% opacity.
- **Tinta de Titular** (ink-heading): no longer used for text; section headings now share ink with the h1 so the page has a single black. It survives only as the border of the timeline markers.
- **Pizarra Fuerte** (slate-strong): the summary sentence of each role, the second reading level after the title. It also fills the timeline markers, whose border is ink-heading.
- **Pizarra** (slate): the company and location under each role, and the text of technology tags.
- **Pizarra Apagada** (slate-muted): achievement bullets and date ranges. This is the voice for secondary reading.
- **Pizarra Tenue** (slate-faint): the vertical timeline line and the bullet markers. It is decoration only, never text.
- **Bruma Borde** (mist-border): the outline of technology tags.
- **Bruma** (mist): the background of technology tags.

The 404's home pill does not use tokens from the scale. It uses black with alpha: a 5% fill, rising to 10% on hover, and a 10% border.

### Named Rules

**The One Accent Rule.** Cobalt is the only brand colour, and it has exactly these roles:

- the current-role marker and its halo, and the "Actualmente" label (600, cobalt text, 7.9:1 on paper);
- the highlighter behind the leadership phrase of each role summary (accent-soft, `#cdd9f7`, a band from 40% to 92% of the line box under ink text at 600, so it reads as a marker pen, not as a link underline). One phrase per role, always the leadership one; when the same phrase appears in two roles, it is highlighted only where it is that role's main leadership claim;
- `:focus-visible` outlines on every link and pill;
- the text-selection background (white text on cobalt);
- the pulsing "Estás aquí" marker on the 404.

Nothing else takes it: not headings, tags, pills at rest or decoration. If a new element seems to need colour, use weight or the grey order first. No other colour appears on the page.

**The Grey Hierarchy Rule.** Importance drops in this order: ink, then slate-strong, then slate, then slate-muted. Slate-faint is never used for text. Never skip a step to make something stand out; to stand out, use more weight or size, not a darker grey.

## Typography

**Display Font:** Onest Variable (with sans-serif)
**Body Font:** Onest Variable (with sans-serif)

**Character:** A single humanist geometric sans-serif, self-hosted through the Fontsource npm package for Onest Variable (imported in `src/layouts/Layout.astro`). It is clear and approachable. It gives the page the direct, friendly tone of "Hola, soy Diego Berges." without falling into the generic system-font look.

Onest is declared on `html` and overrides the default Flowbite stack (Inter), which is never used.

### Hierarchy

- **Display** (700, fluid from 2.5rem on phones to 3.5rem on desktop, line height 1.05, tracking -0.02em, `text-wrap: balance`): the h1 greeting only, once per page. It sits more than twice the size of the Headline so the greeting reads as the top of the page, not as another section.
- **Headline** (700, 1.5rem): section headings ("Experiencia"), with 40px of space above and 20px below.
- **Lead** (400, 1.25rem, line height 1.6): the base size of `<main>` and the bio under the greeting (at 80% opacity, capped at 48ch, about 64 characters, with `text-wrap: pretty`).
- **Title** (600, 1.125rem): the role name in each timeline entry.
- **Body** (400, 1rem): the role summary (slate-strong) and achievement bullets (slate-muted), with `text-wrap: pretty`. Capped at `56ch`, about 75 characters of Onest text, because `ch` measures the wide zero.
- **Label** (400, 0.875rem): dates (with tabular numerals), company and location, and the 404's home pill.
- **Tag** (600, 0.75rem): the technology tags.

### Named Rules

**The One Family Rule.** All text uses Onest. Hierarchy comes from size and weight (400, 600 and 700, plus 500 only for the opening phrase of each achievement bullet), never from a second family.

## Layout

A single centred column 800px wide, capped at `calc(100% - 2rem)` so narrow screens always keep at least a 1rem gutter on each side. `<main>` adds 16px of inner padding. There is no grid, no sidebar and no breakpoints; the layout is fluid, and mobile only changes how lines wrap.

The rhythm runs on a 4px base. Sections open with 20px at the top, section headings sit 40px below what precedes them and 20px above their content, and entries in the timeline are 40px apart. Inside an entry the steps are small (8px between the date and the title, 8px before the description, 8px between tags).

The timeline is an `<ol>` with a 1px start border in slate-faint. Each entry is indented 16px, and its marker overlaps the line.

## Elevation & Depth

Completely flat. There are no shadows and no layered surfaces; every element sits directly on the white paper. Separation comes from space, thin 1px borders and the grey scale.

### Named Rules

**The Flat Page Rule.** Nothing floats. If an element needs to separate itself, use space or a 1px border, never a shadow.

## Shapes

There are two forms: the pill and the circle. Buttons and labels are fully rounded (9999px), text links have no container, and the timeline markers are 12px circles. There are no cards or containers with partial corner radii. Borders are always 1px.

## Components

### Social Links (Navigation)

These are the page's only exits, to LinkedIn and GitHub. They replaced a pair of grey pills that looked too much like the technology tags. They have two forms, and the home uses each once, so the same block never repeats:

- **Icon form** (under the bio, and on the 404): a 20px brand icon and the name in ink at 600, 1.125rem, with no fill or border. 10px between icon and name, 28px between links, 44px minimum height (touch target). Underlined on hover.
- **Inline form** (the closing "¿Hablamos?" section, so a visitor who has read the timeline does not have to scroll back): the links sit inside a Lead sentence in first person, in ink at 600 with a 1px slate-faint underline offset by 5px that turns black on hover.
- **Active:** 70% opacity while pressed.
- **Focus:** a 2px cobalt outline offset by 4px on `:focus-visible`.
- **Behavior:** they open in a new tab (`target="_blank"`, `rel="noopener noreferrer"`), announced to screen readers.

### Home Pill (404)

The only pill-shaped control: "Volver al inicio" (Label at 600, no icon), with a 5% black fill, a 10% black border, 8px by 16px padding and a 44px minimum height. The fill rises to 10% on hover and 15% while pressed.

### Not-found Page (404)

Centred vertically in the viewport. A large decorative "404" in ink (700, `clamp(6rem, 24vw, 11rem)`, tracking -0.04em, hidden from assistive tech), then the h1 at 1.875rem/700 ("Esta página no existe."; the numeral already carries the display role) and one Lead line in first person. Below, a two-step timeline borrowed from the experience component: "Estás aquí" with the requested path (filled in client-side) on a hollow pulsing cobalt marker, a dashed slate-faint line, and "Inicio" with "diegoberges.com" as plain slate text at 400 (data, not a destination) on a solid marker (the "Volver al inicio" pill is the single way home, so the page has no duplicate link). It ends on one row: the "Volver al inicio" pill, then the LinkedIn and GitHub links in their icon form. No error-code label above the heading, no illustration.

### Favicon

The current-role marker, lifted out of the timeline: a cobalt dot (r 14 of 64) inside a 22% cobalt halo (r 22), on a 4px slate-faint line running the full height. `public/favicon.svg` switches to a dark variant under `prefers-color-scheme: dark` (dot and halo in a lighter cobalt `#7a92d8`, line in slate-muted) so it holds on dark tabs. `public/favicon.ico` (16, 32 and 48px PNGs) is the fallback for older browsers and feed readers, and `public/apple-touch-icon.png` (180px) puts the mark at 70% on an opaque paper tile, because iOS fills transparency with black.

### Social Preview Image

`public/og.png`, 1200×630: the name in Onest 700 on paper, one slate-strong line with the role, specialism, years and city, and the domain beside a timeline marker. It follows the same monochrome rules as the page.

### Technology Tags (Chips)

These are small, quiet labels that show the stack for each role.

- **Style:** mist fill, a 1px mist-border outline and slate text at Tag weight. Text only, with no brand logos: at 14px most logos are noise, and a mix of logo and text-only tags reads as inconsistent. Every tag looks the same: a stronger "recurring" style was tried and dropped, because two tag styles with no legend read as "important in this role" rather than "shared across roles", made the .NET role look secondary and resembled the clickable pills.
- **Order:** technologies used in more than one role lead every row, in the same order (most roles first, then first appearance); the rest follow in their original order. Recurrence is computed in `Experience.astro` from every role's `tags`.
- **Shape:** a full pill with 4px by 10px padding.
- **State:** static and not interactive. Each entry's tags form a `<ul>` labelled "Tecnologías", wrapped with an 8px gap.

### Experience Timeline (Signature Component)

This is the spine of the page, laid out as a **case file**. It is an ordered list with a thin vertical line in slate-faint.

From 768px up, each entry is a two-column grid (`10.5rem` rail, 32px gap, content):

- **Rail (the record):** the date range on two lines ("Abril 2022 –" / end), tabular numerals, Label in slate-muted, with "Actualmente" in cobalt at 600 for the current role; then the company (Label at 600, slate-strong) and the city (Label, slate). It starts 4px lower than the content so the first date line sits on the title's line, and it is sticky (`top: 2rem`) within its entry, so date and company stay in view while the role is read.
- **Content (the work):** the timeline line runs down its left edge, with the marker centred on the title. Then the role title (Title, ink), the summary (Body, slate-strong) with its leadership phrase highlighted (see the One Accent Rule), the achievement bullets (Body, slate-muted, outside discs in slate-faint; each bullet's opening phrase, 2 to 5 words and never more than about 40% of the bullet, in slate-strong at 500 so a scan reads the verbs; a bullet with no clear verb hook has no lead), both capped at 56ch, and the technology tags 16px below.

The rail is `aria-hidden`: each role's `<h3>` carries an `aria-label` that starts with the visible title and adds company, city and dates, so heading navigation hears the whole record at once.

Below 768px the rail stacks on top and the line moves to the entry's left edge: date range, then "Company · City" on one line, then the title and the rest. The marker aligns with the date line.

The emphasis is data, not markup: `description.highlight` in `Experience.astro` must be an exact substring of `summary`, and each bullet's `lead` must be an exact prefix of its `text`. The build fails with a named error if either does not match, so an edit cannot silently drop the emphasis.

The timeline ends on an **origin marker**: a hollow 12px circle with a 2px slate-faint border, 48px below the last role, centred on the line. It closes the timeline where the career starts and echoes the hollow "Estás aquí" marker of the 404.

The marker for past roles is a 12px circle in slate-strong with an ink-heading border. The **current role** marker is cobalt, with an `animate-ping` halo at 60% opacity that pulses continuously (a deliberate choice: a living marker for the present), hidden under `prefers-reduced-motion`. It is the only movement on the page.

## Do's and Don'ts

### Do:

- **Do** keep the 800px column with its `max-w-[calc(100%-2rem)]` cap. Without it, mobile loses its gutters.
- **Do** build hierarchy with weight (400, 600 and 700; 500 only for bullet openings) and the grey order ink, then slate-strong, then slate, then slate-muted.
- **Do** use the full pill (9999px) for any new button or label; links are plain ink text.
- **Do** keep motion limited to the current-role marker and hide it under `prefers-reduced-motion`.
- **Do** keep cobalt to the roles the One Accent Rule lists, and nowhere else.

### Don't:

- **Don't** add shadows, cards or layered surfaces. The page is flat.
- **Don't** add a second typeface or use Inter (the Flowbite default).
- **Don't** add decorative colour, a second accent or brand logos to the tags. Only cobalt, in its listed roles, carries colour.
- **Don't** drop in stock Flowbite components with their default blue styling as if they belonged to the system.
- **Don't** use slate-faint for text. Its contrast against white is 2.6:1; it is reserved for the timeline line and bullet markers.
