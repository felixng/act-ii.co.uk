---
name: Act II Limited
description: A calm, exact one-screen studio page for a one-person app company; the category standard at Things/Linear craft.
colors:
  ink: "#111827"
  ink-2: "#4b5563"
  ink-3: "#6b7280"
  accent: "#2563eb"
  paper: "#ffffff"
  wash: "#f6f7f9"
  line: "#e5e7eb"
typography:
  display:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(2.5rem, 7.4vw, 5.5rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.03em"
  lede:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(1.125rem, 2vw, 1.5rem)"
    fontWeight: 400
    lineHeight: 1.4
  nav:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.4
  monogram:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 700
  title:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.4
  small:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  focus: "6px"
  card: "16px"
  icon: "0.75rem"
  pill: "999px"
spacing:
  gutter: "clamp(1.25rem, 4vw, 2.5rem)"
  sheet: "1100px"
  nav-block: "2rem"
  main-top: "clamp(4rem, 15vh, 7.5rem)"
  main-bottom: "4rem"
  lede-gap: "1.5rem"
  image-gap: "4rem"
  apps-gap: "clamp(3.5rem, 11vh, 6rem)"
  grid-gap: "1.5rem"
  column-min: "21rem"
  card-pad: "1.5rem"
  card-inner: "1rem"
components:
  nav-brand:
    textColor: "{colors.ink}"
    typography: "{typography.nav}"
  nav-email:
    textColor: "{colors.ink}"
    typography: "{typography.nav}"
  app-card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  app-icon:
    rounded: "{rounded.icon}"
    size: "3.5rem"
  app-icon-blank:
    backgroundColor: "{colors.wash}"
    textColor: "{colors.ink-2}"
    typography: "{typography.monogram}"
    rounded: "{rounded.icon}"
    size: "3.5rem"
  status-chip:
    backgroundColor: "{colors.wash}"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0.125rem 0.625rem"
  footer-line:
    textColor: "{colors.ink-3}"
    typography: "{typography.small}"
    padding: "1.5rem 0 2rem"
---

# Design System: Act II Limited

## Overview

**Creative North Star: "The Quiet Credential"**

A white page, near-black ink, the device's own sans. The whole site is one sheet the height of the screen, held in a centred 1100px column: the company name and email across the top, a large bold two-line statement and one short line set high on the page, the app cards beneath it, and the registered company details along the bottom edge. It exists to make a one-person studio read as a real, careful company within a glance, held to the finish of Things and Linear: nothing is decorative, every value is deliberate, and craft shows in spacing, weight and restraint rather than in ornament.

Density is low and there is nothing to scroll to. There are no section headings, no panels and no buttons; the page carries one statement, the apps, and the facts. Colour is rationed to the point of absence: the only colourful objects are app icons, and the single blue appears only as the keyboard focus ring. An image under the statement is supported but off by default; when the owner sets one in the CMS it sits as a rounded panel inside the palette.

Motion is a single authored moment: on load the headline, the lede and the app list settle upward into place in a short stagger. Everything else moves only in response to the pointer, briefly and on one easing curve.

**Key Characteristics:**
- One full-height sheet in a centred 1100px column: top row, statement set high, apps, bottom-edge company line.
- White ground, near-black ink, three grey tiers; blue only as the focus ring.
- The system font stack for every role; hierarchy from size and weight (700 for the headline and app names), with tracking only on the headline.
- Compact app cards on a hairline at one 16px corner, three to a row on wide screens; app icons are the only colour objects.
- Plain text where nothing needs clicking: the email is text, not a link.

## Colors

A cool neutral grey family on white; colour arrives only through app icons, and blue only through focus.

### Primary
- **Signal Blue** (`accent`): the 2px `:focus-visible` outline and nothing else. Never text, fills, borders or hover colour.

### Neutral
- **Studio Ink** (`ink`): the headline, brand name, email, app names and app taglines; the hover colour of the app-card chevron.
- **Graphite** (`ink-2`): the lede, the status-chip text and the monogram in a blank app icon.
- **Slate** (`ink-3`): the bottom-edge company line and sign-off, image captions, and the resting app-card chevron.
- **Paper** (`paper`): the page ground and the card ground.
- **Wash** (`wash`): the status chip, the blank app icon, and the placeholder behind an image.
- **Hairline** (`line`): the 1px app-card border.

### Named Rules
**The Icons Carry Colour Rule.** App icons are the only multicoloured objects on a page. Surfaces, images and chrome stay in ink, greys and white.

**The Focus-Only Blue Rule.** Signal Blue appears only when a keyboard user focuses something. At rest and on hover the page has no blue at all.

## Typography

**Display Font:** system-ui (with -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif)
**Body Font:** the same stack

**Character:** The platform's own sans (San Francisco on Apple devices) does all the work, so the page reads like a native app's About screen. The headline is set bold (700) and tight; everything else is plain and untracked. No webfont is loaded.

### Hierarchy
- **Display** (700, clamp 2.5rem to 5.5rem, line-height 1, -0.03em): the two-line headline only, with a hard break between the lines.
- **Lede** (400, clamp 1.125rem to 1.5rem, line-height 1.4): the one short line under the headline, in Graphite, with no measure cap.
- **Nav** (600, 1.125rem): the brand name and the email on the top row.
- **Title** (700, 1rem, line-height 1.25): app names in cards.
- **Body** (400, 1rem, line-height 1.4): default text; app taglines use it in Studio Ink at the card's 1.25 line-height.
- **Small** (400, 0.875rem): the bottom-edge company line and sign-off.
- **Label** (500, 0.8125rem): status chips; image captions use the same size at 400.
- **Monogram** (700, 1.375rem): the first letter of an app's name in a blank icon.

### Named Rules
**The Headline Alone Is Tracked Rule.** Only the display headline carries negative tracking (-0.03em). The nav row, app names, body, lede and small text are set at the face's default spacing.

**The One Stack Rule.** Every role uses the system stack. Hierarchy comes from size and weight, never from a second family. Registration numbers use tabular figures.

## Layout

One sheet, at least the full viewport height (`100svh`), laid out as a three-row grid: top row, main, bottom edge. It is a centred column `min(100% - 2 * gutter, 1100px)` wide, with fluid gutters (1.25rem to 2.5rem); everything inside is left-aligned to the column's edge.

The top row has 2rem block padding: brand name left, email right. Main is not vertically centred; it starts clamp(4rem, 15vh, 7.5rem) below the top row and closes with 4rem, and the middle grid row absorbs the remaining height so the company line rests on the bottom edge. The lede sits 1.5rem under the headline; the app list starts clamp(3.5rem, 11vh, 6rem) below the lede. The optional image follows the lede at 4rem, spans the column, and is 4:3 on narrow screens and 19:7 from 40rem up.

The app list is an auto-fill grid with columns of at least 21rem (or the full width when narrower) and 1.5rem gaps: three columns across the full 1100px column, two on mid-size screens, one on phones, so a lone card keeps a sensible width and taglines do not wrap.

The bottom edge is a wrapping flex row: company details left, sign-off right. The details run on one line separated by middots; below 40rem they stack one per line and the middots drop.

## Elevation & Depth

Flat. Structure comes from the hairline and the white. There is one shadow, soft and ink-tinted: a lift under a linked app card on hover, paired with a 2px rise. App icons sit on the card with no shadow or ring.

### Shadow Vocabulary
- **Card hover** (`box-shadow: 0 1px 2px rgb(17 24 39 / .05), 0 12px 24px -12px rgb(17 24 39 / .18)`): a linked app card under the pointer.

### Named Rules
**The Flat Until Touched Rule.** Cards rest flat on a hairline. They lift only in response to the pointer, and only when they link somewhere.

## Shapes

One soft corner (16px) serves the app cards, the full-card link target and the optional image. App icons use a smaller fixed 0.75rem corner; status chips are full pills (999px). The focus ring has its own small 6px radius. The only stroke is the 1px Hairline around cards.

## Components

### Navigation
- **Style:** the brand name (a quiet link home, no underline) left and the email as plain selectable text right, both Studio Ink at nav weight, untracked. No menu, no button, no blue.

### Cards / Containers
- **App card:** Paper ground, 1px Hairline border, 16px corner, 1.5rem padding; a 3.5rem icon, then the name (Title) directly over the tagline (Body, Studio Ink), 1rem between icon and text, all at line-height 1.25. When the app has a URL, the whole card is the link target and a 1.25rem chevron in Slate sits at the right edge.
- **Hover (linked only):** border deepens slightly, card-hover shadow, 2px lift, chevron turns Studio Ink and nudges 2px right, all over 0.25s. Unlinked cards do not react.
- **Blank icon:** when no icon is set, a Wash square at the icon corner with the app's first letter in Graphite (Monogram).

### Chips
- **Status chip:** Wash pill, Graphite label text, 0.125rem 0.625rem padding, 0.5rem under the tagline when the CMS status field is filled. Not interactive.

### Company Line
The bottom edge in Slate at 0.875rem, kept to one short line: copyright and name, then the registration phrase joined to the company number ("Registered in England and Wales No. 17558828", tabular figures), then the registered office address with no label, separated by middots; sign-off on the right. Stacks one per line below 40rem.

### Image (optional)
Off by default. When set in the CMS: a 16px-cornered panel on a Wash placeholder under the lede, 4:3 narrow and 19:7 wide, no shadow, with an optional Slate caption at 0.8125rem.

### Motion
One easing curve for everything: `cubic-bezier(.16, 1, .3, 1)`. Hover transitions run 0.25s. The load moment: headline, lede and app list rise 12px over 1.1s, staggered 0.08s, only under `prefers-reduced-motion: no-preference`.

## Do's and Don'ts

### Do:
- **Do** keep the whole page on one screen inside the 1100px column: top row, statement and apps, company line on the bottom edge.
- **Do** keep every surface in white, Wash, greys and Studio Ink; let app icons supply the colour.
- **Do** keep Signal Blue to the focus ring alone.
- **Do** set every role in the system stack; weight 700 for the headline and app names, and tracking (-0.03em) on the headline only.
- **Do** use the 16px corner for cards and the image, 0.75rem for icons and full pills for status.
- **Do** lift cards only on hover and only when they link; use the one documented shadow and the single easing curve.
- **Do** keep all motion behind `prefers-reduced-motion: no-preference`.

### Don't:
- **Don't** add section headings, panels or buttons; the page states itself without them.
- **Don't** add a second accent colour, or use blue for text, fills, borders or hover.
- **Don't** add a webfont or a second family.
- **Don't** put eyebrows or kickers above the headline.
- **Don't** add resting shadows to cards or icons, or hard offset shadows anywhere.
- **Don't** centre-align content; the page reads from a single left edge.
