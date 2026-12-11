# Conversion Audit: Rabbit Roofing

**Page audited:** https://rabbit-roofing.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Free inspection/quote request — `/contact-us/` Elementor form, per-page "Request Call Back" mini-forms, phone 813-699-7663 ("Free quote: 813-699-7663" in the homepage meta)
**Audience:** Tampa Bay homeowners and commercial property owners evaluating a roofing contractor; secondary audiences in Broward/Miami-Dade per homepage copy
**Views reviewed:** Desktop [yes — curl DOM; headless-Chrome renders attempted] | Mobile [yes — 412px renders attempted; not a physical device]

**Access note (evidence method):** curl reaches this host reliably, so this pass used curl fetches (56 pages dumped in full — homepage, contact, services hub + ~35 service pages, 9 county/city pages, credential page, cost guide, legal pages) plus an extraction pass (titles/metas/H1–H6, forms/fields/labels, image counts, tel links, dollar amounts) and the Impeccable detector on the dumped homepage. **Headless-Chrome screenshots came back essentially blank on both viewports** (white/off-white frames at 1440px and 412px across four attempts, while the contact page rendered content) — consistent with scroll-triggered fade-in animations that never fire in headless capture; real-browser first-screen appearance is therefore **Not verified** visually, and the invisible-until-scrolled pattern is reported as a finding (§9), not silently assumed away. No scores invented for anything not rendered or measured.

**Pages reviewed (56 dumped in full; representative detail below):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (DOM; renders blank — see Access note) |
| 2 | `/contact-us/` | ✅ visited (render partial + DOM) |
| 3 | `/services/` hub | ✅ visited (DOM) |
| 4 | ~35 service pages (`/roof-replacement-tampa/`, `/residential-roofing-tampa/`, `/commercial-roofing-tampa/`, `/roof-inspection-tampa/`, `/storm-damage-repair-tampa/`, metal/tile/flat/EPDM/PVC/slate/wood-shake, gutters, skylights, fascia/soffit/flashing, cleaning/coating/maintenance…) | ✅ visited (DOM) — template-extracted in full |
| 5 | County/city pages (Hillsborough, Pinellas, Pasco, Polk, Hernando, Manatee, Sarasota, Charlotte + Clearwater, Lakeland, St. Petersburg) | ✅ visited (DOM) |
| 6 | `/gaf-certified-and-bbb-accredited/` | ✅ visited (DOM) |
| 7 | `/how-much-does-roof-replacement-cost-in-the-us/` (cost guide) | ✅ visited (DOM) |
| 8 | `/about/`, `/areas-we-serve/`, `/blog/`, `/privacy-policy/`, `/terms-conditions/` | ✅ visited (DOM) |

*No dedicated reviews page, gallery/portfolio page, or FAQ page exists — FAQs are embedded per service page. There is no prior December audit for this site; this is a fresh first audit. The homepage H1 claims a three-metro footprint (Tampa, Broward, Miami-Dade) while the 56-page matrix is Tampa-centric — see §1.*

---

## Summary (one page)

**First impression (5-second test):** "Your Local Roofing Company in Tampa, Broward and Miami-Dade Florida" with a GAF Certified / BBB Accredited strip and a clear 3-step process — on paper, a credible Tampa roofer. In practice the first thing a careful visitor (or a headless browser) meets is a blank white hero: the page's animated blocks don't paint until scrolled into view. Underneath, the site is a 56-page SEO matrix with real substance — a licence number in the meta (CCC1338036), a Tampa-specific price range on the replacement page ($11,000–$22,000 for architectural shingle), genuine cost-guide content — undermined by unfinished template debris: an "Edit Content button" placeholder in the served HTML, animated stat counters stuck at **0** ("Years of experience 0 · Roofing Experts 0 · 0 + Commercial Projects"), and zero testimonials anywhere in 56 pages.

**What is working**

- **Real pricing honesty (rare in this set):** the replacement page anchors Tampa architectural-shingle replacement at "roughly $11,000 to $22,000, with tile and metal roofs often costing two to three times as much," and a full US cost guide gives material/house-size tables. A buyer can budget before calling — the thing [6] and [7] both lacked.
- **Credentials are specific:** meta prints "Licensed Tampa roofing contractor (CCC1338036)"; a dedicated GAF Certified + BBB Accredited page exists; the homepage repeats both marks.
- **Process copy is genuinely reassuring:** "Inspection → Installation → Review," "fair quote with no sales pressure," "No shortcuts, no surprises… we show up on time and finish the job right."
- **Contact page carries substance:** office hours, a labeled form (First/Last Name, Phone, Email, "Are you a new customer?", Message), plus an embedded shingle FAQ — the contact page does double duty.
- **Structural hygiene is light:** ~5–6 scripts per page, 1 stylesheet, skip link, 0 missing alts, current WordPress 7.1.5 / Elementor 4.4.2.

**Top 3 issues to fix first**

