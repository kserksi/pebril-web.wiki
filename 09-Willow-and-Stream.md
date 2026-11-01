# 7.4 Willow & Stream — Willow Tips and Stream: exit afterglow and tiered feedback (v0.3 motion supplement)

[08 Spring Rain Gathering](08-Spring-Rain-Gathering) · [Home](Home) · [10 Timeline Exploration](10-Timeline-Exploration)



> Source: official site design white paper v0.3 · Section 7.4 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-7-4"></a>

**Core imagery:** the small number of photographs retained after exit are like the tender buds at the tips of willow branches in spring rain, and the wave divider below, evolved from the time axis, is like the little river beneath the willow tree. Photographs are not cropped into willow leaves, nor are birds, willow trees or raindrops drawn; the natural influence relationship is expressed through tiny displacement, angle changes and local ripples. Movement above can elicit a response below, but movement does not always produce a wave.

Space and state

The exit first dissolves the collection and restores the same-direction slow flow, then gradually disperses, rises slightly and recedes; the first three representative photographs of each collection (or the actual number when fewer than three) become local residual groups, and the specific visible density is adjusted by container and viewport.

Residual photographs keep their true rectangular outline, slight stagger and loose relationships, and do not form a mechanical arc array; they represent the afterglow, not a reduction or permanent deletion of the original collection's capacity.

The wave line evolves continuously from the time axis main spine and retains the structural duty of separating the footer. Low amplitude, long wavelength and lower contrast are the default state; the whole line is not made into a continuously synchronised decorative water wave.

During the active scrolling transition stage, spatial state is decided first by unified scroll progress; only after reaching the stable footer zone is ambient motion allowed to take over, avoiding jumps or unreproducible layout states when scrolling recovers in reverse.

Three motion intensities

| Situation | Upper photographs: willow tips | Lower wave line: stream | Response relationship (prototype suggestion, not frozen parameters) |
| --- | --- | --- | --- |
| Spring Drizzle · 绵绵春雨 (continuous spring drizzle; no operation) | Most groups are quiet most of the time, with occasional extremely slight displacement or angle sway | Very weak, tiny local fluctuations; completely silent intervals are allowed | A single group may first use an average of roughly 2–4 seconds between micro-movements as its verification starting point; one action may contain one or two finer changes internally; the ripple may lag by several seconds, and may also not respond to that micro-movement |
| Breeze · 清风拂过 (a light breeze passing; mouse brush / finger glide) | Nearby groups shift gently and settle back; neighbouring groups may show a weaker linked reaction | Small-range, low-amplitude fluctuations arise at the corresponding position | Try a soft stagger of about 0.2–0.8 seconds; restrained, decaying local feedback predominates |
| Bird Pass · 小鸟掠枝 (a small bird brushing the branch; click / explicit touch activation / keyboard activation) | The current group receives clearer, brief but not exaggerated displacement or angle feedback, then quietly returns to place | The corresponding local area responds almost immediately, followed by a weak small tail wave | Try about 0–0.2 seconds to start the response; the wave line's afterglow may fade naturally later than the photographs come to a complete stop |

Stagger, naturalness and interaction priority

No mechanical one-to-one mapping: photograph micro-movement is a possible source of disturbance, not something that must drive the wave in sync every time; ambient events allow staggered, random but constrained intervals, and complete silence is also allowed.

Active interaction must be perceptible: clicks, explicit touch activation and keyboard activation should give timely feedback, and explicit operations are not discarded by random probability. The ripple spreads from the local position below the current group and leaves a moderate afterglow after the photographs settle.

Light interaction must not compete with scrolling: mouse hover or a light brush may serve as a breeze trigger; touchscreens must not rely on hover alone, and light-swipe recognition must not intercept the user's normal vertical scrolling or conflict with the time axis's primary gestures. Decorative feedback cannot replace real click, selection or focus behaviour.

Ripples follow locality and decay: wave peaks corresponding to different moments and different groups have stagger and phase differences; influence is mainly on neighbouring segments, passing slightly to both sides and then decaying, without driving the whole horizontal line to shake together.

