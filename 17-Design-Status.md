# Currently Confirmed and To-Be-Verified Items

[16 Footer](16-Footer) · [Home](Home) · [18 Acceptance Criteria](18-Acceptance-Criteria)



> Source: official site design white paper v0.3 · Chapter 15 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-15"></a>

Confirmed design directions

The brand character of Quietly Present.

A balance between rationality and sensibility.

A colour direction of warm paper white, deep graphite and low-saturation mineral blue.

A desktop design baseline of 1920 × 1080.

The brand display typeface pairing of 霞鹜文楷 (LXGW WenKai) and Manrope.

The functional typeface division of labour among 思源黑体 (Source Han Sans), Inter and Cascadia Code.

A first-screen composition direction built on a central axis.

A half-hidden, low-focus, slowly moving initial photo river; photos are presented as a slow flow in the same direction as the stream, with controlled leaf-fall-like micro-motion.

First-screen photos are organized with three exposure ceilings and reference values of 50% / about 25% / 15%, plus overlap and spacing specifications with dynamic safety margins.

Elastic photo envelope space: photos keep their original aspect ratio, adapting to many shapes with a similar visual area and relative boundaries; a uniform 16:9 visible frame is not imposed.

Default 16:9 site assets and the user's local photos share the photo container, six-stage motion and timeline data logic; local images are processed within the current page session and are not uploaded to a server.

"Spring Rain Becomes a River" motion: photos first appear fully with scrolling, then a representative lead photo goes first while subsequent photos gather one by one, forming a slight fan-shaped photo collection, with the timeline appearing in sync.

The collection's true membership is separated from its visible preview: at most five photos in the foreground, with more content implied by a few weakened background layers; the five are not mistaken for a capacity limit.

Gathering uses the lead photo producing about 20% occlusion as the visual target for the second photo's response, then the third to fifth photos join in sequence; the whole segment follows scroll progress, can pause and is reversible.

The timeline keeps a stable anchor in the middle; the photo collection sits above and aligns with its true time position, with no connector by default and a lightweight auxiliary link shown only on explicit focus.

The second screen allows real interaction.

The latter half uses an exit narrative of "collection release → river return, a slight rise and gradual receding → a few representative photos from each collection leaving traces → the timeline becoming a low-amplitude wave line → the footer appearing quietly".

"Willow Tips and Stream": residual photos are like the tender buds at willow tips in spring rain, and the wave line is the stream beneath them; ordinary spring rain, a light passing breeze and a deliberate bird-skim action use different feedback intensities, allowing time offsets, silence and lingering ripples.

The footer and the timeline keep a lightweight visual connection.

Design Tokens are centrally managed.

Single Source of Truth: shared rules, assets and behaviours have a single authoritative definition.

One System, Adaptive Everywhere: different viewports share components, design language and the six-stage narrative.

Responsive by Composition: continuous adaptation through container and composition constraints, adding local breakpoints only when needed.

Long-term maintenance cost for an independent developer is used as a constraint on design decisions.

Current implemented local prototype (2026-10-25): the accepted Prelude/album channel remains intact. The river continues right-to-left through the half-screen full reveal until the three-screen gathering begins. Five sample collections settle above a raised date-proportional tuning ruler with a fixed central needle; users drag the ruler directly, without a separate arrow-control device. Rear photos weaken behind each leader. Scene two omits the fixed header and includes real browser-only local-photo selection/drop, capture-date/unknown-date grouping and explicit reset. A stable exploration interval precedes one further screen of reversible release. Independent representative photos return to an upper river above the brand; the quiet wave divider and compact legal band close the scene. The third scene has three rounded-square project entries, no duplicate discovery link or back-to-top control, and a floating local-privacy text popover.

