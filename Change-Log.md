# Change Log

[24 Design System Spec](24-Design-System-Spec) · [Home](Home) · [Source Map](Source-Map)



## 2026-11-01 · Site icon, 404 page and repository conventions

- The site has its own icon: a letter P in the brand accent colour `#526b79` on a transparent ground, with the glyph taken from Manrope (`assets/icon.svg`, 1.6KB), exported as `favicon.ico` (16/32/48), `assets/icon-180.png` and `assets/icon-512.png`. All three pages (home, journal, 404) declare `icon`/`apple-touch-icon`; no rounded colour tile or outlined tray was made, to avoid becoming a coloured square in the browser tab.
- Added `404.html` and `src/not-found.css`: no script, its own CSP, `robots noindex`; an eyebrow `404`, the title 「这一页不在河里」(this page is not in the river), one English echo sentence, and two ways out (return to the home page / take a look at the journal). The layout keeps the site's paper, ink, WenKai and 32rem reading column; the entrance is a single 420ms fade-in, and under reduced motion the page is presented directly.
- The brand WenKai subset now also collects the 404 page copy (200 → 217 characters / 49,204B); otherwise 「这一页不在河里」 would fall back to the system Kai typeface.
- The repository was completed with the reusable constraints of the product repository: `CONTRIBUTING.md`, `SECURITY.md`, `.gitattributes`, issue/PR templates, `.github/workflows/site.yml` (static checks + journal build with no diff + four pure suites); commits use English conventional prefixes, `dev` for development and `main` as the baseline.
- Added `scripts/check-site.py` (standard library only): checks local references, external links, CSP hashes of inline styles, sitemap and canonical agreement, robots/llms pointers, and icon files; it does not depend on a browser and can run in CI and locally at any time.
- Added `qa/tests/not-found.browser.test.mjs`: asserts the copy, the fonts, `noindex`, the availability of all three icon assets, no external links and no console errors, and actually clicks 「回到首页」(back to home page) once.

## 2026-11-01 · Standalone repository