Restraint over frequency: the average of 2–4 seconds is not a metronome to be strictly enforced; longer silences are allowed, as is reducing or stopping autonomous animation because of visibility, device performance or user settings. No persistent normal-state shaking at two or three times per second.

Accessibility first: support a static or greatly simplified alternative for prefers-reduced-motion; keyboard, touch and mouse can all obtain the necessary interaction feedback; the ripple itself is not the only means of conveying information, and footer text and links stay stably readable at all times.

Quantitative parameters to be verified

The average micro-movement interval and internal rhythm, the displacement/rotation amplitude of different interaction levels, the response delay of Breeze and Bird Pass, the ripple amplitude and wavelength, the local influence range, the propagation and afterglow decay durations, the stacking cap when several groups are interacted with at the same time, and the fallback rules for low-performance devices and reduced-motion scenarios are all determined through prototypes and on-device testing. The poetic metaphor is not turned into concrete special effects or complex physical simulation ahead of time.

## Owner-confirmed closure prototype · 2026-10-25

After the existing half-screen reveal and three-screen gathering, one additional viewport height drives the reversible closure. Stacks loosen toward the same leftward direction, rise slightly and shed rear members. The first three available members per collection remain as loose residual groups; this is a visual preview, not a reduction of collection membership. The time axis fades into the divider at the same height before the divider settles lower, avoiding two separated replacement lines.

Only stable closure permits ambient motion: each group's first disturbance and subsequent intervals are staggered within 2–4 seconds, with quiet intervals and optional weak delayed wave responses. Hover/touch movement uses approximately 0.4-second wave delay; explicit click/tap/keyboard activation responds immediately. Wave packets remain local, damped and capped at four. Reverse scrolling clears ambient state and restores the deterministic transitional pose. Reduced motion keeps the divider and photographs static while preserving readable activation feedback. These are confirmed first-prototype settings; visual acceptance and physical-device tuning remain pending.

Latest owner correction (2026-10-25): the third scene must recover the independent river-style photographs of the first scene, above the brand, instead of the previously implemented bottom groups. The controller now releases selected real representatives into the same shared right-to-left flow and bob/sway behavior; other members depart. The upper placement supersedes the second-review bottom-row composition without changing source membership. The stable legal band and low-amplitude wave divider remain at the end of the scene, with localized photo-triggered wave feedback. Reverse scrolling restores the scroll-driven release pose rather than preserving autonomous elapsed motion.

Interaction correction (2026-10-25): the closure photographs, continuous leftward flow and local wave responses activate over the same final visible/usable interval as the footer, starting at exit progress 90%, rather than requiring an exact 100% endpoint. This removes the visible-but-inactive interval. Reversing below that interval clears autonomous motion and wave packets, restoring the scroll-driven geometry. The timeline overlay relinquishes pointer hits once inert. At the absolute endpoint the existing upper river and wave divider were reproduced as visible; the report of total absence was not reproduced there in Chromium. Actual pointer-hit and decoded-image checks now cover both the near-end interval and the endpoint, including local-photo sources. No increase in wave intensity or change to accepted scene travel distances is implied.

A genuine exploration interval now precedes the one-height exit. The accepted gathering and exit travel distances are preserved. New body positions and the exploration interval are prototype corrections, not changes to the original six-phase narrative or claims of final visual approval.

---

## Owner single-photo interaction correction · 2026-10-25

The latest owner requirement makes an individual displayed photograph the unit of pointer, touch and keyboard feedback. Activating or brushing one photograph perturbs only that photograph; membership in the same collection must not move its peers. Other photos continue their existing river motion. The earlier collection-wide prototype disturbance is superseded.

Environmental timing and active disturbances are now keyed per card, without retaining removed cards. A photo still generates a bounded local wave packet at its own horizontal location, and the existing local propagation/decay rules remain. Reverse scrolling clears autonomous state. The browser regression compares an actual single-photo click against an untouched trajectory and includes other members of the same collection, distinguishing intended river flow from accidental shared activation.

---

[08 Spring Rain Gathering](08-Spring-Rain-Gathering) · [Home](Home) · [10 Timeline Exploration](10-Timeline-Exploration)