1. **The homepage stats counters read 0.** Evidence: dumped homepage text — "Years of experience 0, Roofing Experts 0, Commercial Projects 0 +, Residential Roofs Completed 0 +." Four zeros in the trust section directly under the hero. Whether the counters animate up in a real browser (Not verified — headless renders were blank) or truly sit at 0, the served markup ships zeros, and any visitor whose JS/animation fails sees a firm claiming zero roofs completed. (Severity: Critical.)
2. **The hero doesn't paint without scrolling (headless-verified), and template placeholder text ships in production HTML.** Evidence: four headless-Chrome captures (desktop 1440px, mobile 412px) returned blank white/off-white first frames while the DOM contains full hero content; the homepage HTML literally contains "Click on the Edit Content button to edit/add the content." (visible in dumped text twice — header area and cost page). Why it matters: animation-gated above-fold content = invisible to slow devices, reduced-motion users, some crawlers, and anyone whose JS hiccups — plus the placeholder text tells every competitor the site was never proofread. (Severity: Critical.)
3. **Zero testimonials in 56 pages.** Evidence: extraction across all dumps found no testimonial/review names or quotes; the cost guide even advises readers to "Check reviews and ask for references" — advice the firm itself doesn't take on its own site. Lead-sheet data claims 4.8★ / 36 reviews (verify before publishing), none of which appear on-page. (Severity: High.)

**Quick wins (can be done this week)**

