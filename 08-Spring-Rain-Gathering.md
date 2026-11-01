# 7.3 Spring Rain to River — 春雨成河: Gathering Keyframes and Data Boundaries (v0.3 motion supplement)

[07 Scroll Storyboard](07-Scroll-Storyboard) · [Home](Home) · [09 Willow and Stream](09-Willow-and-Stream)



> Source: Official website design white paper v0.3 · Section 7.3 of the original white paper. The original text's confirmed, candidate and to-be-verified statuses are preserved.

<a id="s-7-3"></a>

Core imagery: 「随风潜入夜，润物细无声」(it slips in with the night wind, moistening things silently). Photographs, like spring rain, return drop by drop into local convergence points, gradually condensing into one photo collection after another; the timeline, like a stable riverbed, slowly appears as they settle into place. Borrowing the rhythm of natural convergence, without directly drawing raindrop, water-ripple or river effects.

Key state sequence

| Keyframe | Main change | Synchronization relationship |
| --- | --- | --- |
| K0 · Quiet Flow | Half-hidden, staggered photographs at the bottom of the first screen flow slowly in the same direction and float slightly | Timeline not visible |
| K1 · Full Reveal | As the user scrolls down, the photographs gradually emerge in full; gathering begins only after full reveal | The river's autonomous micro-movement hands over control smoothly |
| K2 · Leading Photo | The representative leading photograph of each photo collection moves down first and shrinks moderately | Other photographs still keep a natural transitional state |
| K3 · Second Follows | The leading photograph forms an overlap of about 20% with the adjacent photograph, and the second responds | Subsequent photographs join in order, without triggering abrupt jumps |
| K4 · Layered Gathering | The third, fourth and fifth gather successively, and a restrained fan-shaped stacking gradually appears | The weakened background layer begins to appear, and collections may be slightly staggered |
| K5 · Collection Forms | At most five clear foreground photographs together with a small number of weakened background layers form the collection preview | The timeline has already begun to appear at its fixed position |
| K6 · Riverbed Reveal | The photo collections tend toward stability and align to their respective time coordinates; the time scale gradually becomes clear | Collection settling and timeline reveal overlap each other and close in sync |
| K7 · Stable Exploration | The second screen is complete, entering a stable exploration state that is touch- and keyboard-operable | Animation exits the lead, interaction takes priority |

The K0–K7 above are storyboard checkpoints within the six-phase narrative; they do not establish eight independent playback chapters, nor require each keyframe to correspond to a non-overlapping scroll distance. The order of K2–K4 and the leading-photograph relationship of about 20% are already established; specific coordinates, curves and time ratios are not yet frozen.

Actual content of photo collections versus visible preview

Collection member count and preview count are separated: a photo collection may contain more than five photographs; the foreground is at most five, expressing the multi-photo relationship through slight fan-shaped offset; when actually fewer than five, photographs are not duplicated to make up the number.

The background expresses only depth: a small number of soft, low-contrast or lightly blurred layers suggest the remaining content, rather than rendering all remaining photographs one by one; real count information may be presented, and the number of weakened cards is not used to pass off as the actual total.

Natural motion does not tamper with real attribution: the collection a photograph belongs to, its credible capture time and its timeline position are determined by real data semantics. Randomness is used only for leading-photograph display selection, minor visual differences and reproducible motion choreography, and should not misattribute photographs that are spatially adjacent but unrelated in data to the same collection.

Owner-authorized demo-data exception (2026-10-24): the owner explicitly permitted invented sample times and confirmed five collections of five photos from the supplied WebP pool. src/demo-photos.mjs persists five distinct demoTime values and fixed membership; the river and gathering must share this data. These values are fictional demonstration chronology, not EXIF/capture metadata, and must be identified as example times in the timeline. This exception does not authorize invented timestamps or inferred grouping for user-selected local photos.

Scroll binding: a shared normalized scroll position serves as the progress source, so slow scrolling, fast scrolling, pausing and reverse scrolling all correspond to the same set of recoverable spatial states; scroll speed affects how fast progress advances, and does not separately trigger irreversible queuing animation through instantaneous velocity.

Lightweight first: there is no need to prove collection depth through complex real-time blur, creating cards for every hidden member, or a large number of layers running simultaneously; the implementation details of the background layer should be decided in performance and accessibility verification.

## Owner-confirmed first prototype

The owner confirmed these prototype parameters:

- Keep the existing 1.3-viewport-height Prelude channel. Reveal the full river over another 0.5 viewport-height, then gather over 3 viewport-heights.
- Gathering 0–20% guides each leading photo to 20% horizontal projected overlap with its second member. Followers begin at 20%, 35%, 50% and 65%, approaching their fan arrangement by 80%; the last 20% settles the collections.
- Final card scale is approximately 75% of river size, with container-height limits. Fan angles remain within ±3°. The latest owner correction raises the fully revealed river to the upper scene after navigation has faded; all additional members share that same upper origin before descending.
- The timeline fades from gathering progress 30% and reaches full visibility with settlement. It preserves the persisted example-date intervals and supports horizontal browsing, instead of vertically staggering collections to fit dates.
Implementation details following the existing continuity, accessibility and interaction requirements:

- Reuse the currently flowing nodes; defer remaining source-pool members until gathering and give them the same upper-river geometry as the flowing members. Do not include those noncritical images in Prelude resource gating. Reversing to the river removes added nodes and restores current source identities and motion phase.
- Normal gathering is position-driven, pausable and reversible. Active exploration holds its settled composition through the final 20% when reversing slightly, then releases for a deliberate return. Reduced-motion mode presents static collection exploration rather than long scroll trajectories.

These are implemented prototype settings subject to visual review, not acceptance of the complete six-phase site. This paragraph describes the initial gathering-only iteration; current local-photo and closure implementation status is maintained in [the status topic](17-Design-Status). Independent time-label filtering remains separate work.

Still to be verified by prototype

The actual calculation basis of the about 20% overlap (projected or visible area), the specific start intervals of the third to fifth photographs, the stagger scale of each collection, the fan angle of the cards, the number and blur degree of the background layers, the settling paths, the timeline's detailed reveal interval and the scroll interval lengths are all unfrozen parameters.

---

## Owner caption-container correction · 2026-10-25

Each collection's date/count now has its own bounded responsive caption inside the collection control. During formation, the caption gradually emerges upward from behind that stack; the photograph envelope, rather than a detached page heading, is its visual origin. The prototype uses gathering progress 65–100% for opacity and an offset relative to the caption's own height. It reaches its settled position above the stack and fades there during exit, without falling back into the photographs. Reverse scrolling restores the same caption state, and reduced motion uses the settled static placement. Date semantics, actual member counts and opening the full collection remain unchanged.

## Owner visible-first assembly correction · 2026-10-25

Gathering now captures the current visible river context when collection formation starts. Within each real collection, visible members are promoted into the preview, led by the photograph nearest the viewport center; remaining members follow in their existing source order. A visible member beyond the five-photo foreground limit may become the leader without dropping full membership. The central visible photograph also selects the initial collection/date for the ruler, so the sequence need not begin at the earliest sample date.

This is deterministic presentation ordering, not reassignment of photos, invented dates or new collection membership. The chosen ordering remains fixed during held/reversed gathering, and source nodes keep their actual identities. Opening the collection uses that same complete ordered member list so the enlarged photograph matches its current leader. Re-entering from the river may capture a new visible context after the source pool has continued flowing.

---

[07 Scroll Storyboard](07-Scroll-Storyboard) · [Home](Home) · [09 Willow and Stream](09-Willow-and-Stream)
