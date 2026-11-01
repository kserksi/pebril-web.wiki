# Journal Design

[Wiki home](Home) · [Previous page](12-Design-System) · [Next page](14-SEO)

> Source: official site design white paper v0.3 · Chapter 11 of the original white paper; rewritten on 2026-11-01 to match the actual implementation.

<a id="s-11"></a>

The Journal is Pebril's public development-notes space.

It covers product design, the development process, technical implementation, interaction exploration, version changes and major design decisions.

## Implemented form (2026-11-01)

- **Static generation, separate source**: `journal-src/` is the Hugo source (`hugo.toml`, `layouts/`, `i18n/`, `assets`), generated into `journal/` at the site root, in the same domain and the same directory as the statically hosted official site, with no server-side dependency.
- **Build**: run `tools/bin/hugo --source journal-src --cleanDestinationDir` at the repository root (Hugo v0.169; the binary is not committed to the repository, see `tools/README.md`). The rest of the website needs no npm or build step.
- **Bilingual, Chinese authoritative**: `content/zh/` is the source text and `content/en/` the parallel translation; the two editions point at each other with `hreflang`, and `x-default` points to the Chinese page. The default language, Chinese, carries no language prefix; English lives at `/journal/en/`.
- **Routes**: the index is `/journal/`, articles are `/journal/<slug>/`, and the English counterparts are `/journal/en/…`; RSS at `/journal/index.xml` and `/journal/en/index.xml`; plus `/journal/sitemap.xml`.
- **Discovery chain**: the root `sitemap.xml` lists `/journal/` and the article pages with `hreflang` alternates; `llms.txt` gains journal entries; `robots.txt` is unchanged.
- **Chinese navigation** uses 「手记」(notes), while the section title stays Journal.

## Typography

It shares the brand colours and type system, but puts long-form reading first: a 40rem reading column, system sans-serif body text, 霞鹜文楷 (LXGW WenKai) headings, hairline dividers. The homepage's large-scale scrolling narrative animation is not brought in.

The heading typeface is a separate subset: `journal-src/tools/build-kai-font.sh` collects characters from 「article titles + markdown headings at every level + fixed strings in templates」, and generates `journal-src/static/fonts/pebril-kai.woff2` (about 12KB) from the full LXGW WenKai 1.522. **After adding or renaming a heading, the script must be run again**, otherwise the new characters fall back to KaiTi. The Manrope used for Latin text reuses the site's self-hosted `/assets/fonts/manrope.css`.

## Editorial stance

Public articles must clearly distinguish what is **already done**, what is **already decided** and what is **still being figured out**. The first piece, 《Why Pebril Exists》, covers the project's origins, its name and its values, and closes by stating that what is written there is intent, not features already delivered.

The prose leans toward the essay, with little jargon or engineering slang; technical details are left to later implementation-oriented journal entries.

## Transitions between pages

A journal navigation is a very light breath rather than a hard cut: `journal.css` uses a pure-CSS cross-document view transition (`@view-transition { navigation: auto; }`); the outgoing page settles in 160ms and moves up 4px, and the new page fades in over 180ms starting 10px below after 170ms; the two page snapshots deliberately do not overlap, so text does not ghost, and the easing matches the site (`cubic-bezier(.2, .75, .2, 1)`). The brand word Pebril carries `view-transition-name: journal-brand`, keeping its position continuous across the index, the articles and the Chinese and English editions, like the same sheet of paper turning over. Under `prefers-reduced-motion: reduce` the transition does not play and the page arrives directly.

This set of transitions relies on no scripts and continues to satisfy the journal's `script-src 'none'`; browsers that do not support view transitions jump instantly, quietly, and the page itself is unaffected.

「返回官网」(back to the official site) takes the same path: the homepage has also joined cross-document transitions, with the old page settling in 120ms and the new page fading in over 180ms after 90ms, and on landing Prelude still begins its own sequence from the loading state. The homepage's `@view-transition` rule is inlined in `index.html` (allowed by a CSP hash), because this rule has to be in place at the first style parse, otherwise it is occasionally skipped on fast networks.

## Security and deployment

Journal pages carry no scripts (CSP `script-src 'none'`), reference only first-party styles and fonts, and request no third-party resources. On deployment, publish them same-origin with the homepage, and do not make `journal-src/` (the source) public together with `content/`.

---

[Wiki home](Home) · [Previous page](12-Design-System) · [Next page](14-SEO)
