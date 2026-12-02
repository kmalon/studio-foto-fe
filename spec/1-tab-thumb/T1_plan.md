---
name: 1-tab-thumb T1: Logo as tab icon / site icons
spec: 1-tab-thumb
task: T1
status: implemented        # created -> in-progress -> implemented
branch: feature/spec-1-logo-tab-icon
---
## Approach
- Hand-build static `public/favicon.svg`: copy the single path `d` (+ `fill-rule="evenodd"`) from `public/logo.svg`, set fill #f2f0ed, put a #0d0d0d bg rect behind it, crop with a square viewBox.
- Measured logo bbox (sharp trim on logo.svg, 1600 grid): x 401–1254 (w 853), y 182–1322 (h 1140). Centre (827.5, 752).
- viewBox `177.5 102 1300 1300` → vertical padding 80 = 6.2% per side (within the 5–8% assumption), drawing centred horizontally, no clipping.
- Bg: `<rect x="177.5" y="102" width="1300" height="1300" fill="#0d0d0d"/>` (covers the whole viewBox).
- Rerun the existing `scripts/make-icons.mjs` unchanged. Its density formula assumes a 32-unit viewBox, so with 1300 units sharp rasterises at low density and `.resize()` upscales → blurry PNGs. Fix inside favicon.svg, not the script: add `width="32" height="32"` to the root `<svg>` (keeps the viewBox) so sharp's intrinsic size is 32 and the density math matches as before.

## Steps
1. `public/favicon.svg`: replace the content with `<svg xmlns width=32 height=32 viewBox="177.5 102 1300 1300">` + bg rect + logo path (fill #f2f0ed, evenodd). No "A" path remains. (AC1, AC4, AC5)
2. Run `node scripts/make-icons.mjs` → regenerates favicon.ico (48/32/16), apple-touch-icon.png, icon-192.png, icon-512.png. (AC2, AC3, AC4)
3. `claude/plans/app_description.md` line 87: "gold Cormorant "A" path" → "Logo path (from logo.svg) #f2f0ed, cropped square viewBox". (spec App description impact)
4. Don't touch logo.svg, Logo.tsx, index.html, site.webmanifest, make-icons.mjs. (AC6)
5. `npm run build`, `npm run lint`. (AC7)

## Tests
One-off check script in the scratchpad (node + sharp), not committed. Manual visual checks.
- T-AC1: open the dev/preview site in a browser; the tab shows the logo, light on dark, no "A". `grep -c '#c9a227' public/favicon.svg` = 0.
- T-AC2: parse the favicon.ico header: 3 entries, 48/32/16; decode each PNG and check the corner pixel = #0d0d0d and that some light (#f2f0ed-ish) pixels are present.
- T-AC3: sharp metadata: apple-touch 180², icon-192 192², icon-512 512²; same corner/light-pixel check; visual look at the 512.
- T-AC4: on icon-512, find the bbox of light pixels: top/bottom padding ≈ 6% (±1.5%), left/right margins equal (±2 px), bbox doesn't touch the edges.
- T-AC5: open public/favicon.svg directly in a browser: dark square fills the view and matches the tab icon; check that the viewBox w = h.
- T-AC6: `git diff --stat master -- public/logo.svg src/components/Logo.tsx index.html public/site.webmanifest` is empty.
- T-AC7: build + lint exit 0; `ls dist/` lists favicon.svg, favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png; `cmp dist/favicon.svg public/favicon.svg`.

## Risks / open points
- `git fetch origin` failed (no access) → rebase on the local `origin/master` ref (may be stale); branch already exists with the spec commit.
- Thin lines at 16–32 px (accepted, D5).
- favicon.svg ≈34 KB, a static copy of the logo path; it won't follow future logo edits.
- Favicon browser cache may still show the old "A" after deploy.

## Planning Q&A
- Test strategy → one-off scratchpad checks + manual visual checks; no vitest, no committed check script.
- (self) Rendering sharpness → solved by width/height=32 on the svg root instead of editing make-icons.mjs (it's out of scope).

## Outcome
- Implemented as planned: favicon.svg = logo.svg path (byte-identical d), fill #f2f0ed, evenodd, bg rect #0d0d0d, viewBox `177.5 102 1300 1300`, width/height 32; make-icons.mjs rerun unchanged.
- Deviations: none in code. AC2 16x16 ICO image is faint (max brightness 108/255, 46/256 px > 40) due to thin lines; accepted per D5 (user decision during implementation) -> 16px check uses "visible > bg" rule instead of "light > 128".
- Verified:
  - one-off scratchpad check script (node+sharp, not committed): AC1–AC6 ALL PASS (padding top/bottom 6.1–6.3%, L/R margins equal on 180/192/512; ICO 48/32/16; corners #0d0d0d).
  - manual visual: icon-512 shows full logo incl. "Angelika Malon" text, light on dark, unclipped; 32/16 ICO upscaled = recognisable but faint.
  - AC7: `npm run lint` exit 0; `npm run build` with default .env fails before our code (missing gitignored `src/assets_external`, env issue) -> rerun `ASSETS_SOURCE=internal npm run build` exit 0; dist favicon.svg/ico/apple-touch/icon-192/512 byte-identical to public/; dist/index.html icon links intact.
  - fresh-context subagent review of diff vs ACs/plan: no findings.
- Not verified: real browser tab rendering (AC1/AC5 checked via SVG structure + sharp render, not in a live browser); `git fetch origin` failed (no access) -> base = local origin/master ref.
- Follow-ups: thicker/simplified small-size (16–32 px) icon variant; generate favicon.svg from logo.svg in make-icons.mjs; favicon cache may show old "A" after deploy.
- PR: not created.
