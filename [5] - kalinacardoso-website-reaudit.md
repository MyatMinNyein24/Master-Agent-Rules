# Conversion Audit: Kalina Cardoso Business Coaching

**Page audited:** https://www.coachkalina.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Free 45-minute consultation booking — "Schedule a consultation" / "Schedule a free consultation" buttons + `info@coachkalina.com` email (`SEND ME A NOTE`)
**Audience:** San Diego entrepreneurs, executives and coaches considering 1:1 business/life coaching; cold visitors arrive mainly via blog/organic search
**Views reviewed:** Desktop [yes — headless-Chrome renders + dumped DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** `kalinacardoso.com` does not resolve (parked/no DNS) — the live domain is **coachkalina.com**, behind a SiteGround bot-check ("One moment, please…" fingerprint page) that refuses curl. Headless Chrome with a normal UA passed the check, so this pass used Chrome screenshots (desktop 1440px top-of-fold + full page, mobile 412px), `--dump-dom` source for 7 pages, the Impeccable detector on the dumped homepage, and DOM/inline-CSS checks. Where behaviour lives in linked stylesheets or the (removed) Calendly flow, it is flagged Not verified. No scores invented for anything not rendered or measured.

**Pages reviewed (current site structure — 7 dumped in full, blog posts inventoried):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/business-coaching/` | ✅ visited (DOM) — **did not exist in December** |
| 3 | `/praise/` | ✅ visited (DOM) — **new since December** |
| 4 | `/about-me/` | ✅ visited (render + DOM) |
| 5 | `/get-in-touch/` | ✅ visited (render + DOM) |
| 6 | `/blog/` index | ✅ visited (DOM) |
| 7 | Representative blog post (`/san-diego-business-coach-imposter-syndrome-fresh-mindset/`) | ✅ visited (DOM) |
| 8 | Remaining ~20 blog posts | ✅ inventoried from blog index/homepage (titles verified; 2 dated 2021–2022, rest older) |

*December's `/services/`, `/coaching/`, `/work-with-me/`, `/programs/` were 404 then; only `/business-coaching/` (plus `/praise/`) exists now — the others were not re-probed. Blog post count: 20+ titles verified on index/homepage.*

---

## Summary (one page)

**First impression (5-second test):** A soft-pink, script-and-serif personal brand — "DARE TO GO FOR YOUR *Best-Case Scenario*" over a white card between two photos of Kalina, with three checkmarks (clarity / strategy / world-class coaching) and a **"LEARN MORE"** button. It is warm, distinctive and recognizably *her* — and it is also a brochure with the price tag missing: the button leads to more reading, not to a booking; scrolling reveals genuinely better sections (an outcome-led pitch, a consultation CTA, testimonials) but no package, no format details beyond "45 minutes," and no price anywhere on the site.

**What is working — and this section is longer than December's, because the site has genuinely improved**

- **The December criticals are partly fixed:** `/business-coaching/` now exists with a real 3-step process ("1. Schedule a consultation… 2. Pick a coaching program… 3. See your life transform week by week"), a "signature offering" explainer and a testimonial; `/praise/` carries named, detailed testimonials (Victor Nzeata, Emily Blackwood, Willie Johnson, Oriana S.); the homepage carries a testimonial card and a real "SCHEDULE A FREE CONSULTATION" button mid-page.
- **The offer language is outcome-shaped:** "Gain clarity on what you truly want / Create an inspiring strategy / Experience world-class coaching" — benefit bullets in the hero card, not credentials.
- **The "HOW COACHING WORKS" process genuinely answers "how does this start"** — free, no-pressure, 45 minutes by phone (Business Coaching page).
- **Voice and brand are coherent:** script + serif + navy-on-blush-pink reads personal and feminine without being saccharine; photos are hers, real, and consistent.
- **Hygiene basics are good:** 0 missing alts (every page), lazy-loading present on most images (home 7/12, blog 18/21, about 3/3), footer © current (2026), single H1s on Home/About/Praise.

**Top 3 issues to fix first**

1. **There is still no way to buy — no packages, no format/prices, and the booking word never reaches a button that books.** Evidence: Business Coaching copy says "I offer simple plans… flexibility to change plans" but no plan is ever shown (0 dollar amounts across 7 dumped pages; `price` appears once, in a blog post); the hero button is "LEARN MORE," the offer button is "MY SERVICES," and "Schedule a consultation" links onward — while `/get-in-touch/` (render) contains **no form and no calendar at all**, just `info@coachkalina.com` and "I'll get back to you within the same day." December's Calendly embed is gone. A visitor ready to pay must email a stranger and hope. (Severity: Critical.)
2. **The hero H1 is a keyword label, and the real promise sits in an H3.** Evidence: dumped homepage H1 = "SAN DIEGO BUSINESS COACH"; the persuasive "DARE TO GO FOR YOUR Best-Case Scenario" is an H3. Title tag is the same keyword string ("Business Coach San Diego Entrepreneur Coach Mentor"), and the meta still contains December's typo: "**Executive Caching**." (Severity: High.)
3. **Contrast fails across the brand palette — measured, not aesthetic.** Evidence: Impeccable detector on the dumped homepage: pink `#ef5985` on blush `#f6e9eb` = **2.8:1** (need 4.5:1); white on `#dcbab7` = **1.8:1**; white on `#f5f5f5` = **1.1:1** (need 3:1 for large text); `#999999` on white = 2.8:1; white on the tan `#c59880` = 2.6:1; white on `#ef5985` (buttons/hover) = 3.3:1. The signature look is, measurably, hard to read — this is the single most fixable critical on the site. (Severity: High.)

**Quick wins (can be done this week)**

- Fix the meta typo "Executive Caching" → "Executive Coaching"; set the H1 to the promise ("Dare to go for your best-case scenario" + subhead with San Diego/coach/audience).
- Hero button: "Book my free 45-min consultation" → `/get-in-touch/` (or a real scheduler); keep "Learn more" as the secondary.
- Darken the pink one step (detector re-run until ≥4.5:1 for body text, ≥3:1 large) and darken the tan band text — the brand survives, legibility arrives.
- Add the missing commercial facts to `/business-coaching/`: session length/frequency, Zoom or phone, and either prices or "programs from $X/mo — details on the call" (only if true).
- Blog: add one booking CTA + one email capture per post; refresh or date-badge the two newest posts (latest found: 2022-01-24).

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 5/10 |
| Pricing | 1/10 |
| Forms | 2/10 |
| Mobile | 4/10 |
| Accessibility | 3/10 |

**Overall: 3.7/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Pricing scores 1/10 — not 0, because the free 45-minute consultation *is* a real, zero-risk entry price; everything after it is unpriced.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Kalina at **Performance 22/100, LCP 10.8 s, page weight 2 638 KB** — the worst LCP of the five measured sites. Corroborating fresh evidence: 74 KB of inline CSS on the homepage dump, 6 stylesheets + 12 scripts on home, `transition: all` ×4 in inline CSS, legacy UA still shipped ×2 alongside GA4. Treat 22/10.8 s/2.6 MB as a snapshot to re-verify with a fresh run before quoting — the structural cause (Impreza + VC addons) is visible in today's DOM.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero (render), title/H1/H2 sets for all 7 dumped pages, Business Coaching/About intros.

**What is working**

- The hero card's promise is real positioning: "Dare to go for your Best-Case Scenario" + clarity/strategy/coaching bullets names an outcome and a method in six seconds.
- The homepage's second section is targeted: "Business Coaching For Individuals Who Want Intentional Personal & Professional Success" addresses a felt tension (ambitious goals vs. overwhelm) in the visitor's own words.
- About's H1 subhead — "a professional, highly trained, and experienced coach who has a reputation of integrity and excellence" — is trust-shaped, if generic.

**Findings**

- **H1 is still a keyword label; the promise is an H3** (Severity: High). Evidence: §Summary #2. Why it matters: search, screen readers and the 5-second test all meet "SAN DIEGO BUSINESS COACH" first; the differentiator (best-case scenario, clarity→strategy) is demoted to a heading inside a card. Fix: H1 = promise; keep "San Diego business coach" in the title tag/subhead.
- **Title + meta are still keyword stuffing, typo included** (Severity: Medium). Evidence: homepage `<title>Business Coach San Diego Entrepreneur Coach Mentor</title>`; meta "…Executive **Caching** | Life Coaching San Diego | Mentor Coaching for Coaches" — December's typo, still live. Why it matters: the search snippet is the first sales sentence; a typo there reads careless on a trust purchase. Fix: benefit-led title/meta per page.
- **No H1 on the two most commercial pages** (Severity: Medium). Evidence: `/business-coaching/` H1 count = 0 (first content heading H2 "PRIVATE BUSINESS COACHING"); `/get-in-touch/` H1 = 0; `/blog/` index H1 = 0. Why it matters: the booking-adjacent pages carry the weakest topic signals. Fix: one H1 each ("Private business coaching in San Diego," "Book your free 45-minute consultation," "Coaching resources & articles").
- **Audience is three audiences** (Severity: Low). Evidence: homepage alternates "for individuals," "Coaches / Business Owners / Business Leaders," "navigating transitions & career change." Why it matters: a coach *for everyone in transition* competes with nobody in particular; the Praise page proves she has niches (founders, coaches) that could lead.

**Recommended fix:** H1 pattern: promise + who ("Dare to go for your best-case scenario — coaching for San Diego founders and executives"); fix meta typo; H1s on Business Coaching/Contact/Blog.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (full-page render + headings), Business Coaching page flow, Contact page, About → CTA path, blog post conversion elements.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Header (signature logo, 6-item nav) + hero card ("Dare to go for your Best-Case Scenario" + LEARN MORE) | Fix — CTA mislabelled | Promise lands; the only button asks to learn, not to book |
| 2 | "Business Coaching For Individuals…" + paragraphs + SCHEDULE A FREE CONSULTATION | Keep (promote) | Best copy on the site; the CTA is real but sits one section too deep |
| 3 | "Business Coaching for COACHES / OWNERS / LEADERS — NAVIGATING TRANSITIONS" + MY SERVICES | Fix — leads nowhere commercial | Three audiences in one breath; button opens the (priceless) services page |
| 4 | "Hello! I'm Kalina" + bio + LEARN MORE | Keep copy, shorten path | Warm, credible (PCC, 15 years, several hundred clients) — but bio before proof again |
| 5 | "WORK TOGETHER — Business Coaching" + LEARN MORE | Fix — third "learn more" | Three identical non-committal buttons to three different pages |
| 6 | Blog cards (TOP RESOURCES / 24-7 Happy Hour Blog) + VISIT THE BLOG | Demote | Articles before Praise (the proof block is section 7) |
| 7 | "Praise" testimonial card (rotator) | Keep (promote) | Named, specific quotes exist — they belong directly under section 2 |
| 8 | Footer (Instagram / CHECK OUT THE BLOG / SEND ME A NOTE) | Fix | Footer CTAs are social/blog/email — no booking verb at the page end |

**Findings**

- **Three "LEARN MORE" buttons, zero booking buttons in screen one-two** (Severity: High). Evidence: hero "LEARN MORE," transitions section "MY SERVICES," Kalina bio "LEARN MORE," Work Together "LEARN MORE" (all renders). Why it matters: repeated low-commitment verbs train the visitor that reading is the product; the one real booking CTA ("SCHEDULE A FREE CONSULTATION," section 2) is stylistically identical to the learn-more pills around it.
- **Offer page exists but doesn't close** (Severity: High). Evidence: `/business-coaching/` runs hero → "Book your consultation" → 3-step process → signature offering → praise — then the page ends. No packages, prices, formats, FAQ or second booking block found in the dumped text (5,887 chars total). Why it matters: the visitor who did the reading still cannot answer "what would I buy?"
- **Blog posts don't convert** (Severity: Medium). Evidence: sampled post carries share buttons and "schedule yourself" text link, no email capture, no end-of-post booking block in the dump. Why it matters: 20+ articles of top-of-funnel are spent with no capture — December's finding, unchanged.

**Recommended fix:** Hero CTA pair ([Book my free consultation] [See how coaching works]); collapse the three LEARN MOREs into one verb each with a destination-matched label; move the Praise card under section 2; add package/facts block + second booking CTA to Business Coaching; per-post CTA + capture.
**Impact / Effort:** High / Low–Medium.

### 3. Copy (5/10)

**What I checked:** Homepage sections, Business Coaching full text, About bio/credentials, Praise quotes, Contact copy, blog index/post, metas.

**What is working**

- The homepage section-2 copy is the voice to keep: "Achieving your ambitious goals and bold vision while maintaining balance in life can feel challenging and overwhelming. Let's break through the perfectionism, overthinking, procrastination, and fear…" — named pains, plain verbs.
- Business Coaching's process copy is concrete: "We'll meet for 45 minutes over the phone… Always free and no pressure" — the clearest "what happens" text on the site.
- Testimonials are specific and attributable (Victor Nzeata, Founder & CEO, Cyber Brain Academy; Emily Blackwood; Willie Johnson; Oriana S.; Dale Boyer on Contact) — outcomes named (landed clients, boundaries, clarity), not adjectives.
- About's human detail works: "a San Diego transplant from Bulgaria who loves the ocean, oat milk lattes, and lululemon leggings."

**Findings**

- **Credentials still untranslated** (Severity: Medium). Evidence: About headings show year-led credential rows (2011/2011/2016/2017/2017/2020) — December's "icon boxes with years only" pattern persists in the dump; the homepage bio claims "(PCC)" and "gold-standard coaching credentials" without the one-line client benefit December asked for. Why it matters: clients buy outcomes, not acronyms; translate once ("ICF PCC — 500+ coaching hours, ethics-bound") and the section starts selling.
- **Meta/title keyword strings everywhere** (Severity: Medium). Evidence: §1. Business Coaching title: "Business Coach Near Me San Diego Small Business Coaching Services" (stuffed, "Near Me" included); Praise meta ends in an unfinished ellipsis string. Why it matters: snippets under-sell a site whose body copy is good.
- **Proof of scale is asserted, never shown** (Severity: Low). Evidence: "several hundred business owners, executive coaches, and professionals" (homepage bio) with no number, timeframe or corroboration on-page. Why it matters: the claim is probably true and currently worthless — one sourced figure would carry it.

**Recommended fix:** One copy pass: credential benefit lines, benefit-led titles/metas, promote one sourced scale figure ("500+ clients coached since 2011" — only if true), keep section-2 voice as the house template.
**Impact / Effort:** Medium / Low.

### 4. CTAs (3/10)

**What I checked:** Every button/link on homepage/about renders, Business Coaching page, Contact render, footer, blog post (text, type, destination).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | ≫ LEARN MORE | Hero card | Pill button → (learn path) | The lead action asks to *read*, on a booking site | "Book my free 45-min consultation" → booking |
| 2 | SCHEDULE A FREE CONSULTATION | Homepage §2 | Pill button | The real CTA — buried at section 2, styled like the learn-mores | Promote to hero; keep wording sitewide |
| 3 | MY SERVICES | Homepage §3 | Pill button → `/business-coaching/` | Opens a page with no prices/packs to choose | "See coaching programs" (after §6 fix) |
| 4 | LEARN MORE ×2 | Bio + Work Together sections | Pill buttons | Same label, different destinations | "Meet Kalina" / "Work with me" |
| 5 | Schedule a consultation / I'm interested, let's talk | Business Coaching page | Buttons | Two different verbs for one action on one page | One verb: "Book my free consultation" |
| 6 | SEND ME A NOTE | Footer (every page) | Link → mailto | The only footer action; email-only conversion | Add [Book a free consultation] primary |
| 7 | CHECK OUT THE BLOG / INSTAGRAM | Footer | Links | Footer sells reading/social, not booking | Demote below the booking CTA |
| 8 | info@coachkalina.com | Contact page body | `mailto:` text | Only conversion mechanism on the contact page (no form/scheduler) | Pair with a scheduler embed or short form |

**Findings**

- **CTA verbs contradict the funnel** (Severity: High). Evidence: above — "learn more / my services / schedule a consultation / I'm interested let's talk / send me a note" compete across one page-set. Why it matters: each click should answer "what happens next" identically; five verbs say five different things.
- **The consultation button exists but is outranked visually** (Severity: Medium). Evidence: §2 render — "SCHEDULE A FREE CONSULTATION" is an outlined pill among filled learn-more pills. Why it matters: hierarchy lies; the money action has the weakest styling.
- **No persistent booking action** (Severity: Medium). Evidence: header nav ends at "GET IN TOUCH" text link (no button); no sticky/mobile bar found in dumps or renders; blog posts carry none. Why it matters: on a 20-article blog, the booking door must follow the reader.

**Recommended fix:** One primary verb sitewide — "Book my free consultation" — as the filled button in header, hero, section 2, Business Coaching (×2), footer, and every blog post end. "Learn more" survives only as a secondary text link.
**Impact / Effort:** High / Low.

### 5. Trust (5/10)

**What I checked:** Testimonial inventory (names/outcomes), credential displays, third-party mentions, About proof elements, footer signals.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| Victor Nzeata (Founder & CEO, Cyber Brain Academy), Emily Blackwood, Willie Johnson, Oriana S., Dale Boyer — named, outcome-specific quotes | Testimonials | `/praise/` (full page), homepage card, Business Coaching page, Contact page (Dale Boyer) | Medium-strong content; rotator + deep placement waste it |
| "ICF-accredited professional coach (PCC)… over 15 years… several hundred business owners" | Credential/scale claims | Homepage bio | Medium — asserted, uncorroborated on-page |
| Credential year-rows (2011 SDSU/NSCA → 2020) | Credentials | About | Weak-medium — years without client-facing translation |
| Cornell Consumer Behavior Certification (latest achievement) | Credential | Homepage bio | Medium — specific and current |
| SDVoyager mention | Press | About (per December; not re-verified in today's dump headings) | Weak — if still present, one line is all it gets |
| Google reviews aggregate (5★/16 per lead data) | Rating | **Not displayed anywhere** | Absent — the December gap persists |
| Cookie banner (bright-pink bar, "Ok") | Hygiene | Every page (renders) | Negative micro-signal: covers content incl. mobile hero bottom; no decline/settings affordance found |

**Findings**

- **Good proof, wrong depth** (Severity: High). Evidence: Praise page exists (December fix delivered) but the homepage shows one rotator card at section 7, Business Coaching buries one quote at the page end, and Contact uses Dale Boyer's quote below the email ask. Why it matters: trust must sit beside the ask, not in a page the prospect may never visit. Fix: one named quote with outcome under every primary CTA (hero, Business Coaching head, Contact above email).
- **Aggregate rating never shown** (Severity: Medium). Evidence: no star-average/review-count string found in 7 dumps. Why it matters: "5.0 · 16 Google reviews" (verify current figure) is two seconds of credibility the site currently declines to use.
- **Testimonial rotator hides proof behind interaction** (Severity: Low). Evidence: homepage Praise card shows pagination dots (full render) — one quote at a time. Why it matters: a scanning visitor may see the weakest quote or none; static two-quote layout proves more.

**Recommended fix:** Static quote + name + outcome under each primary CTA; aggregate rating line (verified) in hero + footer; translate credentials to one-line benefits; shrink cookie bar to non-blocking placement (see D8).
**Impact / Effort:** High / Low.

### 6. Pricing (1/10)

**What I checked:** All 7 dumped pages for any price/format/commercial term (dollar amounts, "price," "investment," session counts).

**Findings**

- **Nothing is for sale on this website** (Severity: Critical). Evidence: zero dollar amounts across 7 dumps; "price" appears once (blog post); Business Coaching promises "simple plans… flexibility to change plans" and "Pick a coaching program" — no program is ever named, sized or priced; no session frequency, duration, delivery (Zoom/phone/in-person beyond the free call) found in the dumped Business Coaching text. Why it matters: coaching buyers budget before they book; a site that won't say what engagement looks like forces the free call to do all commercial work — most prospects simply don't book. Fix: three program cards (name, who it's for, format/length, price or "from $X," what's included) + "details on your free call" for anything genuinely bespoke.
- **The free consultation is the only priced thing** (Severity: Low — positive). Evidence: "45-minute… Always free and no pressure… over the phone" (Business Coaching). Why it matters: zero-risk entry is correctly framed; it just can't carry the whole funnel alone.

**Recommended fix:** Add the commercial facts (programs + price shape + format) to `/business-coaching/` and a one-line version ("Programs from $X — finalized on your free call," only if true) under every booking CTA.
**Impact / Effort:** Critical / Medium (needs the owner's real numbers).

### 7. Forms (2/10)

**What I checked:** `/get-in-touch/` render + DOM (all inputs/buttons/iframes), homepage DOM, blog post DOM, footer links.

**Field audit:**

| Page | Form present? | Evidence |
|---|---|---|
| Contact (`/get-in-touch/`) | **None** | Render: portrait + "Get in touch" card + email text + response promise. DOM: `forms=0, inputs=0, iframes=0` |
| Homepage / About / Business Coaching / Praise / Blog | None | `forms=0` on every dump |
| All pages | `mailto:` only | `info@coachkalina.com` (Contact body + footer "SEND ME A NOTE"); blog post share has a `mailto:` share link (not a form) |

> Caveat: December's page embedded Calendly; today's render shows **no scheduler and no form** — the mechanism changed to plain email. Whether a Calendly/scheduler link hides behind "Schedule a consultation" targets (JS/redirect behaviour) was **Not verified** — link destinations were inventoried, not clicked through (the dump shows button *labels*, and the Contact page has no button at all). What is verified from the rendered page: a visitor who lands on Get in Touch can only email.

**Findings**

- **The booking page doesn't book** (Severity: Critical). Evidence: above. Why it matters: "email me, I'll reply the same day" is a 2015 conversion pattern — no calendar, no callback choice, no timezone clarity. Every prospect who won't cold-email is lost at the final step.
- **No capture anywhere else either** (Severity: High). Evidence: 0 forms sitewide; blog offers no lead magnet/newsletter (December's finding, unchanged). Why it matters: the not-ready majority leaves with nothing exchanged.

**Reduced-friction version (Contact + Business Coaching footer):** restore a scheduler embed (Calendly or equivalent) beside a 3-field fallback (Name · Email · "What would you like to achieve?" one line) with microcopy "Free 45-min call · No pressure · Reply within one business day." Add one email capture on the blog ("One question to clarify your direction — weekly") — only with a real send cadence behind it.
**Impact / Effort:** Critical / Low–Medium.

### 8. Mobile (4/10)

**What I checked:** 412px headless homepage render; DOM tap-target/link structure; viewport. Not a physical device.

**What is working**

- Hero card survives mobile intact: headline/script/sub-points/button all legible; nav collapses to "Menu"; photos stack cleanly.
- Viewport correct, zoom not disabled; images mostly lazy-loaded (the builder's habit helps here).

**Findings**

- **First screen still asks to "LEARN MORE"** (Severity: High). Evidence: 412px render — logo block, hero photos, white card, pill button = LEARN MORE; the cookie bar (bright pink) sits directly under it, visually competing with the card. Why it matters: the highest-intent mobile tap (book) is one more scroll + one more page away.
- **Cookie bar occupies the conversion zone** (Severity: Medium). Evidence: full-width pink bar fixed at viewport bottom in both renders, covering the hero card's lower edge on desktop and the first content on mobile. Why it matters: the persistent chrome on mobile is a consent notice, not a booking action — the exact inversion §4 calls out.
- **Speed evidence (snapshot, corroborated)**: Perf 22 · LCP 10.8 s · 2 638 KB (worst LCP of five); today: 74 KB inline CSS, 6 stylesheets, 12 scripts, `transition: all` ×4. Re-run before quoting; structural cause = Impreza/VC stack.

**Recommended fix:** Mobile hero: card + booking CTA in-flow; cookie bar → slim bottom-left pill or dismissible top notice (never a full-width bar over the CTA); sticky bottom [Book a free consultation] on mobile pages; lazy/priority image discipline already partly present — keep and extend.
**Impact / Effort:** High / Medium.

### 9. Accessibility (3/10)

**What I checked:** Heading order, alt/dimensions (counted), skip link, detector contrast output, inline-CSS focus/motion/tracking rules, viewport.

**What is working**

- **Images are well-kept:** 0 missing `alt` on all 7 pages; width/height missing on only 2/12 homepage images; lazy-loading on most (blog 18/21).
- Zoom allowed; single H1s on Home/About/Praise; `Send me a note` (mailto) is real text, operable by keyboard.

**Findings**

- **Contrast fails across the palette (detector-measured)** (Severity: High). Evidence: §Summary #3 — 2.8:1 pink-on-blush, 1.8:1 white-on-pale-pink, 1.1:1 white-on-`#f5f5f5`, 2.8:1 `#999` body grey, 2.6:1 white-on-tan, 3.3:1 white-on-brand-pink buttons (incl. hover). Why it matters: low-vision and aging readers — a core coaching demographic — get the faintest version of the brand. This is the site's signature look failing its own text. Fix: darken pink/tan/grey steps until detector clears 4.5:1 body / 3:1 large; re-run detector post-change.
- **No skip link; no `:focus-visible` or reduced-motion in inline CSS** (Severity: Medium). Evidence: skip-link absent in all dumps; 68–75 KB inline CSS has `:focus` but no `:focus-visible`, no `prefers-reduced-motion`, and `transition: all` ×4 (Vercel anti-pattern). Linked stylesheets not fetched — global behaviour **Not verified**; spec it in any rebuild/repair.
- **Tracking + leading hurt body copy** (Severity: Low). Evidence: detector — `letter-spacing: 0.16em` on body text; line-height 1.20× (need ≥1.3). Why it matters: wide-tracked, tight body text is the classic readability tax on premium-looking sites; reserve tracking for short uppercase labels. (The ALL-CAPS nav/eyebrow pattern is §D2's design issue; here it's the measured legibility cost.)

**Recommended fix:** Contrast pass first (detector-verified), skip link, `:focus-visible` rings, reduced-motion support, body tracking ≤0.05em, line-height ≥1.4 — most achievable as CSS edits inside Impreza without a rebuild.
**Impact / Effort:** High / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: meta typo + H1 swap (promise up); hero button → booking verb; contrast darkening pass (detector-verified); quotes beside CTAs; header booking button; programs/facts block on Business Coaching (owner supplies numbers) | Major projects: scheduler restore/embed + 3-field fallback form; blog capture system; lightweight rebuild (<500 KB, <2.5 s LCP target) replacing Impreza/VC stack; sticky mobile booking bar |
| **Low impact** | Fill-ins: unify CTA verbs; credential benefit lines; aggregate rating line (verified); cookie bar slimming; title/meta benefit rewrite; blog date-badges | Later: video intro on Contact; FAQ page (cost/format/Zoom); case-study depth on Praise; audience-split landing sections |

### Ordered action list

1. Make booking bookable: `/get-in-touch/` gets a scheduler embed (restore Calendly or equivalent) + 3-field fallback; Business Coaching page gains program cards (name/format/length/price or price-shape) | Forms/Pricing | Critical | High impact / Medium effort | The final step finally closes
2. Hero primacy: H1 = promise (Best-Case Scenario), subhead keeps San Diego/coach; lead button becomes "Book my free 45-min consultation" (one verb sitewide) | Positioning/CTAs | Critical | High impact / Low effort | First screen sells and acts
3. Contrast pass: darken pink/tan/grey steps to ≥4.5:1 body / ≥3:1 large (buttons included); re-run detector | Accessibility | High | High impact / Low effort | Signature look becomes readable; measurable win
4. Proof beside the ask: static named quote + outcome under hero/BC/Contact CTAs; verified Google aggregate line; credential benefit lines on About | Trust | High | High impact / Low effort | December's Praise fix gets deployed where decisions happen
5. Metadata hygiene: fix "Executive Caching," benefit-led titles/metas per page, H1s on Business Coaching/Contact/Blog | Positioning | High | High impact / Low effort | Search snippets sell instead of stuffing
6. Header + footer + blog: persistent [Book my free consultation] (filled, header right; footer primary; per-post end block); demote LEARN MORE/CHECK OUT THE BLOG to secondary text links | CTAs/Flow | High | High impact / Low effort | One door, always visible
7. Mobile: booking CTA in-flow in hero card; sticky mobile booking bar; cookie bar slimmed off the CTA zone | Mobile | High | High impact / Medium effort | Phone visitors can act without hunting
8. Blog capture: one email-capture + booking block per post; refresh/date-badge the 2021–22 posts; resume cadence only if sustainable | Flow | Medium | High impact / Medium effort | 20 articles start compounding instead of expiring
9. A11y CSS pass: skip link, `:focus-visible`, reduced-motion, body tracking/leading fixes, remove `transition: all` | Accessibility | Medium | Med impact / Low effort | Keyboard/low-vision visitors fully served |
10. Rebuild on lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP, verified by fresh Lighthouse; keep the blush/script identity, darken its steps | Mobile/Speed | High | High impact / High effort | Structural fix for Perf 22 / LCP 10.8 s |

---

## Recommended tests

1. **CTA:** If we replace the hero "LEARN MORE" with "Book my free 45-min consultation," then hero-to-booking clicks will increase, because the lead button currently asks for reading instead of the booking the visitor came for.
2. **Form:** If we restore a scheduler (plus short fallback form) on Get in Touch, then bookings will increase, because email-only contact loses every prospect unwilling to cold-email.
3. **Pricing:** If Business Coaching shows named programs with format/length and price-shape, then consultation bookings will increase, because buyers can budget before they commit to a call.
4. **Accessibility:** If we darken the pink/tan text steps to pass 4.5:1 (detector-verified), then body-copy readability/completion will increase, because the signature palette currently renders key text at 1.1–2.8:1.

*(Low-traffic note: solo-practice site — treat as prioritized recommendations; compare before/after over 60 days of bookings, emails and scheduler completions. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop 1440px top-of-fold + full page, About top-of-fold, mobile 412px, Contact top-of-fold) + `--dump-dom` for 7 pages + Impeccable detector on the dumped homepage + inline-CSS checks. Detector findings (measured): low-contrast ×8 instances (1.1:1–3.3:1, details §9), cramped-padding ×4 sections, wide-tracking (0.16em body), tight-leading (1.20×). Brand facts from renders: blush grounds (`#f6e9eb`-family), hot pink (`#ef5985`-family), deep navy text, tan (`#c59880`), script logo/headlines ("Kalina Cardoso, ACC"), serif display, Impreza builder chrome.

**What is working (design):** this is the most ownable visual identity of the five sites so far — script signature logo, blush/cream grounds, navy-on-pink, warm personal photography of the coach herself, consistent pill buttons. The hero card-over-two-photos is a genuine composition, not a template default. The About page's circular photo collage and split nuggets card show the brand can be charming. Keep the bones; fix the legibility and the commerce.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **The palette fails its own text** (renders + detector): hot-pink `#ef5985` on blush `#f6e9eb` = 2.8:1; white on pale pink `#dcbab7` = 1.8:1; white on `#f5f5f5` = 1.1:1; grey `#999` body = 2.8:1; white on tan `#c59880` = 2.6:1; button white-on-pink = 3.3:1 — every body-text pair sampled fails 4.5:1 | The signature look is measurably faint — for a 45+ coaching audience this is not a style debate, it's legibility. A11y cost counted in §9 | Keep blush/hot-pink/navy/tan; deepen each text-bearing step until the detector passes (body ≥4.5:1, large ≥3:1): pink text toward a berry shade on blush, tan band gets navy text or a darker ground, button pink deepens. One token change per role, re-measure |
| D2 | **Template chrome: ALL-CAPS eyebrows/nav + tracked-out labels** (renders + detector wide-tracking 0.16em on body): uppercase nav, "SAN DIEGO BUSINESS COACH" subtitle caps, script headline over caps subheads | Caps + wide tracking reads "premium template" and taxes readability (measured §9); the script already provides the personality — the caps add nothing but pressure | Sentence case as the house voice; tracking only on short labels (≤0.05em body); let script + serif carry hierarchy (frontend-design: caps labels are a generic default, not a choice to spend here) |
| D3 | **Three fonts available, no scale discipline** (renders + detector tight-leading 1.20×, flat roles in dump): script display alternates with serif H2s and sans body at eyeballed sizes; sections switch palettes (blush → tan → pink band) per block | Hierarchy is vibes, not system; the eye re-learns each band (consistency effect in §5) | Specify the rebuild scale: script (display accent only, sparingly) / serif H1–H2 / sans body at ≥1.25 steps, line-height ≥1.4 body (detector: need ≥1.3), sentence case; one ground rhythm (blush/cream) with tan reserved for quotes |
| D4 | **Hero composition is strong; its action is not** (desktop + mobile renders): centred card (promise + 3 checks + LEARN MORE) over split photos — the button is the palest element on the page | The best-designed 30% of the site ends in the weakest action; mobile compounds it under the cookie bar (§8) | Keep the card composition verbatim; filled deep-pink [Book my free 45-min consultation] (contrast-passed), "See how coaching works" as underlined secondary; move cookie bar off the card's foot |
| D5 | **Section rhythm is preset roulette** (full-page render): blush hero → blush/cream pitch → tan band → split bio → cream offer → blog cards → pink Praise band → navy-ish footer bits | Each band is a different Impreza demo colour-block; nothing compounds into "Kalina's site," except the photos | One rhythm: cream ground, blush bands alternating, tan only behind testimonials; consistent heading grammar (script eyebrow once per section max); consistent card/pill component |
| D6 | **Imagery is her — proof of work is absent** (renders + DOM): lifestyle portraits (rug/laptop, window, tree, beach hammock), cookie-bar stock warmth; no client/setting/session imagery, no results visuals | A coach sells the *room* and the *work*; lifestyle-only photography says influencer, not practitioner (§5 trust cost) | Add 3–5 working images: a real session setting (desk, notebook, two chairs — no client faces needed), conference-talk or workshop shot if available; keep the portraits (they're good) but stop letting them be the only evidence |
| D7 | **Subpages wear home's clothes at conversion moments** (About/Contact renders): Contact's first screen is portrait + script "Get in touch" + email sentence — no scheduler, no form (CRO §7) | The highest-intent page spends its first screen on atmosphere; Business Coaching repeats the hero's blush formula instead of leading with programs (CRO §6) | Page-type templates: Contact = scheduler + fallback form + quote beside the fold; Business Coaching = program cards first (name/format/price), process/proof after; About keeps charm but gains the commercial bridge (§3) |
| D8 | **Mobile: cookie bar owns the bottom; booking absent** (412px render): bright-pink consent bar fixed full-width under the hero card; "Menu" replaces nav; no sticky booking action | The persistent mobile chrome serves compliance theatre, not conversion; the card's button sits directly above the intrusion | Slim/dismissible consent (bottom-left pill), hero CTA in-flow, sticky bottom [Book free consultation] on mobile; ≥44px targets, safe-area padding specified |
| D9 | **Interface-quality gaps measured in DOM** (Vercel guidelines on dumps): no skip link; no `:focus-visible`/reduced-motion in inline CSS; `transition: all` ×4; 0.16em body tracking; 1.20× leading; legacy UA shipped ×2 beside GA4; generator "WordPress 6.9.12" exposed; 74 KB inline CSS | Keyboard users get no visible focus guarantee; motion-sensitive users get none honoured (inline evidence); weight hurts LCP (§8) | Rebuild/repair spec: skip link, visible focus rings, reduced-motion respected, explicit transitions (never `all`), body tracking ≤0.05em/leading ≥1.4, tag consolidation (drop UA), versions stripped; keep the current good habits (alts, dimensions, lazy) |

### Redesign Direction

**Concept: "Blush, but legible — and bookable"** — keep everything that makes this site recognizably Kalina's (script signature, blush grounds, navy serif, her own photographs, the hero card) and fix the two things the current build gets wrong: text you can read, and a door you can walk through. Explicitly **not** a corporate-blue coaching template, not a funnel-guru dark theme, not SaaS.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand, high fidelity: blush/cream grounds, deepened hot-pink→berry action colour, navy text, tan reserved for the praise band. Direction B (client's choice): slightly bolder editorial variant — larger serif display, fewer bands, photography-led sections. Both on the same fast skeleton |
| Typography | Script for logo + one accent word per hero (the current "Best-Case Scenario" move, used once); serif for H1/H2; clean sans body. Real stepped scale (≥1.25), sentence case, body tracking ≤0.05em, leading ≥1.4; H1 carries the promise |
| Layout | Cream/blush rhythm, left-aligned bands: Hero card (kept) → outcome pitch + booking CTA → Praise (static, dual quotes) → programs preview (3 cards) → Meet Kalina (short) → process (the existing 3 steps) → blog (latest 3) → contact band. Footer leads with booking, not Instagram |
| Colour | Blush `#f6e9eb`-family grounds kept; every text pair darkened to detector-pass (body ≥4.5:1, large ≥3:1, buttons included): berry pink for script/labels on blush, navy body text, tan band switched to navy-on-tan or deepened ground |
| Imagery | Her portraits retained (they're the brand); add working-session imagery (setting, not faces); testimonial band gets the tan ground + real names/outcomes; retire hammock-stock if a real workshop/setting shot exists |
| UI / components | One kit: filled berry pill = book (single verb sitewide), outlined navy = call/email secondary, program card (name/who/format/price), quote card, scheduler embed + short form with visible labels/autocomplete/inline errors/visible focus; sticky mobile booking bar; slim consent pill |
| Hero / sections | H1 pattern: "Dare to go for your best-case scenario" + sub "San Diego business coach for founders, executives and coaches — book a free 45-min call." Program cards answer what/how much; process (already written) answers what-next; praise answers why-her |
| Brand feeling | "Warm, credible, one-to-one": a practitioner you can picture in a room with you. Success test: 5 seconds → who (Kalina, San Diego coach), what (clarity→strategy→best-case), how (book the free call) — readable at 412px, in sunlight, by a 55-year-old |

*Direction fitted to this business (solo San Diego coaching practice; existing blush/script identity and photography); proposed from rendered evidence, not quoted as existing brand guidelines — confirm palette darkening steps and program pricing with the client.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 2–6 — H1/hero CTA swap, meta typo, contrast pass, quotes beside CTAs, header/footer booking buttons, Business Coaching facts block (owner supplies the real program numbers). All Impreza/style edits; fixes the criticals December listed except the structural ones.

**Then pitch the rebuild:** Perf 22 / LCP 10.8 s / 2.6 MB (snapshot — re-run fresh) on Impreza+VC with 74 KB inline CSS is structural. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT editing for the owner), two design directions to choose/tweak — (A) evolved-brand blush, legible + bookable per above, (B) bolder editorial variant — both on the same fast, conversion-structured skeleton (scheduler + fallback form, program cards, static praise band, sticky mobile booking bar). The identity survives the rebuild; the invisible price tag and the 1.1:1 text do not.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (GA4 actuals), Search Console, fresh Lighthouse/Core Web Vitals (snapshot figures from `50-wordpress-leads.xlsx` only — re-run before quoting), whether "Schedule a consultation" buttons resolve to a live scheduler (destinations inventoried, not clicked through — the rendered Contact page itself shows no scheduler), Calendly's current state (December embed no longer present in today's render/DOM), competitor comparison, ROI modelling, technical SEO beyond titles/meta/headings observed. Linked-stylesheet CSS was not fetched — focus/motion items depending on it are flagged Not verified, based on dumped inline CSS.
- Evidence notes: Chrome renders + `--dump-dom` used because curl hits a SiteGround bot-check fingerprint page and `kalinacardoso.com` has no DNS. The Impeccable detector ran on the dumped homepage: low-contrast ratios are computed from the site's own CSS values (body text included); cramped-padding/wide-tracking/tight-leading are detector measurements on dumped styles, reported as such. Mobile evidence is a 412px viewport render, not a physical device.
- Assumptions: primary goal = free 45-min consultation booking by email/scheduler (inferred from site CTAs; the meta/December record names Calendly, but no scheduler renders today — verify owner's current booking link before quoting); the 5★/16-review figure and Perf-22 snapshot are from the owner's leads sheet (verify current values before publishing); program names/prices/formats are the owner's to supply — this report specifies the *slots*, not the numbers; "several hundred clients" is the site's own claim (uncorroborated on-page).
- Superseded December findings (state honestly): `/business-coaching/` and `/praise/` **now exist** (December: all commercial pages 404) — the "no services page" critical is downgraded to "services page without commerce"; testimonials **now exist** (named, outcome-specific) — December's "zero proof" no longer holds, though placement/rotation waste them; the Get in Touch Calendly embed is **gone** — today's page is email-only (worse, not better); hero still lacks a booking CTA as the lead button and the meta typo ("Executive Caching") and keyword H1/title **remain live**, re-verified today; blog still unconverted and effectively dormant (latest dated item found 2022-01-24). Original audit file left untouched.
