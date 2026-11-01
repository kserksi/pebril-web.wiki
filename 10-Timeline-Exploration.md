# Second screen: time roaming

[09 Willow and Stream](09-Willow-and-Stream) · [Home](Home) · [11 Local Photo Demo](11-Local-Photo-Demo)



> Source: official site design white paper v0.3 · Chapter 8 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-8"></a>

<a id="s-8-1"></a>

## 8.1 Stable state of the second screen

The second screen ultimately presents the complete time roaming demonstration.

Its main structure is:

Concise product philosophy copy at the top.

A relatively fixed-position time axis in the middle of the visual area.

The photo collection above the time axis.

The necessary interaction hints and the entry to the local photo demonstration.

The second screen cannot be merely a static screenshot after the animation ends.

It needs to allow the user a limited but genuine exploration.

<a id="s-8-2"></a>

Owner-authorized sample chronology (2026-10-24): use the five persisted fictional demoTime values from src/demo-photos.mjs for the five approved sample collections, each containing five files. Clearly label their displayed times as examples. Do not regenerate dates on refresh or mistake them for original capture times. The real-time rules continue to apply to real/local-user photos. The data is implemented; gathering/timeline rendering and unresolved motion parameters are not yet accepted.

## 8.2 How the time axis appears

The time axis gradually appears through opacity, slight contrast and structural detail.

No obvious fly-in, bounce or violent scaling is used.

The time axis remains a stable visual anchor during the transition.

The photo collection moves toward the corresponding position on the time axis, rather than making the whole time axis chase the photo collection.

The collection's settling and the time axis body's fade-in happen at the same time and gradually converge; the time axis's lines and ticks may be filled in in layers, but must not only start appearing after the photo collection has entirely finished. Visually the two keep a stable spatial anchor and breathing distance, and 「承托」(hold up, support) is not expressed through collision, bounce or obvious form transformation.

<a id="s-8-3"></a>

## 8.3 Linked feedback between the photo collection and the time axis (v0.3 motion supplement)

Default state: the photo collection is arranged above the time axis according to its real time relationships, and the connection is established through position and tick alignment; no permanent connecting line is drawn, avoiding added visual noise.

Focused state: on mouse hover, keyboard focus entry, touch tap selection or another explicit focus operation, a thin auxiliary connecting line may gently fade in between the current collection and the corresponding time position, and the relevant tick is moderately emphasised; no obvious magnification, bounce or attention-grabbing effect may be produced.

Exit and accessibility: after hovering ends or selection is cancelled, the auxiliary line fades out steadily; touchscreen and keyboard must be able to obtain equivalent feedback. The time relationship should also provide readable time information, and cannot be expressed by lines or colour alone.

Coordination with the scroll narrative: once the second screen's stable interactive state is entered, the connection line is feedback for the user's active exploration and does not take part in the earlier spring-rain gathering main animation; subtle scrolling is prevented from interrupting the current focus operation.

<a id="s-8-4"></a>

Implemented prototype exploration (owner correction, 2026-10-25): a horizontal radio-style tuning ruler moves beneath a fixed central needle. Fine divisions, calendar-month marks, photo positions and the central readable date share one calendar-coordinate mapping; the later long-gap correction below supersedes globally uniform time-to-space scaling. The ruler itself accepts native touch panning and mouse dragging, including gestures beginning over collection controls; arrow keys tune continuously and Home/End reach its endpoints. Independent previous/next controls have been removed following the owner's second visual review. The first and last collections can both reach the needle. Unknown capture dates occupy an explicitly labeled separate collection, without fabricated time ticks. Sample dates remain labeled as fictional examples.

Owner update (2026-10-25): when horizontal input pauses or the pointer is released close to a collection node, the ruler gently aligns that node beneath the fixed needle. Attraction is limited to 36 CSS pixels or 8% of the viewport width, whichever is smaller, after 140 ms without further scrolling. Positions outside that range remain free; fresh input interrupts alignment, and reduced-motion mode aligns without an animated glide. This prototype tuning does not add separate navigation controls or capture vertical page scrolling.

The collection/ruler composition is raised toward mid-screen. Its vertical anchor clears the actual heading text and the full rotated-card envelope on short viewports rather than using one fixed percentage everywhere. The entire fixed navigation fades away for scene two. Collection buttons expose dates/counts, selectable states and focus/hover helper lines. Rear members progressively weaken behind their leading photograph. Small reverse movement within settlement preserves focused exploration; leaving settlement restores scroll-driven geometry. The browser-only photo experience sits directly below the tuner instead of being pinned near the bottom. The previous exact-coordinate interaction gate was a defect: normal scroll positions could disable both the ruler and file input. The prototype now includes a 0.6-viewport-height stable exploration interval, enables controls near completed settlement with CSS-pixel tolerance, and keeps them available across small initial exit movement. This distance is an implementation prototype value, not a newly owner-frozen design parameter. Visible selection controls and interaction hints appear only when they can actually receive input. Independent user-created time tags and OR filtering remain outside this prototype iteration.

