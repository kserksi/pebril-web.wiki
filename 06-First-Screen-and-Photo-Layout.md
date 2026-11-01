# First Screen: Album Title Page

[05 Homepage Narrative](05-Homepage-Narrative) · [Home](Home) · [07 Scroll Storyboard](07-Scroll-Storyboard)



> Source: official website design whitepaper v0.3 · Chapter 6 of the original whitepaper. The original text's confirmed, candidate and to-be-verified statuses are preserved.

<a id="s-6"></a>

<a id="s-6-1"></a>

## 6.1 Composition Principles

Adopt a central-axis composition that references the existing PowerPoint concept diagram.

From top to bottom it mainly comprises:

The 「溪石 / Pebril」(Creek Stone / Pebril) brand mark, centered at the top.

The centered main Slogan.

Brief product philosophy copy.

A light downward exploration prompt.

The photo river, faintly revealed from the bottom of the frame.

The page keeps a large area of whitespace and does not lay photographs directly behind the main heading.

The photo river sits at the bottom of the first screen; some cards enter the frame from outside the viewport, creating the suggestion that the page is still extending.

<a id="s-6-2"></a>

## 6.2 Initial State of the Photographs and River Motion

The initial state presents photographs in a half-hidden, low-focus manner.

Before the user has actively explored, the photographs only faintly appear at the bottom of the first screen; the brand, Slogan and introductory text remain the visual focus.

Space and visibility

The photographs form a bottom band distribution through staggered heights, slight angle differences and local overlapping, and are not arranged into a mechanically neat grid.

Half-hiding is mainly achieved through position and cropping at the bottom of the viewport: different photographs are revealed from the lower edge in different proportions, some cards extend beyond the viewport; a global reduction in opacity is not used as the main means.

Photographs do not obscure the main copy and do not create a strong single-photograph focus; the composition and cropping should adapt continuously to the container space.

Exposure layers and spatial density (v0.3 motion supplement)

The photo river organizes the bottom composition with three visual exposure layers. Here "layer" describes the depth of exposure and the visual hierarchy; it does not require arranging into three neat horizontal rows, nor does it presuppose a fixed DOM or z-index layering.

| Visual layer | Visible height of a single photograph as a proportion of the full photograph height | Design meaning |
| --- | --- | --- |
| Lower layer · more pronounced | No more than 50% | Provides the bottom river's main sense of presence, while the photographs remain in a half-hidden state |
| Middle layer · more subtle | About 25%, in principle no more than 25% | Forms the transition from pronounced to subtle |
| Upper layer · most restrained | No more than 15% | Leaves only a faint visual suggestion, without competing for the attention of the brand copy |

The exposure ratio refers to the actually visible height of a photograph after cropping by the bottom of the viewport, as a proportion of that photograph's full height; reducing opacity is not used in place of cropping. These values are the design targets and upper limits of the current prototype, not a requirement that every image reveal exactly the specified proportion; staggered heights and size differences must still remain natural.

Owner-confirmed layer emphasis (2026-10-24): the up-to-50% layer is dominant; the 25% and 15% layers are accents. The current prototype keeps one slot for each accent and uses remaining slots for the dominant layer, including additional wide-screen slots. Vertical placement reserves the entire confirmed bob/sway envelope and actual image bounds, measuring the visible vertical extent against each photo's unrotated displayed height. This conservatively enforces the caps even while rotated; it does not require every frame to sit exactly at a cap. Density, image prominence and final visual approval remain subject to owner review.

Density control for adjacent photographs is based on their arrangement relationship along the primary flow direction:

Overlap: normally recommended at about 20%–35%; locally denser areas may approach 40%; considering the actual state after individual micro-motion, in principle no more than 50%.

Gap: adjacent photographs are normally recommended to stay at 10%–30% of the reference photograph width; sparser areas may extend to 40%; during motion the maximum gap should in principle not exceed 50% of the reference photograph width, to avoid a visual break in the flow.

