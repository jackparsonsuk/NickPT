# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

delegated: plain static HTML/CSS (+ minimal vanilla JS), deployed to Vercel as a
zero-config static site. Chosen over Astro/Next because the surface is a single
page: no build step, no dependency upkeep, no build minutes, and the copy stays
editable by a non-developer. Vercel serverless functions remain available under
`/api` if a real contact form is added later without adopting a framework.

## Users

Primary: **dads in and around Exeter who are tired of watching their kids play
from the sofa** and want to be able to keep up with them and be present for them.
Typically carrying weight, out of the habit of exercise, and more worried about
being a good father than about a physique. They are deciding whether to make
first contact at all, not comparing programme details. The site's job is to lower
the cost of that first message.

This narrowed on 2026-08-19 at the user's direction, from the broader "people who
feel gyms are not for them". The earlier audience is still served by the same
page — the tone and the ME paragraph both still land for beginners and returners
— but the story and the group offers name dads explicitly.

**The headline no longer does, as of 2026-12-03**, at the user's direction: it
reads "Personal training for those who want to keep up, and stay there". The
audience above was not re-decided and still stands — dads remain who this page
is for and who the rest of its copy names. What changed is only who the first
line *addresses*, which is now anyone. `CONTENT.md` §2 carries the reasoning and
the recommendation that was made against it. If the intent was to widen the
audience itself rather than the address, that is still an open decision and
needs Nick, not an inference drawn from this line.

Secondary: their kids, via the dads-and-lads and dads-and-daughters groups; and
general 1-2-1 clients with ordinary fitness goals who are choosing a trainer in
Exeter, including confident gym-goers who only want online accountability.

## Product Purpose

A one-page personal site for Nick Davies, letting him promote himself as an
individual trainer separately from Thrive Collective, and giving him somewhere
to hold his own story, testimonials and images. Success is a stranger sending
Nick a WhatsApp message or email.

## Positioning

Nick is a Thrive Collective co-founder who arrived as a client, not a trainer,
and a dad of three who sat on his own sofa too tired to play with his kids. He
has lived with ME since he was seventeen. A Christmas gift of six sessions with
Tom Bottoms changed that, and he is now training towards his own PT
qualification, due to complete by Christmas 2026.

He is selling neither chronic-illness coaching nor a weight-loss programme. He is
offering ordinary 1-2-1 training, and family training, from a father who has been
the man on the sofa. Two things a neighbouring trainer cannot truthfully copy:
the client-to-co-founder-to-trainer route, and the dad's own starting point.

The ME is credential, not product, and the copy says so in his own words: "not a
specialist qualification, just real, lived understanding".

## Operating Context

Nick trains at three kinds of venue: Thrive Collective (Exeter Business Centre,
39 Marsh Green Road West, Marsh Barton, Exeter), T60 at Seale Hayne (which may
carry a travel charge), and private gyms by arrangement. Thrive is a small
private personal-training facility, not a big-box gym.

Visitors will often arrive from Nick's Instagram or from Thrive's team page, and
many will cross-check him against thrivecollectiveexeter.co.uk. The site must
send people to Thrive for the gym itself and for booking, and keep enquiries
about Nick coming to Nick.

Nick is building his own training business alongside continuing work at Thrive,
so the site has to read as his, not as a Thrive sub-page.

## Capabilities and Constraints

- Single page. Six nav sections (About Nick, What I offer, Prices, Thrive,
  Testimonials, Contact) plus two reachable only by scrolling: the Christmas
  offer panel and Where I train.
- The Christmas offer is a self-contained petrol panel with no nav link, so it
  can be deleted in one cut when the season ends.
- Static hosting on Vercel; no database, no auth, no CMS.
- Primary action is a direct WhatsApp message or email to Nick. No contact form
  and no form backend in v1. Actual booking happens on Thrive's site after
  sign-up, so this page never needs a calendar.
- Must link out to Thrive Collective rather than reproduce it.

### Undecided — do not invent

- **How much of the rest of the brand is settled.** The Aug 2026 brief supplies
  colours, type, a signature device and twelve icons, and Nick described all of
  it as a work in progress. The Nov 2026 logo guide restates the same five
  colours and the same two faces without changing a value, which is good
  evidence the palette and type have held — but Nick has not said so in as many
  words, so treat them as current rather than final.
- The exact awarding body and completion date of the PT qualification. As of
  2026-08-19 it is **in progress, due by Christmas 2026** — which resolves the
  earlier open question of whether it was already held.
- When the Christmas offer expires, and whether the six-session block discount
  is the same reduction as the six-session Christmas price or a separate one.
- Session length; availability and opening hours at Thrive and at T60; the travel
  charge for T60; per-child pricing for the family groups.
- Whether the dads-and-lads and dads-and-daughters groups have enough interest to
  run at all — the copy asks readers to say so, which means the page is doing
  demand discovery, not selling a scheduled class.
- Whether the 12 days of Christmas giveaway should live on the site rather than
  only on Instagram. Nick has supplied no prizes, dates or entry mechanism, so
  the page points at Instagram and states none.
