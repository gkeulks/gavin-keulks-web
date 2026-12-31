# gavinkeulks.com

Gavin Keulks's professional site — writer and scholar. Astro, deployed to
**Cloudflare Workers** at **gavinkeulks.com**.

Separate project from the Martin Amis Web: its own repo, domain, and design
system. It shares that project's working conventions (Astro, self-hosted fonts,
Pagefind, the same verify loop and editorial standards).

**Every push to `main` publishes to the live site.** Workers Builds auto-deploys
in about 1–2 minutes. There is no staging. Commit accordingly.

## Status

All nine sections are built and live; there are no placeholders left. The site
replaced the WordPress page at `wp.wou.education/keulksg/`, preserving its
material and adding the sections below.

- **Home** — name, lede, portrait; a tinted band of the three book covers; a
  numbered "Currently Working On" list (*Flight* / Irish Traumatic Spaces / The
  Martin Amis Web, whose link now goes to Digital Work like the other two go to
  their pages, followed since 30 Dec 2026 by a second link, after a dot, to the
  live site — Gavin ruled the three stay, for the parallel with the three
  books). Redesigned Sept 2026; the old section index is gone, since
  the top nav already lists the sections. The portrait is **no longer the WOU
  studio headshot** — it is a 2013 frame of Gavin reading aloud from a
  manuscript, cropped 5:7, to lead with writer rather than professor. It and the
  Creative Work photograph were **swapped in Sept 2026**: the reading frame is
  the public image, so it took the hero; the working frame went to *Flight*.
- **About** — bio, Appointments and Leadership, Select Grants and Awards, CV.
  Carries a photograph **in the page header**, right of the h1 and byline and
  landing on the 1024 rule. That placement was chosen over floating it in the
  prose (mock-up, Sept 2026) because the header row leaves the rule below it
  whole and full-width, and lets the bio keep its own 42rem measure — a float
  costs either the measure or the alignment. The figure is **15rem and cropped
  4:5**, not 5:7 like Home's: the ratio is what let it widen without opening up
  vertical space beside it. Its byline uses `text-wrap: pretty`, not `balance`.
- **Books** — the three books, newest first, with covers.
- **Scholarship** — chapters and essays, grouped by theme. The Martin Amis Web
  section moved out to Digital Work (29 Sept 2026). **Gavin considered deleting
  the page for a CV link on Books, and merging Books into it; both ruled no** —
  the essays are not in the books, a PDF indexes badly, and *Flight* will need
  a Books page to join.
- **Digital Work** — added 29 Sept 2026: the Martin Amis Web (prose, papers)
  and Other Sites. Byline is Gavin's: "Web design and digital
  humanities." (changed 30 Sept from "...and archival work"). Two **full-column screenshots** (768px, 1px border): the live
  2026 home page after the first paragraph, linked to the site; and **the 2006
  design as archived in 2009**, closing the section below the papers. The 2009
  one is a reconstruction: the Wayback capture renders its two Flash slideshows
  as empty boxes, so the page, stylesheet, both SWFs and their image lists were
  pulled from the archive and the Flash replayed in **Ruffle**, then captured.
  Nine of 24 covers were never archived and were left out of the rotation. A
  side-by-side pair was tried and rejected — Gavin wanted each at full size.
  **Both screenshots include a third-party portrait of Amis** (flagged to him).
  Date ranges carry a word joiner (`&ndash;&#8288;`) — "(2007–" was breaking
  from "2009)". No `.cv-line`.
- **Fieldwork** — Gavin's own site-based photographs, for a book he is writing on
  spatial trauma in Ireland and Northern Ireland. **Live with his photographs
  since Sept 2026.** His images, his rights. Each strand runs its heading and
  conference papers **across the wide band in three columns**, then **six
  photographs, 3×2**, on the same edges — 56→1224, at 373px each and 4:3, the
  ratio every supplied photograph shares, so nothing is cropped. The full ACIS
  deck closes the page, also wide. **Photographs are uncaptioned by decision**,
  not by omission: alt text describes only what is visible, with no place names.
  Click any photograph for a lightbox at 94vw — that is what lets the grid stay
  at 373px. The page's rule: **continuous prose keeps the 42rem measure; short
  records and pictures take the wide band.**