- Fix or remove the four stat counters (real numbers or delete the row — never ship 0).
- Remove the "Click on the Edit Content button…" placeholder strings from the header/cost-guide templates; grep the theme for other "edit/add the content" leftovers.
- Make above-fold hero content visible without scroll animation (fade-ins only below the fold, or honor reduced-motion); re-shoot headless captures until the hero paints.
- Print the aggregate rating ("4.8★ on Google · 36 reviews" — verify current count) beside the GAF/BBB strip and above the contact form; add 3 named testimonials to the homepage + replacement page.
- Reconcile the footprint claim: either the Broward/Miami-Dade pages exist (they don't in this crawl) or the H1 drops to Tampa Bay; remove "0 + Commercial Projects" class debris wherever it renders.

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 4/10 |
| Trust | 4/10 |
| Pricing | 5/10 |
| Forms | 3/10 |
| Mobile | 2/10 |
| Accessibility | 3/10 |

**Overall: 3.8/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Pricing at 5/10 is the best in the batch so far — the only site that tells a Tampa buyer what a roof costs — while Mobile at 2/10 reflects the blank-hero evidence, not a guess about the CSS.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Rabbit Roofing at **Performance 27/100, LCP 11.9 s, page weight 2 369 KB**. Today's DOM is structurally light (~5–6 scripts, one stylesheet, ~52 KB inline CSS on service templates) — but a blank first paint under throttled emulation is exactly what an 11.9 s LCP looks like from the user's chair. Treat 27/11.9 s/2.4 MB as a snapshot to re-verify with a fresh run before quoting; the animation-gating and hero treatment are the first things to inspect in that run.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero/H1 (DOM), title/meta sets, services hub, county pages, replacement/inspection/storm pages.

**What is working**

- H1 names the promise and the metros: "Your Local Roofing Company in Tampa, Broward and Miami-Dade Florida."
- The sub-copy is warm and specific: "We treat every roof like it protects our own home. No shortcuts, no surprises… Our team shows up on time and finishes the job right."
- Service taxonomy is complete (materials × systems × counties) — a buyer can find their exact job.

**Findings**

- **Three-metro claim, one-metro site** (Severity: High). Evidence: H1 + subhead repeat "Tampa, Broward, and Miami-Dade"; the 56-page matrix is Tampa Bay counties/cities (Hillsborough, Pinellas, Pasco, Polk, Hernando, Manatee, Sarasota, Charlotte, Clearwater, Lakeland, St. Petersburg) with no Broward/Miami-Dade pages in the crawl and copy elsewhere saying "based in Tampa… serve our neighbors." Why it matters: a Broward homeowner clicking through finds no local page, no local proof — the headline promise isn't serviced by the site (and may not be serviced by the firm; owner to confirm). Swap-test also fails: "local roofing company… honest work" could be any Florida roofer; the differentiators (GAF/BBB, price honesty, process) are present but not led with.
- **B2B/B2C not separated** (Severity: Medium). Evidence: one H1/copy stream serves homeowners (insurance-claim FAQs) and commercial owners (downtime/waterproofing pages exist but the homepage doesn't route them). Why it matters: commercial buyers need downtime/maintenance proof; homeowners need insurance-claim guidance; the homepage speaks to neither specifically.
- **Footer/header template debris** (Severity: Medium). Evidence: "Click on the Edit Content button to edit/add the content." appears in dumped homepage text (header zone) and on the cost guide. Why it matters: placeholder instructions in production HTML signal an unfinished build to any visitor, crawler, or competitor who views source (@see §3).

**Recommended fix:** Decide the footprint (Tampa Bay only, or build the South Florida pages) and make H1, meta, About, and the county matrix agree; add a homeowner/commercial split under the hero; purge every "Edit Content" placeholder string from templates.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (DOM text order), services hub structure, county matrix, contact page, cost guide.

Section map (homepage, DOM order):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Header (nav + phone + "Edit Content" placeholder string in markup) | Fix | Placeholder debris; phone number present but the first paint is blank (§8/§9) |
| 2 | Hero (H1 + intro + GAF/BBB strip) | Fix | Animation-gated visibility (headless-verified blank) |
| 3 | Services grid (6 material/system cards) | Keep | Scannable entry points into the matrix |
| 4 | "Your Roof. Our Responsibility." + Learn More | Keep | Warm, on-voice |
| 5 | 3-Step Process (Inspection/Installation/Review) | Keep | Answers "how does this start" |
| 6 | Stats counters (0/0/0+/0+) | **Cut or fix** | Ships zeros — credibility-negative (§5) |
| 7 | "Roofing is What We Do Best / Trusted Local Team… / Built for Tampa Weather / Repairs That Last" | Fix | Fine copy, but where are the reviews/projects? Proof slots are empty |
| 8 | Footer (sitemap text-links, Certificate, socials) | Fix | Certificate link exists; footer link-dump reads templated |

**Findings**

- **The conversion path is long and form-switching** (Severity: Medium). Evidence: homepage itself has **0 forms** (extract: forms=0); conversion requires clicking to `/contact-us/` (full Elementor form) or using the per-service-page callback mini-form (Name/Email/Phone + "Request Call Back," 3 JS-templated fields). Why it matters: the highest-traffic page has no on-page action except phone + nav; every service page swaps in a *different* (mini) form — two form patterns for one job.
- **56-page matrix dilutes authority** (Severity: Medium). Evidence: ~35 near-identical service×Tampa pages and 11 county/city pages share one template (52 KB inline CSS, same process/benefits/FAQ skeleton). Why it matters: real local coverage is good SEO craft, but without differentiated local proof (photos, numbers, testimonials per county) the pages read as spun templates — and they crowd out the proof pages (reviews/gallery) that don't exist.
- **Dead-end proof slots** (Severity: Medium). Evidence: "Trusted Local Team / Built for Tampa Weather / Repairs That Last" blocks promise substance; no reviews, no project gallery, and a counters row at 0 follows. Why it matters: the page walks the visitor to the credibility question, then answers it with zeros.

**Recommended fix:** One form pattern (condensed callback form on homepage + service pages; full form on contact); reviews + 3 pulled-up testimonials into slots 6–7 replacing the counters; keep the matrix but add per-county proof (one photo + one line) or prune the thinnest pages.
**Impact / Effort:** High / Medium.

### 3. Copy (5/10)

**What I checked:** Homepage copy, service-page intros/FAQs, cost guide (full text), contact FAQ, stats row, headers/footers.

**What is working**

- Cost guide is genuinely useful consumer journalism: "Most homeowners pay between $6,000 and $19,800… The average cost is about $11,000," with size/material tables ($3.40–$8.75/sq ft asphalt; metal to $24.50; lifespan notes) and a fair-price checklist ("Get 3-4 quotes… Get everything in writing").
- Service FAQs answer real Tampa anxieties: permits, insurance drops for roof age, 15-year inspection law, claim-filing windows.
- Voice is consistent and plain-spoken ("No confusion, no pressure, just clear steps").

**Findings**

- **Shipped zeros and placeholder text** (Severity: Critical/High). Evidence: §Summary #1–2. The copy budget was spent on the matrix; the homepage's own proof copy never got numbers, and template instructions ("Click on the Edit Content button…") ship verbatim. Why it matters: for a firm selling careful, leak-free workmanship, unfinished-looking copy is the anti-proof.
- **Matrix sameness** (Severity: Medium). Evidence: identical process/benefits/FAQ skeletons across service pages; the cost guide's numbers are national ("in the US") while the replacement page carries the Tampa-specific range — the two never cross-reference on-page in extracts. Why it matters: Tampa buyers must assemble their own answer from two pages; the guide could close with "…in Tampa, architectural shingle runs $11,000–$22,000 — see replacement page," and vice versa.
- **Grammar debris at the edges** (Severity: Low). Evidence: "making sure you re fully satisfied" (missing apostrophe, homepage process copy); "Your Home s Height" (cost guide heading). Why it matters: minor alone; pattern-forming next to the counters/placeholder (nobody proofread the finished homepage).

**Recommended fix:** One proofreading pass over homepage + cost guide + templates (apostrophes, placeholder purge, real counters or removal); cross-link cost guide ↔ Tampa replacement page with the local range repeated in both.
**Impact / Effort:** Medium / Low.

### 4. CTAs (4/10)

**What I checked:** Homepage DOM CTAs, header/footer, contact form, service-page callback forms, cost-guide end buttons.

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | 813-699-7663 | Header (every page) | `tel:` link | Real link ✓ — but hero/header paint is animation-gated (§8) | Keep; ensure visible without animation |
| 2 | Learn More | Homepage "Your Roof. Our Responsibility." | Button link | Read-more where a quote verb belongs | "Get my free quote" → contact |
| 3 | Submit | `/contact-us/` form | Submit button | Generic verb; no reply-time microcopy found in extracts | "Request my free inspection" + "We reply within one business day" (only if true) |
| 4 | Request Call Back | Service-page mini-form button (JS-rendered; appears as `${ parent.decodeEntities(\`Request Call Back\`) }` in curl DOM) | Submit/JS button | Cannot verify rendered label/behavior from static DOM — Not verified; two form patterns (§2) | Same verb as contact form, server-rendered label |
| 5 | free inspection | Cost guide closing CTA ("Contact Rabbit Roofing today for a free inspection and quote") | Text/CTA link | Good verb, buried at guide end | Keep + repeat under the cost table |
| 6 | Certificate | Footer | Link | Credential link — destination Not verified in this pass | Keep; label "GAF Certificate" |

**Findings**

- **Homepage has no form and only read-more CTAs** (Severity: High). Evidence: forms=0 on homepage; hero-area actions in DOM are phone + "Learn More." Why it matters: the page with the most traffic asks the ready buyer to navigate away to act.
- **Two verbs, two forms** (Severity: Medium). Evidence: "Submit" (contact) vs "Request Call Back" (service mini-form) vs "Learn More" — three doors, one destination. Why it matters: decode-the-button friction (§7 forms are also split below).
- **Free-inspection promise is under-used** (Severity: Low — positive gap). Evidence: "No Pressure Quotes," "free inspection and quote" (cost guide), and inspection-page FAQs all promise it; the homepage hero CTAs don't carry the words "free inspection." Why it matters: the firm already offers the risk-free entry — say it where the decider lands.

**Recommended fix:** Homepage gets the condensed callback form (or hero "Get my free inspection" → `/contact-us/` anchor); one submit verb sitewide with reply-time microcopy; "Learn More" demoted to secondary everywhere.
**Impact / Effort:** High / Low.

### 5. Trust (4/10)

**What I checked:** Credential claims (GAF/BBB/licence), stats row, testimonials search across 56 dumps, projects/gallery presence, contact-page signals.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| "Licensed Tampa roofing contractor (CCC1338036)" | Credential (numbered) | Homepage meta description | Medium-strong — specific and checkable (but buried in meta, not on-page in extracts) |
| GAF Certified + BBB Accredited strip + dedicated credential page + footer "Certificate" link | Accreditation | Homepage, `/gaf-certified-and-bbb-accredited/`, footer | Medium-strong — real marks, dedicated page; grade/tenure specifics Not verified |
| 3-Step Process + "No shortcuts, no surprises… show up on time" | Process promise | Homepage, every service page | Medium — consistent, concrete |
| Cost transparency ($11k–$22k Tampa range; national guide tables) | Honesty signal | Replacement page, cost guide | Medium-strong — price candor is trust (§6) |
| Stats counters "0 / 0 / 0+ / 0+" | Hygiene (negative) | Homepage trust row | **Actively undermines** — zeroes where proof should be |
| Testimonials / reviews / rating display | Social proof | **None found in 56 dumps** (lead sheet claims 4.8★/36 — verify) | Absent |
| Project gallery / case studies | Work proof | **No gallery page found** in crawl | Absent |
| Address/hours | Business reality | Contact page ("Our Office," "Open Office Hours") | Medium — present |

**Findings**

- **The proof architecture is inverted** (Severity: High). Evidence: credentials (GAF/BBB/licence) are real and repeated, while the two proofs buyers weight most — named reviews and finished-work photos — are entirely missing, and the one quantitative proof slot (counters) ships zeros. Why it matters: the firm proves it's *certified* but not that it's *good*; a competitor with 200 reviews and a gallery wins the shortlist tiebreak.
- **Licence number buried** (Severity: Medium). Evidence: CCC1338036 appears in the meta description; on-page extracts show generic "Licensed Contractor" without the number. Why it matters: like Elemental's EC.0103030, the number is the proof — move it into the header/trust strip where GAF/BBB already sit.
- **Credential page exists but carries no specifics in extracts** (Severity: Low). Evidence: `/gaf-certified-and-bbb-accredited/` H1 only in heading extract; page body specifics (BBB grade, GAF tier/tenure) Not verified from this pass's extraction. Why it matters: the page is the right idea; it needs the verifiable details (grade, years) to finish the job.

**Recommended fix:** Real counters or removal; licence number into the on-page trust strip; aggregate rating + 3 named reviews on homepage/replacement/contact; one small gallery (6–10 jobs, captioned type/city/material) linked from services.
**Impact / Effort:** High / Low–Medium.

### 6. Pricing (5/10)

**What I checked:** Cost guide (full text), replacement page Tampa range, all dumps' dollar amounts (25+ distinct figures).

**Findings**

- **Best pricing surface in the batch — with a split personality** (Severity: Medium — gap, not failure). Evidence: replacement page: "…architectural shingle replacement in Tampa at roughly $11,000 to $22,000, with tile and metal roofs often costing two to three times as much. The only reliable number for your home is a written [quote]" — local, honest, bounded. Cost guide adds national tables but never lands the Tampa number in the guide itself; the replacement page never points back to the guide. Why it matters: buyers must cross-reference two pages to build confidence; one sentence each way closes the loop.
- **Shaping stops at replacement** (Severity: Medium). Evidence: dollar figures cluster on replacement/cost pages; repair, inspection, coating, and storm pages carry no price-shape (inspection is called "free" in title/meta and "No Pressure Quotes" on-page — the free offer is the only figure). Why it matters: the leak/insurance-anxious visitor (storm page) gets process and FAQs but no sense of repair-cost shape or free-inspection terms.
- **Guide dated implicitly** (Severity: Low). Evidence: guide frames costs "in 2025" (dumped text); page crawled Dec 2026. Why it matters: stale-year framing quietly discounts the numbers' authority.

**Recommended fix:** Cross-link guide ↔ replacement with the Tampa range in both; one price-shape line per major service ("Repairs scoped free with inspection" / "$X diagnostic credited to repair" — only if true); refresh the guide's year framing.
**Impact / Effort:** Medium / Low.

### 7. Forms (3/10)

**What I checked:** `/contact-us/` Elementor form markup (fields/labels/required), service-page callback mini-form markup, submit verbs, homepage form absence.

**Field audit:**

| Field | Type / required | Label? | Evidence |
|---|---|---|---|
| First Name / Last Name | text, optional | Visible `<label>` text ("First Name", "Last Name") + placeholders | Labels extracted on contact page ✓ |
| Phone | text (not `type="tel"`) | Visible label + placeholder "Phone" | `form_fields[field_78142cd]` type text — wrong type for mobile keyboards |
| Email | email, **required** | Visible label + placeholder | Only required field; `type="email"` ✓ |
| "Are you a new customer?" | select/radio group (untyped in extract) | Labeled ✓ | Sensible qualifier, low value vs friction? (judgment: keep — routes sales effort) |
| Message | textarea | Label + placeholder "How can we help you?" | Good prompt phrasing |
| Callback mini-form (service pages) | text/email/tel ×3, none marked required in curl DOM; labels JS-templated (`${ parent.decodeEntities(...) }`) | Not verifiable from static DOM | Rendered labels/behaviour **Not verified** |

> Caveat: field counts are from rendered markup. Submission/delivery not tested this pass — delivery, confirmation copy, and the JS mini-form's rendered behaviour are **Not verified**. Homepage: 0 forms. Service pages: mini-form only. Contact: full form (1 form, ~9 visible fields). `autocomplete`: none anywhere in extracts.

**Findings**

- **Contact form is adequate; the system around it isn't** (Severity: Medium). Evidence: visible labels ✓ (better than King/Green Envy), but Phone is `type="text"`, autocomplete absent, only Email required (a lead form that accepts nameless/phoneless submissions), and submit = bare "Submit." Why it matters: placeholder-free is good; keyboard-type and required-field choices still tax the mobile user the firm needs.
- **Two form patterns, one possibly JS-only** (Severity: High). Evidence: homepage none; service pages mini-form whose labels exist only as JS template strings in curl DOM; contact full form different fields/verb. Why it matters: if the mini-form's JS fails (it ships as template literals), the service pages — the SEO traffic landing pages — have no working action at all. Unify to one server-rendered pattern.
- **No expectation microcopy** (Severity: Medium). Evidence: no reply-time/response promise adjacent to submit in extracts. Why it matters: the firm promises "no pressure" everywhere else; the form itself promises nothing about what happens next.

**Reduced-friction version (same fields, fixed presentation):** one form everywhere (homepage hero band + service pages + contact): First name, Phone (`type="tel"`, required), Email (required), "Are you a new customer?" (keep), Message (optional, placeholder "How can we help you?"); visible labels (already), `autocomplete="given-name|tel|email"`, microcopy above submit: "Free inspection · No pressure quotes · We reply within one business day" (only if true), submit: "Request my free inspection." Server-render the mini-form; test delivery + confirmation state.
**Impact / Effort:** Medium / Low–Medium.

### 8. Mobile (2/10)

**What I checked:** 412px headless homepage renders (×2 attempts, taller viewports), contact-page desktop render, DOM structure/mobile classes in dumps.

**What is working**

- DOM hygiene for mobile delivery is decent: ~5–6 scripts/page, lazy-loading present, skip link, zoom allowed, 0 missing alts.
- The contact page does render content headlessly (form fields + FAQ visible in capture) — the blank-hero problem is homepage/template-specific, not site-wide JS failure.

**Findings**

- **Homepage first paint is blank in headless Chrome at 412px (and 1440px)** (Severity: Critical). Evidence: four captures returned white/off-white frames (2–7 KB PNGs) while the DOM holds full hero content; contact page rendered. Consistent with Elementor scroll-triggered entrance animations gating visibility. Why it matters: (a) any visitor/browser where those animations don't fire sees an empty hero on the money page; (b) LCP snapshot 11.9 s is the throttled-emulation version of the same story; (c) reduced-motion users may get the blank page permanently. Whether a healthy desktop browser animates in on scroll is **Not verified** — but content that requires scroll to exist is a defect either way.
- **No sticky mobile Call/Quote bar found** (Severity: Medium). Evidence: none in extracts/renders; scroll stickiness Not verified from static captures. Why it matters: 56 long template pages + no persistent action = the December-pattern leak.
- **Callback mini-form is the mobile action, and it's JS-templated** (Severity: Medium). Evidence: §7. Why it matters: the one action on service pages is the component least verifiable — and most fragile — in the stack.

**Recommended fix:** Above-fold content visible by default (animations below fold only, `prefers-reduced-motion` honored); sticky bottom [Call] [Free inspection] bar; server-render the mini-form; re-shoot headless + fresh Lighthouse after the fix.
**Impact / Effort:** Critical / Medium.

### 9. Accessibility (3/10)

**What I checked:** Heading order (DOM + detector), image counts, skip link, viewport, inline-CSS focus/motion/tracking (55 dumps: 16.7 KB base / 51.7 KB service templates), form labels, animation gating evidence.

**What is working**

- Skip-to-content on all dumps; viewport zoom allowed; ~0 missing alts and sensible lazy-loading; light script load (fast for AT + assistive tech in most respects).

**Findings**

- **Animation-gated content visibility** (Severity: High). Evidence: §8 (blank headless paints). Why it matters: WCAG 2.3/2.2-adjacent risk — content that only exists after animation is content denied to reduced-motion users, screen-reader browse modes that skip animations oddly, and any low-power device. Inline CSS confirms no `prefers-reduced-motion` handling (0 occurrences in all dumps); `:focus-visible` also absent from inline CSS (linked Elementor CSS Not verified).
- **Heading outline skips levels throughout** (Severity: Medium). Evidence: homepage H2 → H5 service cards → H6 eyebrow labels ("Commitment/Process/Specialties" as H6s); detector skipped-heading ×3 on homepage. Service pages repeat H1 → H4 tagline → H5 cards. Why it matters: the document outline is presentational, not structural (§8 D-pattern shared with [7]) — AT navigation and outline-based search extraction both suffer.
- **Flat type hierarchy (detector)** (Severity: Medium). Evidence: body/H1/H2/H5/H6 all 16px role sizes (1.00:1 vs 1.25:1 target) in dumped styles. Why it matters: hierarchy carried by colour/weight only — low-vision scanning cost.
- **Form mechanics** (Severity: Medium). Evidence: §7 — `type="text"` phone, no autocomplete, JS-templated mini-form labels (screen-reader operability of the mini-form Not verified).

**Recommended fix:** Content visible by default + reduced-motion honored; heading discipline per template; stepped type scale; phone `type="tel"` + autocomplete; `:focus-visible` spec'd (linked-CSS audit first).
**Impact / Effort:** High / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: real counters or removal; purge "Edit Content" placeholders; visible-by-default hero (animations below fold); aggregate rating + 3 testimonials; licence number into trust strip; gallery link; cross-link cost guide ↔ Tampa range | Major projects: unify forms (one server-rendered pattern, homepage included); sticky mobile Call/Quote bar; footprint reconciliation (build South Florida pages or fix H1); per-county proof or matrix prune |
| **Low impact** | Fill-ins: apostrophe/typo pass; guide year refresh; "Learn More" → quote verb; certificate link label | Later: commercial routing section; blog development (currently thin); FAQ consolidation |

### Ordered action list

1. Fix proof-row zeros: real counters or delete the row | Trust | Critical | High impact / Low effort | Trust section stops arguing against the firm
2. Make above-fold content visible without scroll animation (+ reduced-motion); re-shoot + re-measure | Mobile/Accessibility | Critical | High impact / Medium effort | Hero exists for every visitor/device; LCP snapshot addressed
3. Purge template placeholder strings ("Edit Content button…") sitewide | Copy | High | High impact / Low effort | Production site stops looking unfinished
4. Publish proof: aggregate rating line (verify), 3 named testimonials (homepage + replacement + contact), small captioned gallery; licence CCC number into trust strip | Trust | High | High impact / Low effort | Certified → proven
5. Unify forms: one server-rendered pattern (homepage + service + contact), phone `type="tel"`, autocomplete, required Name/Phone/Email, reply-time microcopy, "Request my free inspection" submit; test delivery | Forms/CTAs | High | High impact / Medium effort | One working door on every landing page
6. Reconcile footprint: Tampa Bay vs Broward/Miami-Dade claim across H1/meta/About/matrix | Positioning | High | High impact / Low effort | Headline promise the site/firm actually services
7. Pricing loop-close: Tampa range into cost guide + link back; one price-shape/free-inspection line per major service | Pricing | Medium | Medium impact / Low effort | Best pricing surface in the set becomes a funnel, not a blog post
8. Heading/type repair: outline discipline + stepped scale; `:focus-visible` audited in linked CSS | Accessibility | Medium | Medium impact / Low effort | AT/low-vision navigable
9. Hero verb pass: free-inspection CTA pair in hero; Learn More demoted; sticky mobile [Call] [Free inspection] | CTAs/Mobile | Medium | High impact / Low effort | First screen acts; mobile action persists
10. Rebuild pitch: lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP targets verified fresh; visible-by-default hero, scope-first service template with real FAQs, captioned gallery, printed rating, unified form, sticky mobile bar; keep the 56-page matrix's local coverage, differentiate its proof | Mobile/Speed | High | High impact / High effort | Structural fix for blank-paint/LCP class of defects |

---

## Recommended tests

1. **Counters/proof:** If the zeros are replaced by real numbers (or removed) and named reviews appear beside GAF/BBB, then contact-page starts will increase, because the trust row stops contradicting the credentials above it.
2. **Visibility:** If above-fold content paints without scroll animation, then mobile bounce and LCP will improve measurably, because the hero will exist in the first paint on every device.
3. **Forms:** If one server-rendered form (tel-typed phone, autocomplete, reply-time microcopy) replaces the split patterns, then service-page conversions will increase, because the landing pages' only action will reliably work.
4. **Pricing:** If the cost guide carries the Tampa range and links to the replacement page (and back), then guide-to-quote clicks will increase, because national numbers become a local budget in one click.

*(Low-traffic note: single-metro firm — treat as prioritized recommendations; compare before/after over 60 days of form submissions and call-tagged calls. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** curl DOM dumps for 56 pages (full text/order/headings/forms) + partial headless renders (contact page rendered; homepage hero captures blank at desktop 1440px and mobile 412px — see Access note) + Impeccable detector on the dumped homepage + inline-CSS checks across templates. Detector findings (measured on dumped styles): flat type hierarchy (1.00:1), skipped headings ×3; no contrast failures flagged on sampled pairs. **Visual composition (hero layout, colour rendering, photography treatment) is Not verified from renders** — the captures returned blank frames; all composition claims below are drawn from DOM order/copy and the one rendered contact capture, and are labeled accordingly. Brand facts from markup: Elementor 4.4.2 on WP 7.1.5, GAF/BBB marks, rabbit wordmark implied by copy ("Rabbit Roofing") — logo rendering Not verified.

**What is working (design):** structurally, this is a disciplined template system — one service template, consistent process/benefits/FAQ modules, a real credential page, and copy that sounds like a person ("Your Roof. Our Responsibility."). The contact page capture shows a clean two-column form/FAQ layout that renders correctly. Keep the module discipline and the honest copy voice; fix the invisible hero, the zeros, and the sameness.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Hero content is animation-gated to invisibility** (4 headless captures blank; DOM full) | A page whose first screen requires scroll-triggered animation fails first-paint for slow/reduced-motion/no-JS visitors and crawlers — the modern template-design failure (looks fine on the designer's machine, blank elsewhere). CRO cost in §§8–9 | Visible-by-default hero; entrance animation only as enhancement below the fold; `prefers-reduced-motion` honored; acceptance test = headless screenshot shows the H1/CTA |
| D2 | **Unfinished-template signals in production** (DOM: "Click on the Edit Content button…" ×2 contexts; counters at 0) | Placeholder instructions + zero stats read as an unlaunched site; every proof block after them is discounted (§5) | Pre-launch sweep: placeholders purged, counters real-or-removed, one proofread pass over homepage/template strings |
| D3 | **Heading/type system is presentational** (detector: flat 1.00:1 hierarchy; H5 cards, H6 eyebrows) | Visual order (such as renders would show) is carried by size-by-class and colour, not structure; AT/outline consumers get noise (§9) | Template heading discipline (H1 promise, H2 sections, H3 cards) + stepped scale ≥1.25; eyebrows as styled `<p>`, never H6 |
| D4 | **56 pages, one costume** (DOM: identical module skeleton, 51.7 KB inline CSS template ×~45 pages) | Local-matrix sameness: distinct counties/services visually indistinguishable; the eye learns to skip (§2) | Keep the matrix, vary the proof per page (county photo + line, service scope table); one chrome, differentiated content |
| D5 | **Proof slots are empty templates** (DOM order: counters → "Trusted Local Team…" blocks → footer; no reviews/gallery molecules exist) | The layout *reserves* credibility space and fills it with zeros/adjectives — worse than no slots (§5) | Reviews molecule (aggregate + 3 named), captioned gallery molecule, licence-number trust strip — build the components the layout already implies |
| D6 | **Two form components, one JS-fragile** (contact full form renders; service mini-form exists as JS template strings) | Visual inconsistency + reliability risk on the SEO landing pages (§7) | One form component, server-rendered, everywhere; visible labels; `type="tel"`; autocomplete |
| D7 | **Mobile composition unverifiable + no sticky action found** (412px captures blank; no sticky bar in DOM extracts) | The phone experience — where roof emergencies happen — is the one surface this audit could not see working (§8) | Sticky bottom [Call] [Free inspection]; visible-by-default hero; re-shoot proof at 412/390/360 before sign-off |
| D8 | **Credential presentation is text-deep** (GAF/BBB as text strip + page; licence number in meta only; "Certificate" footer link unlabeled) | Marks exist but aren't composed into a trust system (§5) | One credential strip component: licence number + GAF/BBB marks (rendered, linked) + rating line, reused on home/service/contact |
| D9 | **Interface-quality basics are light but incomplete** (DOM checks: ~5–6 scripts ✓, 0 alt misses ✓; no `:focus-visible`/reduced-motion in inline CSS; JS-templated labels) | The stack is lean — animation policy, focus visibility, and heading discipline are the remaining engineering debt | Rebuild spec: visible-by-default content, focus-visible + reduced-motion, heading discipline, dimensioned lazy images (largely ✓), current versions; detector re-run post-build |

### Redesign Direction

**Concept: "The roof, photographed honestly"** — Rabbit's copy voice ("no shortcuts, no surprises") and price candor are the brand; the redesign makes the first screen *show* finished Tampa roofs and the licence on day one, on every device, without animation gatekeeping. Explicitly **not** a lead-gen template (no exit-intent popups), not a storm-chaser hype site, not a dark contractor cliché.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep the friendly plain-spoken voice and GAF/BBB credential system; larger photography, calmer bands, proof components finished. Direction B (client's choice): bolder "Tampa roofs, priced honestly" variant — cost range in the hero subhead, gallery-led first screen |
| Typography | Stepped scale ≥1.25 (display/H2/H3/body/small), sentence case; eyebrows as styled text not H6; tabular numerals for licence/prices/stats |
| Layout | Left-aligned bands: Header (nav + call) → Hero visible-by-default (H1, free-inspection CTA pair, credential strip incl. licence number) → Services (scope cards) → Process (kept) → Proof (reviews + captioned gallery + real counters) → Cost band (Tampa range + guide link) → Contact band. 56-page matrix keeps chrome, gains per-page proof |
| Colour | Palette roles from existing system (Not verified from renders — confirm on real capture); credential strip and CTA one consistent treatment; counters/stats only in tabular numerals on a calm ground |
| Imagery | Real job photography captioned (type · city · material); hero roof photo sized/priority-loaded; gallery molecule on home + replacement page |
| UI / components | One kit: [Request my free inspection] filled (single verb) + tel: secondary; scope-card per service; reviews molecule; credential-strip molecule; unified server-rendered form (visible labels, tel/autocomplete); sticky mobile bottom bar |
| Hero / sections | H1 pattern: "Tampa roofing contractor — free inspections, honest pricing (licence CCC1338036)" with footprint made truthful; under CTAs: GAF/BBB + licence + rating (verify) + counters that are real |
| Brand feeling | "Finished, priced, and provable": a roofer who shows the work and the number. Success test: 5 seconds at 412px, JS half-broken → what/where/proof/action all visible, nothing at zero |

*Direction fitted to this business (Tampa Bay roofing; existing GAF/BBB marks, licence number, 3-step process copy, cost-guide asset); proposed from DOM/text evidence with visual claims marked Not verified — confirm footprint (Broward/Miami-Dade servicing), aggregate rating, counters, and price figures with the client before publishing, and screenshot-verify composition in a real browser before build sign-off.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1, 3, 4, 6, 7, 8, 9 are settings/copy inside the current Elementor stack — counters, placeholder purge, proof publication, footprint reconciliation, pricing cross-links, heading fix, hero verb pass. The two Criticals (zeros, invisible hero) close within the week; animation settings are the one item needing a careful test pass.

**Then pitch the rebuild:** a 56-page matrix on one animation-gated template, with a JS-only mini-form on the landing pages, is structural debt beyond patching. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): two design directions to choose/tweak — (A) evolved-brand modernisation per above (kept voice/credentials, visible-by-default hero, proof molecules), (B) bolder priced-honesty variant — both on the same fast, conversion-structured skeleton (unified server-rendered form, captioned gallery, printed rating + licence, sticky mobile bar), keeping the county matrix's coverage while differentiating its proof. The cost guide, credential page, and process copy carry straight over.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (none verified on-page), Search Console, fresh Lighthouse/Core Web Vitals (snapshot from `50-wordpress-leads.xlsx` only — re-run before quoting), form delivery/confirmation and the JS mini-form's rendered behaviour, real-browser hero appearance (headless captures blank — flagged throughout; a human/real-Chrome check is the first verification step), BBB grade specifics and GAF tier/tenure on the credential page body, "Certificate" link destination, competitor comparison, ROI modelling. Linked-stylesheet rules (focus rings, exact palette values) Not verified — detector findings are from dumped inline styles.
- Evidence notes: 56 pages dumped via curl and template-extracted; counts (forms, fields, dollar figures, headings) are from those dumps. The cost guide's "2025" framing and national tables are quoted as dumped. Blank-capture findings are reported with the animation-gating interpretation labeled as consistent-with, not proven — the Critical finding stands either way (content must paint without scroll/JS dependency), but "invisible in a healthy real browser" is explicitly Not verified.
- Assumptions: primary goal = free-inspection/quote requests (inferred from site CTAs; no analytics verified); lead-sheet figures (4.8★/36 reviews, Perf 27/LCP 11.9 s, CCC1338036 also in meta ✓) are owner-side snapshots to re-verify before publishing; whether Broward/Miami-Dade are genuinely serviced, the real counter values, and any repair/diagnostic price-shape are the client's to confirm — this report specifies the slots, not the claims. There is no December audit for this site to supersede; findings are first-pass and should be re-verified live (in a real browser) at pitch time.