- Thrive's team page listing for Nick ("Co-Founder & Client") is Thrive's call,
  not this site's.

## Brand Commitments

- **The domain is nickpt.com**, confirmed by the client on **3 Dec 2026**, which
  closes the question of whether Nick wanted his own domain. The site is
  canonicalised to `https://nickpt.com/` and every absolute URL in the head and
  the structured data points there. `www.nickpt.com` 308s to the apex, which the
  client set on Vercel on 3 Dec 2026; that is a Vercel setting, not a repo
  change. His email
  (nickptexeter@gmail.com) is settled and unchanged — the domain does not yet
  carry a mailbox, and the page does not pretend it does.
- **The logo and the trading name are settled.** Nick supplied a logo pack and a
  two-page guide on **3 Dec 2026**, marked "Logo D, approved November 2026". The
  trading name it fixes is **Nick Davies Personal Training**, which closes the
  "still questioning the name" question open since 2026-09-02. The pack ships
  eleven lockups (full colour, reversed, on-yellow, greyscale; each transparent
  and on a ground) as PNG, PDF and SVG, plus a square icon and social banners.
  The guide's own rules, which bind: clear space is the shaded margin already
  built into every file; minimum size is 35mm in print and **180px on screen**,
  below which PERSONAL TRAINING stops being readable; never stretch, squash,
  rotate or recolour it; never put the full-colour version on yellow (the yellow
  block disappears); never add a shadow, outline or effect; never place it on a
  busy photo without a solid panel behind it. Pick by ground — light: full
  colour; dark or photo: reversed; plate yellow: the on-yellow version; one
  colour print: greyscale.
- Name: Nick Davies. Location: Exeter, UK. **Stated reach widened to "Exeter and
  the South West" on 24 Aug 2026** at the client's instruction, to leave room for
  growth; he expects to decline anything too far out. The claim lives in the
  title, meta/OG description and footer only. Both actual venues are still in
  Devon, so do not extend it into the "Where I train" section, which must stay
  literally true.
- Affiliation with Thrive Collective is real and must be visible and linked.
- Existing channels: Instagram @nick_pt_exeter, WhatsApp 07812055812, email
  nickptexeter@gmail.com. Bookings run through thrivecollectiveexeter.co.uk.
- Voice: honest, warm, low-pressure, plain-spoken. Thrive's own register is
  "no pressure, no sales pitch — just a conversation." Nick's site should sit
  comfortably beside that without imitating it.
- Explicit user decision: the visual identity is fully distinct from Thrive's
  (Thrive is dark charcoal, #FF5A00 orange, Montserrat). Nick's site must not
  read as a Thrive sub-page.

## Evidence on Hand

Sourced from Nick's own supplied copy (2026-08-19), which supersedes his message
of 2026-08-18 wherever the two differ, plus his public bio on
thrivecollectiveexeter.co.uk/meet-the-team:

- Dad of three; had three kids under five at his heaviest.
- Lived with ME since age seventeen.
- Christmas gift of six PT sessions with Tom Bottoms; client to co-founder.
- PT qualification in progress, due by Christmas 2026.
- Co-founder of Thrive Collective with Tom Bottoms and Mark Flynn.
- Venues, prices and the Christmas offer as listed on the page.
- Trainer biographies for Tom Bottoms, Mark Flynn, Sarah Patterson and Charlie
  Reynolds, supplied by Nick. These are claims about **other named people** and
  each of the four should approve their own paragraph before launch.

Superseded, and no longer on the page: "diagnosed with ME in 2007" (now "since I
was seventeen"), the completed Level 3 Diploma claim (now in progress), the 35kg
loss and the half-marathon, and the business-management / teaching / leadership
background. None of these are known to be false; the new copy simply does not
carry them, and the 35kg cannot be restored until the starting weight is settled.

Absent, and must not be fabricated:

- No client testimonials of any kind. Any testimonial block ships as an obvious
  placeholder.
- No photography. No portrait, no training shots, no group shots, no facility
  images cleared for use. Any shot of a child or a client transformation needs
  documented permission before it goes anywhere near the page.

## Product Principles

1. **The first message is the conversion.** Every section is judged on whether
   it makes sending a WhatsApp less frightening, not on how much it explains.
2. **His story is credential, not product.** The ME and the sofa are why he is
   trustworthy; they are not the thing being sold. Never let the page read as
   chronic-illness or weight-loss coaching. What is being sold is being able to
   keep up with your kids.
3. **Say only what is true.** No invented clients, results, prices or
   qualifications. Placeholders must look like placeholders.
4. **Point at Thrive, don't absorb it.** Thrive gets a real, generous section
   and an outbound link; the gym's story is not retold here.
5. **Anyone can edit it.** Copy changes should never require a toolchain.

## Accessibility & Inclusion

The audience explicitly includes people with long-term health conditions and
reduced mobility, and Nick's own route in was through chronic illness — a site
that is hard to use contradicts the pitch. Target WCAG 2.2 AA: real text over
images of text, visible focus states, full keyboard operation, honoured
`prefers-reduced-motion`, and contrast that holds at AA for body copy.
