# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Mainly people checking that Act II Limited is a real, legitimate company: app store reviewers, partners, press, and anyone who follows a link from an app listing or a legal page. App users come second.

## Product Purpose
The company home page for Act II Limited, an indie studio run by one person. It shows the company is real, lists the apps it makes, and gives people a way to get in touch (email). It works when a visitor quickly leaves confident that there is a real, caring company behind the apps.

## Positioning
A one-person indie studio, "the next chapter": a second act. For the founder, Act II is the second phase of life: moving from being a company employee to building their own things. The theatre name is about that new chapter, not a theatre-only focus; apps can be on any topic. The site keeps this meaning implied, not spelled out.

## Operating Context
- Single-page Jekyll site hosted on GitHub Pages at act-ii.co.uk.
- Content is edited by a non-developer in Pages CMS (`.pages.yml`), which commits to `main`.
- Content lives in `_data/home.yml` (hero, headings, contact, footer) and `_data/apps.yml` (app list).

## Capabilities and Constraints
- Every piece of text and imagery must stay editable from Pages CMS; no content hard-coded in templates.
- The app list grows over time and must work with one app or many, with or without a link or icon.
- Content stays very minimal: name, apps, contact, and official company details.
- Official company details (company number, registered office) are shown as editable CMS fields; the owner supplies real values.
- Contact is by email only (`hello@act-ii.co.uk`), shown as plain text; no forms or back end.
- Static site only: GitHub Pages' supported Jekyll build.

## Brand Commitments
- Name: Act II Limited. Tagline lines: "An indie company" / "The next chapter".
- The main image is optional and off by default; it stays an editable CMS field and shows under the headline only when set. Stage artwork remains in `assets/uploads/` (`stage.svg`, `stage-ink.svg`).
- Warm, personal voice, including the "Made with love by Felix" sign-off.

## Evidence on Hand
- One app so far: Stubbed, "A social theatre diary" (`assets/uploads/stubbed.svg`), not yet linked.
- No testimonials, press, customer numbers, or company registration details are on the site; don't invent them.

## Brand Preferences
- The owner wants minimal pages that are visually bold.
- One screen, as few headings and sections as possible: no section titles, no contact panel. The owner chose this compact layout over a longer scrolling page that felt generic.
- The email address is shown as plain text, not a clickable link.
- Use the platform's system font (San Francisco on Apple devices), not a downloaded web font.

## Product Principles
1. Legitimacy first: a visitor should trust the company within seconds.
2. Personal, not corporate: it is clearly one person's studio, made with care.
3. Easy to keep up to date: the owner can change anything from the CMS without code.
4. Room to grow: the layout holds one app today and many later.
