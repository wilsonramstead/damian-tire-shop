# Damian Tire Shop — demo site

**Live:** https://wilsoninnovations.net/damian-tire-shop/
**Business:** Damian Tire Shop · 201 US-17, Haines City, FL 33844 (Polk County)
**Phone:** (863) 588-9054 — matched on GBP **and** hand-painted on the shop's own sign
**Google:** 4.7 ★ across 240 reviews (shown — above the 4.4 threshold)
**Existing website:** none
**Tier:** 1 — Clean Slate · **Fonts:** Archivo (display) + Inter Tight (body)
**Palette:** crisp white + deep slate (`#0e1c24`) + vivid turquoise (`#0ab5ab` / `#3fe3d6`)

---

## ⚑ PITCH OPENER FOR WILSON — the Google hours are sending people to a locked door

A **5-star** reviewer wrote:

> "Google said it was going to open at 8:00am. I was there waiting for a half an hour.
> Service was pretty quick though."
> — Will, Google review

That customer still gave them five stars. The next one might not. Google currently publishes
**Mon–Sat 8:00 AM – 5:00 PM, Sunday closed**, and at least one paying customer stood outside
for thirty minutes because of it.

**Open the call with this.** Something like: *"Damian — your Google hours say you open at 8, and
one of your own 5-star reviewers wrote that he sat outside for half an hour waiting. That's
customers driving off to the next shop. What time do you actually open?"*

**How the site handles it (deliberately):**
- The hours card is framed as **"Google currently lists these hours for the shop. Opening time has
  been known to run late, so treat them as a guide."** — the site never asserts the hours as fact.
- A turquoise call-out under the table reads **"Call ahead to confirm today's hours"** with the phone
  number, and the same message leads the "Three things worth knowing" section and the footer.
- **`openingHoursSpecification` is deliberately OMITTED from the JSON-LD.** Do not add it back until
  Damian confirms the real opening time on the call. Everything else (address, phone, rating,
  payment methods) is in the schema.
- Will's review is **not** used as a review card on the site — quoting the complaint on their own
  homepage would be self-sabotage. It lives here, for the call.

Once Damian gives the real hours, updating the table + adding the JSON-LD block is a two-minute
edit and an obvious first "look what I already fixed for you" win.

---

## Facts used (verified — GBP via Places API, their own reviews, their own photographed signs)

- **Phone (863) 588-9054** — GBP national number, and legible on the shop's sign in three separate
  photographs (`863-588-9054`). **Painted-phone check PASSED**; shipped GBP-only.
- **201 US-17, Haines City, FL 33844** — commercial highway storefront, matched on GBP.
- **4.7 ★ / 240 Google reviews** — shown in the hero trust chip, the topbar, the split badge, the
  numbers strip and the JSON-LD. Top-5 reviews verified all 5-star.
- **Services** — new tires, used tires, plugs/flat repair, mounting, balancing, air-and-pressure
  checks, full sets. Every one is either printed on their own sign (`NEW & USED TIRES`) or named in
  a review ("They sell tires. Repair tires. Balance tires. Got used tires and much more.").
- **Payments: Cash, Zelle, Cash App — NO CARDS.** Double-evidenced: a reviewer lists
  "Payments: Zelle, Cash app, Cash", and a red **CASH ONLY** plate is bolted to their own sign in two
  photographs. **No card logos or card-payment implication appears anywhere on the site.**
- **Parking is limited** — one honest line in the visit section plus a "Good to know" card, quoted
  from the same reviewer: *"Parking is limited — if it's full give them a few minutes and you'll get
  service. As soon as one leave one comes in."*
- **$15 plug in 15 minutes** — quoted and attributed to the customer who wrote it, never presented
  as a shop-wide price list. The numbers strip labels it "In and out on a plug, per one customer".
- **Owner Damian** — referenced factually only, via the verbatim review "Damian and Crew are
  awesome". No "Why Damian" section, no invented title, no biography.
