# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single static page promoting Nick Davies, a personal trainer in Exeter who
co-founded [Thrive Collective](https://www.thrivecollectiveexeter.co.uk/). Three
files, no dependencies, no build step, deployed to Vercel as a static site.

```
index.html    markup, all copy, and the inline SVG pictogram sprite
styles.css    the entire visual system
app.js        two behaviours: the tick-stamp animation and the nav section-spy

robots.txt    crawl rules; points at the sitemap
sitemap.xml   one URL, because there is one page; lastmod is hand-maintained
og-source.html  source the 1200x630 share card is rendered from — not a page
img/og.png    the rendered share card
```

## Commands

```bash
python -m http.server 4321          # serve locally at http://localhost:4321
git push origin master              # deploy: Vercel builds every push to master
npx --yes impeccable detect index.html styles.css app.js   # design anti-pattern scan
```

There is no test suite, no linter and no package.json. Do not add a build step,
a framework, or a dependency without being asked — the absence of a toolchain is
a deliberate product decision recorded in `PRODUCT.md` under `## Stack`, so that
Nick can edit his own copy forever.

**Deploying is pushing, and `npx vercel --prod` is not the deploy path** — this
file said it was until 4 Dec 2026. The Vercel project (`nick-pt`, team
`toastieteam`) is connected to `github.com/jackparsonsuk/NickPT`, and every
deployment in its history — eleven at the time of writing — was built from a
push to `master`, all of them production. There is no build command and no output directory; Vercel
serves the repo as it stands.

The CLI is logged out on this machine and the repo has no `.vercel/project.json`,
so `vercel --prod` exits with `No existing credentials found` and deploys
nothing. Leave it that way. A push is the deploy that leaves a trace: the commit
sha is on the deployment, so production can always be read back to a line of
this repo. A CLI upload from a dirty working tree cannot.

No branch but `master` has ever been pushed, so this project has never built a
preview deployment. Vercel would build one; nothing here has tested it.

**Serving the repository as it stands served the repository's notes too.** There
is no build step, so every committed file was a URL. Until 4 Dec 2026
`CONTENT.md`, `DESIGN.md`, `PRODUCT.md` and this file all answered 200 at
nickpt.com, and `robots.txt` said "nothing private, nothing to hold back" and
`Allow: /`. `CONTENT.md` describes photographs of Nick's three identifiable
children and, in the same passage, printed the GPS coordinates of what is almost
certainly their home — read out of the EXIF of a photo he sent, stripped from
the shipped image as a privacy measure, and then written down in plain text at a
public URL. The file documented the discipline and broke it on the same page.

Three things changed, and they are three because the first is not certain to
fire:

- `.vercelignore` ignores `*.md`, which keeps the files out of the deployment.
  Vercel documents it for CLI uploads; every deployment here comes from a push,
  and whether it is honoured on a Git build was not something to bet a child's
  address on.
- `vercel.json` rewrites `/(.*).md` to a path that does not exist, so a `.md`
  URL is a 404 at the edge whatever reached the CDN. **It holds `rewrites` and
  nothing else.** No `buildCommand`, no `outputDirectory` — the absence of a
  toolchain is the product decision in `PRODUCT.md` and a `vercel.json` is the
  easiest place to lose it.
- `robots.txt` disallows `/*.md`, for crawlers that already hold the URLs.

**Which of the first two is doing the work is not known**, and finding out means
deploying with the rewrite removed to see whether `.vercelignore` alone 404s the
files — which re-exposes them for the length of a deployment. That is not a
trade worth making to satisfy curiosity, so it stays untested and both stay in.
Verified on 4 Dec 2026: `CONTENT.md`, `DESIGN.md`, `CLAUDE.md` and `PRODUCT.md`
answer 404 on the apex and on `nick-pt.vercel.app`, `www` still 308s to the
apex, and the page, the stylesheet, the script, the sitemap and the images
still answer 200.

The coordinates are out of `CONTENT.md` and the note in their place says why
they are not coming back. **They are still in git history and the GitHub repo
is public**, so the redaction fixed the website and not the record; nobody has
decided whether to rewrite history, and that is the client's call. Writing a
coordinate, a postcode or a street into any file here is the thing not to do.

**`og-source.html`, `.impeccable/config.json`, `.impeccable/design.json` and
`.impeccable/shot.mjs` are still served**, and nobody has decided whether they
should be. None of them carries anything about a person. `og-source.html` is
deliberately reachable-but-unindexed and has its own `robots.txt` note.

To regenerate the share card after editing `og-source.html` (serve first, then):

```bash
"/c/Program Files (x86)/Google/Chrome/Application/chrome.exe" --headless=new \
  --disable-gpu --hide-scrollbars --virtual-time-budget=6000 \
  --window-size=1200,630 --screenshot="E:\Git\NickPT\img\og.png" \
  http://localhost:4321/og-source.html
```

`--window-size` is right here and wrong elsewhere: Chrome's 500px floor only
bites below it, and the 1200x630 card needs an exact viewport capture rather
than the full-page one `shot.mjs` takes — that returned 1200x900. Chrome also
needs a Windows path for `--screenshot`; a `/e/...` path fails silently.

To screenshot at real device metrics, use `node .impeccable/shot.mjs <url> <out.png> <width> [dpr] [mobile]`.
Do **not** use `chrome --headless --screenshot --window-size` for narrow widths:
Chrome clamps the window to a 500px floor and silently crops the capture instead
of reflowing, which makes a fine page look broken.

## The design contract is binding

The first child of `<body>` in `index.html` is an HTML comment holding the
direction contract — THESIS, OWN-WORLD, STORY, FIRST VIEWPORT, FORM. Read it
before changing anything visual. `DESIGN.md` records the built system;
`PRODUCT.md` records durable product facts and the list of things nobody has
decided yet.

The world is public-health information design: a notice, not a gym advert. Five
rules break the page quietly if violated:

1. **`--signal` (`#F2B705`, Nick's plate yellow) is punctuation, not a colour you
   reach for.** Exactly three kinds of object may wear it: the three `.action`
   links, the `.device` squares on the Christmas panel, and the `.stop` after the
   `h1`. Nothing else — the skip link was yellow at one point and had to be
   changed, and focus rings are ink or paper, never yellow. If something else
   needs emphasis, it gets weight or size. Check with: every element whose
   computed `background-color`, `color`, `fill` or `stroke` is `rgb(242, 183, 5)`
   should be an `.action`, a `.device li`, or the `.stop`. At the time of writing
   that is 3, 16 and 1.

   **The logo is a fourth yellow object, and the check cannot see it.** Its
   yellow lives inside `img/logo-reversed.svg`, which loads through an `<img>`,
   so the DOM query above still returns 3 / 16 / 1 and will keep returning that
   however much yellow the artwork gains. Count the mark by eye, not by query.
   It is Nick's own artwork and the rule does not get to overrule it.
2. **The signature device only counts real things.** A row of `.device` squares
   stands for something countable — six squares for the six-session block, ten
   for the ten. It is Nick's brief's own rule for the motif. If there is nothing
   to count, the device does not go on the page.
3. **No shadows, no gradients, anywhere.** Depth is flat overprinted colour. The
   stylesheet says so in its opening comment and currently contains neither.
4. **One layout law.** Every content section is `.law`: a sticky index column
   (pictogram + uppercase label) beside a body column. Sections do not invent
   their own arrangements. Inside a body column, reach for the existing `.ticks`
   or `.rows` list before writing a new one — `.rows` is already shared by three
   sections for exactly that reason.
5. **Pictograms are authored SVG in Nick's icon grammar**: a 24-unit grid, an
   even 2-unit stroke, square caps and joins, no rounding. Never substitute an
   emoji, an icon font, or one of Nick's PNGs — a raster cannot invert on an ink
   panel. Two mechanics are binding and both were bugs first:
   - `stroke-width="2"` goes on the `<symbol>` as an attribute. Set as a CSS rule
     on `.mark` it computes to an absolute 2 CSS pixels, inherits across the
     `<use>` boundary already resolved, ignores the viewBox scale, and every mark
     silently draws at half weight. A `<g>` wrapper does not help either: `<use>`
     clones the symbol, not its ancestors.
   - Colour rides on `color` and is read as `currentColor`, so
     `.notice .mark { color: var(--paper) }` inverts a whole mark on an ink
     ground in one declaration. A solid shape inside a symbol declares
     `fill="currentColor"` for itself.

Motion: the tick list is the page's single authored moment. Ticks are stamped by
default in CSS; `app.js` adds `.js-motion` and only then un-stamps them, so
no-JS and `prefers-reduced-motion` users get the finished state rather than an
empty one. Preserve that inversion — the naive version leaves empty boxes for
anyone the animation does not reach.

**The un-stamp rule is scoped to `#ticks`, and that scope is load-bearing.** The
page has two tick lists: `#ticks` under "What I offer", which animates, and the
unidentified one under "What's included" in Prices, which does not. `app.js`
observes `#ticks li` and nothing else, so it is the only list that ever gets
`.is-stamped` back. While `.js-motion .tick-mark` was unscoped it un-stamped
every tick on the page and stamped only four of them back, and the eight
inclusions rendered as empty boxes forever — the exact failure the inversion
exists to prevent, arrived at from the other direction. A third tick list either
animates (give it to `app.js`) or stays static (leave it out of both), but the
un-stamping and the stamping have to name the same list.

## Content rules

Nick had no photographs and no client testimonials when this was built, and the
site must never paper over that.

- **Do not invent testimonials, clients, results, or qualifications.**
  Placeholders are marked with `data-draft` and a dashed `--sage` border, and
  they must stay obviously fake. `CONTENT.md` is the list of what Nick owes.
- Every fact on the page comes from Nick's own supplied copy of **19 Aug 2026**,
  which replaced the earlier positioning wholesale, plus his public Thrive bio.
  Anything beyond those needs a source. Where the 19 Aug copy differs from his
  18 Aug message, the newer text wins: ME since he was seventeen (not "diagnosed
  2007"), the PT qualification **in progress and due by Christmas** (not a
  completed Level 3 Diploma), and no 35kg loss or half-marathon claim.
- **Prices are real, they move, and since 4 Dec 2026 there are two sets of them
  live at once.** Until **12 January** the session rates are a Christmas and
  January offer: £35 a session; £32.50 a session in a block of six (£195); £30 a
  session in a block of ten (£300). From **13 January** the standard rates apply:
  £40 a session; £37.50 a session in a block of six; £35 a session in a block of
  ten. Groups from £10 a head and online coaching from £90 a month carry no date
  and did not move, which is why they sit under their own undated heading rather
  than inside either dated group — a date above them would imply they change too.
  The offer figures are exactly the prices Nick supplied on 3 Dec 2026 as his
  standard ones; on 4 Dec 2026 he relabelled them and set higher standards above.
  Nothing was recalculated, so the two tables must stay distinct and must not be
  averaged, merged or blended into a single "from" figure. Do not adjust or
  extrapolate any figure.
- **The Christmas panel is a third, separate offer, and it closes first.** It is
  a **free-session offer closing 6 December** — a seventh session free with a
  six-block, two more with a ten — and it replaced the earlier
  6-for-£150 / 10-for-£225 offer, which the block rates contradicted. Do not
  reinstate the £150/£225 figures. Its £195 and £300 block totals are the offer
  rates and stay true until 12 January, but the free sessions do not: after
  6 December that panel is false, not stale. It is a self-contained ink panel
  with no nav link precisely so it can be cut in one go.
- **"What's included" is Nick's own list of 4 Dec 2026**, in his words, carried
  as a tick list at the foot of the Prices section. Note that four of its eight
  items — the training app, the programme, regular check-ins and between-session
  support — are also what the £90-a-month online coaching line sells. That
  overlap is on the page as supplied and has not been queried with Nick.
- **Prices live in the markup only.** The JSON-LD carries a `priceRange` band and
  deliberately no `makesOffer`, so there is exactly one place to edit a number.
  Keep it that way: this site exists so Nick can edit his own copy forever, and a
  second copy of every price in a script tag is a second place to forget.
- The **12 days of Christmas giveaway** is on Instagram and the page only points
  at it. Nick supplied no prizes, dates or entry mechanism, so the page states
  none — if it ever does, they need to come from him.
- **The page is positioned for dads** who want to keep up with their kids and be
  there for them. That narrowing was the user's explicit direction on 19 Aug 2026.
  **The headline stopped naming them on 3 Dec 2026**, also at the user's
  direction and against the recommendation recorded in `CONTENT.md`: the `h1`
  now reads "Personal training for those who want to keep up, and stay there".
  Everything else still names dads — the lead, the dads-and-lads and
  dads-and-daughters groups, the whole sofa story — so the page addresses
  anyone and still speaks to dads. Five strings carry that headline and they
  move together or not at all: the `h1`, `meta description`, `og:description`,
  `og:image:alt`, and the JSON-LD `description`, plus the `h1` in
  `og-source.html`, which means **changing the headline means regenerating
  `img/og.png`**. The audience in `PRODUCT.md` was not re-decided and still
  reads dads first.
- **His story is credential, not product.** The ME and the sofa establish why he
  is trustworthy. The page is explicitly *not* positioned as chronic-illness
  coaching or as a weight-loss programme — the user ruled both out.
- The Thrive section carries **four biographies of other named people** (Tom
  Bottoms, Mark Flynn, Sara Pattinson, Charlie Reynolds), supplied by Nick and
  unverified against those people. Do not embellish them, and do not add a fifth.
  Two of those details were wrong until **4 Dec 2026**, both corrected by Nick:
  she is **Sara Pattinson**, not Sarah Patterson, and her business is **Strong
  from Here**, not Evolve Fitness. Tom's role line gained the business he
  founded and now reads **"Co-founder, founder of T60, and personal trainer"** —
  the same T60 at Seale Hayne that the "Where I train" section already names.
  A name and a business spelt wrong for a month is the argument for the consent
  pass `CONTENT.md` §7 asks for: nobody but Nick has read these four paragraphs.
- The starting weight is **twenty stone (126kg)**. The supplied copy originally
  read "twenty five stone (126kg)" — two different weights — and Nick settled it
  from his own data on 24 Aug 2026. The `data-draft` note that flagged it is
  gone. Do not reintroduce either the note or the 25 st figure.
- The visual identity is **deliberately unlike Thrive's** (Thrive is dark
  charcoal, `#FF5A00` orange, Montserrat). Do not drift toward matching it.

## Brand

The palette, the type and the icon grammar come from **Nick's own brand brief of
Aug 2026** (`website-brand-brief.docx`, with twelve icon PNGs): five colours and
two free Google faces.

**The logo arrived 3 Dec 2026** — "Logo D, approved November 2026", a pack of
eleven lockups plus a guide — and settled the trading name as **Nick Davies
Personal Training**. The guide repeats the five hexes and the two faces below
without changing a value, so the logo cost the system nothing; only the masthead
changed. `img/logo-reversed.svg` is the reversed lockup as supplied, placed at
200px because the guide sets a 180px screen floor and the file carries ~10% clear
space a side. **Do not shrink it below 200px, recolour it, or crop its clear
space**; for a light ground use the full-colour file from the pack instead of
recolouring this one. `img/icon.png` is the pack's square icon, used as favicon.

Two things the logo changed that are easy to miss. It made the sticky bar 106px
on desktop and 138px below 860px, so **all three `scroll-padding-top` values are
tuned to measured bar heights** — change the mark or the bar's padding and you
must re-measure `.masthead` and reset them, or anchor jumps land underneath the
bar. And the compact scrolling index strip now starts at **860px, not 640px**:
between those widths the bar used to flex-wrap to three rows and stand 193px.

| Token | Hex | Job |
| --- | --- | --- |
| `--ink` | `#141B22` | dark grounds, headings on light, the foot |
| `--steel` | `#2E4756` | body text on light grounds; seam rules on dark ones |
| `--paper` | `#ECEDE9` | light grounds, and all text on dark grounds |
| `--grey` | `#7A8C99` | secondary text **on dark only**; dashed placeholder marks |
| `--signal` | `#F2B705` | plate yellow — see rule 1 |

`--paper-2` and `--rule` are tints derived from those five; there is no sixth
hue in the stylesheet. **Grey is 2.96:1 on paper and fails AA there**, so it
never carries text on a light ground — steel does, at 8.3:1. That is the one
place the build narrows the brief rather than following it.

Type is **Oswald** (headings, buttons, nav, labels — uppercase for `h1`, `h2` and
`.sub` only, sentence case for row headings) and **Inter** (body, never italic,
emphasis at 600). Oswald is condensed, so it sets far more per line than the old
display face: measures were tightened rather than sizes cut, and the nav needed
a 32px gap because at 20px the condensed caps ran the whole bar into one word.

Nick's brief permits more yellow than this build uses — a yellow square before
the wordmark, yellow accents inside the icons, a yellow header on a price block.
Holding it to three objects is a judgement about where the accent is worth most,
not a finding, and it is his to overturn.

## SEO

The domain is **nickpt.com**, confirmed 3 Dec 2026, and the canonical, `og:url`
and `og:image` that were held back until it existed all went in together. Every
URL in the head and in the JSON-LD is **absolute**: a scraper resolves these
against nothing, so a relative path is a path to nowhere.

- **One canonical, one host.** `https://nickpt.com/` with the trailing slash.
  Confirmed live on 3 Dec 2026: the apex serves 200 and `www.nickpt.com` 308s to
  it. It was briefly the other way round — the apex redirected to www while the
  markup canonicalised to the apex, so the page named an official URL that
  redirected away from itself. If the direction is ever flipped again, the
  markup has to flip with it: a canonical must name a URL that answers 200.
  The redirect is a Vercel domain setting, not a repo change, and is the one
  piece of this that lives outside the repo.
- **`nick-pt.vercel.app` also serves production and carries no
  `X-Robots-Tag: noindex`**, so it is indexable. The canonical is the only thing
  keeping it from being indexed as a duplicate of the real domain. That is
  another reason the canonical must point at a host that answers rather than one
  that redirects.
- **The share card is the point.** The site converts through a link pasted into
  WhatsApp. `img/og.png` is 1200x630, built by `og-source.html` from the page's
  own tokens, faces and headline so it cannot drift into claiming something the
  page does not. Regenerate it, do not hand-edit it.
- **The JSON-LD asserts nothing the page does not show**, and omits three things
  a generator would have filled in: no `postalAddress` (Nick has no premises —
  Thrive's address is Thrive's), no `makesOffer` or itemised prices (one place
  for a number), and no `hasCredential`, with `jobTitle` naming the role rather
  than a qualification he has not yet completed. Keep all three omissions.
- `og-source.html` is not a page of the site: `noindex` in its own markup,
  `Disallow`ed in `robots.txt`, and absent from `sitemap.xml`.
- `sitemap.xml` lists the one URL. Do not add the in-page anchors — they are the
  same document, and six URLs where one exists invites five duplicates.

## Accessibility

Targets WCAG 2.2 AA, and this is not decorative: the audience explicitly
includes people with long-term health conditions. Keep real text over images of
text, visible focus rings (`--ink` on light grounds, `--paper` on ink — never the
signal yellow, which is reserved), full keyboard operation, and honoured
`prefers-reduced-motion`.

## Impeccable

The [impeccable](https://impeccable.style/) design skill is installed at
`.claude/skills/impeccable/` (gitignored; restore with `npx impeccable install`).
`PRODUCT.md`, `DESIGN.md` and `.impeccable/config.json` are tracked and are the
project's real records. `buildPath` is set to `code`, meaning builds go straight
to code and the ambition lives in the direction contract rather than in a
generated comp.

Its detector does not resolve `calc()`, `var()` or `clamp()`. It therefore
reports false `cramped-padding` and `flat-type-hierarchy` findings against this
stylesheet, which uses all three throughout. Measure computed values in a real
browser before acting on either. At the time of writing that is 36 findings, all
of them `cramped-padding` and none of them worth acting on — it was 24 until
4 Dec 2026, when the Prices section gained twelve list rows. Every one of those
rows computes to 24px of block padding, against the 8–16px the detector asks
for, so the count rises with the row count and means nothing.

### Why the config suppresses what it does

`detector.ignoreValues` stores a reason with each entry. `detector.ignoreFiles`
stores bare globs with nowhere to put one, so the reason lives here:

- **`og-source.html`** is excluded entirely, with the client's agreement of
  3 Dec 2026. It is not a page of the site — it is the 1200x630 template that
  `img/og.png` is rendered from, and the detector grades it as a web page and is
  wrong four ways at once. Fixed `px` type sizes are correct for an image that
  is always exactly one size and never reflows; `all-caps-body` is the site's own
  documented `h1` treatment; and `oversized-h1`, which objects to a headline
  filling the frame with nothing left above the fold, describes a share card's
  entire job — a 1200x630 image has no fold. Four separate value-ignores would
  have muted those values on the real pages too, which is why this is a file
  exclusion and not four narrower ones.
  **The cost:** nothing checks that file any more. It is a static template that
  changes about never, but if it is ever reworked, look at it yourself.