The owner confirmed the prototype's 2–4-second staggered ambient intervals, approximately 0.4-second hover delay, immediate activation feedback, and third-scene links. No reference-image prose, new animation dependency, server-side photo operation, persistent photo store, GitHub Issue, commit, push or publication was added. Journal `/journal` is wired as a link only by explicit owner choice. Independent time-tag creation/OR filtering, Journal content, production limits and full cross-browser/physical-device acceptance remain unimplemented or unverified as applicable. Prototype implementation and automated Chromium evidence do not imply final visual approval. Prior exact-checkpoint Chromium evidence did not cover ordinary near-settlement scroll positions: the owner subsequently reported a real interaction defect. The latest correction therefore checks actual pointer hit targets, native file-chooser activation and ruler movement across a stable scroll interval, in addition to visual checkpoints. Original tests passing did not establish full visual or interaction acceptance. Final correction evidence: 30 pure checks passed; five-viewport Chromium journeys now verify near-boundary pointer hits and real file selection, plus a real-time hero-button → ordinary wheel scroll → ruler drag → native chooser path. Shared upper origins, restored upper river flow, floating privacy, local metadata/lifecycle and reduced-motion/touch checks passed. This supersedes the earlier exact-coordinate-only usability evidence. Physical devices and other browser engines remain unverified.

Owner update (2026-10-25): the ruler now gently attracts nearby collection nodes after horizontal input settles, while remaining freely pannable outside the capture radius. Local selections replace samples one for one, preserve earlier local selections and untouched sample nodes, and append overflow beyond the 25 supplied samples. Remaining fictional sample dates and real/unknown local dates are labeled separately. Current evidence: 34 pure checks passed; actual Chromium release/snapping checks passed at 686×956, 390×844 and 1920×500, including free movement outside the attraction range and reduced-motion alignment. Incremental selection checks covered a single replacement, a second batch, 27 additional files, retained sample nodes and earlier local previews, invalid input, bounded foreground previews, reset/resource release, no upload and no persistent writes. Five-viewport journeys and gathering regressions also passed. This evidence is not final owner visual approval or physical-device/cross-engine acceptance.

Owner correction (2026-10-25): collection activation now opens a native modal viewer for all real members, with previous/next, keyboard browsing, Close/Escape, focus return, original image proportions and no background story scrolling. The previous controller only selected/aligned a collection, and the photograph layer also intercepted actual image clicks; both deficiencies were corrected. Closure interaction/flow now starts over its final visible footer interval, rather than only at exactly 100% exit. Near-end and endpoint rendering, pointer reachability, local waves and the upper river are checked using actual interactions. Verified evidence: 34 pure checks passed; real photograph clicks, complete sample membership, a 29-member local collection, image/control viewport fit, focus/scroll restoration, drag/open distinction, failed-member recovery, touch/reduced motion and actual upper-river/wave feedback at 92% and 100% exit passed in Chromium. Four-viewport gathering, existing journeys and incremental-source/snapping regressions also passed. The reported total absence at the absolute endpoint was not reproduced there; the confirmed near-end interaction gap and image hit-layer defect were corrected. This implementation remains subject to owner visual review and cross-engine/physical-device acceptance.

Owner-confirmed follow-up (2026-10-25): opened photos now have an elastic content-sized container, a date-only heading and accessible icon controls; a restrained native animation starts at the actual originating collection. The visible example/status badges are removed, while source honesty remains in accessible labels. Rounded local-photo controls expose privacy on hover/focus without shifting layout. Collection leaders and exact-date ruler nodes align through one mapping. The owner separately confirmed contraction of long empty gaps between adjacent collections, and faster sliding narrowing the visible date range for detail. Visible axis breaks distinguish compressed intervals; scaling anchors the center date, and ordinary attraction, reverse scrolling and unknown-date handling remain supported. Final evidence: 36 pure checks and five affected Chromium suites passed. Actual input checks cover opening bounds and elastic sizing on desktop/narrow/short viewports; date-only/icon controls; hover/focus privacy; aligned exact-date nodes and compressed gaps; fast/slow scaling with the center date anchored; local aspect ratios/resize; and reduced motion. Existing reverse, touch, attraction, incremental source, complete member viewing and closure behavior also passed. Endpoint navigation preserves keyboard focus when a button becomes disabled. Numeric motion/speed settings remain prototype values; owner visual and physical-device/cross-engine acceptance remain pending. No dependency, fabricated user time, upload or persistent storage was added.

Owner-requested motion correction (2026-10-25): scroll-cue text floats gently within stable hit areas, and the album continuation cue is passive. The separate Prelude action is retained above the album hit layer. The local-photo panel fades with the other timeline text rather than blinking away when input is released. Final-scene ripple narration is visually hidden. The viewer panel and image now share their source-origin opening; photo changes fade directionally and resize the envelope, and Close/Escape returns toward the collection with synchronized background blur removal. Default black focus/tap frames are replaced by the existing mineral-blue keyboard indication and restrained text selection. Reduced motion and immediate lifecycle cleanup remain available. Numeric motion settings remain prototype tuning, subject to visual/device acceptance.

