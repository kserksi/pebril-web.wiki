# Performance, Responsiveness and Accessibility

[Wiki home](Home) · [Previous page](14-SEO) · [Next page](16-Footer)

> Source: official site design white paper v0.3 · Chapter 13 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-13"></a>

<a id="s-13-1"></a>

## 13.1 Responsive by Composition — composition-adaptive (v0.3)

Adopt a strategy of one design, one scroll narrative, continuously adaptive composition, and local treatment only where genuinely needed.

The homepage keeps its central axis, brand hierarchy, generous whitespace, the half-hidden photo river at the bottom, and the six-stage Memory in Motion narrative. It is not rebuilt as different brand pages on the grounds of screen width, nor is the complete 1920 × 1080 frame scaled proportionally to other viewports.

The main means of adaptation, in order, are:

Fluid layout with maximum/minimum container size constraints.

Flexible type sizes, spacing and safe whitespace.

Container-based relative coordinates, anchors and motion boundaries.

Adjusting the flexible cards' visual area, maximum width and height, visible density, collection distribution and time-scale tick density according to available space and each photo's original aspect ratio.

When the above means are not enough to solve a real problem, use a small number of local breakpoints based on content failure points.

No product-level versions are defined by device name. The same components and core logic should keep working across desktop, tablet, phone, foldable and ultra-wide screens.

<a id="s-13-2"></a>

## 13.2 Atypical Viewports and Local Exceptions (v0.3)

Narrow screens: text stays readable; photos may be cropped by the viewport edges but must not obscure the main copy; flexible cards may reduce their size and visible count, timeline ticks may reduce in density, and action entry points must remain usable.

Short screens: prioritize reducing unnecessary vertical spacing and the space occupied by background elements, avoiding overlap between titles, photo collections and the timeline.

Ultra-wide screens: body content keeps a comfortable maximum width; the photo river may extend naturally to both sides, without forcing all content to stretch.

Foldable screens and changing viewports: calculate from the actual container, window aspect ratio and available space; do not pre-build dedicated pages for specific models.

The timeline on the second screen may offer appropriate local interaction adaptations for touch, keyboard and mouse input, but it should retain the same trustworthy time coordinates and interaction semantics. Vertical page scrolling and timeline exploration must not compete with each other.

<a id="s-13-3"></a>

## 13.3 Storyboard Strategy and Verification Sizes (v0.3)

The storyboard uses the six main stages as its sole narrative thread, and does not pre-build three complete storyboards for desktop, tablet and phone. The first round draws the six main keyframes at 1920 × 1080, then tests the adaptive rules with a small number of representative viewports, for example:

Verification viewport (examples)

Verification focus

390 × 844

Narrow-screen text, photo cropping and timeline operation

1024 × 768

Hierarchy and photo density at a medium viewport

1366 × 768

Whitespace on short screens, and collection/timeline overlap

1920 × 1080

Design baseline and narrative rhythm

2560 × 1080

Content width on ultra-wide screens and photo river extension

These sizes are test samples, not hard breakpoints for the corresponding device models. If real problems are found at other aspect ratios, add storyboard frames, constraints or verification tests for that specific problem.

<a id="s-13-4"></a>

## 13.4 Performance Principles

Static first; load client-side interaction on demand.

Optimize responsive thumbnail assets for the site's example photos; local photos are decoded and previewed in the browser only as needed for display, so that small cards do not hold unnecessary full-size renders for long periods; lazy-load modules that are not on the first screen.

Avoid large-scale layout jank; prefer scroll-animation properties and strategies with stable performance.

Limit the load caused by blur, filters, long lists and continuous motion.

Recalculate layout and animation anchors smoothly when the viewport changes, avoiding abrupt jumps.

Monitor interaction smoothness on real devices, and make actual performance the basis for adding visual complexity.

<a id="s-13-5"></a>

## 13.5 Accessibility and Reduced Motion

Important functions must not rely on mouse hover alone; ensure that keyboard focus, touch and mouse input can all operate them.

When the user enables the system's reduced-motion setting, provide a simplified or static version. Core product information, the timeline demonstration and the Journal must not become inaccessible because animation is turned off.

The completeness of animation and adaptation is judged by real testing and interaction usability, not by device count or the number of visual effects as performance metrics.

---

[Wiki home](Home) · [Previous page](14-SEO) · [Next page](16-Footer)

## Local motion/focus correction · 2026-10-25

Pointer focus and mobile tap highlights no longer use a default black selection frame. Keyboard focus remains visible in the existing mineral-blue accent, including generic tabindex regions, and text selection uses a restrained mist tint. This changes focus appearance, not keyboard reachability or text selectability.

Viewer opening, changing and dismissal share a cancellable native motion lifecycle. Background blur follows opening/closing; reduced motion presents a static modal and immediate photo changes/dismissal. Floating cue content moves inside a stable hit area. The viewer preserves focus return, endpoint-keyboard browsing and immediate cleanup on fallback, page exit or source reset.