Measurement basis: in the first prototype round the above percentages are computed on the projection along the primary flow direction (usually the horizontal axis); the overlap amount is normalized by the smaller of the two photographs' projected widths, and positive gaps are likewise normalized by this reference width. Actual occlusion area and the degree of visual crowding after rotation are accepted separately; horizontal projection ratios are not to be mistaken for occlusion area ratios.

Dynamic safety margin: the static initial arrangement should be more conservative, with overlap initially held at about 15%–30% and gaps at about 10%–25%, leaving margin for vertical bobbing, slight rotation and relative speed differences; during operation there should be no obvious collisions, sudden increases in local occlusion, or breaks in the flow.

The above values are based on first-round design judgement and serve to constrain the feel of the composition rather than to fix coordinates for every viewport. During implementation the number, size and distribution of visible photographs may be adjusted with the container space; if a narrow screen genuinely cannot satisfy these recommended ranges at the same time, priority should be given to copy legibility, continuous flow and uncrowded visuals, then local constraints adjusted after prototype validation, without maintaining a separate device-specific animation set.

Motion language: the stream leads, the leaves respond

Overall primary motion: photographs flow continuously and slowly in the same direction, sharing a common flow direction, as if carried by the same current.

Owner-confirmed prototype settings (2026-10-24): flow from right to left at one current viewport-width per 60 seconds. This specifies travel speed, not a fixed loop duration. The owner subsequently confirmed secondary motion: vertical amplitude ±2% of each photo’s displayed height, additional angular amplitude ±0.6°, and complete-cycle periods from 8 to 12 seconds. Each card starts at zero additional displacement/angle; periods are distributed deterministically within that range. These are prototype settings, not final visual acceptance.

Owner-confirmed local sample pool (2026-10-24): use the 25 supplied 1920 × 1080 WebP images as a rotating source pool, not 25 simultaneous foreground cards. Standalone assets preserve the supplied bytes and source/license manifest. Only initial slots gate the Prelude; one replacement is decoded ahead and applied when a card recycles completely outside the viewport. A slow or failed replacement leaves the current photo intact. Keep at least the existing four slots; add the minimum slots needed at wider widths to respect the 50% projected-gap ceiling, bounded by the available pool. Existing sizes, vertical positions and base angles remain prototype values; the full exposure-layer composition has not received final acceptance. No capture dates or collection membership are inferred from these samples.

Individual secondary motion: each photograph superimposes on the primary motion a very small, mutually different vertical bobbing, slight angular sway and subtle differences in speed or phase, presenting a natural state like fallen leaves on the water's surface.

Individual micro-motion uses constrained natural variation: changes should be continuous, low-frequency and gentle, avoiding frame-by-frame irregular jumps; a sense of randomness is not the same as complete disorder.

The primary motion is always stronger than the secondary motion. Individual differences must not break the order of the overall one-way gentle flow, nor should they evolve into floating pop-ups, flying particles or a mechanical marquee.

Motion should be continuous with no perceivable loop reset; no obvious flicker, bouncing, glowing, sudden reversal or large rotation is used.

The first screen should let users first understand the brand, then gradually notice that the photographs are flowing. This is not about letting the animation actively attract attention, but about letting the flow be discovered naturally.

The exposure ratios, overlap and spacing in this section are stated as first-round design targets, but still must be validated through keyframe storyboards and real viewports; the specific flow speed, micro-motion amplitude, phase differences, photograph sizes and layout coordinates are not yet frozen as fixed values.

<a id="s-6-3"></a>

## 6.3 Fluid Photo Envelope — elastic photo envelope space (v0.3)

What is fixed is the shared spatial constraint, not the pixel size or aspect ratio of each photograph. Pebril's photo river uses an elastic layout composed of relative area targets and container bounds: each photograph retains its own true rectangular silhouette while carrying a similar, not overly jarring visual weight within the same scene.

