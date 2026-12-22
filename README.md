# Design contest entries

Live pages for design entries submitted to Freelancer.com contests. Each entry is a design concept for a specific contest brief, published here as a page that can be opened in a browser rather than judged from a screenshot.

Every entry names the contest it was made for, the entry number, and what the page actually is. These are concepts, not client work, and they are AI-assisted.

## Entries

### The safety equation: an RxLogix homepage concept

- Contest: Build RxLogix Unified Safety Platform Website (Freelancer.com), prize $1,000 USD
- Entry: #281, submitted 22 Dec 2026
- Live: https://billyfreeman.github.io/contest-entries/entries/rxlogix/
- Board 2, navigation and module template: https://billyfreeman.github.io/contest-entries/entries/rxlogix/navigation.html
- Board 3, demo form, design system and coverage: https://billyfreeman.github.io/contest-entries/entries/rxlogix/system.html

A homepage concept built against the holder's 113-row requirements spreadsheet, with the platform's own equation (3 core products, 14 modules, 8 domains, 1 intelligence layer) as the structural device.

Stack: HTML5 and CSS3, hand-written, with all styling inline in each document. No CSS framework, no JavaScript, no build step. Icons are inline SVG drawn for this entry. Fonts are Noto Sans, Noto Serif and Noto Sans Mono from Google Fonts, used under the SIL Open Font License, installed locally for rendering. The PNGs submitted to the contest were rendered from these files with headless Google Chrome at 1440 px width.

### Underlay: build your own Git

- Contest: Design Developer Learning Platform Homepage (Freelancer.com), prize $60 AUD
- Entry: #407, submitted 22 Dec 2026
- Live: https://billyfreeman.github.io/contest-entries/entries/underlay/

A homepage concept for a programming course built around building your own version control system, plus the reusable design system sheet submitted with it.

Stack: HTML5 and CSS3, hand-written, no framework and no build step. Fonts are Noto Sans and Noto Sans Mono, SIL Open Font License. Both boards were rendered to PNG with headless Google Chrome for the contest submission. The two boards are shown at full size on the page, served from the contest entry.

## How the pages are built and published

1. Each page is written as a single self-contained HTML document with its CSS inline, so it renders the same locally and on a static host.
2. The document is rendered with headless Chrome at a fixed viewport width, and the rendered pixels are checked before anything is submitted or published.
3. The contest submission is the rendered PNG. The page in this repository is the same document the PNG came from.
4. Publishing is GitHub Pages, served from the `main` branch at the repository root. There is no build step and no generated output: what is in the repository is what the browser receives.

## Layout

```
index.html                     list of entries
entries/rxlogix/index.html     board 1, homepage
entries/rxlogix/navigation.html board 2, navigation, mobile and module template
entries/rxlogix/system.html    board 3, demo form, design system and coverage
entries/underlay/index.html    Underlay homepage and design system
```

## Notes

- Nothing here is client work and no client material is reproduced. Contest briefs are summarised, not copied.
- Value figures, customer logos, regulator references and certifications shown inside the designs are marked placeholders in the designs themselves, not claims.
- No credentials, keys or personal data are stored in this repository.