- **Creative Work** — the novel *Flight* (with a full
  description drawn from Gavin's own query letter) published poems, both
  Merton poems linked to the Thomas Merton Society's PDFs, and (added 30 Sept) a
  one-entry **Creative Nonfiction** section for his Huxley-volume essay. Byline
  stays "Fiction and poetry." Carries **the site's
  only photograph set inside prose**: a `.beside` grid in the *Flight* section,
  prose in one column and a `<figure>` in the other, starting level with the
  first body paragraph rather than the heading. Caption "Workshopping the mss.",
  centred under the picture, no year — the frame shows a notepad on a table, so
  it must not claim more than that.
  Its 13rem width is sized to the prose block, so **re-measure it whenever the
  *Flight* copy changes**.
- **Consulting** — external program review, assessment, and curricular reform.
  Since Dec 2026: a **Services** list (eyebrow + single-column record rows)
  between the opening and iSPARK, and a **Leadership and Governance** section (not "Administration": Gavin was never an administrator) (prose, then the
  Honors / Trustee / Senate rows, matching About's) follows the lede, so the
  credentials a hiring reader needs are on this page. An Inquiries line with an
  email was proposed and declined (no addresses in markup; it would end on
  signposting). About's first bio paragraph links to it ("external program
  reviewer") &mdash; its only inbound link besides the nav.
  Deliberately carries **no `.cv-line`**: it pointed at both About and the vita,
  so the page ended on signposting rather than a thought.
- **Teaching** — course list. Header reads *Teaching Portfolio*; nav says
  *Teaching*. That split is deliberate, ruled by Gavin.

Plus a custom 404. **Contact was retired** — it is folded into the footer, and
`/contact/` 301s to `/`. Class material may be added to Teaching later; the IA is
built so that can slot in without restructuring.

## Design system

Chosen Sept 2026 from three built preview directions ("Review + Field" hybrid).
Positioning: understate the professorship, lead with writer/scholar.

- **Type:** **Spectral** (`@fontsource/spectral`) for display *and* body; **Inter**
  (`@fontsource-variable/inter`) for nav, small UI labels, eyebrows.
- **Colour:** true monochrome — `--color-accent` *is* the ink. Cool-bone
  `#faf8f4` on ink `#1a1a17` (light); cream `#ece7dc` on warm near-black `#15140f`
  (dark). The intent was that colour come from the Fieldwork photographs; those
  are not uploaded yet, which is why the site read as bare.
- **Accent — site-wide.** Claret `#7a1f38` (light) / `#d98fa3` (dark), sampled
  from the *Father and Son* cover; 9.5:1 and 7.4:1, both AAA. It *is*
  `--color-accent`, which is used for exactly one thing: the global link colour.
  So it marks **prose links only** — nav, wordmark, book titles, `.book-links`,
  `.cv-line` and the footer all set their own quieter colours and must keep
  them. Underlines take a 45% mix of the accent.
- **Contrast — the faint tier is AA, measured Oct 2026.** `--color-ink-faint`
  (quiet nav, record-list years, publisher lines, captions, `.cv-line`, footer
  labels) was 3.32:1 in light and 4.16:1 on the dark tinted band. Now **light
  `#74706a` (4.64:1)** and **dark `#8c8678` (4.70:1)**, so every text element on
  all nine pages clears 4.5:1 in both themes. Gavin approved it from a
  before/after widget. **Do not lighten `--color-ink-faint` again**, and check any
  new text colour against `--color-paper-raised` (the Home band, the deck bar) as
  well as the page.
- **Layout:** one book-like column. `--content-width: 50rem`,
  `--page-width: 53rem`; `--page-width-wide: 78rem`, **used by Fieldwork** for
  its galleries, its three-column paper lists and its deck (56→1224 at 1280).
  Nothing else on the site breaks wide. Header, nav and content share one left edge; the footer and the
  `.cv-line` deliberately centre.
- **Theming:** three tiers in `src/styles/global.css` — `:root` light,
  `prefers-color-scheme: dark`, and `[data-theme]` overrides. Never give a colour
  its only definition inside a media query.
- **Footer:** three columns (Contact / Address / Elsewhere) plus a colophon. The
  column *trio* centres on the page, but each column's own text stays flush left
  so the address keeps its left edge. Colophon centres on the same axis as the
  pages' centred CV lines. Columns stack full-width below 34rem.
- **Header:** wordmark left, nav right — **identical on every page: eight
  links in two groups, no "Home" item.** The work first (Books, Scholarship,
  Digital Work, Fieldwork, Creative Work) in `--color-ink-soft`; a hairline
  divider; then About, Teaching, Consulting — flagged `quiet` in `nav.ts` — in
  `--color-ink-faint` at weight 400. Chosen 29 Sept 2026 from four formats
  (flat / grouped / seven with Consulting in the footer / two rows); dropdowns
  argued against. **"Classes" for "Teaching" was proposed and declined** — it
  saves 8px and breaks the *Teaching Portfolio* pairing. The `quiet` entries
  must stay last in `sections`, since the divider renders between the groups.
  The same order drives the 404's section index. It used to render a "Home" link on the
  Home page only, where it pointed at the page you were already on and was
  absent everywhere it would have been useful; the wordmark carries that job.
  Removing it moved nothing, because the nav is right-aligned — the extra item
  had been extending it leftward, not shifting the others. **Hamburger below 52rem** (was 48): eight items and the divider need ~825px of window to stay on one line; at 48rem they broke onto two lines between 769 and 825. In the open menu the divider becomes a gap, and the menu
  spans the full width, its items level with the wordmark.
- **Content-page pattern:** `Layout` + `.wrap` + `header.page-head` (h1 +
  `.page-intro`), and where a page carries one, a centred `.cv-line` at the foot.
  About, Scholarship and Teaching carry the `.cv-line`; Consulting and Digital
  Work do not.
- **Figures:** every image is a rectangle with a 2px radius, right edge on the
  1024 rule. An **oval was tried and rejected** (Sept 2026): an ellipse crops a
  photograph's own background into the frame, so it reads as a light shape on
  bone and a *pale* one on near-black — it inverts between themes where a
  rectangle sits correctly in both.
- **`text-wrap: balance` holds lines short of the column** — it evens the rag
  instead of filling, so About's byline stopped ~100px early and read as the
  photograph sitting too far right. Where a byline shares its row with a figure,
  use `pretty`. Measure the longest rendered line, not the box.
- **`text-wrap: pretty` (global on `p`) re-sets a short paragraph whole.** Chrome
  applies it to a paragraph's last four lines, so a paragraph of four or five
  lines is rewrapped from the top: words come down early and lines stop 70–130px
  short. Long paragraphs (About) are barely touched. Digital Work's prose
  therefore uses plain `wrap`. Safari's `pretty` works on the whole paragraph
  and Firefox breaks differently again, so **a fix tuned to one browser's breaks
  is not a fix.** In order of robustness: reword (Gavin cut "newly released"
  from the Home lede and it set cleanly under both rules); bind a pair with
  `&nbsp;`; change the wrap rule. A forced `<br>` holds at every width and was
  rejected. Test any binding at 375 too — binding "Martin Amis Web" opened a
  short line on phones and was reverted.
- **A breakout wrapper must be a *sibling* of the column blocks.** `.wrap-wide`
  nested inside `.wrap` inherits the parent cap and renders *narrower* than the
  column it meant to exceed (688px against 768px). `SlideDeck` gets this right
  by sitting outside the page's `.wrap`.
- **`sizes` must match the CSS width, not a guess.** The Creative Work figure
  declared `40vw` below 46rem while its CSS width is `13rem` at every width, so
  phones were served a 336w file for a 416-device-pixel slot.

## Development

```
npm run dev -- --port 4323
```

Port 4323 avoids the Martin Amis Web's 4321. `.claude/launch.json` defines this
as `gavinkeulks-dev`. **Stop the dev server at close-out.**

`npm run build` runs `astro build` then `pagefind --site dist` (postbuild).
Pagefind only exists after a full build — it never works under `astro dev`.

**The dev server can lie about CSS.** When a style appears not to apply, build and
check `dist/` before "fixing" it.

## Editorial rules

- **Voice:** first person. Gavin is the authority on all biographical and
  bibliographic content — never invent facts, citations, dates, or page numbers.
- **HTML entities only** in `.astro` prose: `&rsquo; &ldquo; &rdquo; &mdash;
  &ndash;` — never raw Unicode curly punctuation. Use `&nbsp;` to hold phrases
  together across line breaks.
- **Martin Amis Web wording (30 Dec 2026):** Gavin has "curated and edited" it,
  not "overseen and administered"; and it is the "UK Web Archive project",
  lowercase p, everywhere.
- **External links open in a new tab:** `target="_blank"` plus
  `rel="noopener noreferrer"`. Internal links and `mailto:` stay in-tab.
- ***Flight* is roman in headings, italic inside sentences** (his rule). So
  `<h2>Flight</h2>` on Home and Creative Work, but `<em>Flight</em>` in prose.
- **Entities in a *prop* are escaped, not rendered.** `&mdash;` in a
  `description=` attribute reached Google as the literal text `&mdash;`; the
  same happened earlier with `&middot;` in the deck's title. Prose in `.astro`
  markup takes entities; **anything passed as a prop takes the character.**
- **No email addresses in the served markup.** The footer assembles them at
  runtime from pieces; keep it that way.
- **Astro eats whitespace at inline-tag boundaries.** A line break sitting
  against `<em>`, `<a>` or `<strong>` is deleted, silently joining words. Keep one
  word attached to the tag, or use `{' '}`. Verify after every build:

```
grep -rEo '.{0,10}[A-Za-z0-9;]<(a|em|strong|i|b)[ >]' dist --include='*.html' | grep -vE '&nbsp;<a |&ldquo;<em '
```

## Verify loop

Required for any content or markup edit: read → edit → `npm run build` →
whitespace scan → asset check → desktop (~1280) *and* mobile (375, including the
hamburger) in light *and* dark → commit → push → confirm live.

Check wrap points by reading the *rendered* lines, not by eye or by line count —
walk the text nodes taking a `Range` rect per character and group by rounded
`top`. Gavin is sensitive to column alignment and line breaks.

## Structure

- `src/pages/` — one file per section, plus `404.astro`. `[slug].astro` is the
  placeholder route; every section is now `live: true`, so it generates nothing.
  Left in place for any future placeholder.
- `src/data/nav.ts` — section list with a `live` flag per entry. Its `blurb`
  strings show only on the 404's section index, may carry `<em>` (the 404
  renders them with `set:html`), and **must be kept in step with the pages** —
  three had drifted by Sept 2026.
- `src/layouts/Layout.astro` — the single layout. Takes a `noindex` prop for
  mock-up routes. It builds `<main>`'s attributes by spread, because **Astro
  renders a `data-*` boolean as the string `"true"`/`"false"`** — so
  `data-pagefind-body={false}` is still a body tag and Pagefind indexes the
  page. Tripwire: **the page count must stay 10** (9 until Digital Work, 29 Sept 2026). (The word count moves with every
  content edit, so it is only a rough companion &mdash; don't treat it as a fixed
  baseline; that number went stale within a day of being written down.)
- `src/components/` — `SiteHeader`, `SiteFooter`, `SectionPlaceholder`, and
  **`SlideDeck`** (conference-presentation viewer: tinted band, one stage,
  prev/counter/next, native `<dialog>` lightbox, optional PDF link; props
  `slides`, `title`, `meta`, `pdf`, `wide`). **It loads nothing until the deck is near
  the screen:** every slide is `loading="lazy"` (the first included), and an
  IntersectionObserver warms the neighbours at 300px. Eager loading cost ~670KB on
  every Fieldwork visit. Fieldwork passes no `pdf` &mdash; Gavin will not offer one.
  `title`/`meta` must be **plain
  text** — they are the accessible name, and entities in a prop are escaped.
- `src/assets/images/fieldwork/<strand>/` — gallery photographs, `01.jpg` to
  `06.jpg`, imported at 2400px on the long edge. Strands are `laundries`,
  `estates`, `contested`.
- `src/assets/images/decks/<deck>/` — slide images, `slide-01.jpg` upward.
  Source them at **2560×1440**: the stage is 768 CSS px and the lightbox 1203,
  so a retina screen wants 1536 and 2406 device pixels.
- `src/styles/global.css` — tokens and base typography.
- **Search and sharing (added 11 Sept 2026).** `@astrojs/sitemap` writes
  `sitemap-index.xml` at build (filtered to drop any `/preview/` mock-up route); `public/robots.txt` points at it. `Layout`
  emits a canonical link, `og:url`, `og:image` and a Twitter card on every
  page, and takes an optional `jsonLd` prop — Home passes a schema.org
  `@graph` of a `Person` (its `sameAs` links — LinkedIn, X, Linktree, the
  Martin Amis Web — are what let a search engine treat them as one identity)
  and a `WebSite`; Books passes three `Book` entries (Gavin inline as editor or
  author, no ISBNs — each page is read alone, so no cross-page `@id`).
  **Every fact in it came from the site; change it there first.** Titles are
  descriptive, set 30 Sept 2026 (&ldquo;Books on Kingsley and Martin Amis ·
  Gavin Keulks&rdquo;): `Layout` appends the suffix, and Home alone uses
  `bareTitle` to carry its own ("Gavin Keulks — Writing and Web Design", 22 Nov
  2026; About is "Biography and Academic Leadership · Gavin Keulks" since 28 Dec 2026). **Gavin does not call
  himself a "writer" in titles or descriptions for now** — he may in a year, and
  that is the goal; the lede's first sentence is what Google shows as the snippet.
  The Layout fallback description is used by no current page. Keep titles under ~60 characters and
  descriptions under ~155; both are props, so they take the character, never an
  entity. The card image is
  `public/og/gavin-keulks.jpg`, 1200×630, cropped like the Home hero so the
  students in the source frame fall outside it. The domain is verified in
  Google Search Console (DNS record on Cloudflare — do not remove it) and the
  sitemap is submitted. The old WordPress site
  (`wp.wou.education/keulksg/`) 301s each of its four pages to the matching page
  here, via the Page Links To box in its editor; the `people.wou.edu` and
  `wou.edu/~keulksg/` pages 301 here too, done by WOU IT in Nov 2026.
  **Cloudflare Crawler Hints is on** (28 Dec 2026; Caching → Configuration), so
  Bing and other IndexNow engines are told when pages change.
- `public/_headers` — HSTS, CSP, nosniff, X-Frame-Options, Referrer-Policy,
  Permissions-Policy, COOP, immutable `/_astro/*`. **The CSP allows exactly one
  third party: Cloudflare Web Analytics** (`script-src` +
  `static.cloudflareinsights.com`, `connect-src` + `cloudflareinsights.com`,
  22 Nov 2026). Cloudflare injects that beacon at the edge **only for
  browser-like requests**, so a plain `curl` never shows it — fetch with a
  browser User-Agent and `Accept: text/html` before claiming the site loads no
  third-party script. Before the CSP change the beacon was silently blocked.
  The frame-ancestors/X-Frame-Options deny means online validators must fetch
  the live URL themselves; you cannot iframe the live site.
- `public/_redirects` — `/spatial-trauma/` → `/fieldwork/`, `/contact/` → `/`.
- `wrangler.jsonc` — Workers Static Assets. `not_found_handling: "404-page"` is
  what makes the custom 404 reachable; Workers' default never serves it.
- `_edits.md` (gitignored) — Gavin's editorial scratch file. He types under
  per-page headings and says "go".
- `_incoming/` (gitignored) — source material he supplies. Contains his CV, a
  photo batch, and two 2007 *Flight* documents. **`Synopsis V.doc` is a
  spoiler-complete plot summary — never publish from it**, and both novel
  documents carry a home address and phone that must not reach any page.

`CLAUDE.md` is a symlink to this file. Edit **`AGENTS.md`**; both are tracked.

## Documentation

Full docs: https://docs.astro.build
