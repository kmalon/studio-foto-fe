---
spec-id: 1-tab-thumb
status: created
branch: feature/spec-1-logo-tab-icon
---
## Context
- Browser tab icon now = gold Cormorant "A" (#c9a227) on #0d0d0d square, from `public/favicon.svg`.
- `index.html` links favicon.ico (48), favicon.svg, apple-touch-icon.png, site.webmanifest (icon-192/512).
- `scripts/make-icons.mjs` (one-off, sharp) renders all png/ico from `public/favicon.svg`; outputs committed.
- Logo component `src/components/Logo.tsx` → `public/logo.svg` (LOGO_PATH, `src/seo/site.ts`): 1600×1600, single black path, transparent bg, wide empty margins (≈ top 11.3%, right 21.7%, bottom 16.5%, left 25.2% per `.logo` CSS in `Navbar.css`); drawing portrait ≈850×1155. Site shows it inverted (light on dark).

## Goal
Tab icon (and the other site icons) show the Logo from Logo.tsx instead of the "A".

## Scope / Out of scope
- In: `public/favicon.svg` new content; regenerate `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` with existing `scripts/make-icons.mjs`.
- Out: changes to `public/logo.svg`, Logo.tsx, navbar styling, `index.html` link tags, `site.webmanifest`, `make-icons.mjs` logic; line thickening for small sizes; creating spec/app_description.md.

## Decisions / Assumptions
- D1 Colours: logo lines #f2f0ed (`--fg`, `src/styles/tokens.css`) on #0d0d0d square background (`--bg`).
- D2 All icons change (svg, ico, apple-touch, manifest 192/512), not only tab favicon.
- D3 Framing: empty logo margins cropped; drawing scaled to fill the square height with small padding, centred horizontally.
- D4 favicon.svg hand-made static file (logo path recoloured, cropped viewBox, bg rect); make-icons.mjs unchanged and rerun.
- D5 Thin lines at 16–32 px accepted as-is.
- [ASSUMPTION] Padding ≈ 5–8% of icon size per side vertically.
- [ASSUMPTION] Icon file names/paths stay the same → no index.html/manifest edits needed.

## Requirements & rules
- R1 `public/favicon.svg` contains the logo drawing (same path geometry as `public/logo.svg`), fill #f2f0ed, on a full-square #0d0d0d background; no "A" glyph remains.
- R2 favicon.svg viewBox is square and crops the logo's empty margins; drawing is vertically fitted with small padding and horizontally centred.
- R3 `favicon.ico` (48/32/16), `apple-touch-icon.png` (180), `icon-192.png`, `icon-512.png` are regenerated via `node scripts/make-icons.mjs` from the new favicon.svg and committed.
- R4 `public/logo.svg`, `Logo.tsx`, `index.html`, `site.webmanifest` are unchanged.
- R5 `npm run build` and `npm run lint` pass.

## Acceptance criteria / Definition of done
- AC1 Given the site is opened in a browser that uses the SVG favicon, when the tab is viewed, then the tab icon shows the Logo drawing in light (#f2f0ed) lines on a dark (#0d0d0d) square and no longer shows the "A" letter.
- AC2 Given a browser or crawler that requests `/favicon.ico`, when the file is fetched, then it contains 48×48, 32×32 and 16×16 images that show the Logo drawing in light lines on a dark square.
- AC3 Given `apple-touch-icon.png`, `icon-192.png` and `icon-512.png` in `public/`, when each is opened, then it has its stated pixel size and shows the Logo drawing in light lines on a dark square.
- AC4 Given any of the new icons, when it is viewed, then the logo drawing is centred horizontally, fills the icon height except for small top/bottom padding, and no part of the drawing is clipped.
- AC5 Given `public/favicon.svg` is opened in a browser directly, when it renders, then it shows the same image as the tab icon, with a square viewBox and the dark background covering the whole square.
- AC6 Given the change is complete, when `git diff master` is inspected, then `public/logo.svg`, `src/components/Logo.tsx`, `index.html` and `public/site.webmanifest` are unchanged.
- AC7 Given the change is complete, when `npm run build` and `npm run lint` are run, then both finish without errors and `dist/` contains the new favicon.svg, favicon.ico, apple-touch-icon.png, icon-192.png and icon-512.png.

## Approach
n/a (single task)

## App description impact
- spec/app_description.md: none (file does not exist).
- [ASSUMPTION] `claude/plans/app_description.md` (`scripts/make-icons.mjs` line: "gold Cormorant "A" path on #0d0d0d") updated to describe the logo-based favicon.

## Risks / trade-offs / follow-ups
- Thin line art may be hard to read at 16–32 px (accepted, D5); follow-up: thicker or simplified small-size icon variant.
- favicon.svg is a static copy of the logo path → won't follow future logo.svg edits; must be redone by hand (follow-up: generate it in make-icons.mjs).
- Browsers cache favicons heavily → old "A" may persist locally after deploy until the cache clears.
- Logo path is ~34 KB → favicon.svg grows from ~2 KB to ~34 KB.

## Tasks
n/a (single task)

## Changelog
