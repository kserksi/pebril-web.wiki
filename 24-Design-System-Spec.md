# Pebril General Design Specification

[23 Sustainability and Community](23-Sustainability-and-Community) · [Home](Home) · [Change Log](Change-Log)



> Number PEB-DES-SYSTEM-001 · v0.1 · 2026-11-01
> Status: **actionable draft**. Most values are taken from the currently shipped site and Journal implementation and can be referenced directly by the parent project (the application interface). Three kinds of content must be read differently, and each is marked in place in the body: **proposal** (semantic colors, filled primary button) — the values stay within this hue family and their contrast has been checked, but owner approval is required; **to be defined** (tables, form validation, notifications, sidebar, dark mode) — the site has no corresponding form, so derivation constraints are given rather than finished artifacts; **implemented** — everything else, which can be copied directly.
> Relationship to the existing documents: [12-Design System](12-Design-System) explains "why it is managed centrally"; this document gives "which values to take and how to use them". [04-Visual Baseline](04-Visual-Baseline) records where the candidate colors and type roles come from; this document is their frozen candidate implementation.

---

## 0. One-Page Quick Reference

| Item | Value |
|---|---|
| Canvas | `#f8f7f3` (warm paper white, not pure white) |
| Body text | `#242b30` (deep graphite, not pure black) |
| Secondary text | `#59666c` |
| Accent | `#526b79` (low-saturation mineral blue) |
| Divider | `#e3e0d8`; strong divider `#cfcbc0` |
| Light wash | `#f1efe8` |
| English display type | Manrope (letter-spacing tightened by around −0.04em) |
| Chinese heading type | 霞鹜文楷 (LXGW WenKai), letter-spacing +0.03–0.13em |
| Body type | System sans-serif stack (starting with `system-ui`, including PingFang SC / Microsoft YaHei / Noto Sans CJK) |
| Reading measure | 40rem (about 640px, about 24–30 Chinese characters per line) |
| Corner radius | 8px (buttons) / 10px (inputs, file selection) / 12px (cards, dialogs) |
| Shadow | Card `0 3px 16px #242b3012`; overlay `0 8px 32px #242b3014` |
| Easing | `cubic-bezier(.2, .75, .2, 1)` (the only one) |
| Durations | 120 (exit) / 180 (entry) / 220 (micro-interaction) / 270 (page transition) / 440 (viewer) / 1500 (brand alternation) |
| Touch target | ≥ 40×40px |
| Focus | `outline: 2px solid #526b79`, offset 4–5px |

In one sentence: **warm paper, graphite, one fine line, a touch of mineral blue; type stays steady, motion stays light, and whitespace outweighs decoration.**

---

## 1. Design Stance

### 1.1 Three Non-Negotiable Principles

1. **Quietly Present** — the interface does not shout. No pure black or pure white, no high-saturation colors, no gradients, no stacked shadows, no bouncing animation. Information is present, but it does not compete with the photographs.
2. **Images Come First** — in any interface, photographs carry more visual weight than containers, borders, controls and text decoration. Decoration gives way; it must not cover the picture.
3. **One System, Adaptive Everywhere** — the same Token and the same set of components are shared by the site, the Journal and the application interface; differences come only from layout and density, never from another color set or another typeface.

### 1.2 How These Three Principles Land (Four Rules)

| Decision | How it lands |
|---|---|
| Single source of truth | Colors, font sizes, spacing, corner radius and motion are defined in one place only (the Token block in Appendix A); components reference role variables only and never copy values |
| Light containers, heavy content | Cards use a 1px fine line + light wash, not heavy shadows; photo containers use a 5px paper-colored border to imitate photographic paper |
| Motion serves understanding | Every motion must be able to answer "what is it explaining"; anything that cannot is removed |
| Maintainability over showmanship | Zero dependencies first; introducing an animation library must be able to state clearly what it buys |

---

## 2. Color

### 2.1 Roles and Values

| Token | Value | Contrast (against canvas) | Use | Can it carry text |
|---|---|---|---|---|
| `--canvas` | `#f8f7f3` | — | Page background, the backing behind cards | No |
| `--wash` | `#f1efe8` | — | Secondary background: blockquotes, inline code backgrounds, selected rows | No (put body color on top) |
| `--ink` | `#242b30` | 13.39:1 | Body text, main headings, icons | Yes (AAA) |
| `--secondary` | `#59666c` | 5.53:1 | Explanatory text, dates, navigation, subheadings | Yes (AA, ≥12px) |
| `--accent` | `#526b79` | 5.24:1 | Links, interactive text, focus outline, progress | Yes (AA) |
| `--ring` | `#bfc4c1` | 1.65:1 | Decorative outlines, inactive ticks, rings | **No**, it cannot carry text or act as the only state indicator |
| `--rule` | `#e3e0d8` | — | Divider lines (1px) | — |
| `--rule-strong` | `#cfcbc0` | — | Input borders, structural lines that must be clearly seen | — |
| `--mist` | `167 182 164` (RGB components) | — | Selection highlight `rgb(var(--mist) / .3)`; use it when transparency is needed | — |

