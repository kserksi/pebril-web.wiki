# Unified Design System

[11 Local Photo Demo](11-Local-Photo-Demo) · [Home](Home) · [13 Journal](13-Journal)



> Source: official site design white paper v0.3 · Chapter 10 of the original white paper. The original's confirmed, candidate and to be verified statuses are retained.

<a id="s-10"></a>

Pebril adopts the Single Source of Truth (one single source of truth) principle, and takes One System, Adaptive Everywhere (one system, adaptively presented) as its responsive implementation goal.

Each shared rule, resource and behavior should have only one authoritative location of definition. Site-wide colors, fonts, spacing, corner radius, shadows, animation parameters and responsive constraints are managed through centralized design Tokens or corresponding shared modules. After a public parameter is modified, its dependent components should automatically receive the update, avoiding cross-page duplication and manual synchronization.

This does not mean that all configuration, components and business logic must be crammed into the same file, or that any functional change is guaranteed to involve only one file; what is really pursued is that when a shared rule is modified, only its authoritative definition is modified.

<a id="s-10-1"></a>

## 10.1 Main Components

Color Tokens

Typography Tokens

Layout Tokens

Motion Tokens

Icon System

Shared Components

The homepage, Journal and future applications share the foundational design specifications as much as possible.

<a id="s-10-2"></a>

## 10.2 Icons and Assets

The Logo, icons and lines suited to vector expression preferentially use SVG.

Photos use bitmap formats with appropriate compression and responsive handling.

Body text remains native HTML text; large blocks of text are not converted into images or SVG outlines.

<a id="s-10-3"></a>

## 10.3 Animation Technology Candidates

Complex animations preferentially evaluate:

GSAP

ScrollTrigger

GSAP Flip

GSAP matchMedia

The animation library is responsible for executing motion; the brand's own Motion Tokens determine the rhythm and style of motion.

These are preferred candidates; the official library versions and implementation approach are not yet frozen.

<a id="s-10-4"></a>

## 10.4 Single Authoritative Source for Assets and Components (v0.3)

Brand colors and typography: maintain color roles, font roles, sizes and spacing in a unified Token definition, and do not repeatedly hard-code the same values on each page.

Icons and static assets: share the same authoritative set of assets and the same referencing approach; preferentially use SVG to express marks and line graphics, and use suitable bitmap formats for photos as needed.

Photo river and timeline: PhotoRiver, PhotoCard, Timeline etc. serve only as suggested shared component boundaries; it is not presupposed that they are implemented or that these file names must be adopted; the same purpose is not duplicated into independent components by device model or photo ratio. Photo source is separated from size calculation, spatial layout and motion execution; the authoritative definitions of the elastic envelope and the six-stage narrative are shared.

Motion and responsive layout: share the six-stage state machine, the progress model and Motion Tokens; layout calculation and animation execution may be encapsulated separately, but reference the same set of semantic parameters.

Official site and Journal: reuse the foundational visual system as much as possible; reading-oriented pages are allowed to avoid the complex motion specific to the homepage.

Shared configuration should maintain clear responsibility boundaries. Colors, fonts, layout, motion etc. may be stored in separate modules and provided through a unified entry, without establishing a giant configuration file that is hard to understand and modify.

<a id="s-10-5"></a>

## 10.5 Maintenance Cost and Criteria for New Abstractions (v0.3)

Pebril is currently maintained mainly by one developer. When implementing a new design or special adaptation, first confirm whether it can be accomplished through existing layout constraints, shared components or unified parameters; then weigh whether the added complexity brings genuinely perceptible value.

Do not create multiple complete sets of pages just because there are many kinds of devices, nor introduce animation implementations requiring long-term repeated maintenance for slight visual differences. When there are genuine interaction, accessibility or performance problems, localized exceptions may be made, but exceptions should remain testable, explainable and as small in scope as possible.

---

[11 Local Photo Demo](11-Local-Photo-Demo) · [Home](Home) · [13 Journal](13-Journal)