- **Henry** — named as staff exactly as the reviewer named him ("Henry provided great customer
  service"); not conflated with Damian.
- **The building** — bright lime-green over grey painted brick, two open bays, used tires racked with
  sizes written on the sidewalls, floor jacks lined up on the concrete. All described straight from
  their own photographs.

## Reviews on the page

All five quotes are verbatim from the Google profile (light normalization only — sentence-ending
periods added, decorative emoji removed). Attributed first name + last initial. No review card was
invented or paraphrased.

| Shown as | Source review |
|---|---|
| Eric Z. | "Great fast service and very reasonable prices…" |
| Julio R. | "Been coming here for years. Fast & Reliable…" |
| RickóShei W. | "…in and out in 15 minutes and the Plug was only $15…" |
| Maria C. | "Henry provided great customer service…" |
| Eric Z. | the limited-parking note, quoted as its own card |

## Photography — 100% the shop's own GBP imagery, zero stock

Ten photos were pulled from the Google Business Profile through the Places API photo-media endpoint
at full resolution and re-encoded with PIL (all ≤ 350 KB, progressive JPEG). **No stock photography
is used anywhere on this site**, so no Unsplash IDs were introduced.

The mandatory dedup grep (`(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` across
`websites/*/index.html`, `websites/*/README.md` and `templates/*/`) was run immediately before
download and again immediately before commit: **2264 IDs in use portfolio-wide, zero consumed by
this build.** No phash comparison against the UNKNOWN self-hosted folders was required for the same
reason — nothing here came from a stock library.

| File | Source | Notes |
|---|---|---|
| `hero-shop.jpg` | GBP photo | both bays open, tires stacked across the concrete, sign centred — cropped 16:9 from the 4:3 original |
| `og-preview.jpg` | same frame | 1200×630 link-preview crop for the DM |
| `storefront.jpg` | GBP photo | the full green-and-grey frontage with three floor jacks parked outside |
| `tech-wheel.jpg` | GBP photo | technician torquing a wheel on the concrete; used for the split feature and a gallery tile |
| `cash-only.jpg` | GBP photo | the sign with the CASH ONLY plate legible — the payment fact, photographed |
| `bay-sign.jpg` | GBP photo | the sign and the stock lined up out front |
| `wheel-off.jpg` | GBP photo | a coupe on a floor jack, wheel off, spare alloys on the ground |

**Four GBP photos were rejected:**
- Two showed the interior of a **Spectrum store** — wrong business entirely.
- One showed a **mobile detailing van carrying another company's phone number (407-566-1023)**.
- One showed customers including a **child** at close range in the lot — privacy.

Every surviving image was opened and visually checked against its alt text. The `KUMHO TIRE` banner
visible inside one bay is a tire brand on their wall, not a competitor — no brand claim is made
anywhere on the site from it.

## Facts deliberately left out

- **The GBP hours as an assertion** — see the pitch-opener section above.
- **Any pricing beyond the one attributed $15 plug** — no price list, no "starting at".
- **Years in business / founding year** — a reviewer says "been coming here for years", which is not
  a number, so no number is claimed.
- **Brands carried** — the Kumho banner is in a photo but was never turned into a claim.
- **Email address, licence numbers, warranty terms, appointment booking** — none exist on record.
- **Number of bays as a hard count** — the photos show two large bay openings but the frontage may
  continue past the frame, so the site says "both bays" only where a single photograph shows them.

## Build notes

- Single self-contained `index.html` + `assets/`. Tier 1 Clean Slate per DESIGN.md.
- `noindex` + DEMO comment in place. `og:` tags absolute at
  `https://wilsoninnovations.net/damian-tire-shop/` with `og:image`.
- Mobile header standard: call CTA flush right at all widths, icon-only ≤ 600px, brand never clipped.
- **No fixed/sticky bottom mobile call bar** (banned 8/3) — the header call CTA is the persistent
  contact affordance.
- Scroll reveals use the standard recipe (translateY 26px / scale .975 / blur 7px, .8s, IO
  `rootMargin` bottom +12%, momentum sweep), all gated behind `prefers-reduced-motion`.
- Verified with puppeteer-core + Edge at true 390px and 1440px: **zero horizontal overflow at both
  widths**, and the full hero stack (eyebrow → headline → sub → CTA pair → trust chip) sits above the
  fold with **no scroll at 1440×900 (chip bottom 703px) and 1366×768 (chip bottom 648px)**, and on
  mobile 390×844 (chip bottom 738px).
- Palette is deliberately turquoise, not blue — kept clear of the tire siblings (tires-r-us
  charcoal/signal-red, ma-used-tires white/cobalt, southland-tire cream/barn-red/brass,
  left-lane-auto-tire graphite/orange) and of the parallel wave-62 build spikers-wheels-tires
  (white/gunmetal/electric-purple).

Website by Wilson Innovations.