**Rules**

- The canvas is always `--canvas`; never `#fff`. Body text is always `--ink`; never `#000`. These two rules are half of the brand identity.
- Within one screen use only three text colors: `--ink` (primary), `--secondary` (secondary), `--accent` (clickable). Do not introduce a fourth gray.
- Accent color goes only to things that "can be clicked" and "are in progress". Do not decorate keywords in body text with the accent color.
- `--ring` is only for decorative lines; any boundary that must be seen clearly (inputs, selectable cards) uses `--rule-strong`.

### 2.2 Color Proportions (rules of thumb, not hard targets)

Background 85% / text 10% / lines 4% / accent ≤1%. At any moment, shrinking a screenshot of the interface to a thumbnail should still read as a "sheet of light paper", not as a patch of colored interface.

### 2.3 Semantic Colors (proposal, not frozen)

The application interface needs success / warning / error; the site has no such states. The values below are candidates taken within this hue family, all checked for contrast ≥ 4.5:1 (against the canvas), and **must be approved by the owner before they are written into the Tokens**:

| Role | Proposed value | Contrast | Use |
|---|---|---|---|
| `--success` | `#4f6b57` (quiet green) | 5.48:1 | Done, saved, healthy |
| `--warning` | `#8a6136` (ochre) | 5.10:1 | Needs attention but does not block |
| `--danger` | `#8a4a45` (brick red) | 6.23:1 | Delete, failure, unrecoverable |

Usage constraint: semantic colors appear only in icons, status dots, 1px borders and a single line of text; **never as a whole colored background block**. If a base is needed, take an extremely light wash such as `rgb(var(--mist) / .18)`, with the text still in the semantic color itself.

### 2.4 Prohibited

