# Conversion Audit: Stay Dry Roofing of Tampa Bay

**Page audited:** https://staydryfl.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Free-estimate request — phone call (813-232-9430) or Roofle "Instant Roof Quote" widget
**Audience:** Tampa Bay homeowners and property managers needing roof replacement/repair; storm/leak-driven searchers are a primary mobile audience
**Views reviewed:** Desktop [yes — headless-Chrome renders + dumped DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl and Node fetches to this host fail (`schannel: server closed abruptly` / `socket hang up`), but headless Chrome loads the site fine — so this pass used Chrome screenshots (desktop 1440px top-of-fold + full page, mobile 412px), `--dump-dom` source for all 13 pages, the Impeccable detector on the dumped HTML, and inline-CSS checks. Where a claim needs live CSS files (linked stylesheets), it is marked as based on inline/dumped CSS only. No scores were invented for anything not rendered or measured.

**Pages reviewed (13 pages — every visitor-facing page linked from nav/footer/sitemap structure):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/residential-shingle-roof/` Residential Shingle | ✅ visited (render + DOM) |
| 3 | `/residential-flat-roof/` Residential Flat | ✅ visited (DOM) |
| 4 | `/residential-metal-roof/` Residential Metal | ✅ visited (DOM) |
| 5 | `/commercial-shingle/` Commercial Shingle | ✅ visited (DOM) |
| 6 | `/commercial-flat-roof/` Commercial Flat | ✅ visited (DOM) |
| 7 | `/gallery/` Gallery | ✅ visited (render + DOM) |
| 8 | `/stay-dry-roofing-history/` Our History / About | ✅ visited (DOM) |
| 9 | `/roof-financing/` Roof Financing | ✅ visited (DOM) |
| 10 | `/stay-dry-roofing-reviews/` Our Reviews | ✅ visited (DOM) |
| 11 | `/faqs/` FAQs | ✅ visited (DOM) |
| 12 | `/blog/` Blog index | ✅ visited (DOM) |
| 13 | `/contact/` Contact | ✅ visited (render + DOM) |

*Blog posts (6 articles linked from homepage/blog index) were inventoried from the homepage carousel and blog index; individual posts were not opened line-by-line — the pattern (real, useful titles; dated content) was verified, and no post was found to be a conversion path. Two guessed URLs (`/residential-shingle-roofing/`, etc.) returned the designed 404 page and confirmed the real slugs above.*

---

## Summary (one page)

**First impression (5-second test):** A Tampa Bay roofer's navy-blue site with a dusk house photo and the words "Protecting your family and lifestyle with Master Elite roofing." Trade and area are clear; the phone number is in the header. But the hero itself has **no button** — the only actions in the first screen are the header phone pill and a vertical "Instant Roof Quote" tab pinned to the right edge. The reason to choose Stay Dry (since 1987, GAF Master Elite top-2%, 50-year Golden Pledge, BBB A+ since 1992) is all *below* the fold, and the nav's Home/logo link still points at a staging domain.

**What is working**

- The proof is real and now on-page: GAF badge row (Master Elite, Golden/Silver/System Plus) renders on the homepage certifications band and the shingle/commercial-shingle pages; named Google reviews (Alan Bruce, Christopher Cobb, Daniel Herzog, Tiffani Unverzagt) with star rows appear on the homepage, Contact page, Reviews page and every service page footer block.
- The Contact page carries a genuine trust list: "An A+ rating with the BBB since 1992 · GAF Master Elite contractor · Licensed, bonded, and insured · Up to 50 year warranties · 100% satisfaction guarantee · Simple financing."
- Two numbers everywhere (`tel:813-232-9430`, plus 941-955-9440 in the footer), licence number in the footer (Lic# CCC1330343), service-area list, and a real Roofle widget (script + mount present on every page; "Instant Roof Quote" tab visible in renders).
- Service pages have real structure: H1 per service, an explainer H2/H3 set, material specifics (TPO, Modified Bitumen, HydroStop, GAF systems), and a closing estimate CTA block.
- The designed 404 page ("404 — OOPS! PAGE NOT FOUND" + Go Back button) is better than most sites' — worth keeping in a rebuild.

**Top 3 issues to fix first**

1. **The homepage hero has no primary CTA, and the Home/logo link goes to staging.** Evidence: hero render shows H1/H2 text over the photo with no button — the DOM's only hero-adjacent actions are the header phone pill and the Roofle tab; homepage buttons found are "Request a free estimate" and "Request Estimate" (both further down, both to `/contact/`). Separately, the dumped DOM still contains `danielf48.sg-host.com/` references (logo/Home links) — clicking Home leaves the production site for a staging domain. (Severity: Critical.)
2. **Estimates have no verified form — the conversion path is phone or a third-party widget.** Evidence: dumped DOM for `/contact/` contains **zero `<form>` elements and zero inputs**; the enquiry mechanism is the Roofle widget (`roof-quote-pro-widget.js` + mount div) plus `tel:` links. A visitor who won't call and doesn't trust/persist with the Roofle tab has no first-party way to leave name + number. (Severity: Critical/High — see §7 caveat.)
3. **Trust arrives late and sideways.** Evidence: no reviews, stars, "since 1987", or GAF badges in the hero/first screen; the swap-test headline ("Residential & Commercial roofing Tampa Bay") leads, the benefit subhead follows, and proof starts several sections down. The December audit made the same point; the reviews/badges that now exist are still below the fold and not adjacent to the header CTA. (Severity: High.)

**Quick wins (can be done this week)**

- Fix every `danielf48.sg-host.com` href to `https://staydryfl.com/` (header template) — one change, removes the most visible "broken" signal.
- Add one primary button in the hero: "Get My Free Estimate" → `/contact/` (or opens Roofle), with 813-232-9430 as the secondary.
- Put a one-line proof strip under the hero CTAs: "GAF Master Elite · BBB A+ since 1992 · 4.5★ from 205 Google reviews · Since 1987" (verify star count/rating before publishing).
- Fix the footer address link: the address currently wraps a `tel:` link (`4700 N. Florida Ave…` → `tel:813-232-9430`) — tapping it dials instead of opening maps.
- Replace the blog archive meta description (live today it still reads "Another Blog post | August 13, 2020 Lorem ipsum…") and the Gallery `<title>` typo ("Residential a commercial roofing").

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 5/10 |
| Pricing | 3/10 |
| Forms | 2/10 |
| Mobile | 4/10 |
| Accessibility | 4/10 |

**Overall: 3.9/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Note: Trust is up from the December audit's implied standing because reviews + GAF/BBB proof now render on-page; Forms stays 2/10 for the reason in §7.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Stay Dry at **Performance 18/100, LCP 6.5 s, page weight 3 046 KB**. Corroborating fresh evidence this pass: 30 stylesheets on the homepage DOM, ~112 image elements on the Contact render DOM (mostly map tiles/testimonial widgets), zero lazy-loading on homepage images (`lazy=0`), and Roofle + map + review widgets loaded sitewide. Treat the 18/6.5 s/3.0 MB as a snapshot to re-verify with a fresh run before quoting — but the page-weight cause (builder + widgets) is visible in today's DOM.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage H1/H2, all 5 service-page H1s, Contact/Reviews/History/Financing/Gallery/FAQ/blog H1s and titles.

**What is working**

- The subhead "Protecting your family and lifestyle with Master Elite roofing" is benefit-led and specific — the differentiator (Master Elite) is in the first screen's text, even if it's not in the H1.
- Longevity + credentials are true and strong: "since 1987 / over 30 years", "GAF Master Elite… less than 2% of all contractors", "Golden Pledge covers 100% of material defects for 50 years."

**Findings**

- **H1 is a service+place list; it fails the swap test** (Severity: High). Evidence: homepage `<h1>Residential & Commercial roofing Tampa Bay</h1>` — and the same H1 is reused as the hero H1 on Contact and FAQs. Why it matters: every Tampa roofer's headline could be this; the actual reasons (1987, Master Elite, 50-year pledge) are one heading lower. Fix: H1 = outcome + proof, keep service+city as the subhead or title tag.
- **Every page's hero repeats the same two lines** (Severity: Medium). Evidence: Contact H1 is the homepage H1 with H2 "Contact Stay Dry Roofing of Tampa Bay for a FREE estimate today"; FAQs carries both "FAQs" H1 and the homepage H1 again. Why it matters: page-identifying headlines are wasted; a visitor landing from search can't tell which page they're on by headline.
- **Titles carry typos into search results** (Severity: Medium). Evidence: homepage `<title>Residential a commercial roofing Tampa Bay</title>`; Gallery `<title>Residential a commercial roofing</title>`. Why it matters: the title is the ad — a typo there reads as carelessness before the click.

**Recommended fix:** H1 pattern per page: proof-first outcome ("Tampa Bay roofs protected for 50 years — family-owned since 1987"), service pages add the material ("Asphalt shingle systems with GAF's 50-year Golden Pledge"). Fix both titles.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (desktop full-page render + heading order), each service page's path hero → content → CTA block, contact route length.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Header (logo, nav, phone pill) + hero photo/H1/H2 + Roofle tab | **Fix — no hero CTA** | First screen offers only header phone + edge tab; Home link → staging |
| 2 | "Commercial and residential roofing runs in our family" (30+ years story) | Keep copy, move proof up | Good story; tenure proof belongs in hero, not paragraph 2 |
| 3 | "Elite level craftsmanship and certifications" + 4 GAF badges + Request a free estimate | Keep (promote) | Strongest trust block on the site — currently mid-page |
| 4 | "First impressions that last 50 years" + blue-roof photo + 50-year badge + Request Estimate | Keep | Outcome-led ("impressing neighbours… for half a century") — the model for service copy |
| 5 | Blog carousel ("Money saving articles") | Demote | Useful content, but it occupies prime mid-page real estate ahead of reviews |
| 6 | "Committed to customer satisfaction" — 3 Google review cards | Keep (move up) | Named, specific, starred — belongs directly under the hero |
| 7 | Footer: address/phones/map/Hours/Lic#, ©2020 | Fix | ©2020, address wrapped in `tel:`, map iframes `aria-hidden` |

**Findings**

- **Hero dead-ends the highest-traffic arrival** (Severity: Critical). Evidence: §Summary #1. Why it matters: a landing visitor must self-invent the next step.
- **No service overview on the homepage** (Severity: High). Evidence: full-page render + heading order — no Shingle/Flat/Metal/Commercial cards; self-selection requires the nav dropdowns. Why it matters: three residential + two commercial intents all enter through one menu.
- **Service pages share one skeleton; endings are decent, middles generic** (Severity: Medium). Evidence: H2 patterns repeat ("Protecting your family…" residential, "Protecting your business…" commercial-shingle), each page carries the same testimonials block + "Get A Free Roofing Estimate Now!" footer band. Why it matters: consistent, but a Flat-roof visitor and a Metal-roof visitor read near-identical pages until the material sections.

**Recommended fix:** Hero CTA → proof strip → the 3 reviews → certifications band → 5 service cards → blog. Service pages: unique outcome subhead per material (the "First impressions" section is the voice model), review snippet adjacent to the estimate button.
**Impact / Effort:** High / Low–Medium.

### 3. Copy (5/10)

**What I checked:** Homepage intro/certifications/first-impressions sections, all 5 service pages' heading sets, Contact trust list, History, Financing, FAQ headings, blog index.

**What is working**

- The homepage mid-sections are genuinely good: outcome-led ("First impressions that last 50 years"), specific ("Golden Pledge covers 100% of material defects for 50 years"), human ("treating you like our very own family").
- Service pages name real specifics: TPO, Modified Bitumen, HydroStop, "GAF Asphalt Residential Shingles System at a Glance" — a knowledgeable visitor can judge fit.
- Contact trust list is crisp and quotable: BBB A+ since 1992, Master Elite, licensed/bonded/insured, 50-year warranties, 100% satisfaction guarantee, simple financing.

**Findings**

- **Service intros still feature-led** (Severity: Medium). Evidence: shingle H2/H3 set opens "Residential shingle roofing installed by a GAF Master Elite contractor with a 50 year warranty"; flat leads with "modern design with functionality". Why it matters: warranty/license are table stakes claims; the outcome ("no leaks through hurricane season", "lower cooling bills") is missing until later sections.
- **Placeholder/typo debris still live** (Severity: Medium). Evidence: blog meta description "Another Blog post | August 13, 2020 Lorem ipsum dolor sit amet…"; two titles with "Residential **a** commercial roofing"; footer "© 2020 Stay Dry Roofing Services, Inc."; History H1 "About Stay Dry Roofing **ofTampa Bay**" (missing space). Why it matters: each says "unmaintained" on a $15–30k purchase.
- **Reviews are truncated mid-sentence with "Read More »"** (Severity: Low). Evidence: homepage cards end "…the only company of the first ones I contacted to..." etc. Why it matters: the visible snippet often cuts before the payoff; and the "»" suffix is template chrome, not copy.

**Recommended fix:** One copy pass: outcome-first service intros, finish or trim review snippets at sentence ends, fix the four debris items, update footer/copyright year.
**Impact / Effort:** Medium / Low.

### 4. CTAs (3/10)

**What I checked:** Every CTA on the homepage render, header, service pages, Contact, footer (text, type, destination).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | 813-232-9430 | Header pill (desktop) + phone icon (mobile) | `tel:` | Works; only hero-visible action | Keep — demote to secondary once hero CTA exists |
| 2 | Instant Roof Quote | Vertical right-edge tab, every page | Roofle widget trigger | Works visually; unlabeled mechanics, edge-collision risk on mobile | Keep, but pair with an in-flow "Get My Free Estimate" button |
| 3 | *(none)* | Homepage hero | — | **No button in the hero** | "Get My Free Estimate" → `/contact/` |
| 4 | REQUEST A FREE ESTIMATE | Certifications band | Button → `/contact/` | Works; inflated caps label | "Request my free estimate" |
| 5 | REQUEST ESTIMATE | First-impressions section | Button → `/contact/` | Works | Unify label with #4 (one verb, sitewide) |
| 6 | Get A Free Roofing Estimate Now! | Footer band heading above address/phones | Heading (address is `tel:`-wrapped) | Address tap dials the phone instead of opening maps | Heading stays; address → `maps` link; phones stay `tel:` |
| 7 | Get Your Free Estimate (service pages) / footer band | Service-page endings | Button/link → contact | Present on service pages — good — but identical generic label | Per-service: "Get my shingle roof estimate" etc. |

**Findings**

- **Hero has no CTA** (Severity: Critical). Evidence: §Summary #1.
- **Two labels for one action** (Severity: Medium). Evidence: "REQUEST A FREE ESTIMATE" vs "REQUEST ESTIMATE" on the same page, both to `/contact/`. Why it matters: inconsistent verbs make the button feel unconsidered; pick one ("Request my free estimate") and reuse it.
- **Address-as-phone-link bug** (Severity: Medium). Evidence: footer anchor `4700 N. Florida Ave. Tampa, Fl. 33603` → `tel:813-232-9430`. Why it matters: mobile users tapping for directions get a dialler instead of a map — a small, daily friction guaranteed to be hit.
- **Header hierarchy inverts the funnel** (Severity: Medium). Evidence: header offers phone twice (icon + pill) and zero estimate action; a visitor who wants written pricing must find the edge tab or scroll. Why it matters: not everyone will call a roofer cold; the written path should be equally visible (see §7).

**Recommended fix:** Header: logo (fixed href) · nav · [Get My Free Estimate] primary · [813-232-9430] secondary. Hero: same pair. One label sitewide. Fix the address link.
**Impact / Effort:** High / Low.

### 5. Trust (5/10)

**What I checked:** Review rendering/inventory, certification badges, BBB/licence signals, guarantee statements, gallery/History imagery, footer.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| Alan Bruce, Christopher Cobb, Daniel Herzog, Tiffani Unverzagt — named Google reviews, 5-star rows, truncated snippets | Testimonials | Homepage, Contact, Reviews page, all service pages | Medium-strong content; snippets cut mid-sentence |
| GAF Master Elite + Golden Pledge + Silver Pledge + System Plus badge images | Manufacturer credentials | Homepage certifications band; shingle + commercial-shingle pages (badges in DOM) | Strong where present; absent as images on flat/metal/commercial-flat (0 GAF- badge hits) |
| BBB A+ since 1992 (text) + BBB badge image | Accreditation | Contact trust list; BBB svg `<img>` in flat/metal DOM | Medium — text claim strong, badge inconsistently placed |
| "Licensed, bonded, and insured" · Lic# CCC1330343 · HomeAdvisor Screened & Approved badge | Licensing | Contact list, all service pages, footer | Medium-strong |
| "100% satisfaction guarantee" · 50-year Golden Pledge (100% material defects) | Risk reversal | Contact list; homepage copy | Strong text; not adjacent to hero/header CTA |
| 205 Google reviews / 4.5★ (lead-sheet figure) | Rating | **Not displayed anywhere found** | Weak — the aggregate proof never renders |
| Gallery (52 photo `<img>`s in DOM, 0 captions) | Work proof | Gallery page | Weak — photos exist; zero captions/context (see §9) |
| Blog meta = Lorem ipsum; footer ©2020 | Hygiene | Blog index, footer | Negative micro-signals |

**Findings**

- **Aggregate rating never shown** (Severity: High). Evidence: no "205 reviews" / star-average string found in homepage/contact DOM despite the lead sheet recording 4.5★/205. Why it matters: individual reviews persuade; the aggregate number is what a scanning visitor trusts in 2 seconds. Fix: "4.5★ · 205 Google reviews" in the hero proof strip (verify current figure first).
- **Certification badges uneven by page** (Severity: Medium). Evidence: GAF badge images on shingle/commercial-shingle (15–18 hits), none on flat/metal/commercial-flat; BBB badge image present only on some pages. Why it matters: the flat/metal visitor gets a thinner proof page for the same money decision.
- **No team/shop photography** (Severity: Medium). Evidence: hero/gallery imagery is houses and roofs (`Home-hero.jpg`, `Gallery-Hero.jpg`, `50yearhouse.jpg`); History page DOM shows badge/testimonial images, no founder/team photos identified. Why it matters: "family runs in our family" copy with zero faces — the claim is textual only.

**Recommended fix:** Proof strip under hero CTA (rating aggregate + Master Elite + BBB 1992 + since-1987); uniform badge row on all 5 service pages; finish review snippets at sentence boundaries; add 3–5 real crew/job photos to History + homepage.
**Impact / Effort:** High / Low–Medium.

### 6. Pricing (3/10)

**What I checked:** Financing page, homepage sections, service pages, Contact page for any price/financing signal.

**Findings**

- **Financing exists but is a dead-end showcase** (Severity: Medium). Evidence: Financing page DOM carries the Payzer payment link (`payzer.com/Payment/ExternalMake…`) and a `jpp-button.png`; body copy promises "affordable financing to make payments easy" but no pre-qualification, rate range, term example, or "check eligibility" action was found in the dumped text. Why it matters: for a $15–30k roof, "how much per month" is the question right after "how much" — the page answers neither in the visible copy this pass could capture.
- **No price anchors anywhere** (Severity: Low). Evidence: zero dollar figures for services across 13 pages (warranty years and licence numbers yes; prices no). For replacement roofing, full pricing transparency isn't expected — but reassurance patterns are ("detailed breakdown, not a ballpark" — the Contact page actually says this; it should sit next to the estimate CTA, not only in body copy).

**Recommended fix:** Financing page: one worked example ("$18,500 roof ≈ $XX/mo over 60 months — check eligibility in minutes, no obligation" — only if true), keep Payzer for payments, add the apply path. Move "detailed written breakdown, not a ballpark figure" to under the CTA buttons.
**Impact / Effort:** Medium / Low.

### 7. Forms (2/10)

**What I checked:** `/contact/` dumped DOM (all inputs/buttons), homepage DOM, header — form presence measured, not inferred.

**Field audit:**

| Page | Form present? | Evidence |
|---|---|---|
| Contact (`/contact/`) | **No first-party form in DOM** | `forms=0, inputs=0` in dumped DOM; page = hero + "ready and here for you" copy + commitment list + reviews + footer band |
| Homepage | No first-party form | Same counts; conversion is `tel:`, `/contact/` buttons, and the Roofle tab |
| All pages | Roofle widget | `roof-quote-pro-widget.js?id=AGKeC1QH2YqDAp1w61KcC` in `<head>` + mount present (7 roofle mentions on Contact); "Instant Roof Quote" vertical tab visible in every render |

> Caveat: the Roofle widget is third-party JS — this pass confirms it **loads and renders its tab** (screenshots), but did not complete a quote flow. Whether the widget's questions, pricing output and lead hand-off work well is **Not verified** and should be tested end-to-end before quoting. What is verified: there is no Stay-Dry-owned form anywhere to fall back on.

**Findings**

- **Single-vendor conversion risk** (Severity: High). Evidence: above. Why it matters: if the Roofle tab fails, is blocked, or confuses, the only remaining path is a phone call. A roofing estimate also needs photos/measurements a 4-field form can't hold — but name + mobile + roof type + "leak/replacement" gets the callback booked.
- **Contact page wastes its intent** (Severity: High). Evidence: a visitor who navigated to "Contact" finds copy, a trust list and reviews — then must either spot the edge tab, call, or use the footer phone list. Why it matters: the highest-intent page has the weakest capture.

**Reduced-friction version (Contact page + service-page footers):** Name · Mobile · Roof type (Shingle/Flat/Metal/Not sure) · Leak or replacement? · [Request my free estimate]. Microcopy: "Detailed written breakdown — not a ballpark. We'll call within one business day." Keep Roofle as the instant-pricing path beside it, and the phone number as equal primary.
**Impact / Effort:** High / Low–Medium.

### 8. Mobile (4/10)

**What I checked:** 412px headless renders of homepage + Contact (actual viewport captures), DOM tap targets/links. Not a physical device — pinch-zoom, real touch latency and OS behaviours untested.

**What is working**

- Header collapses to logo + phone pill; the number is a real `tel:` link; hero text remains legible at 412px (eyebrow + headline over the photo).
- The Roofle tab is present on mobile renders.
- Viewport meta is correct (`width=device-width, initial-scale=1`); zoom is not disabled.

**Findings**

- **First screen still has no estimate action** (Severity: High). Evidence: mobile homepage render — logo row, hero photo, eyebrow/H1/H2, then content; the estimate path is the header phone icon or the edge tab. Why it matters: storm/leak searchers on phones are the most urgent segment and the least served: call-or-nothing in screen one.
- **Edge tab + sticky header compete for the thumb** (Severity: Medium). Evidence: vertical "Instant Roof Quote" tab pinned mid-right on mobile renders; header is sticky on mobile too. Why it matters: two floating chrome elements on a 412px screen crowd the content and risk mis-taps; a single bottom action bar (Call / Free estimate) would do both jobs.
- **Speed evidence (snapshot, corroborated)**: leads-sheet mobile Lighthouse 18/100 · 6.5 s LCP · 3 046 KB; today's DOM confirms the causes (30 stylesheets, `lazy=0` on all 32 homepage images, ~110 images on Contact incl. map tiles). Re-run before quoting; the structural cause is builder/widget weight.

**Recommended fix:** Mobile hero: headline + proof line + [Get My Free Estimate] [Call] pair in-flow; replace edge tab + icon with one sticky bottom bar (Call · Free estimate); lazy-load below-fold images; drop the Roofle script from non-conversion pages.
**Impact / Effort:** High / Medium.

### 9. Accessibility (4/10)

**What I checked:** Heading order, alt/dimension attributes (counted in DOM), aria-hidden usage, iframe labelling, inline-CSS focus/motion rules. Linked-stylesheet rules not fetched — items needing them are flagged.

**What is working**

- Heading order is sane on sampled pages (h1 → h2 → h3 chains; homepage h1, then h2 subhead, then h3 sections) — with two exceptions below.
- Testimonial avatars carry real alt text ("Daniel Herzog", "Alan Bruce"…); most homepage images have alt (28/32) and width+height (22/32).
- Zoom not disabled in viewport meta.

**Findings**

- **Duplicate H1s** (Severity: Medium). Evidence: homepage DOM order starts `h1:Home` then `h1:Residential & Commercial…`; FAQs carries two H1s (`FAQs`, homepage H1). Why it matters: screen readers and search engines get two competing page titles. Fix: single H1 per page.
- **Map/info iframes hidden from AT** (Severity: Medium). Evidence: `aria-hidden="true"` ×77 on homepage DOM, ×72 Contact (map embeds + widget frames); no `title` found on the map iframes in the dumped markup. Why it matters: location/hours info is often inside these frames. Fix: remove `aria-hidden`, add `title="Stay Dry Roofing — 4700 N. Florida Ave, Tampa"` (once the address link bug in §4 is fixed).
- **Images missing dimensions/lazy** (Severity: Medium). Evidence: homepage 32 imgs — 22 with width/height, **0 lazy**; Contact 112 imgs — only 5 with width/height, 15 with alt; gallery photo imgs mostly `w=- lazy=false`. Why it matters: CLS + slow mobile LCP (compounds §8). Fix: dimensions everywhere, lazy below fold, priority only on the hero.
- **No `:focus-visible` or `prefers-reduced-motion` in inline CSS** (Severity: Low — partial evidence). Evidence: dumped inline styles (27 KB) contain neither; linked Elementor stylesheets not fetched this pass, so global behaviour is **Not verified**. Flagged for the rebuild spec rather than asserted sitewide.

**Recommended fix:** One H1 per page; label or remove hidden iframes; image dimensions + lazy loading; rebuild spec requires visible `:focus-visible` and reduced-motion support (see Design D8).
**Impact / Effort:** Medium / Low.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: staging Home/logo links → production; hero CTA button; proof strip (aggregate rating + Master Elite + BBB'92 + since-1987) under hero CTA; fix address→`tel:` bug; blog meta + title typos + © year; one-H1-per-page; uniform GAF/BBB badges on flat/metal pages | Major projects: first-party short estimate form beside Roofle (Contact + service footers); homepage service cards + proof moved up; mobile sticky Call/Estimate bar; lightweight custom-theme rebuild (<500 KB, <2.5 s LCP target) |
| **Low impact** | Fill-ins: unify "Request estimate" labels; finish review snippets at sentence ends; gallery captions; remove `aria-hidden` from map iframes; conditional Roofle loading; remove WP generator meta | Later: real crew/team photography shoot; financing worked-example/calculator; blog → lead capture with real meta descriptions |

### Ordered action list

1. Repoint all `danielf48.sg-host.com` hrefs (logo/Home, header + mobile nav) to `https://staydryfl.com/` | CTAs/Trust | Critical | High impact / Low effort | Removes the "broken/staging" signal from every page's first click
2. Add primary hero CTA ("Get My Free Estimate" → `/contact/`) + proof strip (4.5★/205 Google — verify, Master Elite, BBB A+ since 1992, Since 1987) | CTAs/Trust | Critical | High impact / Low effort | First screen finally offers an action and a reason |
3. Add first-party short form (Name · Mobile · Roof type · Leak/replacement) on Contact + service-page footers, Roofle kept as instant-quote path; test Roofle flow end-to-end | Forms | High | High impact / Low–Med effort | Written-quote path exists even if the widget fails |
4. Fix footer address link (maps, not `tel:`), unify estimate-button labels sitewide, add header "Get My Free Estimate" button | CTAs | High | High impact / Low effort | Daily-use frictions removed; one verb everywhere |
5. Uniform badge row (GAF set + BBB) on all 5 service pages; show aggregate rating near every primary CTA; finish review snippets | Trust | High | High impact / Low effort | Flat/metal visitors get the same proof as shingle visitors |
6. Homepage: move reviews + certifications above the blog carousel; add 5 service cards (outcome-labelled) | Flow | High | High impact / Medium effort | Proof and self-selection before content marketing |
7. Mobile: in-flow hero CTA pair + sticky bottom bar (Call · Free estimate); drop the edge tab on small screens | Mobile | High | High impact / Medium effort | Urgent phone searchers can act in screen one |
8. Rewrite service intros outcome-first (voice model: "First impressions that last 50 years"); unique subheads per page | Copy | Medium | High impact / Medium effort | Visitors see their problem solved, not contractor features |
9. Hygiene pass: blog meta, two title typos, © year, History H1 spacing, one H1/page, map iframe titles, image dimensions + lazy | Accessibility/Copy | Medium | Low–Med impact / Low effort | Removes "unmaintained" signals on a high-ticket purchase |
10. Rebuild on lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP, verified by fresh Lighthouse | Mobile/Speed | High | High impact / High effort | Structural fix for Perf 18 / LCP 6.5 s / 3.0 MB |

---

## Recommended tests

1. **CTA:** If we add a primary "Get My Free Estimate" button to the homepage hero, then estimate-path clicks from the homepage will increase, because the first screen currently offers no in-flow action besides the header phone.
2. **Form:** If we add a 4-field first-party form beside the Roofle tab on Contact and service pages, then written enquiries captured will increase, because visitors unwilling to call (or blocked by the widget) gain a Stay-Dry-owned path.
3. **Trust:** If we place the aggregate rating + Master Elite/BBB proof strip directly under the hero CTA, then call/estimate clicks will increase, because proof at the decision point substitutes for scrolling to find it.
4. **Mobile:** If we replace the edge tab with a sticky Call/Estimate bottom bar, then mobile estimate starts will increase, because urgent searchers act from the thumb zone without hunting for the tab.

*(Low-traffic note: single-metro trade business — treat as prioritized recommendations; compare before/after over 30–60 days of call-tagged, form and Roofle-completion counts. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop 1440px homepage top-of-fold + full page, Contact top-of-fold, mobile 412px homepage + Contact) + dumped DOM for all 13 pages + Impeccable detector on homepage/shingle DOM + inline-CSS checks. Detector findings: `low-contrast` — white text on `#0086ff` computes 3.6:1 (needs 4.5:1) on both pages sampled; `flat-type-hierarchy` — role sizes body/h1/h2/h3/h4 all 16px in dumped CSS (largest step 1.00:1; target 1.25:1) — note the *rendered* hero type is clearly larger, so this reflects the dumped-CSS measurement (Elementor preview CSS is class-driven), not the visual size; treated as a prompt to specify a real scale in the rebuild, not as a rendered-size claim. Brand facts from the renders: navy `#072b43`-family header, bright blue `#0086ff`-family buttons, umbrella-over-roofline logo ("STAY DRY ROOFING / OF TAMPA BAY INC."), dusk house photography, GAF red/blue/silver badge set.

**What is working (design):** the navy/white/blue system is coherent top-to-bottom (header, buttons, footer band, tab all one family); the dusk-house hero photography is warm and Florida-appropriate; the certifications band with four real GAF badges is the strongest visual block on the site; the designed 404 page shows the brand can do personality when it tries; review cards with avatars/stars/names render cleanly.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Hero is a photo with text on it — and nothing to do** (renders): eyebrow + H1/H2 over the dusk house, no button, no proof, no phone in the hero block itself | The most expensive pixels on the site (first screen) carry information only; every other roofer's hero has the same photo+headline shape. Trust cost counted in §5; this is its visual form | Hero becomes an argument: outcome headline (proof in the H1, §1), one proof line, [Get My Free Estimate] + [Call] pair, badge mini-row. Photo stays — it's good — but sits behind a designed layout, not as a backdrop for naked text |
| D2 | **Template chrome: tracked ALL-CAPS eyebrows over every heading** (renders + DOM + frontend-design anti-pattern): "RESIDENTIAL & COMMERCIAL ROOFING TAMPA BAY" eyebrow, navy header with ALL-CAPS nav, "REQUEST A FREE ESTIMATE" button labels, "GET A FREE ROOFING ESTIMATE NOW!" footer heading | ALL-CAPS-everywhere is the builder default tell; when nav, eyebrows, buttons and headings all shout at the same volume, hierarchy flattens (detector's flat-hierarchy warning is the measurable shadow of this) | Sentence case as the house voice; caps reserved for at most one element (the phone number in tabular figures). Hierarchy by size/weight/space, not by shouting |
| D3 | **Type scale is not a system** (renders + detector): serif-ish display headline over photo, sans body, heading roles measuring flat in dumped CSS; section heads alternate white-on-photo, dark-on-white, dark-on-charcoal with no visible scale discipline | Nothing ranks: a visitor's eye lands on the photo, then wanders. The certifications band gets emphasis from its dark background, not from type | Specify one scale for the rebuild (display / h2 / h3 / body / small, ≥1.25 steps) in one family pairing; headings sentence-case; numbers (phone, years, rating) in tabular lining figures |
| D4 | **One blue, four jobs** (renders + detector contrast): bright blue `#0086ff` is the header phone pill, the section buttons, the Roofle tab, and link colour — all at white-text contrast of **3.6:1** (detector-measured, below the 4.5:1 body-text requirement) | The action colour fails its own text-legibility floor, and because it is used for chrome *and* actions, "blue" doesn't mean "tap me" | Darken the action blue one step until white text clears 4.5:1 (detector-verifiable), reserve it strictly for actions; links in body copy get underline+navy instead of the button blue; header/footer chrome goes quiet navy/white |
| D5 | **Sections look individually fine, collectively assembled** (full-page render): white intro → charcoal certifications → white/blue-roof split → grey blog carousel → review cards → navy footer; diagonal white-to-grey transitions between bands | Each band is a different Elementor preset demo; the diagonal transitions and band-switching are 2020-builder period style. Consistency effect on trust counted in §5 | One section rhythm for the rebuild: white/warm-grey alternating at most, one divider treatment (none, or a rule), consistent heading+eyebrow grammar, consistent card style. Retire diagonals and photo-band-per-section variety |
| D6 | **Imagery proves houses, not workmanship** (renders + DOM): dusk-house hero, blue-roof stock-style shot with a "50 YEAR WARRANTY" sticker graphic, gallery of 52 DOM photos with **0 captions and 0 figcaptions**, no crew/faces anywhere | A roofer sells the crew and the finished install; staged houses + a sticker badge read as marketing graphics. Gallery photos without captions (§9) waste the best proof asset | Real job photography first: crew on a tear-off, finished shingle/flat/metal installs, a panel-side detail — captioned "Standing-seam metal · Palm Harbor · 2024". One warm finished-home hero retained. Sticker-graphic badges replaced by the real GAF badge row already in the toolkit |
| D7 | **Subpages reuse the homepage's clothes** (Contact/shingle renders): same hero formula (eyebrow + big serif headline over photo) on Contact, Gallery, service pages; Contact's first screen is a photo banner + headline, the enquiry mechanism (Roofle tab) at the edge | Landing from search, every page announces itself identically; the Contact page — highest intent — spends its first screen on atmosphere instead of capture (CRO cost in §§2/7) | Page-type templates: service pages get material-specific hero (real material photo + outcome H1 + proof strip); Contact leads with the form + trust list side by side; Gallery leads with captioned work, not a camera-person banner (current gallery hero photo is a photographer holding a DSLR — meta, but not proof) |
| D8 | **Mobile: two floating chrome systems + no in-flow action** (412px renders): sticky navy header (logo + phone pill) *and* mid-edge vertical Roofle tab, hero photo full-screen, headline wraps to 3 lines over the photo | Thumb-zone chaos: the two floating elements fight, and the primary action (estimate) isn't in the flow at all. Speed compounding in §8 | One sticky bottom bar (Call · Free estimate); hero text block compact with CTAs in-flow; tab retired on small screens (its job moves into the bar); specify `:focus-visible`, ≥44px targets, `prefers-reduced-motion`, safe-area padding in the rebuild — inline CSS today shows no focus-visible/reduced-motion rules (**Not verified** in linked sheets; spec it regardless) |
| D9 | **Interface-quality gaps measured in DOM** (Vercel guidelines applied to dumped source): images without dimensions (homepage 10/32 missing width/height, Contact 107/112), zero `loading="lazy"` on homepage (32 imgs), duplicate H1s, `aria-hidden` iframes, no `:focus-visible` in inline CSS, WP/Elementor versions exposed in meta (WordPress 7.2) | CLS + slow LCP (measured context §8), AT users locked out of map info, keyboard focus state unknown | Rebuild spec: explicit width/height on every image, lazy below fold + priority hero only, one H1/page, titled iframes, visible focus rings, reduced-motion respected, versions stripped. Detector contrast item (D4) re-run post-build |

### Redesign Direction

**Concept: "Dry in every storm since 1987"** — the umbrella in the logo is the brand's one memorable idea: protection, family, Florida weather. The redesign makes that literal and visible: deep storm-navy + one trustworthy blue, real roofs and real crew, the 50-year promise as the hero's proof — a roofer that looks as durable as its warranty. Explicitly **not** a generic blue-trades template (which is what the current Elementor build already is), not dark/tech, not SaaS.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep navy/white/blue + umbrella-roofline mark; strip ALL-CAPS chrome, diagonals, sticker graphics. Direction B (client's choice): bolder "storm-ready Florida" variant — deeper navy, larger display type, full-bleed real-install photography |
| Typography | One sturdy grotesque for headings + body (or a warm serif display *only* for the hero line, used once); real stepped scale (≥1.25), sentence case, tabular numerals for phone/years/rating. Headline type carries the promise: "Covered for 50 years." |
| Layout | Left-aligned bands, white/warm-grey rhythm, no diagonals: Hero (headline/proof + CTA pair + badge mini-row) → reviews once → certifications band → 5 service cards → first-impressions/warranty band → captioned gallery → financing explained → contact band. Blog demoted below proof |
| Colour | Storm navy (chrome/text), action blue **darkened to ≥4.5:1 with white text** (detector-verified), warm off-white ground, light warm-grey dividers. Footer navy kept; © current; licence line retained |
| Imagery | Real installs + crew first, captioned by material/city/year; one dusk-house hero moment retained; blue-roof stock + sticker badge retired; GAF badge row (real artwork) as the recurring proof motif |
| UI / components | One kit: single button style/label ("Request my free estimate"), navy secondary for call, badge row component, review card component, form with visible labels/autocomplete/≥44px targets/visible focus/inline errors; sticky mobile bottom bar; reduced-motion respected; every image dimensioned + lazy below fold |
| Hero / sections | H1 pattern: outcome + proof + place ("Tampa Bay roofs covered for 50 years — family-owned since 1987"). Under CTAs: "4.5★ · 205 Google reviews · GAF Master Elite · BBB A+ since 1992" (verify figures). Service pages: material photo hero + outcome subhead + review snippet by the CTA + uniform badge row |
| Brand feeling | "The umbrella over Tampa Bay since 1987": steady, warrantied, unbothered by weather. Success test: 5 seconds → what (roofs), why them (Master Elite + 50-year + reviews), how (estimate or call) — at 412px as well as desktop |

*Direction fitted to this business (family-owned Tampa Bay roofer, Master Elite, storm-driven demand); proposed from rendered evidence + existing mark/palette, not quoted as existing brand guidelines — confirm palette/type with client.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1–5 — staging links, hero CTA + proof strip, address-link fix, label unification, badge uniformity, hygiene pass. Hours of Elementor/copy work; removes the critical breaks and the visible-neglect signals.

**Then pitch the rebuild:** Perf 18 / LCP 6.5 s / 3.0 MB (snapshot — re-run fresh) on a 30-stylesheet builder stack with sitewide third-party widgets is structural, not patchable. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT editing for the owner), two design directions to choose/tweak — (A) evolved-brand modernisation per the direction above, (B) bolder storm-ready variant — both on the same fast, conversion-structured skeleton (hero CTA + proof strip, service cards, uniform badges, short form + Roofle, sticky mobile bar).

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (GA4, Clarity, call tracking), Search Console, fresh Lighthouse/Core Web Vitals (snapshot figures from `50-wordpress-leads.xlsx` only — re-run before quoting), Roofle widget end-to-end UX/pricing accuracy, Payzer payment flow, competitor comparison, ROI modelling, technical SEO beyond titles/meta observed. Linked-stylesheet CSS (focus states, motion) was not fetched — §9/D8/D9 items depending on it are flagged Not verified, based on dumped inline CSS.
- Evidence notes: Chrome renders + `--dump-dom` used because curl/Node fetches are refused by this host (`schannel` close / socket hang-up) — page content verified in-browser, so link/form/image counts are from the rendered DOM. The Impeccable detector ran on dumped HTML (home + shingle): low-contrast `#ffffff` on `#0086ff` = 3.6:1 (measured); flat-type-hierarchy reflects dumped CSS roles (all 16px), while rendered hero type is visibly larger — reported as a scale-spec item, not a rendered-size claim. Mobile evidence is a 412px viewport render, not a physical device.
- Assumptions: primary goal = estimate request by call or Roofle (inferred from site CTAs; no first-party form exists to infer from); the 4.5★/205-review figure and Perf-18 snapshot are from the owner's leads sheet (verify current values before publishing any of them); "danielf48.sg-host.com" is staging (inferred from domain + `sg-host` pattern and the December audit's identical finding); gallery photos in DOM (52 img elements excl. UI/testimonial/map tiles) are real project photos (inferred from uploads naming; captions absent either way — verified).
- Superseded December findings (state honestly): reviews and GAF badges **do** now render on-page (homepage lower sections, Contact, service pages) — the December "zero trust on-page" claim no longer holds; the staging Home link, hero-CTA absence, and blog-meta/typo debris **do** hold, re-verified today. Original audit file left untouched.
