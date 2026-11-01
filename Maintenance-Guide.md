# Wiki Maintenance Guide

[Source Map](Source-Map) · [Home](Home)


## Source Authority and Scope

The current basis for the official site design is the *Pebril Pre-release Official Website Design White Paper* (《Pebril 预发布官网设计白皮书》) v0.3 provided by the user. This Wiki splits that original text completely by topic, retaining the original distinctions between confirmed, candidate and to be verified.

The product philosophy comes from `docs/design-philosophy.md` in the product repository. The four English pages in the Wiki are reading snapshots; the maintained original text in the development repository, together with its product specifications, plans and API contracts, continues to determine the scope of technical delivery. No separate technical specification or release plan is created here.

If the white paper and the product vision differ in scope, timing or technical status, the specific differences should be recorded and checked against the maintenance specification, and the vision is not upgraded into a release commitment. This time, no legacy prototype capabilities or early chat suggestions were mixed into the body of the white paper.

## One Location for Each Rule

- Brand copy is maintained in "Brand and Copy"; typefaces and candidate colour values are maintained in "Visual Baseline".
- Photo exposure, density and envelope are maintained in "First Screen and Photo Layout".
- The six-stage sequence is maintained in "Scroll Storyboard"; the gathering rules are maintained in "Spring Rain Gathering"; the footer motion is maintained in "Willow and Stream".
- Time coordinates, labels and focus behaviour are maintained in "Timeline Exploration".
- Shared implementation principles are maintained in "Design System"; cross-viewport and accessibility requirements are maintained in "Responsive and Accessibility".
- "Design Status" is the status index. When a design status changes, update the related topic pages at the same time; the index refers to the details by link.

The original text contains necessary repetition across the storyboard, the detailed rules and the status summary. This round retains that content; when detailed rules are updated later, update the topic details first, then check the storyboard and status summary for consistency, so that the three locations do not end up with different parameters.

## How to Use Design Status

| Status | Meaning |
|---|---|
| Confirmed principle | A design baseline has been established; this does not mean implementation is complete or acceptance has passed |
| Candidate option | Colours, technology choices or implementation approaches that are not yet frozen |
| Prototype starting point | Values or ranges used for experiments, which may be adjusted based on verification |
| To be verified | A decision requires checking through a prototype, real devices or data semantics |
| Long-term vision | A product direction that cannot be treated as a delivery requirement for this round |
| Historical archive | Used for traceability only; no longer a current rule |

For example, "an average micro-motion of 2–4 seconds" is a prototype starting point and must not be rewritten as a fixed rhythm; five photos is the upper limit for the foreground preview, not a limit on the capacity of the photo set.

## Routine Change Workflow

1. From the home page, find the topic page and edit the corresponding rule directly, rather than appending another duplicate white paper.
2. Keep qualifiers such as "candidate", "approximately" and "to be verified"; when a status changes, state the basis for it.
3. Check related pages and the status index; when adding or renaming a page, update the home page, the source map and the links.
4. In the changelog, record the date, the pages changed, the decision and the basis for verification. Pure typo fixes may be noted briefly.
5. Source snapshots and historical drafts remain unchanged. When a new version of the white paper is received again, save a snapshot of the new version, then merge item by item, so as not to overwrite historical sources.

The Wiki is a set of local Markdown files that can be browsed and maintained with any Markdown-capable editor; no separate Wiki service is deployed, and no additional runtime dependency has been introduced.

---

[Source Map](Source-Map) · [Home](Home)