The site, journal, docs and QA/tool chain moved into a standalone repository (previously `pebril-web/` in the product repository, with its tests in that repository's `qa/`).

- New layout: site files together with `journal-src/` at the repository root; `qa/` holds tests, probes and screenshot artefacts; `tools/` holds the Hugo binary, WenKai fonts, asset scripts and the venv (dependencies and binaries are not committed).
- Paths updated with the layout: `tools/bin/hugo --source journal-src --cleanDestinationDir`, `tools/build-brand-kai-font.sh`, `tools/build-kai-font.sh`, `tools/resize-photos.py`; tests are all started from the repository root, and Playwright uses `qa/node_modules`.
- Assets and sizes unchanged: brand WenKai 45,492B (200 characters), journal WenKai 11,936B (76 characters), photos 25 originals 6.19MB + 50 variants 2.44MB; pages still make no third-party requests.
- The design specification is authoritative in the wiki page [24-Design-System-Spec](24-Design-System-Spec); this change only revises how paths are stated, without changing any value.

## 2026-11-01 · General Design Specification (for the parent project front end)

- Added [24. General Design Specification](24-Design-System-Spec), gathering the values already stable in the official site and the journal into a specification executable outside this site: colour and contrast, typeface roles and type scale, spacing and breakpoints, corner radius and elevation, component specifications (button, input, card, entry, navigation, dialog, empty/loading/error), motion parameters and cross-page transitions, accessibility, and copy tone and vocabulary.
- All values are taken from the current implementation; no new visual language was invented. Forms unique to application interfaces (tables, form validation, notifications, sidebars, dark mode) are marked 「待定义」(to be defined), with derivation constraints supplied, so that nothing is improvised on the spot where no specification exists.
- Appendix A is a directly copyable `tokens.css` (colour, typeface, font size, spacing, corner radius, shadow, duration, layout); Appendix B is a base-style fragment; both were verified in Chromium to parse and to compute the correct values.
- The semantic colours (success `#4f6b57`, warning `#8a6136`, danger `#8a4a45`) are proposals, all with contrast ≥ 4.5:1, marked to be written into the tokens only after owner approval.

## 2026-11-01 · Returning to the home page is still the same sheet of paper

- 「返回官网」(back to the official site) now has the same speed and shape as navigation inside the journal: the home page also opts into the cross-document view transition — the old page settles in 120ms, and the new page fades in over 180ms after 90ms; both directions, journal → site and site → journal, are a single breath rather than a hard cut.
- The home page's transition rules are written in an inline `<style>` rather than in `src/styles.css`. A cross-document transition only recognises an `@view-transition` that already exists at first style parse; an external stylesheet occasionally arrives a frame late on a fast network, which silently skips the transition (measured at roughly one in five). The inline version is allowed through a CSP hash (`style-src 'self' 'sha256-…'`), and `index.html` carries a comment: changing these bytes requires recomputing the hash in step.
- The journal brand wordmark carries `view-transition-name: journal-brand`; when returning to the home page there is no corresponding element, so the home page CSS sets that orphaned snapshot to `opacity: 0`, avoiding the small 「Pebril 手记」(Pebril Journal) being stacked over the prelude.
- The motion of the brand and the prelude themselves is entirely unchanged: the transition covers only the instant of navigation, and after landing the Prelude still runs its original loading, ripple and convergence sequence.
- Regression: `qa/tests/journal-transition.browser.test.mjs` gained a second case that really clicks 「返回官网」, asserting that `pagereveal` carries the transition, that the animation names are `site-arrive`/`site-leave`, that the inline rules pass CSP, and that nothing plays under reduced motion; it also verifies that the prelude starts as usual after landing and that the first-screen prompt is still a `<p>`.

## 2026-11-01 · The first-screen prompt becomes a quiet read, and journal pages get a breath

- The 「向下，慢慢展开 ↓」(scroll, slowly unfold) prompt at the bottom of the first screen is no longer a button: in `index.html` it changed from `<button class="explore">` to `<p class="explore">`, `pointer-events` and `cursor: pointer` were removed, and the two listeners in `src/prelude.mjs` — "click to scroll to the album" and "disturb the ripple on focus" — were deleted. The prompt still floats gently in place, but clicking it only drops one ring of ripples on the paper and never scrolls on your behalf; keyboard users can press PageDown when they need to pass through the prelude.
- Journal page-to-page navigation now uses a pure-CSS cross-document view transition (`@view-transition { navigation: auto; }`): the leaving page settles in 160ms with a 4px upward shift, and the new page fades in over 180ms from 10px below after 170ms (the two page snapshots do not overlap, so text does not ghost), with the site's `cubic-bezier(.2, .75, .2, 1)` easing; the 「Pebril」 brand wordmark stays continuous across index, article and the Chinese/English editions through `view-transition-name: journal-brand`. Under `prefers-reduced-motion: reduce` the transition does not play. The journal remains a zero-script page.
- Tests updated with the contract: `qa/tests/browser.test.mjs` and `motion.browser.test.mjs` now assert the prompt's `tagName`, `pointer-events`, `cursor` and that "clicking it does not scroll", while page turning switched to the keyboard PageDown or direct scrolling; a new `qa/tests/journal-transition.browser.test.mjs` proves the transition really happens using `pagereveal` and the animation name `journal-arrive`, and separately verifies the reduced-motion path.
- Full serial re-run: all 55 items pass.

## 2026-11-01 · Journal back-links and language switching

- Fixed 「Pebril 手记」(Pebril Journal) in the journal header and 「全部手记」(all notes) at the foot of articles: the links were originally generated with `{{ "/" | relLangURL }}`, which under Chinese (the default language) became the site home page `/`, and on English pages became `/en/` (a 404 under a static server). After switching to `.Site.Home.RelPermalink`, they point to `/journal/` and `/journal/en/` respectively.
- The language switch itself is generated from the translated page's `RelPermalink` and has always behaved correctly (`/journal/` ↔ `/journal/en/`, and switching inside an article keeps the article); this change brings the three paths — brand, language switch and all notes — into the regression tests together, so that `relLangURL`-style code cannot again lead them out of the `/journal` prefix.
- Added `qa/tests/journal-links.browser.test.mjs` (real clicks), covering the Chinese and English indexes and articles: the brand returns to the journal index in the current language, the language switch stays within `/journal`, 「全部手记」 in an article returns to the index, and switching language inside an article stays on the same article; it also asserts that the only thing allowed to leave `/journal` is 「返回官网」.

## 2026-11-01 · Tests and performance monitoring moved out of the site directory

- `pebril-web/` now holds only the site itself; tests, performance probes, screenshot artefacts and the browser tool chain moved to `qa/` at the repository root (`qa/tests`, `qa/probes`, `qa/artifacts`, `qa/node_modules`, `qa/browsers`, `qa/libs`), with how to run them written clearly in `qa/README.md`. The site directory no longer mixes in tests, probes and the browser tool chain.
- Suite imports and paths were adjusted together with this: Playwright uses bare imports from `qa/node_modules`, site modules are referenced as `../../src/…`, and screenshots are written to `qa/artifacts/`; the preview address is still `http://127.0.0.1:4173`.
- Also cleared the 26MB of duplicated screenshots written earlier under `pebril-web/pebril-web/.qa/`, and deleted the now-empty `pebril-web/tests/` and `pebril-web/.qa/`.
- Full re-run (serial): all 53 items pass; the performance capture and journal audit scripts output the same results from the new location as before the move (first screen about 311KB / 23 requests).

## 2026-11-01 · Lighter assets and stricter boundaries

- Images: two new WebP variants at 480w/960w (`assets/photos/480|960/`); the four first-screen photos, together with gathering and the viewer, all moved to `srcset`+`sizes`, so phones no longer download 1920px originals. Cards added during gathering now use native lazy loading (`loading="lazy"`), and the 7-second decode gate for images not yet in the viewport was removed.
- Fonts: Manrope and 霞鹜文楷 (LXGW WenKai) are now self-hosted. Manrope uses only the latin subset (14KB); WenKai was rebuilt from the full 1.522 version as a 200-character brand subset (45KB, previously 7 shards totalling 284KB), by `tools/build-brand-kai-font.sh`. The masthead no longer requests Google Fonts, and pages have no third-party requests.
- Security: a CSP (`default-src 'self'`, `script-src 'self'`, `img-src 'self' blob: data:`, `style-src 'self'`) and `strict-origin-when-cross-origin` were added to the document head; the inline boot script moved to `src/boot.mjs`, the inline positioning styles of the four river-surface photos moved to `styles.css`, and the inline `onerror` handler became a capturing listener in `boot.mjs`. Journal pages have a stricter CSP (`script-src 'none'`).
- The Journal became part of the site: the Hugo source is in `journal-src/` and the output in `journal/`; the root sitemap lists the journal and its articles with `hreflang`, `llms.txt` gained entries, and the "no journal" assertion in `qa/tests/seo.browser.test.mjs` was updated accordingly.
- The first journal entry was rewritten in prose (Chinese authoritative, English parallel), with fewer terms, keeping the distinction between 「意图 / 已定 / 已做成」(intent / decided / done).
- Measured (Chromium headless, local 4173): the first screen went from 1843KB to **310KB** (requests 27 → 23), and scrolling the whole story from 6880KB to about **700KB** (same probe script `qa/probes/perf-probe.mjs`).
- Three details corrected along the way: the river surface's four slots' `--x/--y/--angle` are now rewritten by script from `RIVER_POSES` (the fifth slot cloned in wide viewports no longer loses its variables); replacing a sample with a local photo now uses a new `<img>`, avoiding the old `srcset` pixel density making the local image's intrinsic size come out too small; the viewer's first frame uses a centred frame box as a stand-in while the image is not yet decoded, so it no longer produces a `NaN` transform.

## 2026-11-01 · X account correction

- The X entry on the closing screen and the `twitter:site` card metadata were unified to `@pebril_dev` (previously `@pebril`), with the public `llms.txt` project-updates link and the footer record synchronised.
- Only the target address and handle were changed; icons, copy, layout and motion were not, and the local preview and test assertions were made consistent with them.

## 2026-10-25 · Search and agent discoverability

- Added descriptive localized head metadata, canonical URL, Open Graph/X sharing metadata, a first-party PNG and minimal site-name structured data.
- Corrected fallback language and main/footer semantics while preserving the animation hierarchy and resource-failure fallback.
- Added an open crawl policy, homepage-only sitemap, public llms.txt overview and the requested llm.txt entry. Excluded unpublished Journal content and private documentation from discovery lists.
- Recorded deployment-only acceptance, private-file exclusion and the distinction between local checks, indexing and field performance in the existing SEO topic.

## 2026-10-25 · Visible-first gathering and one ruler readout

- Fixed the missing cue motion at visible near-complete Prelude positions by using the cue's visible interval rather than an exact progress value.
- Promoted currently visible photos into their real collections' preview order and used the central visible member to select the initial ruler date. Preserved original nodes, source membership and full-viewer coverage.
- Matched the opened collection's first image to its current preview leader. Kept ordering stable through held/reversed gathering.
- Removed duplicate lower node/month text, keeping one fixed-needle date readout plus accurate tick geometry and gap-compression marks.

## 2026-10-25 · Caption emergence and independent photo feedback

- Added independent elastic date/count captions that emerge from behind forming stacks and fade at their settled position; kept the motion reversible and reduced-motion aware.
- Added the local-photo region's late entry and retained its shared text exit. Added restrained project-action hover/focus/press feedback.
- Changed closure disturbance/timing from shared collection state to individual cards, so one activation does not perturb peers from the same collection.
- Corrected cumulative native-pixel rounding in the anchored date scale. Grouped current motion captures under .qa/motion/ and consolidated superseded task logs into the existing handoff evidence.

## 2026-10-25 · Coordinated viewer and cue motion

- Floated cue content within stable hit areas; made album continuation passive and preserved the separate Prelude action above the album layer.
- Kept the local-photo panel visible through the shared timeline text fade, while releasing input when the scene becomes inert. Visually removed ripple narration from the compact footer.
- Coordinated the full viewer panel/image opening with background blur, added directional photo changes with elastic resizing, and animated Close/Escape back toward the collection while removing blur.
- Replaced default black pointer/tap/focus frames with the existing keyboard accent and restrained text selection; kept reduced-motion alternatives and immediate cleanup of pending views/scroll locks.

## 2026-10-25 · Elastic viewer and adaptive date ruler

- Changed the opened-photo panel to a responsive content envelope, date-only title and accessible inline icon controls, with a restrained native opening from its real collection photo and a reduced-motion alternative.
- Aligned photo leaders, collection nodes, minor/calendar marks and the needle readout through one calendar mapping. Contracted long empty gaps with visible break marks, preserving date order and source data.
- Implemented the owner-clarified direction: faster horizontal sliding narrows the visible date range for detail, anchored beneath the fixed needle; slower input broadens it. Kept bounded attraction and keyboard/touch exploration.
- Removed the two visible example/status badges. Rounded the local-photo actions and moved browser-only privacy prose into a hover/focus tooltip with a native-input description.

## 2026-10-25 · Collection viewing and visible closure interaction

- Added a native, single-image modal viewer for complete collection membership, including photos beyond the five-card preview. Supports previous/next, keyboard arrows, Close/Escape, focus return, loading/failure messages and original aspect ratios, without upload or persistence.
- Corrected the settled photograph hit layer so clicking the actual photo reaches its collection control, while dragging still moves the ruler.
- Made upper-river flow and local photo/wave responses available throughout the final visible/usable footer interval rather than requiring the exact scroll endpoint; reverse scrolling restores deterministic transition geometry.

## 2026-10-25 · Timeline attraction and incremental local photos

- Added gentle, bounded alignment to nearby collection nodes when horizontal input settles. Free panning, new-input interruption and static reduced-motion alignment remain available.
- Each valid local selection now replaces one remaining sample, preserving untouched sample nodes and earlier local selections. Extra photos append after the samples are exhausted; no 25-file cap is imposed.
- Mixed-source collections distinguish fictional sample dates from real/unknown local capture dates. Reset and page exit release all accumulated temporary preview URLs; no upload or persistent storage was added.

## 2026-10-25 · Project icons and display punctuation

- Added only the three inline Journal/GitHub/X SVG icons and removed external-arrow text from the project entries; preserved labels, destinations and the original MIT notice. No runtime icon dependency or request was added.
- Removed terminal periods from headings, slogans and short display copy; full privacy/error explanations retain prose punctuation.

## 2026-10-25 · Narrative/interaction correction after full specification review

- Read the complete active Wiki and distinguish normative design, implementation records and later owner changes. Prior exact-checkpoint test results did not establish ordinary-scroll usability or visual acceptance.
- Reproduced the disabled timeline and photo-picker at normal near-settlement positions. Added a stable exploration interval, pixel-tolerant endpoints/readiness and controls that appear only when usable.
- Raised the full river to the upper scene; all visible and deferred collection members descend from that shared region. The third scene restores independent upper river-style photos using the original shared motion helpers, following the latest owner feedback.
- Raised local-photo selection, removed the duplicate discovery link, and changed privacy to a native floating text popover. No new dependency, backend photo operation or publication.

## 2026-10-25 · Seven-comment visual correction

- Raised the collection/tuner composition with measured heading/card clearance, and removed independent navigation arrows. The ruler itself supports mouse/touch dragging and keyboard tuning.
- Moved sparse loose residual groups directly above the low-amplitude wave divider; density adapts to available width and the tuned collection without changing source membership.
- Changed project entries to rounded squares, removed back-to-top, and compacted the legal/privacy band. Privacy disclosure remains accessible without expanding that band.
- Kept accepted Prelude/mist parameters, one-height reversible closure, graded local waves and browser-only photo-source handling.

## 2026-10-25 · Complete three-scene local prototype correction

- Fixed river motion through full reveal; gathering remains scroll-driven, pausable and reversible.
- Replaced the sparse timeline with a movable tuning ruler, fixed center needle, real calendar mapping, mouse/touch/keyboard exploration and weaker rear stack members. Removed the fixed header from scene two.
- Added browser-only image selection/drop, original-ratio sizing, local EXIF capture-day reading, explicit unknown-date grouping, reset and object-URL release. Kept all 25 supplied samples and labeled fictional dates distinct from user metadata.
- Added the confirmed one-screen dissolution, quiet residual groups, localized graded wave feedback and complete third-scene footer. Project actions moved to closure; Journal is link-only by owner choice.
- Added first-paint/fallback safeguards. All work remains local; production visual approval, broader browser/device checks, independent time-label filtering and Journal content remain separate work.

## Gathering and horizontal timeline prototype

- Implemented the owner-confirmed half-screen full reveal, three-screen gathering, leader-first 20% projected guide overlap, sequential followers, ±3° fan and 75% target scale with responsive height limits.
- Kept the Prelude progress independent in one shared sticky canvas; added source-node reuse, deferred remaining members, reversible scene geometry and static reduced-motion exploration.
- Added a horizontal date-proportional timeline with example-time labels, counts, keyboard/touch selection and browsing, and focus-only helper lines. Source dates and image bytes remain unchanged.
- Footer storytelling, time-label filtering and local-photo input remain outside this prototype iteration. Visual approval and non-Chromium/physical-device checks remain pending.

## 2026-10-24 · Owner-authorized fictional demo chronology

- The owner permitted invented random example times and confirmed five collections of five sample photos.
- Persisted five chronological demoTime values and fixed sample membership in one shared data module. Original image/provenance files remain unchanged. Fictional dates are not capture metadata and must be labeled as examples when rendered.
- Gathering/timeline visuals and pending motion parameters remain separate work; real/local-user photo rules remain binding.

## 2026-10-24 · Dominant exposure layer

- The owner chose the 50% exposure layer as the dominant layer, with 25% and 15% accents.
- The prototype keeps one slot for each accent and uses remaining slots for the dominant layer. Positions account for actual displayed image size and the full bob/sway envelope rather than fixed river-height percentages.

## 2026-10-24 · Local rotating sample pool

- The owner supplied 25 WebP samples and confirmed a rotating pool with bounded visible slots and offscreen replacement.
- Replaced remote sample-image requests with standalone local assets, preserving original bytes and provenance. Initial slots gate entry; only one upcoming replacement is prefetched. Responsive slot count follows the existing maximum-gap constraint.
- Photo dates, collection membership and complete exposure-layer acceptance remain pending.

## 2026-10-24 · Confirmed photo-river main motion

- The owner confirmed right-to-left flow and one viewport-width of travel per 60 seconds. Recorded these settings in the first-screen photo-layout topic.
- The owner subsequently confirmed ±2% vertical motion, ±0.6° additional rotation and 8–12-second complete cycles as prototype settings; this does not approve the complete six-phase experience.

## 2026-10-23 · Wiki first established

- Using official-site white paper v0.3 as the baseline, split seventeen chapters into nineteen official-site topic pages; the longer scroll narrative was split out further into Spring Rain Gathering and Willow and Stream.
- Kept the product design philosophy in its English original across four themes, making the boundary between the vision and the current delivery scope explicit.
- Added a home page, chapter navigation, cross-page references, source mapping and maintenance rules.
- Retained original snapshots of the two user-specified sources; the early consolidated draft was archived, and its original path became a Wiki entry point.
- Filled in content missing from the old consolidated draft, including body and functional typefaces, candidate colour values, photo exposure and the envelope, real-time-data rules, the local photo demo, Journal and SEO.
- This was a documentation-organisation change; the original white paper's design status was not adjusted, and no product or prototype acceptance was performed.

---

[24 Design System Spec](24-Design-System-Spec) · [Home](Home) · [Source Map](Source-Map)