- Gradients (including background gradients, text gradients and glows).
- Pure black `#000` or pure white `#fff` as large-area backgrounds.
- Glassmorphism / frosted-glass cards (the only exception is the blur of the photo viewer's `::backdrop`, which exists to let people focus on one photograph).
- Rainbow-style status palettes; the same semantics changing color across pages.
- Expressing state with color alone (it must be paired with text or a shape).

---

## 3. Type and Typography

### 3.1 Type Roles

| Token | Font stack | Used for |
|---|---|---|
| `--display-en` | `'Manrope', system-ui, sans-serif` | The brand wordmark Pebril, large English headings, eyebrows, numeric dates |
| `--display-zh` | `'Pebril Kai', 'LXGW WenKai', 'KaiTi', 'STKaiti', serif` | Chinese headings, the Chinese brand name 「溪石」 (Creek Stone), image collection names |
| `--sans` (body) | `system-ui, -apple-system, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif` | All body text, UI copy, forms, tables |
| `--mono` (optional) | `ui-monospace, 'SFMono-Regular', 'Cascadia Code', 'Consolas', monospace` | Code, paths, IDs (used by the application interface) |

**Three hard rules**

1. **WenKai is only for headings and the brand**, never for body text, buttons, tables or form labels. It is "a signature with a handwritten feel"; used too much it blurs.
2. **Body text uses the system stack; the Latin body face is not self-hosted.** The gain (cross-platform familiarity, zero loading) outweighs the custom feel; and Chinese fallback glyphs are in any case the most appropriate on Chinese users' systems.
3. **Subset fonts are allowed only for the characters actually needed.** The site cuts WenKai down to 76 characters (12KB) and Manrope to 6 glyphs (14KB); if the parent project uses WenKai for headings, it must build the subset from "the character set of the headings actually used" and rebuild after any heading changes (scripts: `tools/build-kai-font.sh`, `tools/build-brand-kai-font.sh`).

### 3.2 Type Scale

Only the following steps are allowed (the middle value of `clamp()` is the desktop baseline):

| Name | Value | Line height | Letter spacing | Use |
|---|---|---|---|---|
| `--text-2xs` | 10px | 1.5 | `.22em` (English uppercase) / `.08em` | Eyebrows, legal fine print, tick labels |
| `--text-xs` | 12px | 1.7 | `.035em`–`.12em` | Navigation, buttons, dates, supporting notes |
| `--text-sm` | 13px | 1.8 | `.03em` | Tables, secondary body text, form labels |
| `--text-base` | 17px | 1.85–1.95 | `.008em` | Body text (Journal, explanatory prose) |
| `--text-md` | `clamp(13px, 1.2vw, 17px)` | 1.9 | `.08em` | "Explanations with room to breathe", such as album sub-copy |
| `--text-lg` | `clamp(17px, 1.6vw, 21px)` | 1.7 | `.02em` | Lead sentences, card titles |
| `--display-sm` | 21–28px | 1.35 | `-.04em` (English) / `.06em` (Chinese) | Journal brand, closing brand |
| `--display-md` | `clamp(27px, 3.2vw, 42px)` | 1.45 | `.035em` | Section headings (such as the closing main heading) |
| `--display-lg` | `clamp(32px, 4.5vw, 66px)` | 1.5 | `.035em` | Page main headings (at most one per page) |
| `--display-xl` | `clamp(40px, 5vw, 72px)` | 1.25 | `-.045em` (Pebril) / `.13em` (溪石) | Brand wordmark, only on the first screen / brand page |

**Heading mapping for the application interface** (a suggestion for the parent project):

- h1 = `--display-md` (application pages do not need a 66px declaration)
- h2 = `--text-lg` + `--ink`
- h3 = 17px body text in a heavy weight (no font change)
- Card title = `--text-base` + `--ink` (WenKai is not used)
- Data table header = `--text-xs` + `--secondary` + `.06em` uppercase (for Chinese use `.04em`; uppercase is not forced)

### 3.3 Measure and Paragraphs

- The Chinese body reading measure is **40rem**; on mobile `max-width: 23em`. Beyond 32 Chinese characters per line it becomes very hard to read.
- Paragraph spacing `1.1em`–`1.3em`; between paragraphs use **no blank line and no first-line indent** (this is the modern default for Chinese web pages).
- Do not use justification (`text-align: justify`); use the default left alignment + `text-wrap: pretty`.
- Mixed Chinese and Latin: no space is added between numbers or Latin text and Chinese; separation comes naturally from the font's `letter-spacing` and from full-width punctuation; **punctuation uses Chinese full-width forms** (，。：；「」), while inside English abbreviations and version numbers half-width forms are used.
- Numbers: dates use `tabular-nums` monospaced figures; the dot-separated format `2024.06.08` is used only for photograph times.

### 3.4 Punctuation Rules (from the brand copy guidelines)

- Headings, slogans, brand names, short labels: **no sentence-final full stop**.
- Body text, privacy notices, error messages, help text: normal punctuation.
- No exclamation marks; no tone particles such as 「哦」 or 「啦」.

---

## 4. Space, Grid and Responsiveness

### 4.1 Spacing Scale

On a 4px base, only the following are allowed: `4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 56 / 72 / 88`.

Exceptions (historical implementations, retained but not promoted): the 5px photographic-paper border, and `.explore`'s `padding: 12px 24px`. Corner radius is not spacing; see Section 5.

**Relationship rules**

- 8–12px between elements of the same group; 20–24px between groups; 40–72px between sections; 56–88px at the top and bottom of a page.
- Vertical spacing is always greater than horizontal spacing (within the same level), so that the layout "stands up".
- Inside a card: 20px top, 24px left and right, 24px bottom (the bottom slightly exceeds the top, which looks more stable).

### 4.2 Containers and Page Margins

| Context | Width | Page margin |
|---|---|---|
| Reading / form column | `40rem` | `clamp(20px, 5vw, 56px)` |
| Application main content | `78rem` | Same as above |
| Full-width stage (first screen, photo river) | 100% | 0 (elements calculate their own safe edges) |

### 4.3 Breakpoints

| Name | Range | Main changes |
|---|---|---|
| `xs` | < 600px | Single column; navigation compressed to 72px high; page margin pulled in to 20px; where conditions allow, touch targets raised to 44px |
| `sm` | 600–767 | Single column + wider page margins |
| `md` | 768–1023 | Two columns and up; tables are allowed to scroll horizontally instead of compressing |
| `lg` | 1024–1279 | Sidebar appears (240px suggested for the application interface) |
| `xl` | 1280–1724 | The content max-width takes effect |
| `2xl` | ≥ 1725 | Large screens: card size reaches its ceiling (500px) and no longer grows with the viewport |

Prefer expressing fluid behavior once with `clamp()` rather than writing 6 media queries; write breakpoints only for structural changes (column count, sidebar).

### 4.4 Density and Touch

- Any clickable area is **≥ 40×40px** (table rows in the application interface are ≥ 44px high; icon buttons 40×40).
- Inline links and icon buttons may be **visually small; the hit area is filled out with padding**.
- At least 8px between adjacent clickable elements, to avoid mis-taps.

---

## 5. Shape, Borders and Hierarchy

| Element | Corner radius | Border | Shadow / background |
|---|---|---|---|
| Button (primary / secondary) | 8px | 1px `--rule-strong` (secondary button) | Primary: `--ink` background + `--canvas` text; secondary: transparent background + `--ink` text |
| File selection / input | 10px | 1px `--rule-strong` | `--canvas` |
| Card / action entry | 12px | 1px `--rule` | `0 3px 16px #242b3012`, or line only |
| Dialog / overlay | 12px | None | `0 8px 32px #242b3014` |
| Note bar (privacy/inline note) | 12px | 1px `--rule` | `--wash` |

- Only these two shadow levels are used, and they are **never combined with heavy borders**. Lines take priority over shadows.
- No "card inside a card". When grouping is needed, use spacing and a fine line rather than another container layer.
- Dark blocks (`--ink`) are used only for the primary button and the very few emphasis blocks; no more than one or two per screen.

---

## 6. Icons

- Line icons: 1.5px stroke, round caps, 24×24 view box, actual visual sizes 16/20/24.
- When placed beside text, icons are vertically centered with 8px spacing to the text; icon color inherits the text color and is not colored separately (semantic colors excepted).
- Icons get no decorative background (no circular color block behind them).
- Photographs, the Logo and the brand wordmark do not take icons; where the brand wordmark already appears, no Logo is added.
- Delivery format: inline SVG (able to inherit `currentColor`); icon fonts are not used.

**Site icon (favicon)**:

- Transparent background, no rounded tray, no outline, no gradient; the shape is just a letter, and it does not clash with any tab-bar background color.
- The letter is the first character of the brand name, `P` (Manrope), colored with the brand accent `--accent #526b79`, distinct from the body ink color.
- The same glyph is exported four times: `icon.svg` (vector), `favicon.ico` (16/32/48), `icon-180.png` (iOS home screen), `icon-512.png` (sharing and install entry points). The four must share one source; change the glyph and regenerate all of them together.
- Every page declares `rel="icon"` and `rel="apple-touch-icon"`; without the declaration the browser requests `/favicon.ico` and leaves a 404 behind.
- The icon is not a Logo: where the brand wordmark (`Pebril`/`溪石`) already appears in the page, no graphic mark is added; the site icon serves only the tab and external sharing.

---

## 7. Components

> Each component is written as "structure — size — state — keyboard — copy". The values take the live implementation as their baseline and can be copied directly; parts that are proposals are marked in place.

### 7.1 Buttons

**Primary button** (at most one per screen; the site has no filled button, so this form is a new proposal for the parent project, with colors still taken only from the `--ink` / `--canvas` Tokens)

```
Height 40px; horizontal padding 20–24px; radius 8px;
background --ink; text --canvas; type 13px/500; letter-spacing .04em;
hover: background unchanged, opacity .92; active: translateY(1px);
focus-visible: outline 2px --accent, offset 4px;
disabled: background rgb(var(--mist) / .5), text --secondary, receives no pointer events
```

**Secondary / outlined button** (the site's 「选择本地照片」 (choose local photos) and 「清除并恢复示例」 (clear and restore examples) take this form)

```
Height 40px; 1px --rule-strong (or --ring) border; radius 10px; transparent background; text --ink;
hover: background --wash; active: translateY(1px)
```

**Text button / link style**: `--accent` text, no underline, a 1px underline appears on hover (`text-underline-offset: 3px`).

**Icon button**: 40×40, no border, `--wash` background on hover, 20px icon.

**Rules**: no more than 1 primary button per view; button copy is 2–6 characters and starts with a verb (「选择本地照片」, 「保存」 (save), 「重试」 (retry)); never 「点击这里」 (click here).

### 7.2 Links

- Links in body text: `--accent`, underline on hover; no color change when visited (album/document sites do not distinguish visited).
- Whole-card links: the whole block is an `<a>`, the text color inside does not change, and on hover the card gets `translateY(-2px)` plus one step deeper shadow.
- External links: color unchanged, no external-link icon (stay quiet); state in `title`/`aria-label` that the link leaves this site.

### 7.3 Inputs and File Selection

```
Label: above the control, 13px, --secondary, 6px gap to the control
Control: height 40px, radius 10px, 1px --rule-strong, background --canvas, padding 12px,
     font size 15–17px, placeholder --secondary
Focus: border becomes --accent + outline 2px (box-shadow is not used instead)
Error: border --danger, 12px error text below (--danger), plus aria-describedby
Help text: 12px --secondary, 6px gap to the control
```

**File selection** (the main entry point for photo import, a form already verified on the site)

```html
<label class="file-choice">
  <span class="file-choice-label">选择本地照片</span>
  <input type="file" accept="image/jpeg,image/png,image/webp" multiple>
</label>
```

- The control itself is visually hidden but must not be `display:none` (keyboard Tab must be kept); the `label` carries the click.
- Drop zone: replace the dashed line with a 1px `--ring` solid line + `--wash` background; while dragging over, the border becomes `--accent` and nothing else changes.
- Processing: replace 「选择本地照片」 with 「正在读取照片与拍摄日期…」 (reading photos and capture dates…), and never spin an animation for more than 1 second (text plus a 2px progress line is enough).

### 7.4 Cards

- Structure: `image/icon → title → one-line explanation`, stacked vertically; no long blocks of body text.
- Action entry cards (the three entry points in the site's closing section): `aspect-ratio: 1`, `max-width: 420px`, three-column grid, `gap: clamp(12px, 3vw, 24px)`.
- hover: `translateY(-2px)`, 220ms; no scaling, no color inversion.
- When the whole card is clickable, keyboard focus lands on the card and `focus-visible` uses a 2px outline.

### 7.5 List Items (Journal / Image Collections)

- Items are separated by 1px `--rule`; **no cards, no zebra stripes**.
- Meta information sits above the title: date 12px `--secondary` + `tabular-nums`; title 17–21px `--ink`; a one-line summary 15px `--secondary`.
- hover: only the title color shifts slightly (`--ink` → `--accent`, or an underline is added); nothing else moves.

### 7.6 Navigation

- Top navigation is 88px high (72px at ≤600px on mobile), brand on the left, links on the right, font size 12–13px, letter spacing `.035em`, color `--secondary`.
- Current page: the text becomes `--ink`, with no underline and no background.
- Footer: begins with a 1px `--rule`; legal/copyright 10px `--secondary`; links the same color as body text.
- Breadcrumb (for the application interface): 12px `--secondary`, separator `/`, current item `--ink`.

### 7.7 Status Labels

Used to distinguish categories (such as the Journal's 「已实现的功能 / 已确定的原则 / 仍在探索的想法」 — implemented features / confirmed principles / ideas still being explored):

```
12px; --secondary; no leading icon; one space or 8px spacing to the body text;
where strength must be distinguished, only the color may change (--secondary / --accent / --danger); no background is added
```

### 7.8 Dialogs

- Prefer the native `<dialog>` + `showModal()`, which bring focus trapping and Esc with them.
- Panel: corner radius 12px, padding 20px, 1px `--ring` border; width calculated from content (the site viewer uses "`max(220, image width × zoom) + 40px`", capped at `100vw - 32px`), `max-height: calc(100svh - 32px)`.
- Background `::backdrop`: `blur(8px)` + `#242b3066`; transition 440ms `cubic-bezier(.2,.75,.2,1)`; reverse on close, removing the `is-visible` class first and forcing one read of the `::backdrop` computed style to refresh the animation's starting frame.
- Focus: focus the primary action or the title on open; return focus to the triggering element after close.
- Copy: a one-sentence title; at most two lines of explanation; the 「关闭」 (close) button sits in a fixed place on the left or the right, never in both.

### 7.9 Notes, Empty States and Errors

- Empty state: one quiet sentence + one action (「还没有照片。选择本地照片，或稍后查看示例。」 — no photos yet; choose local photos, or look at the samples later).
- Loading: prefer words (「正在准备照片与字体」 — preparing photos and fonts), with a discreet 2px `--accent` progress line; no shimmering skeletons.
- Errors: state what happened + what can be done next; no stack traces, no 「未知错误」 (unknown error).
- Inline note (such as 「仅在当前浏览器读取，不上传、不保存」 — read in the current browser only; nothing is uploaded or saved): `--wash` background, 1px `--rule`, 12px `--secondary`, corner radius 12px.

### 7.10 Cross-Context Photo Component Boundaries

Only rules are defined here, not file names (see [12-Design System](12-Design-System) 10.4):

- **Photo card**: container border 5px `#fffefb` (photographic-paper feel), base color `#e1e3dc`, shadow `0 3px 16px #242b3012`; the image uses `object-fit: cover` and must carry `width/height` and `srcset/sizes`.
- **Collection / album**: the date or title is the first-class citizen; the member count is stated in words (「图片集 3 · 5 张」 — image collection 3 · 5 photos), not with numeric badges.
- **Viewer**: browse all members, left/right keys, Esc to close, original image ratio, loading and error states; the opening start point and the currently selected item share one source.
- **Timeline**: a fixed center needle + a single readout; fast swipes widen the interval; long gaps show a break; snapping to nearby nodes; static alignment under reduced motion.

---

## 8. Motion

### 8.1 Principles

1. Motion explains state; it does not perform. Every displacement should correspond to "where it comes from and where it goes".
2. Slow, but short. The easing is fast at the start and extremely slow at the end (`cubic-bezier(.2, .75, .2, 1)`), which reads as "setting something down gently".
3. Everything is reversible. Scrolling, opening and switching must all be able to return by the same path, and the return leaves no ghost trail.
4. When the user says stop, it stops. Under `prefers-reduced-motion: reduce`, animation durations go to zero, positions jump straight to their final state, and only opacity changes remain (or none at all).

### 8.2 Duration Scale

| Token | Value | Use |
|---|---|---|
| `--dur-instant` | 120ms | Exit, hover fade-out |
| `--dur-quick` | 180ms | Entry, a note appearing |
| `--dur-base` | 220ms | Card hover, button press, link feedback |
| `--dur-view` | 270ms | Total cross-page transition |
| `--dur-panel` | 440ms | Dialog/viewer open and close |
| `--dur-brand` | 1500ms | Brand wordmark alternation (Pebril ↔ 溪石) |

### 8.3 Displacement and Opacity

- Entry displacement ≤ 6px, exit ≤ 3px, with the direction matching the origin (coming from below, entering upwards).
- Scaling is used only for the echo between the photo envelope and the viewer, in the range 0.75–1; interface controls are never scaled.
- Opacity transitions are used for "changing page / changing state", not for "hover".
- No bounce (bounce/elastic), no rotation (except the ±8° tilt of the photographs themselves), no looping flicker (breathing is allowed a very slow ±1.2% amplitude).

### 8.4 Cross-Page Transitions (implemented, directly reusable)

- Use native View Transitions: the old document's `<style>@view-transition { navigation: auto }</style>` must be **inlined before the first frame** (putting it in external CSS means it is skipped in fast-path navigation); the CSP allows it with the `<style>` hash.
- Exit 120ms (`1 → 0`, `translateY(-3px)`), a 90ms beat on bare paper, entry 180ms (`0 → 1`, `translateY(6px) → 0`); 270ms in total.
- Across documents, give `view-transition-name` only to genuinely shared elements (such as the Journal brand wordmark); unpaired snapshots must be suppressed explicitly:

```css
::view-transition-group(journal-brand),
::view-transition-old(journal-brand) { animation: none !important; opacity: 0; }
```

- The arriving document decides the animation; to use a different rhythm when "entering the homepage", write the rule in the homepage.

### 8.5 Performance Baseline

- Only `transform` and `opacity` are animated; never `width/height/top/left` (which cause reflow).
- Continuous animation (slight photo movement, breathing) is driven by a single `requestAnimationFrame`, written once per frame.
- Images are decoded before entering; an undecoded image must not take part in layout calculation (otherwise first-frame geometry is empty and `NaN` is computed).
- Long lists / large images must be lazily loaded: `loading="lazy"` + `decoding="async"`, with `fetchpriority="high"` for the first-screen main image, plus `srcset/sizes`.
- JS budget added per page: first-screen critical scripts ≤ 100KB (uncompressed); third-party scripts are not allowed by default (fonts are self-hosted too).

---

## 9. Accessibility

- Body text contrast ≥ 4.5:1, large text ≥ 3:1; decorative lines have no contrast requirement but must not carry information.
- Focus must be visible: `outline: 2px solid var(--accent); outline-offset: 4px`; `outline: none` is not allowed.
- Keyboard reachable: every interactive element can be Tabbed to and activated with Enter/Space; focus cycles inside dialogs, Esc closes them, and focus returns to the trigger afterwards.
- Semantics: one `h1` per page; lists use `ul/li`; navigation uses `nav` + `aria-label`; images must have `alt` (decorative images `alt=""`).
- State announcements: dynamic copy (loading progress, copy succeeded) uses `aria-live="polite"` and does not interrupt the current reading.
- Touch: targets ≥ 40×40px; no function that can only be discovered by hovering.
- Reduced motion: inside `@media (prefers-reduced-motion: reduce)`, turn off all displacement/looping animation and keep the final state.
- Language: `<html lang>` must be correct; on pages mixing Chinese and English, mark fragments with the `lang` attribute.

---

## 10. Copy

### 10.1 Tone

Quiet, specific, non-committal. Use "what it does" instead of "how good it is"; use short sentences instead of parallel constructions; words such as 「极致」 (ultimate), 「颠覆」 (disruptive) or 「一站式」 (one-stop) never appear.

### 10.2 Terminology (authoritative for Chinese)

| Concept | Use | Do not use |
|---|---|---|
| A set of images | 图片集 *(photo collection)* | 相册集, 图库, album |
| Browsing by time | 时间漫游 *(time roaming)* | 时间轴探索 (as a scene name the two are interchangeable; in body text 「时间漫游」 is used consistently) |
| Journal | 手记 *(Journal)* | 博客 *(blog)*, 文章列表 *(article list)* |
| Local preview | 本地照片 *(local photos)* | 上传预览 *(upload preview)* |
| Unknown date | 时间未知 *(time unknown)* | 无日期 *(no date)*, 日期缺失 *(date missing)* |
| Loading | 正在准备照片与字体 *(preparing photos and fonts)* | Loading… |
| Action | 选择本地照片, 清除并恢复示例 *(choose local photos, clear and restore examples)* | 上传, 导入 *(upload, import; in the local preview context)* |

### 10.3 Punctuation and Capitalization

- Chinese uses full-width punctuation; the English product name `Pebril` is capitalized and takes no article; 「溪石」 appears only in Chinese contexts.
- Headings, slogans and short labels take no full stop; body text is punctuated normally.
- No space between numerals and units (`5 张`, `25 张` keep one space; this is Chinese typesetting convention).
- Dates: photograph times use `2024.06.08`; interface dates use `2026-11-01`.

### 10.4 Status and Error Copy Templates

| Scenario | Template | Example |
|---|---|---|
| Loading | 正在 *(in progress)* + action | 正在准备照片与字体 |
| Empty | fact + one action that can be taken | 还没有照片。选择本地照片，或稍后查看示例。 |
| Failure | what happened + what to do | 这张照片暂时无法显示，请切换查看其他照片 |
| Success | one sentence in the past tense | 已加入 5 张本地照片 |
| Privacy | boundary + what is not done | 仅在当前浏览器读取，不上传、不保存 |

---

## 11. Extension Rules for the Parent Project's Application Interface

### 11.1 Forms the Site Does Not Have and the Application Needs

The forms below are **not yet designed**; do not invent them by feel. Handle them in order: ① first add a section of specification to this document (visuals and code included); ② owner approval; ③ then implement.

| Form | Derivation principles (follow these constraints when writing the spec) |
|---|---|
| Data tables | Row height 44px; header 12px `--secondary`; 1px `--rule` between rows; no zebra stripes, no vertical lines; numbers right-aligned + `tabular-nums`; the action column sits on the right and appears only on hover (it must also appear on keyboard focus) |
| Form validation | 12px error text below the control, `--danger`, paired with `aria-describedby`; do not double-emphasize inside the control with a red border and an exclamation icon — choose one |
| Notification/Toast | Bottom left, `--wash` background + 1px `--rule`, corner radius 12px, auto-dismiss after 3–5s, dismissible, `aria-live="polite"` |
| Sidebar | 240px, 1px `--rule` on the right, background `--canvas`; the current item uses a `--wash` background + `--ink` text |
| Loading skeleton | No shimmering skeletons; use a 2px progress line or one line of text |
| Dark mode | **Not designed; not implemented for now.** If it must be done: change the canvas to `#1b1e20`, body text to `#ecebe5`, take the accent one step lighter in the same mineral blue, and re-check contrast; WenKai looks thin on a dark background and needs one step lighter |

### 11.2 Suggested Structure

```
styles/
  tokens.css        # Appendix A: colors, fonts, spacing, durations (the only authority)
  base.css          # reset, body, headings, links, focus, selection
  components/
    button.css
    field.css       # inputs, file selection, errors
    card.css
    dialog.css
    table.css
  pages/            # layout only; no new values
```

Rule: any color value, font size or corner radius appearing in `pages/` counts as a violation; only Tokens and components may be referenced.

### 11.3 Pre-Delivery Self-Check

- [ ] Colors come only from Tokens; no new hexadecimal values (a temporary color must first go into the Tokens with its purpose stated)
- [ ] Only four typefaces are used: Manrope (brand/English large headings), WenKai (Chinese headings), system sans-serif (body), monospace (code)
- [ ] Touch targets ≥ 40px; the keyboard can complete the main flow; focus styles have not been removed
- [ ] No displacement animation under reduced motion
- [ ] Every image has `srcset/sizes`, `width/height`, `alt`
- [ ] Chinese copy follows the terminology and punctuation rules in Section 10
- [ ] Empty/loading/error states all have copy, and there is no 「未知错误」
- [ ] Contrast re-checked: body text ≥ 4.5:1

---

## Appendix A: Tokens You Can Copy Directly

```css
:root {
  color-scheme: light;

  /* 颜色 */
  --canvas: #f8f7f3;
  --wash: #f1efe8;
  --ink: #242b30;
  --secondary: #59666c;
  --accent: #526b79;
  --ring: #bfc4c1;
  --rule: #e3e0d8;
  --rule-strong: #cfcbc0;
  --mist: 167 182 164;

  /* 语义色（提案，需批准） */
  --success: #4f6b57;
  --warning: #8a6136;
  --danger: #8a4a45;

  /* 字体 */
  --display-en: 'Manrope', system-ui, sans-serif;
  --display-zh: 'Pebril Kai', 'LXGW WenKai', 'KaiTi', 'STKaiti', serif;
  --sans: system-ui, -apple-system, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB',
          'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif;
  --mono: ui-monospace, 'SFMono-Regular', 'Cascadia Code', 'Consolas', monospace;

  /* 字号 */
  --text-2xs: 10px;
  --text-xs: 12px;
  --text-sm: 13px;
  --text-base: 17px;
  --text-md: clamp(13px, 1.2vw, 17px);
  --text-lg: clamp(17px, 1.6vw, 21px);
  --display-sm: 21px;
  --display-md: clamp(27px, 3.2vw, 42px);
  --display-lg: clamp(32px, 4.5vw, 66px);
  --display-xl: clamp(40px, 5vw, 72px);

  /* 间距 */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px; --space-8: 32px; --space-10: 40px;
  --space-14: 56px; --space-18: 72px; --space-22: 88px;

  /* 形状 */
  --radius-sm: 8px;
  --radius-md: 10px;
  --radius-lg: 12px;
  --shadow-card: 0 3px 16px #242b3012;
  --shadow-overlay: 0 8px 32px #242b3014;

  /* 动效 */
  --ease-quiet: cubic-bezier(.2, .75, .2, 1);
  --dur-instant: 120ms;
  --dur-quick: 180ms;
  --dur-base: 220ms;
  --dur-view: 270ms;
  --dur-panel: 440ms;
  --dur-brand: 1500ms;

  /* 版面 */
  --measure: 40rem;
  --shell: 78rem;
  --gutter: clamp(20px, 5vw, 56px);
}
```

## Appendix B: Base Style Snippet

```css
*, *::before, *::after { box-sizing: border-box; }

html { background: var(--canvas); -webkit-text-size-adjust: 100%; }

body {
  margin: 0;
  color: var(--ink);
  background: var(--canvas);
  font-family: var(--sans);
  font-size: var(--text-base);
  line-height: 1.85;
  letter-spacing: .008em;
  font-synthesis: none;
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}

h1, h2 { font-family: var(--display-zh); font-weight: 400; letter-spacing: .035em; text-wrap: balance; }
h1 { font-size: var(--display-md); line-height: 1.45; }
h2 { font-size: var(--text-lg); line-height: 1.6; }
p { margin: 0 0 1.15em; text-wrap: pretty; }
p:last-child { margin-bottom: 0; }

a { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; text-underline-offset: 3px; }

:focus-visible { outline: 2px solid var(--accent); outline-offset: 4px; border-radius: 2px; }
::selection { background: rgb(var(--mist) / .3); }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
}
```

## Appendix C: Change Process

1. **Adding a Token**: first state which problem it solves that no existing Token can; write it into Appendix A and add contrast/size notes.
2. **Changing an existing value**: it affects every reference, so "before and after screenshots" and the list of affected pages must be provided at the same time.
3. **Adding a component**: first write the spec in Section 7 of this document (structure/size/state/keyboard/copy), then implement it.
4. **Freezing and versions**: this document is currently v0.1, an actionable draft; the site visuals, the WenKai subset and the semantic colors may be raised to v1.0 once the owner approves.

---

[23 Sustainability and Community](23-Sustainability-and-Community) · [Home](Home) · [Change Log](Change-Log)