Owner-requested collection viewing (2026-10-25): activating a settled collection photograph or its date/count opens a native modal viewer. Previous/next controls and Left/Right keys browse its complete, ordered membership, including members beyond the five-card foreground preview. Sample dates remain explicitly fictional, and local dates remain real or unknown. When an endpoint navigation button becomes disabled, focus moves to the available direction so keyboard browsing remains inside the viewer. Close/Escape returns focus to the collection, preserves the tuned ruler position and unlocks background scrolling; the modal holds background scrolling while open. Only the current image is decoded for viewing, with its original aspect ratio, a readable loading/failure status and cancellation of stale display results. The active timeline hit layer sits above its photograph previews so actual image clicks and drags reach the collection/ruler controls. This is a local preview, with no upload, persistent store or new dependency.

Owner-confirmed ruler changes (2026-10-25): long empty intervals between adjacent collections contract, with visible break marks rather than silently pretending that all intervals have the same scale. Each segment maps its real calendar interval continuously; exact collection-day nodes, minor/calendar ticks, photo leaders, panning and the needle readout use that same piecewise mapping. Author-provided calendar clocks remain available for spacing same-day sample/local collections, without shifting the displayed date through host-timezone conversion; source timestamps and local metadata are unchanged. Unknown dates remain separate and receive no invented calendar ticks.

A resumed regression exposed cumulative native scroll-pixel rounding while the detail scale changed. The controller now preserves one logical center date throughout generated scale frames, updates it for real input and clears it for direct node alignment. Generated frames do not count as fresh gesture samples. This preserves the previously required anchored readout rather than introducing another date scale.

The owner explicitly chose faster horizontal sliding to narrow the visible time range and enlarge date detail. It does not zoom out for broad traversal. The prototype smoothly varies horizontal detail between 1× and 2.5×, keeps the date beneath the fixed center needle anchored during scaling, and retains the chosen detail after the gesture; subsequent slower sliding returns toward the broader scale. Programmatic node alignment, keyboard endpoint commands and attraction do not generate a false speed signal. Existing free panning and bounded release attraction remain available. Reduce-motion mode applies the scale change directly. These numerical thresholds are prototype tuning, not frozen product parameters.

Viewer correction: the container fits the current image's true aspect ratio inside viewport limits, instead of retaining a large fixed-height panel. The header shows only the date or unknown-time value; close/previous/next use small inline SVG primitives with accessible names. A 440 ms native transform now carries the entire panel and its image from the selected collection's actual photo bounds, with restrained opacity and no bounce. Background blur begins with the opening and reaches 8 px; Close/Escape reverses the panel toward its live collection anchor over 260 ms while the blur and dimming recede. These later owner corrections supersede the earlier image-only opening. Photo changes keep the outgoing image until the next one is decoded, then use a 120 ms directional fade out and 220 ms entry; the elastic panel/frame dimensions follow the new ratio. Rapid requests retain the latest index. Reduced motion applies these changes without animation. Lifecycle cleanup closes immediately, cancels pending motion and releases the scroll lock. Resize cancels stale motion and refits the displayed or pending photo. All durations, offsets and blur strength remain prototype values. The heading example badge and visible selection-status badge are removed; truthful source labels and ruler instructions remain accessible.

Owner readout/context correction (2026-10-25): initial exploration centers on the collection of the current central visible river photograph, rather than forcing the first sample collection. The single readable time below the ruler is its fixed-needle readout. Repeated dates beneath collection nodes and month marks are removed; their correctly mapped tick geometry and compressed-gap marks remain. Collection dates/counts stay in the separate captions above the photos, and browsing retains the full real member list in the chosen visible-first order.

## 8.4 Interaction priority

When the user begins an explicit interaction with the second screen's time axis, photo collection or tags, interaction stability should be guaranteed first.

The collection currently being operated on should not suddenly re-enter the transition animation because of subtle scrolling or mouse movement.

The specific handling — for example the stable scroll interval of the interaction area, focus transfer and exit logic — will be determined later in the interaction design stage.

<a id="s-8-5"></a>

## 8.5 Basic rules for time tags

Time tags belong to an independent tag system created by users.

The coverage interval of time tags stays conceptually and data-wise independent of the photo's original capture time and upload time.

Selecting a time tag does not change the photo's original time coordinate.

Selecting multiple time tags uses OR matching: a photo collection stays normally displayed as long as it matches any one selected tag.

User-defined tag colours are independent of the brand palette.

Overlapping multiple tags on the time axis, Focused tags and the related exploration behaviours continue to follow the previously confirmed Pebril product interaction specification.

---

[09 Willow and Stream](09-Willow-and-Stream) · [Home](Home) · [11 Local Photo Demo](11-Local-Photo-Demo)
