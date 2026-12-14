# AGENTS.md

Instructions for AI coding agents (and humans) working on this repository. Read [README.md](README.md) first for the project overview, site map and content model.

**The rules shared by all Tknika Hugo sites** (stack, accessibility, no cookies, no hardcoded URLs, don't invent facts, every language, Hugo/Tailwind gotchas, how to verify a change) are in `CLAUDE.md` in the parent workspace folder (`tkn/CLAUDE.md`, outside this repository). This file only covers what is specific to CyberLehia, and wins where the two differ.

## Project in one paragraph

Trilingual (Basque `eu` = default at `/`, Spanish `es` at `/es/`, English `en` at `/en/`) static site for the CyberLehia cybersecurity CTF championship, theme in `themes/cyberlehia`. The production domain is `cyberlehia.fpeuskadi.eus`.

## Commands

```sh
hugo server                              # dev server on http://localhost:1313
hugo --gc --minify --baseURL https://tknika.github.io/cyberlehia/ -d /tmp/out   # subpath build check: links must start with /cyberlehia/
```

Visual changes: check at ~1440px, ~1024px and ~390px wide.

## Site-specific rules

1. **The English version is deliberately shorter** (it is for readers who cannot take part): *About CyberLehia* and *Press room* are single pages, and participate/rules/prizes, the photo gallery, videos and testimonials have no English page. Keep that when updating; the language switcher falls back to the closest translated ancestor. The English legal pages start with a note saying the Basque and Spanish versions are the binding ones. (The `home2`–`home4` drafts exist only in eu/es.)
2. **Stable URLs from the old WordPress site:** the legal pages (`lege-oharra`, `pribatutasun-politika`, `cookie-politika`, `es/aviso-legal`, `es/politica-de-privacidad`, `es/politica-de-cookies`) and `aurreko-edizioak` / `es/ediciones-previas`.
3. **Facts from the organisers** include prizes, results, testimonials and press coverage; placeholders are "Laster" / "Próximamente" or `{{< note >}}`.
4. **Third parties:** the only one is the YouTube embed (youtube-nocookie), used when no self-hosted `video.src` is set (the cookie policy depends on it). `main.js` drives the background player with `postMessage`, never with the IFrame API script.

## Hugo conventions used here

- **Menus come from front matter** (`menus: main` / `footer`). The submenu parent is `identifier: ezagutu` (used in all languages).
- **Footer logos** come from `params.organizers` in `hugo.toml`: Tknika, Cyberzaintza and FP Euskadi. The Basque Government logo is not in the footer (asked in December 2026); its entry stays with `footer = false` because the draft homes read it.
- **Header logo** (asked in December 2026): the CyberLehia logo with the generic Basque Government logo under it, in its horizontal version (shield between the two names), as wide as the menu allows: it fills the gap up to the Spanish menu at 1024px and 1280px and up to the menu button on phones (320px, 360px, 400px). The narrow, stacked version next to the CyberLehia logo was tried and dropped because it looked too small; it is kept on draft home5. Both files (`images/logo-gobierno-vasco-white.png`, 640×76, and `images/logo-gobierno-vasco-vertical-white.png`, 425×321, transparent) are the negative version (white on black) from the official vector file the organisers gave in December 2026 (`_originals/escudo_GV_vectorizado_alta_calidad.ai`, a PDF with every version), rendered at high resolution with the black made transparent. Not linked (the block's link is the home); hidden on the draft homes that show `header_logo`. Use only `sm`…`2xl` or `min-[…]` under `lg` for its widths: arbitrary breakpoints above `lg` lose against the named ones.
- **Current edition:** `partial "current-edition.html"` returns the page with `current_edition: true`. Exactly one per language.
- **Section listing:** `section.html` renders the `_index.md` body, then cards of the child pages ordered by `weight` (`sort: desc` reverses the order, as used for previous editions).
- Goldmark `unsafe = true` is enabled, so raw HTML in Markdown and front matter strings (`| markdownify`) is allowed.

## Styling conventions

- Use the theme tokens: `bg-ink-950 … ink-100`, `text-cyan`, `text-pink`, `text-violet`, `bg-brand`, `text-lime`, plus `font-display` / `font-mono`. Fonts are in `static/fonts/`. Don't introduce new hex colours in templates; add a token to `@theme` if one is really needed.
- Reusable component classes live in `@layer components` in `main.css`: `container-site`, `btn-primary`, `btn-ghost`, `card`, `eyebrow`, `text-gradient`, `bg-grid`, `prose-cyber`, `video-bg`.
- **Links between pages.** The big cards (`_partials/card.html`) are only for a parent page linking to its subpages (section listings). To send the reader on from a page, end it with two compact blocks side by side: `{{< next-links >}}` wrapping two `{{< next "/path" >}}One sentence tying this page to that one{{< /next >}}` (content path without the language). Pick the two pages the reader should logically read next and write the sentences in both languages. Inline links inside a sentence are fine.
- **Registration ("Parte hartu" / "Participa", i18n `takePart`)** is on the home: in the middle of the video, under a phrase inviting to take part (`hero: {title, button, url}` in both home `_index.md`; the phrase is white, in the main menu's font (`font-mono`, uppercase), over a blurred dark band that keeps its contrast over the video; the page's `h1` stays screen-reader only) and under the active phase (`timeline_button`). Both go to `registrationURL` and show the external-link icon (`_partials/icon-external.html`). It is not in the header (tried and removed in November 2026).
- **Buttons to other sites open in a new tab** (asked in November 2026, mainly for the registration form): the registration buttons (`{{< register >}}`, the home `cta`, `benefits` and `timeline_button`), `{{< button >}}` with a full URL and the header's `utility` menu get `target="_blank" rel="noopener"` plus a screen-reader note (i18n `newTab`) and, on the home registration buttons, the external-link icon when `_partials/is-external.html` says the URL is http(s) to another host. Internal paths, `mailto:` and downloads stay in the same tab. Use that partial for any new button that can point outside the site.
- **Cyberzaintza is always a link** to its website (asked in November 2026), opening in a new tab: write `{{< cyberzaintza />}}` in the text, or `{{< cyberzaintza >}}Cyberzaintzak{{< /cyberzaintza >}}` for an inflected Basque form. The URL is `cyberzaintzaURL` in each language's params in `hugo.toml` (also used by the footer logo, through `url_param`). Spell it *Cyberzaintza*, not *CyberZaintza*. Video titles inside `{{< videos >}}` stay plain text (the tile is already a link).
- **The Deputy Ministry for Vocational Training is a link too** (asked in November 2026), opening in a new tab: wrap its name in `{{< lanbide-heziketa >}}…{{< /lanbide-heziketa >}}` (*Lanbide Heziketako Sailburuordetza(k)* / *Viceconsejería de Formación Profesional* / *Deputy Ministry for/of Vocational Training*). URL: `lanbideHeziketaURL` in each language's params in `hugo.toml`. Both links follow the page language: the Basque sites on Basque pages, the Spanish ones on Spanish and English pages. Link every mention in the presentation texts, but only the first one on the legal and accessibility pages, which repeat the name many times. Generic uses of "Lanbide Heziketa" / "Formación Profesional" / "Vocational Training" (students, schools…) are not linked.
- Markdown output is wrapped in `.prose-cyber` (shortcodes like `timeline`, `gallery` and `youtube` add `not-prose`). Prose link styles only apply to `<a>` without a `class`.
- Reduced motion: animations use `motion-reduce:`; the background video is never loaded (see below).
- The site is dark-only (`color-scheme: dark`).

## Home page specifics

- The background video area is `.video-bg` (`container-type: size`). The YouTube iframe is sized to *cover* using the picture ratio of the current video (≈2.25:1 letterboxed inside 16:9) and scaled ×1.2 to crop YouTube's UI. If the video changes, recompute the `width`/`height` in `main.css`. A self-hosted MP4 (`video.src`) uses `object-cover` and needs no maths.
- The HTML never downloads video: the poster `<img>` is the hero. `assets/js/main.js` attaches the video after `load` (when idle), and only without reduced motion, Save-Data or 2G. The self-hosted `<video>` uses `<source data-src>` + `preload="none"`; the YouTube iframe is created from `data-youtube-id`. Either one is created only while the hero is on screen and the viewport is ≥ 768px (re-checked on resize: narrowing pauses it and shows the poster again), fades in only once it is playing, and pauses off-screen or in a background tab.
- To make the self-hosted loop from an original file: `scripts/encode-hero-video.sh <file> [start] [duration]` (needs ffmpeg), then set `video.src` / `video.webm` / `video.poster` in both `_index.md` files.
- The home body lives in `_partials/home-main.html` (`home.html` only calls it). **Draft homes** `/home2/` … `/home5/` (and `/es/…`) are pages with `layout: home-variant` that render the real home's content plus the promoters' logos: above the phases (`hero_partners`, home3), or the Basque Government logo via `header_logo` (read by `_partials/header.html`): inside the header, euskadi.eus style (home4), or on the left of the language bar, instead of the tagline, with `position: topbar` (home2). home5 (`logo_below: true`, asked in December 2026) puts the header's stacked Basque Government logo under the CyberLehia logo instead of next to it; the header grows to fit them. `hide_cta`, `hide_video` (still image only) and `timeline_button` (a button under the active phase; without `url` it goes to `registrationURL`) are also available; `header_logo.url` overrides the logo link. They are `noindex`, out of the sitemap and not linked from anywhere; delete `content/*/home2.md` … `home5.md` (and the layout and template code, if unused) once a version is chosen.
- **Call to action over the video (`cta` in both home `_index.md`):** optional, for the moments when there is something to announce (registration open, final, results…). Fields: `eyebrow`, `title`, `text`, `button` + `url` (content path or full URL; without `url` it goes to `registrationURL`), and an optional secondary `link` + `link_url`. Change it in both languages for each phase; remove the whole block when there is nothing to announce. Keep it short: on phones it must fit above the phases panel (check at ~390px). The lighter alternative, used now, is `timeline_button: {label, url}` in both home `_index.md`: a button under the active phase of the timeline (without `url` it goes to `registrationURL`).
- **Rules button in the benefits block (`benefits.rules` in the eu/es home `_index.md`):** `page` (content path) and `button` (label) add a secondary button to the rules next to the registration button. Remove `rules` to hide it. The English home has no benefits block.
- The phase bar under/over the video is informative only (no links). `status: active` gets the cyan→pink top line and a pulsing dot.

## Git & CI

- Work on a branch and open a PR; the workflow builds PRs (without deploying) so you can see build errors.

## Open items (as of 2026-10)

- 4th edition: the organisers' first, provisional version (PR #3, November 2026) gives approximate phase dates, the final on 17 March in Bilbao, the new phase 2 tests and points, and the new rules (`4-edizioa/_index.md` and `faseak-eta-oinarriak.md`, Spanish translated from the Basque). Still pending: the final's details ("Laster" / "Próximamente"), the programme and prizes; the warning note on "Faseak eta oinarriak" still says the rules are 2026's. The registration phase text has a visible placeholder, **ESTEKA GEHITU** / **AÑADIR ENLACE**, to be replaced with the new form link (published like that on purpose).
- Accessibility statement (`irisgarritasuna.md` / `es/accesibilidad.md`, required by RD 1112/2018, self-assessment of 2026-11-24): "partially compliant" because of the untagged final programme PDFs, photos without descriptions in the galleries and YouTube videos without transcripts. When one of those is fixed, remove it from both pages and update the review date; review the statement at least once a year. The contact email (`cyberlehia@tknika.eus`) and the Basque Government complaint procedure must be confirmed by the organisers.
- FP Euskadi logo is a small 111×109 PNG from the old site; replace it with an SVG or larger PNG if available.
- The cookie policy was rewritten in November 2026 to match reality: no cookies; the YouTube player only stores technical data (localStorage/IndexedDB on youtube-nocookie.com) once a video plays. If anything that stores data is added (analytics, another embed), update it in both languages first. A legal review is still advisable.
- `registrationURL` points to last edition's (expired) LimeSurvey form; update it with the new survey ID.
- Press dossier PDFs (`static/docs/`, eu/es/en, built by `scripts/press-kit/build.js`) follow the website since November 2026: the 4th edition's format (new phase 2 tests, final scoring) and 2027 calendar, with the 2026 figures. One placeholder is left, marked with a pink dashed border: the increase in women (`%XX`, set `womenPrev` with an earlier edition's figures). Fill it and rebuild; update the calendar and figures whenever the website changes.
- Home background video: YouTube (youtube-nocookie, driven by `postMessage`, no cookies). It loads by itself on desktop and its player stores technical data in the browser (localStorage/IndexedDB), which the cookie policy declares. Strictly, that may need consent; a consent box was tried and rejected by the organisers (November 2026), who chose to keep the video without it. Replacing it with a short self-hosted loop (`video.src`, see `scripts/encode-hero-video.sh`, needs the original file) removes the question; update the cookie policy in both languages then.
