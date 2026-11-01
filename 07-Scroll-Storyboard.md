# Memory in Motion: Six-Phase Storyboard and Scroll Behavior

[06 First Screen and Photo Layout](06-First-Screen-and-Photo-Layout) · [Home](Home) · [08 Spring Rain Gathering](08-Spring-Rain-Gathering)



> Source: Official website design white paper v0.3 · Chapter 7 of the original white paper. The original text's confirmed, candidate and to-be-verified statuses are preserved.

<a id="s-7"></a>

<a id="s-7-1"></a>

## 7.1 Motion Definition
Memory in Motion — 流动的记忆 (flowing memories)

This is the most important visual interaction on the Pebril homepage.

The same batch of photographs goes from the freely flowing state of the first screen, first emerging gradually from half-hidden into full view as the user scrolls down, then, in the manner of 「春雨成河」(spring rain becoming a river), joining local collections one by one, condensing into photo collections, and finally forming, together with the timeline of the second screen, a stable temporal order.

The whole process is led by user scrolling.

The animation supports both forward and reverse change, and does not force playback for a fixed duration.

<a id="s-7-2"></a>

## 7.2 Six-Phase Storyboard

Detailed specification: [Spring Rain Gathering](08-Spring-Rain-Gathering) · [Willow Tips and Streams](09-Willow-and-Stream)
### Phase 0 · Quiet Flow

Initial state of the first screen: half-hidden memories

Brand, Slogan and introductory text occupy the visual center.

