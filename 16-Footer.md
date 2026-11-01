# Footer

[15 Responsive and Accessibility](15-Responsive-and-Accessibility) · [Home](Home) · [17 Design Status](17-Design-Status)



> Source: official site design white paper v0.3 · Chapter 14 of the original white paper. The original's confirmed, candidate and to-be-verified statuses are retained.

<a id="s-14"></a>

The footer closes the brand narrative.

It mainly contains:

Pebril / 溪石

你的图片，自有归处。(your images, a place of their own)

as well as Journal, GitHub, X, and the necessary privacy and legal information.

The connection between the footer and the timeline is a continuation in visual imagery, not a functional conversion of the timeline directly into the footer. The timeline's main line may gradually weaken into a low-amplitude wave divider; above it, a few residual photos and the divider form a local, time-offset echo of "Willow Tips and Stream" (see [Section 7.4](09-Willow-and-Stream#s-7-4)).

The footer itself must stay clear, stable and easy to operate. The wavy line takes no additional interaction priority, and it does not affect the reachability of links such as Journal, GitHub and X.

## Implemented local closure · 2026-10-25

The three project actions belong to the third scene. The duplicate discovery link has been removed; its GitHub destination remains available through the rounded-square GitHub entry. It contains the brand, existing approved slogan, truthful development status, stable action links, native local-photo privacy disclosure and the repository's MIT/copyright attribution. The back-to-top control was removed following the owner's second visual review. The footer replaces the earlier generic photography attribution bar. No reference-image prose was copied.

Owner-confirmed destinations: Journal `/journal`; X `https://x.com/pebril_dev`; GitHub `https://github.com/kserksi/Pebril`. The owner explicitly selected link wiring only for Journal in this iteration: no Journal content page or placeholder was created, so the local static preview does not implement that route. The fixed header is absent from scene two; third-scene actions use responsive rounded squares. The legal/privacy band is sized by its contents near the bottom, with the stream divider above it. Following the latest owner correction, independent river photos return above the brand instead of remaining at the bottom. Privacy opens as a native floating text popover, closes by Escape/outside activation or its close control, and does not enlarge the legal band. Privacy wording describes browser-session preview and capture-date reading, with no upload or persistent storage.

---

Owner correction (2026-10-25): the ripple status is visually clipped instead of adding explanatory phrases such as hover/click feedback to the footer. Pointer, touch and keyboard actions still produce the same photo/wave response; equivalent status remains available to assistive technology. The copyright and privacy controls remain visible and the legal band stays compact.

Project actions now respond with a restrained lift and tint on hover or keyboard focus, then a small settling/press response on activation. The prototype uses 220 ms transitions, approximately 2 px lift and a 0.985 press scale, without bounce or continuous decorative animation. Reduced motion keeps color/focus feedback and omits displacement. Destinations and rounded-square geometry are unchanged.

---

[15 Responsive and Accessibility](15-Responsive-and-Accessibility) · [Home](Home) · [17 Design Status](17-Design-Status)