Resumed owner corrections (2026-10-25): collection date/count labels have independent responsive caption containers and emerge from behind forming stacks, then fade at their settled location. The local-photo region now has both entry and exit motion. Project entries use restrained hover/focus/press feedback. Third-scene interaction is keyed to a single photograph rather than its collection; counterfactual browser checks verify same-collection peers keep their untouched trajectories. Current-motion captures are grouped under .qa/motion/; original fixtures, older acceptance evidence and shared QA dependencies remain in place. A cumulative pixel-rounding defect in detail-scale anchoring was corrected without changing the requested scale direction. Current evidence: 36 pure checks and the affected Chromium regressions passed. Real motion tests cover three viewports, synchronized blur/panel/image phases, changing photo ratios, pending-navigation dismissal, colored focus and reduced motion. Caption tests cover formation behind photos, bounded text, entry/exit/reverse and project feedback. The single-photo test compares a click with the untouched trajectory and checks peers from the same collection. The corrected date-anchor and attraction/local-source suites also passed. Current capture names are grouped under .qa/motion/. Visual parameters remain prototype values, and final owner/device/cross-engine acceptance remains pending.

Owner visible-context correction (2026-10-25): the continuation cue animates while actually visible instead of only at exact intro completion. Current visible photographs determine each collection's preview leader/order; the central visible source selects the ruler's initial date. Source membership and metadata remain unchanged, and the viewer uses the same full ordered membership. One lower fixed-needle time replaces repeated lower node/month labels, while mapped ticks and compressed gaps remain. Initial context is held through reverse gathering and may refresh only after returning to the flowing river. Current evidence: 38 pure checks and the affected browser suites passed. The new context suite checks three viewports, cue motion before exact completion, actual source-pool rotation into later collections, original-node reuse, visible-first order, later-date centering, one lower readout, reverse continuity and a matching viewer leader. Visual approval and physical-device/cross-engine acceptance remain pending.

Still to be verified

Final confirmation of the brand name 溪石.

Formal freezing of the specific HEX colour values.

The fonts' actual rendering, letter spacing and type sizes.

How the first-screen photo exposure ratios and density actually look across different viewports and original aspect ratios.

Area calculation for the elastic envelope, the experimental target-area range of about ±15%, the maximum/minimum sizes and exceptions for extreme ratios.

Card layout reflow, continuous motion, unknown-time information and resource-release strategy when local photos are switched.

The precise scroll progress of each stage, the photo collections' stagger scale and sync intervals.

The spring-rain gathering path, the measurement basis for the roughly 20% occlusion, the response intervals of the third to fifth photos, and the stable selection method for the display lead photo.

The photo collection's foreground fan angle, background layer count and blur level, and the real grouping algorithm for collections.

The second screen's stable interaction interval and accessibility details of the focus guide lines.

The footer's return flow, slight rise, the spatial relationship of the three residual representative photos, and the specific geometry when the timeline transitions into a low-amplitude wave line.

"Willow Tips and Stream": the ambient micro-motion frequency (2–4 seconds as a prototype starting point rather than a fixed frequency), the amplitude of light-skim and click feedback, local ripple time offsets, propagation, lingering decay and limits on multiple concurrent groups.

Composition verification of the unified six-stage storyboard on narrow, short, ultra-wide and other aspect-ratio screens, and any necessary local exceptions.

The final animation library version and performance budget.

The specific implementation scope of the local photo demonstration.

Owner correction (2026-11-01): the Prelude note "向下，慢慢展开 ↓" (scroll, slowly unfold) is now passive. It keeps its place and its float but no longer reacts to click or focus, superseding the earlier decision to retain a separate Prelude action above the album hit layer; the story advances only by scrolling (PageDown included). Journal navigation now uses a CSS-only cross-document view transition that follows the site's motion tokens — a 160ms departure, then an 180ms arrival from 10px below after a 170ms breath, and the "Pebril" wordmark held in place through a shared transition name — with no script and no motion under reduced-motion. Numeric timings remain prototype values subject to visual and device acceptance.

---

[16 Footer](16-Footer) · [Home](Home) · [18 Acceptance Criteria](18-Acceptance-Criteria)