The photographs are staggered in height at the bottom of the first screen, naturally cropped by the lower edge of the viewport; the three visual exposure tiers use 50% / about 25% / 15% as their current upper limits and reference targets; see [Section 6.2](06-First-Screen-and-Photo-Layout#s-6-2) for the specific definitions.

The photographs have no obvious individual focus, and the brand copy keeps visual priority.

Photo display size is constrained by the elastic envelope space; different original ratios keep their own contours and comparable visual weight, and are not forced into uniform 16:9 cards.

The image river flows slowly in the same direction as a whole, and each photograph superimposes a slight, continuous and constrained individual micro-movement, like fallen leaves in a stream.

The timeline has not yet appeared.

Emotional keywords: faint, quiet, flowing.

### Phase 1 · Gentle Gathering

The user begins to scroll down: first fully revealed, then naturally converging

The first-screen text shifts slightly upward or fades out, and the half-hidden photographs at the bottom gradually enter more visible area as the user scrolls.

Only after the entire photo river has been fully and completely revealed, and the user continues to scroll, does photo gathering begin; the whole is not gathered up in advance before the photographs have been seen clearly.

Autonomous flowing gives way smoothly to scroll-progress control, avoiding photographs jumping back to a preset starting point, stopping abruptly or turning sharply.

Each photo collection first selects a representative leading photograph; the leading photograph is the first to move slowly downward from its current visual position along a soft curve while gradually shrinking, indicating the direction of local convergence.

The motion metaphor transitions from 「溪流中的落叶」(fallen leaves in a stream) of the first screen to 「春雨逐滴归点」(spring rain returning drop by drop to its point). The earlier flower-like soft arc may serve as a path reference, but does not form a figurative flower or raindrop.

Emotional keywords: revealing, approaching, drawing in, natural.

### Phase 2 · Gentle Alignment

Photographs gather one by one: the photo collection takes shape

The leading photograph moves down; when it forms an overlap of about 20% with the adjacent photograph, the second begins to move; then the third, fourth and fifth join in turn. 20% is the current visual target; the actual measurement basis and tolerance remain for prototype verification.

During displacement the photographs gradually shrink and reduce their rotation amplitude, finally forming a slight fan-shaped stack of at most five clear foreground photographs, rather than a complete overlap or an exaggerated playing-card fan.

When the second and third begin to gather and the outline of the photo collection is initially established, a small number of weakened background layers symbolizing the remaining photographs in the collection slowly emerge from behind the foreground, completing the visual depth around the time the fifth settles into place; layering and low contrast are preferred, with restrained blur used when needed.

Five is only the upper limit of the visible preview, not the actual capacity limit of the photo collection. If there are fewer than five, the actual number is shown; more photographs still belong to the collection, and not every one is required to be rendered as a separate background card.

Multiple photo collections may condense with a slight stagger, but they belong to the same continuous scroll narrative; the timeline begins to appear slowly as the photo collections gradually take shape, without waiting for all photo collections to be fully formed.

The slight stacking and alignment discipline of 「卡牌式整序」(card-like ordering) is retained, but the overall dominant imagery is 「春雨凝聚成集」(spring rain condensing into collections), without forming water-drop entities, collision effects or mechanical queuing animation.

Emotional keywords: drop by drop, condensing, layered, settling into order.

### Phase 3 · Timeline Reveal

The second screen takes shape: photo collections and timeline stabilize in sync

The timeline gradually increases its visibility in the middle of the frame at a relatively fixed layout anchor; it does not fly in from the edge, nor move or scale substantially.

The photo collections gradually move down along their own trajectories and stop above the timeline, aligned with the corresponding real time positions, keeping appropriate breathing space, and without visual collision or bouncing against the timeline.

Timeline reveal and photo-collection settling share the scroll progress and proceed with partial overlap: while the photographs form order, the time structure that carries them also gradually becomes clear; it is not first completing one and then playing the other segment.

The time scale, the correspondence between collections and time positions, and the second-screen heading and hints are then gently filled in; the stable state can enter timeline interaction directly.

In the final default state, no persistent connecting lines from photo collections to the timeline are drawn; the relationship is expressed through spatial alignment; auxiliary association is shown only on explicit focus or selection, see [Section 8.3](10-Timeline-Exploration#s-8-3).

The timeline should present a feeling of 「它原本就在这里，只是现在被看见」(it was always here, only now it is seen).

Refer to the restrained Apple-style product presentation rhythm, but keep Pebril's own visual language.

Emotional keywords: appearing, stable, precise.

### Phase 4 · Quiet Dissolution

Continue scrolling down: released from photo collections into a river

The second screen first keeps enough stable browsing space; as the user continues to scroll down, the photo collections release their slight fan-shaped stacking, and the foreground photographs gradually return to independent photographs with different contours and postures.

The weakened background layers gradually recede, and the independent photographs re-form the same-direction slow flow that echoes the first screen; the one-by-one gathering of 「春雨成河」 is not played back in full reverse.

The river is mainly horizontal flow, supplemented by a slight upward stretch, gradually releasing the whitespace above the footer. Most photographs exit successively along their original flow direction, without suddenly scattering or collectively fading away.

The first three representative photographs of each photo collection are retained as looser local residual groups (the real number when actually fewer than three), no longer keeping the complete photo-collection structure; they leave a visual afterglow near their original time positions, with a form reminiscent of the tender buds at willow tips, rather than composing figurative water ripples.

The timeline's scale, labels and interaction emphasis gradually weaken, while the main line retains a steady spatial anchor and slowly transitions into a soft wave divider with low amplitude and long wavelength above the footer.

The main exiting motion is still uniformly controlled by scroll position and is reversible; the timeline and the footer have a visually continuous relationship, and not all timeline sub-elements are forced to deform into footer components. See [Section 7.4](09-Willow-and-Stream#s-7-4) for the specific implementation.

Emotional keywords: loosening, receding, stretching, leaving a trace.

### Phase 5 · Quiet Closure

The footer appears: the quiet afterglow of willow tips and streams

The footer brand name, Slogan and links such as Journal, GitHub and X emerge gently in the stable whitespace, no longer creating a new animation climax.

The small groups of photographs retained above are nearly static, like tender buds at the ends of willow tips, undergoing weak, non-continuous natural disturbance only at appropriate moments.

The wave line below also serves as the structural separation between the last screen and the footer; at a few local positions, it makes rippling responses to the micro-movement of the photographs above or to user interaction that are not fully synchronized, with time difference and attenuation.

When the user explicitly clicks, touches or activates by keyboard, timely and perceptible feedback should be provided; in the non-active state long periods of quiet are allowed, and photographs are not required to trigger ripples with every micro-movement.

The linkage between the wave line and the photographs should not hinder reading, link clicks, focus visibility or page scrolling; under the system's reduce-motion setting, a static or significantly simplified presentation should be used.

The page as a whole is ultimately not absolutely still, but still with movement, moving without disturbing, leaving 「时间仍在向前、记忆仍有回响」(time still moves forward, memory still echoes) above the footer.

Emotional keywords: calm, echo, whitespace, afterglow.

<a id="s-7-5"></a>

## 7.5 On Transition Intensity
The following distinction is formally adopted:

The first half is responsible for revealing, the second half is responsible for closing.

From the first screen to the second screen, a relatively complete process of photo convergence, settling and timeline reveal may be used.

From the second screen to the footer, a visual performance of equal intensity should not continue to be created.

What users should remember most is the appearance of the timeline and the product experience, not the footer animation.

<a id="s-7-6"></a>

## 7.6 Scroll Behavior
Scroll animation must satisfy:

Progress is determined by the user's scroll position.

Reverse scrolling is allowed to restore previous states.

When scrolling stops, the composition and key positions of the scroll narrative remain stable; the footer's normal-state micro-movement in [Section 7.4](09-Willow-and-Stream#s-7-4) belongs to an independent and constrained afterglow layer, and does not advance scroll narrative progress.

The entire transition is not forced to autoplay.

Reading is not hindered by long scroll locking.

Autonomous photo movement and scroll control do not conflict; when entering or leaving the scroll narrative, photo positions and velocity perception connect continuously, avoiding abrupt jumps.

Different viewports share the same set of six-phase states and scroll progress model; animation coordinates should be calculated based on the scene container and its anchors in preference, not dependent on a single fixed pixel canvas.

When the viewport changes, motion distances, image density and necessary layout constraints may be adjusted, but no separate device-specific narrative implementation is maintained.

The specific scroll intervals, easing curves, movement paths and time ratios remain for the formal storyboard and prototype verification.

---

[06 First Screen and Photo Layout](06-First-Screen-and-Photo-Layout) · [Home](Home) · [08 Spring Rain Gathering](08-Spring-Rain-Gathering)