Assets and actual display

Website sample images: pre-selected by the project team, with source assets uniformly using 1920 × 1080 (16:9); that resolution is the image asset specification, not the fixed size of the photo cards on the web page, and on display sizes are computed from the container with appropriate responsive thumbnail assets provided.

User local images: landscape, portrait, square and other aspect ratios are allowed; they scale proportionally at their original aspect ratio, are not forcibly converted to 16:9, and are not cropped or stretched to fill a uniform rectangle.

Card silhouette: the actually visible photo card follows the image's true aspect ratio; a uniform 16:9 background frame is not forcibly displayed, so differing image ratios do not produce obvious internal whitespace or black bars.

Relative space and visual area

Using the photo river's scene container as the layout reference, define each photograph's target visual area, maximum width and height, range of activity and copy safe zone; the envelope space is an invisible layout constraint, not a visible card that must be filled.

For photographs of common ratios, maintain visual balance with a close target area: landscape images relatively wide and low, portrait images relatively narrow and tall, square images in between; slight size differences are allowed to avoid mechanical uniformity.

The roughly ±15% band above and below the target area serves only as the experimental range for the first prototype round, not as a formally frozen performance metric or hard tolerance. Similar area does not mean the perceived prominence of photographs is necessarily equal; the effects of content, contrast and visible portion still need to be observed.

Extremely wide, long and narrow portrait images or other special ratios may not be able to satisfy the area target and the maximum size constraints at the same time. In that case, priority is given to keeping proportions true, not obscuring copy, not crossing the safe boundary and not causing local crowding, allowing the area to deviate from the target; when needed, the full photograph can be viewed separately through interaction.

Implemented viewer envelope correction (owner review, 2026-10-25): the opened photo uses the same original-ratio and viewport-bound principles, with a content-sized surrounding panel. Landscape, portrait and square members do not inherit a full-height blank viewer shell. The header and icon controls remain outside the image bounds; resizing refits the current image without altering pixels.

After the container and image sizes change, the layout should re-determine spacing, overlap and motion anchors based on the actual card boundaries. The 50% / 25% / 15% exposure layers specified in [Section 6.2](06-First-Screen-and-Photo-Layout#s-6-2) should be calculated from each card's own full height, while also being constrained by the unified first-screen copy safe zone; overlap and gaps follow the horizontal projection measurement basis of [Section 6.2](06-First-Screen-and-Photo-Layout#s-6-2).

Implementation approach and motion continuity

Adopt unified PhotoCard behavior and layout rules, and do not maintain separate components and complete animation sets for landscape, portrait and square images; the specific component naming remains an implementation candidate.

Prefer modern CSS capabilities such as container queries, relative size units, clamp() and aspect-ratio to describe the elastic bounds; for the river scene that requires staggering, overlapping and gathering, positions may be determined by a unified layout computation and motion then executed with transforms, rather than treating ordinary Flex/Grid auto-placement as a complete motion algorithm.

After changes to image aspect ratios, counts or the viewport, card sizes and motion anchors should update smoothly, retaining one six-stage scroll narrative and unified Motion Tokens; handle things locally at content invalidation points, and do not establish device-specific or image-ratio-specific independent animation versions.

The above principles are established; the area calculation method, minimum and maximum card sizes, size distribution, extreme aspect ratio thresholds and animation re-layout strategy still need to be validated in the prototype.

Owner correction implemented on 2026-10-25: autonomous right-to-left flow continues throughout the half-screen full reveal and freezes only when actual gathering starts. Returning to full reveal restores live flow. The intro's accepted exposure layers, speed, bob/sway bounds and mist settings are unchanged. Local photographs use the same source/pool and original-aspect-ratio area envelope rather than a separate motion system.

---

[05 Homepage Narrative](05-Homepage-Narrative) · [Home](Home) · [07 Scroll Storyboard](07-Scroll-Storyboard)
