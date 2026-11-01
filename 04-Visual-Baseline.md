# Visual Design Baseline

[03 Brand and Copy](03-Brand-and-Copy) · [Home](Home) · [05 Homepage Narrative](05-Homepage-Narrative)



> Source: official site design white paper v0.3 · Chapter 4 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-4"></a>

<a id="s-4-1"></a>

## 4.1 Standard canvas

The standard desktop design baseline is:

1920 × 1080, 16:9.

The six-stage main storyboard uses this canvas as its initial design reference. 1920 × 1080 is neither a fixed size for the actual web page nor a requirement that every screen maintain a 16:9 picture ratio.

The actual web page adapts continuously to the available size of the viewport and container. Visual composition, brand hierarchy and narrative logic are unified, and complete page and animation versions are not maintained separately for desktop, tablet, phone, foldable or ultrawide screens.

The design goal is to keep visual consistency across screens rather than mechanically shrinking the whole page. Where necessary, local adjustments to whitespace, the visible density of photos, time-scale density and the arrangement of interactive controls are permitted, but the core composition language does not change as a result. For detailed rules, see [Chapter 13](15-Responsive-and-Accessibility#s-13).

<a id="s-4-2"></a>

## 4.2 Brand colors

Current candidate palette:

| Role | Color value |
| --- | --- |
| Canvas · warm paper white | #F8F7F3 |
| Ink · deep graphite | #242B30 |
| Rain Blue · spring-night rain blue | #526B79 |
| Surface · pale white | #FFFEFB |
| Secondary · neutral gray | #59666C |
| Border · light gray line | #DBE1E0 |

The strategy is neutral colors as the main body, with low-saturation mineral blue for local emphasis.

Large background areas do not use a strong brand blue. Photos keep their own rich colors, and no brand filter is forced on them.

The colors of user-defined time labels are independent of the brand palette.

<a id="s-4-3"></a>

## 4.3 Type system

Selected brand display typefaces:

Chinese display: 霞鹜文楷 (LXGW WenKai)

English display: Manrope

Body and functional typefaces:

Chinese body: 思源黑体 (Source Han Sans)

English body: Inter

Code blocks: Cascadia Code

Chinese brand names, slogans and display titles preferentially use 霞鹜文楷; the Pebril English wordmark and English display titles use Manrope.

For the Journal, body text, navigation, technical names and the time scale prioritize reading accuracy.

Brand copy avoids unnecessary mixing of Chinese and English; technical articles keep the original names of terms such as Astro, TypeScript, GSAP and API.

Type roles are managed centrally; actual weights, letter spacing and font-loading strategy are further verified at the prototype stage.

---

[03 Brand and Copy](03-Brand-and-Copy) · [Home](Home) · [05 Homepage Narrative](05-Homepage-Narrative)
