# Conversion Audit: Simpson's Auto Repair

**Page audited:** https://www.simpsonsautorepair.com/ (full site — all 9 pages in the Yoast sitemap, re-crawled 2026-12-10)
**Date:** 2026-12-09 (CRO audit); **re-audit with Design / Redesign phase:** 2026-12-10
**Page goal:** Schedule an appointment (phone call or online booking) — confirmed from header/hero CTAs
**Audience:** Nashville car owners needing repair/maintenance; fleet operators are a secondary audience
**Views reviewed:** Desktop [yes — rendered screenshots 1440px + page source + CSS] | Mobile [yes — rendered screenshots 412px, homepage + Tires subpage; no physical device]

**Design evidence (new this pass):** rendered desktop/mobile screenshots (homepage above-the-fold and full page, Tires subpage, Appointments page); Impeccable detector (`impeccable detect --json`) on homepage and Tires HTML; Vercel Web Interface Guidelines rules checked against page HTML + the theme skin CSS (`skin-6a3e90d6bdb94.css`) and builder layout CSS (`12-layout.css`); fonts/colours/sizes extracted from CSS. Skills: Impeccable 4.13.1, Anthropic `frontend-design`, Vercel `web-design-guidelines` v1.1.0.

**Pages reviewed (9/9 sitemap pages):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (desktop + mobile screenshots) |
| 2 | `/nashville-auto-repair-services/` Services overview | ✅ visited |
| 3 | `/nashville-auto-repair-services/nashville-auto-repair-maintenance/` | ✅ visited |
| 4 | `/nashville-auto-repair-services/nashville-tires/` | ✅ visited (desktop + mobile screenshots) |
| 5 | `/nashville-auto-repair-services/diagnostic-services/` | ✅ visited |
| 6 | `/nashville-auto-repair-services/fleet-maintenance-repairs/` | ✅ visited |
| 7 | `/reviews/` | ✅ visited |
| 8 | `/appointments/` | ✅ visited (desktop screenshot) |
| 9 | `/join-our-team/` | ✅ visited |

*Excluded from crawl: category/author sitemaps and the single 2019 `hello-world` post (WordPress default, still published — worth deleting, but not visitor-facing). One URL was deliberately **not** opened: `dg.steercrm.com/…` ("My Garage") is an external account portal.*

---

## Summary (one page)

**First impression (5-second test):** A Nashville auto shop. The hero says "NASHVILLE AUTO REPAIR" with a decent subheadline ("…full-service, high-quality automotive service at much lower prices than dealerships") and two big buttons — CALL and SCHEDULE AN APPOINTMENT. A first-time visitor knows *what* it is and *what to do*, but not *why this shop over any other Nashville shop*: the 75-year history and customer proof sit far below the fold or on other pages.

**What is working**

- The homepage hero actually has a subheadline with a benefit ("much lower prices than dealerships") plus a phone CTA and an online-booking CTA side by side — many local competitors have neither.
- Two real, named homepage testimonials are present and specific: Amy H. in Nashville, TN ("I don't want to imagine owning a car without Philip's Auto Repair") and Karen H. in Nashville, TN.
- Every page shows hours (Mon–Fri 7:30 AM – 5:30 PM), address (4304 Kenilwood Drive, Nashville, TN 37204) and a click-to-call `tel:` number (615-329-2282).
- The Diagnostics page is the best-written page on the site: it walks through scan → explain → estimate → repair → "Your car is ready!" call. That process should be the model for the other service pages.
- All imagery carries alt text (10/10 homepage, 2–6/6 on subpages — none missing).
- The Fleet page (recently updated, 2026-01-14) is noticeably more specific than the older service pages: it names who it serves and lists what's included.

**Top 3 issues to fix first**

1. **The main "SCHEDULE AN APPOINTMENT" button is dead on 4 of 4 service pages.** Evidence: on Nashville Tires, Diagnostic Services, Auto Repair & Maintenance and Fleet pages the in-page button links to `href="#"` (does nothing when clicked) — re-verified 2026-12-10 on Tires and Diagnostics. A visitor who lands on a service page from Google, reads two paragraphs, and clicks the only button offered goes nowhere. (Severity: Critical.)
2. **The Appointments page has no booking form in its source — and no explanation either.** The page titled "Schedule Your Appointment" contains only the address/hours and loads an external AutoOps script (`portal.autoops.com/portal-scripts.js`). There is no on-page form, no "what happens after you book" copy, and no fallback (e.g. "prefer to talk? call us"). If the embed fails or is slow, the primary conversion page looks broken. (Severity: Critical/High.)
3. **Proof is missing at the moment of decision.** The homepage hero carries zero reviews, ratings, or guarantee text; the full review set is trapped in a SureCritic iframe on `/reviews/` only; service pages carry no testimonials at all next to their (broken) CTA. The shop's best asset — "serving Nashville since 1950" — is buried in the footer. (Severity: High.)

**Quick wins (can be done this week)**

- Point the four dead `href="#"` buttons to `/appointments/` (or a `tel:` link) — a settings/copy fix, no redesign.
- Render the Join Our Team form: the page currently shows the raw shortcode text `[gravityform id="1" …]` to visitors.
- Fix the Fleet page's "Call Bernie @ 615-329-2282" link (`href="#615-329-2282"` — does not dial).
- Add one line of reassurance under the hero buttons, e.g. "Family-owned in Nashville since 1950 · Mon–Fri 7:30–5:30".
- Move the two existing homepage testimonials up next to the hero CTAs, and add a "Since 1950" badge to the hero.

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 4/10 |
| Pricing | Not applicable |
| Forms | 2/10 |
| Mobile | 4/10 — *scored this pass from rendered 412px screenshots (see §8). Previously Not verified.* |
| Accessibility | 5/10 |

**Overall: 3.7/10** — simple average of the 7 scored sections, used only as a communication aid. (Positioning, CTAs, Trust and Forms are weighted more heavily in practice; both views tell the same story.) The Design / Redesign Audit below is not scored and is excluded from this number.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero (H1 + subheadline visible in source and screenshots), Services overview intro, each service subpage's lead copy, footer "About Us".
**Score reason:** The shop and city are clear in 5 seconds, but the headline fails the swap test — any Nashville competitor could use it unchanged.

**What is working**

- H1 on the homepage is a real heading (`<h1 class="heading-title">NASHVILLE AUTO REPAIR</span></h1>`) — the subpages use styled divs instead (see Accessibility).
- The subheadline does carry a benefit and a differentiator: *"offers full-service, high-quality automotive service at much lower prices than dealerships."*
- The footer does state the strongest positioning asset on the site: *"Since 1950 Simpson's Auto Repair has been serving the Nashville community."*

**Findings**

- **Generic, location-only headline** (Severity: High). Evidence: homepage H1 = "NASHVILLE AUTO REPAIR". Swap test fails — it names the category and city, not an outcome, audience, or reason to choose Simpson's. The "since 1950 / family-owned / lower than dealership prices" story exists on the page but is not in the hero headline. Why it matters: a visitor comparing three Nashville shops from Google tabs has no reason to pick this one from the hero.
- **"Since 1950" is in the footer, not the offer** (Severity: Medium). Evidence: "Since 1950…" appears only in the footer About Us block. Why it matters: 75 years of trading is exactly the kind of specific, believable proof that answers "can I trust them with my car?" — buried at the bottom it does no conversion work.
- **Unverifiable superlatives on subpages** (Severity: Medium). Evidence: Tires page — "best prices in Nashville? Try us!"; homepage maintenance card — "Nashville's preferred repair shop!". Why it matters: claims with no number, comparison, or proof behind them read as advertising filler and can reduce credibility against a competitor who shows a rating or a guarantee.
- **Two audiences, one message** (Severity: Low). Evidence: the same consumer-facing hero serves the Fleet audience; fleet-specific positioning ("minimize downtime… fleets of all sizes") only appears on the Fleet subpage. Why it matters: fleet buyers are a high-value segment who need a downtime/turnaround message at first contact, not retail copy.

**Recommended fix:** Rewrite the hero headline around the proven differentiators, e.g. *"Nashville's family-owned repair shop since 1950 — dealer-level service without dealer prices"* and move "Same-week appointments · Mon–Fri 7:30–5:30" into the supporting line. Keep the existing subheadline's dealership-price angle; it is the strongest line on the homepage.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Section order on the homepage and on all four service subpages; navigation structure (no H1–H4 hierarchy below the homepage hero — see §9).

**Section map (homepage):**

| # | Section | Verdict (keep / fix / cut) | Reason |
|---|---|---|---|
| 1 | Header nav (Schedule Appointment, My Garage, Repair Services ▸, Reviews, Join Our Team) | Fix | "My Garage" (external Steer CRM portal, `dg.steercrm.com/…`) and "Join Our Team" (hiring) sit at the same level as the customer path — they leak visitors off the conversion route |
| 2 | Hero: H1 + subheadline + CALL / SCHEDULE buttons | Fix | Right elements, weak headline; two equal-weight primary buttons with no supporting proof line |
| 3 | Hours / address / phone block | Keep | Useful, factual reassurance |
| 4 | Services grid (Tires, Diagnostics, Maintenance, Fleet) — each with "Learn More" | Fix | Cards lead with features, no outcome/proof; "Learn More" buttons lead to pages whose main CTA is broken |
| 5 | Reviews block (2 testimonials) | Keep — but move | Good content, badly placed: it sits *after* the services, far from the hero decision |
| 6 | Footer (nav, map, About, BBB seal, Facebook) | Fix | Contains the best trust copy on the site ("Since 1950…") in the least-seen position |

**Section map (service subpages):** hero line → 1–2 short paragraphs → dead `SCHEDULE AN APPOINTMENT` button → footer. There is no proof, no process, no objection handling, and no second CTA. Diagnostics partially excepts itself with a real process description.

**Findings**

- **Proof comes after the offer instead of before the CTA** (Severity: High). Evidence: homepage order is hero → services → reviews. The standard hero → proof → offer → objections → CTA order is inverted. Why it matters: the visitor is asked to choose a service before seeing any reason to trust the shop.
- **Competing top-level paths in the header** (Severity: Medium). Evidence: header contains "Schedule Appointment", "My Garage" (external portal), service dropdown, "Reviews", "Join Our Team". Why it matters: existing customers (My Garage), job seekers (Join Our Team) and new buyers all compete for the same first click.
- **Service pages are dead ends** (Severity: High). Evidence: each service page is ~2 paragraphs + a broken CTA (`href="#"`) + footer. Why it matters: these are the pages Google lands visitors on; every one of them fails to convert by construction.

**Recommended fix:** Reorder the homepage to hero (with proof line) → 2–3 testimonials → services → process/objections → final CTA. Give each service page the Diagnostics treatment: outcome headline, 3–4 benefit bullets, one testimonial, working CTA, phone fallback.
**Impact / Effort:** High / High.

### 3. Copy (5/10)

**What I checked:** Hero, all four service subpages, Services overview, Fleet page.

**What is working**

- Diagnostics copy is genuinely good: *"Quit guessing and spending money on 'this might fix it'!"* and the step-by-step process ending in the "Your car is ready!" call. It speaks in the customer's language.
- The hero subheadline is specific and benefit-led.

**Findings**

- **Feature lists instead of outcomes** (Severity: High). Evidence: Maintenance page — *"Brakes, Transmissions, Tires, Exhaust, Oil Changes, A/C Services, Emissions… you name it."* Why it matters: a list of parts/services doesn't answer the visitor's actual question ("will my car be safe/fixed affordably, and how long will it take?").
- **Weak "Learn More" everywhere** (Severity: Medium). Evidence: every service card button reads "Learn More". Why it matters: it describes the click, not the value — and four identical buttons give the eye nothing to prioritise.
- **Typos and garbled lines** (Severity: Low). Evidence: Fleet page "readyto repair" spacing errors in body text ("yourbusiness running" on Services overview; "custom tires" grammar on Tires page). Why it matters: small, but on a trust-critical purchase (your car, your money) sloppy copy quietly undermines the "dependable" positioning.
- **No objection handling near the CTA** (Severity: Medium). Evidence: no page copy near any CTA addresses price fears, wait times, loaners, or "what if the repair costs more than expected" — despite Diagnostics having the raw material ("we'll explain the issue… then you decide"). Why it matters: price anxiety is the #1 hesitation for auto repair; unanswered, it sends visitors to call a competitor instead.
- **Missing meta descriptions sitewide** (Severity: Low). Evidence: no `<meta name="description">` on any of the 9 pages. Why it matters: search snippets will be auto-generated and generic — a lost free selling line on every service page. (SEO detail itself is out of audit scope; flagged once here as copy.)

**Recommended fix:** Rewrite each service card/page around the Diagnostics pattern: pain ("that noise"), process (3 steps), reassurance (estimate before work, you approve first), then CTA. Replace "Learn More" with outcome labels (e.g. "See tire prices & services").
**Impact / Effort:** Medium / Low.

### 4. CTAs (3/10)

**What I checked:** Every CTA-like link/button on all 9 pages (inventory extracted from source).

**CTA inventory (homepage):**

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | CALL SIMPSON'S AUTO REPAIR | Hero | Primary | Good — dials correctly (`tel:1615-329-2282`) | Keep; make number visible in the button: "Call (615) 329-2282" |
| 2 | SCHEDULE AN APPOINTMENT | Hero | Primary | Competes 1:1 with #1; both equal weight | Keep as the single primary; demote Call to a strong secondary link |
| 3 | Schedule Appointment | Header | Primary | Third booking path above the fold | Keep one header action only |
| 4 | My Garage | Header | Secondary | Sends new visitors to an external login portal | Move to footer / existing-customer area |
| 5 | Learn More ×4 | Service cards | Secondary | Vague; identical | "Tires: repair, balancing & prices" etc. |

**CTA inventory (service subpages — the critical finding):**

| Page | In-page CTA | Destination | Works? |
|---|---|---|---|
| Auto Repair & Maintenance | SCHEDULE AN APPOINTMENT | `#` | ❌ Dead |
| Nashville Tires | SCHEDULE AN APPOINTMENT | `#` | ❌ Dead |
| Diagnostic Services | SCHEDULE AN APPOINTMENT | `#` | ❌ Dead |
| Fleet Maintenance & Repairs | SCHEDULE AN APPOINTMENT | `#` | ❌ Dead |
| Fleet | "Call Bernie @ 615-329-2282" | `#615-329-2282` | ❌ Does not dial |

**Findings**

- **Primary CTA broken on every service page** (Severity: Critical). Evidence: `href="#"` on all four subpages (verified in source 2026-12-09; re-verified 2026-12-10 on Tires + Diagnostics). Why it matters: service pages are the landing pages for "[service] Nashville" searches — the highest-intent traffic the shop gets. The only button on each of those pages does nothing.
- **No CTA after proof, no reassurance microcopy** (Severity: Medium). Evidence: hero buttons have no supporting line (no hours, no "no obligation", no response-time promise). Why it matters: the booking form is an external portal — visitors who hesitate have no low-commitment next step.
- **No sticky mobile call button** (Severity: Medium). Evidence: no sticky/floating CTA element found in source; rendered mobile screenshots (2026-12-10) confirm none appears — the mobile visitor must scroll back to the hero to call. Why it matters: "my car just broke" searches are overwhelmingly mobile; the call action should never be more than a thumb-tap away.
- **Weakest CTA rewrite:** service-page "SCHEDULE AN APPOINTMENT" → **"Book a service visit — pick a time online"** with microcopy *"Mon–Fri 7:30–5:30 · Or call (615) 329-2282"*.

**Recommended fix:** Point all four buttons at `/appointments/` today; add a `tel:` fallback button under each; keep exactly one primary action per view.
**Impact / Effort:** High / Low.

### 5. Trust (4/10)

**What I checked:** All trust signals on all 9 pages.

**Signals found:**

| Signal | Type | Location | Strength |
|---|---|---|---|
| "Since 1950" / "over 60 years" / "over 75 years" claims | Numbers / longevity | Footer, Services overview, Fleet page | Weak placement — hero and service pages carry none |
| BBB seal (400×90 image + link → bbb.org Nashville listing) | Accreditation | Footer | Real but footer-only; loads over plain `http://` |
| 2 named testimonials (Amy H., Karen H. — Nashville, TN) | Testimonials | Homepage, below services | Good content, poor placement; no photos, no service/result detail |
| Full review wall via SureCritic iframe (`surecritic.com/businesses/6441/widgets/testimonials/12878`, 640px tall) | Testimonials | `/reviews/` only | Trapped on a separate page; iframe content unverifiable from source |
| Facebook page link (simpsonsservicecenter) | Social | Footer | Passive presence only |
| Google Maps embed (address) | Local presence | Footer, all pages | Present, `aria-hidden="true"` |
| Named people ("meet Phil and the crew", "Call Bernie") | Team | Footer, Fleet page | Human and specific on Fleet; invisible elsewhere |
| Guarantee / warranty / risk-reversal | Guarantee | — | **Absent everywhere** |

**Findings**

- **No proof at the decision points** (Severity: High). Evidence: hero, service pages and Appointments page carry no rating, review snippet, or guarantee. Why it matters: first-time visitors book car repairs on trust; the site asks for it blind.
- **Testimonials are good but generic-placed** (Severity: Medium). Evidence: Amy H. / Karen H. quotes on the homepage mention courtesy and fairness but no specific job, outcome, or price experience; neither is near a CTA. Why it matters: proof works hardest next to the button it supports.
- **Longevity claim is inconsistent** (Severity: Low). Evidence: "Since 1950" (footer), "over 60 years" (Services overview, Maintenance), "serving since 1950" (Fleet). Why it matters: small inconsistency, easy fix — standardise on "Since 1950 — 75 years in Nashville".
- **No guarantee of any kind** (Severity: Medium). Evidence: no warranty, workmanship guarantee, or "estimate-first" promise in booking contexts (the Diagnostics process describes estimate-approval in prose, but nothing stands next to a CTA). Why it matters: risk-reversal is the standard objection-killer in auto repair.

**Recommended fix:** Add a proof strip under the hero buttons (Since 1950 · BBB Accredited · [Google rating if confirmed]); move Amy H.'s quote beside the appointment CTA; add one testimonial + the estimate-approval line to each service page.
**Impact / Effort:** High / Low.

### 6. Pricing (Not applicable)

No prices, price ranges, or specials are shown anywhere on the 9 pages. Per the checklist this is recorded as an observation, not a defect: for high-ticket, quote-based services (diagnostics, transmission work) hidden pricing is a legitimate choice — but the site currently offers no price *signal* at all (no "estimate before we start", no "tire prices from $X", no inspection-fee clarity). The Diagnostics page's "we'll pass on an estimate of cost and time to fix… you decide" is the right reassurance pattern; it should sit next to every CTA. The Tires page is the exception worth reconsidering: shoppers compare tire prices first, and "best prices in Nashville? Try us!" with no figure asks them to make a call to find out.

### 7. Forms (2/10)

**What I checked:** All `<form>` elements on all 9 pages; the Appointments embed; the Join Our Team shortcode.

**Field audit:**

| Page | Form present? | Evidence |
|---|---|---|
| Homepage + 5 service pages | No form at all | 0 `<form>` elements — conversion = phone or external portal only |
| `/appointments/` | No on-site form | External AutoOps script (`portal.autoops.com/portal-scripts.js`) loads the booking experience; page body text is only address + hours. No fallback, no "what happens next" copy |
| `/join-our-team/` | **Broken** | Page renders the raw shortcode text `[gravityform id="1" title="false" description="false" ajax="true" tabindex="49"]` — 0 Gravity Forms elements in source. Copy promises "fill out the form below… attach your resume" — there is no form |

**Findings**

- **Primary conversion page has no reliable on-page path** (Severity: Critical). Evidence: `/appointments/` contains no form markup and no explanatory copy; everything depends on a third-party script loading inside the page. Why it matters: if the embed is blocked, slow, or fails on a visitor's device, the shop's main "Schedule" destination is a dead page with an address on it.
- **No next-step definition** (Severity: High). Evidence: nowhere does the site say what happens after booking — confirmation, how far ahead slots book out, cancellation, or whether a human calls back. Why it matters: uncertainty is friction; visitors who can't picture the next step default to phoning a competitor whose page reassures them.
- **Hiring form visibly broken** (Severity: Medium). Evidence: raw shortcode printed on `/join-our-team/`. Why it matters: not a conversion page for customers, but it is the page prospective technicians see — and it signals neglect. One-line fix in the page builder.

**Reduced-friction version (Appointments):** keep the AutoOps booking, but wrap it properly — short intro line ("Pick a time that suits you, or call (615) 329-2282 — Mon–Fri 7:30–5:30"), the embed, then three reassurance bullets below it ("Free estimate before any work starts · You approve the repair before we begin · We'll call when your car is ready"). On the monitoring side: confirm the portal shows a confirmation screen and a fallback phone number if the embed fails to load.
**Impact / Effort:** High / Low (wrap + copy) — embed replacement would be High effort and is not required.

### 8. Mobile (4/10)

**What I checked:** Rendered screenshots at 412px width (homepage above-the-fold + full page, Tires subpage) taken 2026-12-10 in headless Chrome with a mobile-size viewport. A physical device was not used; touch behaviour/gestures are therefore not verified. This section is now scored, replacing the previous "Not verified".
**Score reason:** The mobile layout works and the hero CTAs are large and tappable, but the first screen is consumed by header + repeated logos, the offer sits low, and there is no persistent call action.

**What is working**

- Phone numbers are real `tel:` links (`tel:615-329-2282`; hero `tel:1615-329-2282`) — tapping dials. The one exception is the Fleet page's `#615-329-2282` link (see §4).
- Both hero buttons render full-width and tall (comfortably above 44px) on mobile; body text is the theme's 16px base — no tiny-text problem.
- No horizontal scrolling or clipped layout observed on the homepage or Tires page renders; service cards stack cleanly one-per-row.

**Findings**

- **The offer is pushed down the first screen** (Severity: High). Evidence: mobile homepage order is top bar → logo → repeated logo inside the hero → stacked H1 ("NASHVILLE / AUTO / REPAIR") → subheadline → buttons. The H1 wraps to three lines and the logo appears twice above the buttons. Why it matters: on a phone, the first screen is mostly branding chrome; the visitor must scroll to reach the value proposition and the actions.
- **No sticky/persistent call button** (Severity: Medium). Evidence: none in source; none visible in mobile screenshots beyond the hero. Why it matters: a driver with a broken car who doesn't convert in the hero has no one-tap way back to calling.
- **Header competes on small screens** (Severity: Medium). Evidence: "SCHEDULE APPOINTMENT" and "MY GARAGE" sit side-by-side in small orange text above the logo; the main nav collapses below. Why it matters: two small, equal-weight text links plus the logo crowd the top of every mobile page before any content.
- **Tap-target sizes for nav links not measured** (Severity: Low). Evidence: buttons are clearly ≥44px tall in renders; the small header links' hit areas could not be measured from screenshots alone. Flagged for a device check, not asserted.

**Recommended fix:** On mobile, drop the in-hero logo repeat, set the H1 on one/two lines, and add a sticky bottom call bar ("Call (615) 329-2282") that appears after the hero. Keep the two large hero buttons.
**Impact / Effort:** Medium / Low.

### 9. Accessibility (5/10)

**What I checked:** Heading structure, alt text, lang/viewport attributes, focus handling — from source and CSS (skin + builder layout CSS), with Vercel `web-design-guidelines` rules and the Impeccable detector. Contrast was **computed from CSS hex values** (labelled estimated, not screenshot-measured).
**Score reason:** Document basics (lang, alt coverage, skip link, real tel: links) are in place, but heading structure is broken, focus visibility is weak in the theme CSS, and several guideline checks fail.

**What is working**

- `<html lang="en-US">`, "Skip to content" link present.
- Alt text is present on 100% of sampled images (homepage 10/10; subpages 2–3/3 checked) — though several alts are filenames rather than descriptions ("imgres", "main-logo", "Auto Diagnostic Servicesq").
- The Google Maps iframe correctly carries `aria-hidden="true"`.
- Hero buttons are real links with `role="button"` and matching `aria-label`s; they remain visible on keyboard focus in the theme's `:focus` background change.

**Findings**

- **Heading hierarchy is broken sitewide** (Severity: Medium). Evidence: homepage outline is h1 → h4 ("HOURS") → h2 → h3s; Appointments has no h1 at all (title is an h2, address block is an h4); the detector flags "skipped heading level" on homepage and Tires pages, and "flat type hierarchy" (h1–h4 all sized 16px in the detector's role read) on both. Why it matters: screen-reader and keyboard users get no usable document outline; on subpages the page title is a styled div (Tires' real `<h2>` "Nashville Tires" exists, but there is no `<h1>`).
- **Weak keyboard focus visibility** (Severity: Medium). Evidence: theme skin CSS sets `outline:none` on `:focus`/`:active` for buttons and inputs while swapping the background to `#d14e1f`; there is no `:focus-visible` rule anywhere in the skin or builder CSS (Vercel guideline: visible focus, prefer `:focus-visible`). Why it matters: keyboard users get a colour change only — easy to miss, and gone entirely for anyone who can't perceive the colour shift.
- **"Learn More" × 4 with no destination context in link text** (Severity: Medium). Evidence: identical link text to four different URLs. Why it matters: link lists read without context are meaningless to screen-reader users (also flagged in the original pass).
- **White button text on rust-orange is borderline** (Severity: Low). Evidence (estimated from CSS hexes): white `#ffffff` on button orange `#d14e1f` computes to ≈4.3:1 — just under the 4.5:1 guideline for normal text; the darker hover/active orange `#9c3a17` passes comfortably. Why it matters: button labels are large/bold, which mitigates this, but the resting state is the one every visitor sees.
- **External BBB seal over `http://`** (Severity: Low). Evidence: seal image and link use `http://seal-nashville.bbb.org…` / `http://www.bbb.org…`. Why it matters: mixed-content/trust signal on an otherwise HTTPS page.
- **No reduced-motion handling** (Severity: Low). Evidence: no `prefers-reduced-motion` rule in the document, skin CSS, or builder CSS; the theme also uses `transition: all` (Vercel anti-pattern: list properties explicitly). Why it matters: visitors who request reduced motion still get animated transitions/slider movement.

**Recommended fix:** Give each subpage one real `<h1>` and section `<h2>`s in Beaver Builder (the builder used here supports heading elements); make service-card links descriptive ("Learn more about Nashville tires"); switch the BBB seal to HTTPS; replace the `outline:none` focus treatment with a visible `:focus-visible` outline; darken the resting button orange one step (toward `#9c3a17`) so white text clears 4.5:1.
**Impact / Effort:** Medium / Low.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: fix 4 dead CTAs; fix Fleet `#615…` call link; render or remove the broken Join form shortcode; proof line under hero buttons; move testimonials beside CTAs; estimate-approval microcopy on Appointments; "Since 1950" in hero | Major projects: restructure homepage flow (proof before services); rebuild each service page to the Diagnostics pattern (process + proof + working CTA); wrap AutoOps embed with intro/fallback/reassurance |
| **Low impact** | Fill-ins: standardise "since 1950"; fix typos ("yourbusiness", "readyto"); descriptive link text; HTTPS BBB seal; real headings + alt-text cleanup; delete `hello-world` post; add meta descriptions; `:focus-visible` outline; darken resting button orange; sticky mobile call bar | Later: fleet-specific landing experience; testimonials with photos/results; measured contrast pass on a device (see Not assessed) |

### Ordered action list

1. Point the dead "SCHEDULE AN APPOINTMENT" buttons on Tires, Diagnostics, Maintenance and Fleet pages to `/appointments/` (and add a `tel:` fallback under each) | CTAs | Critical | High impact / Low effort | Restores the conversion path on the highest-intent pages
2. Wrap the AutoOps booking embed on `/appointments/` with intro copy, a phone fallback, and "what happens next" reassurance | Forms | Critical | High impact / Low effort | Visitors who land on the booking page always see a working path and know what to expect
3. Fix the Fleet page "Call Bernie" link to `tel:615-329-2282` | CTAs | High | High impact / Low effort | Fleet buyers can actually dial the named contact
4. Add a proof line under the hero buttons: "Family-owned since 1950 · BBB Accredited · Mon–Fri 7:30–5:30" and move the two homepage testimonials beside the booking CTA | Trust | High | High impact / Low effort | Proof appears at the moment of decision instead of the footer
5. Add estimate-approval microcopy next to every booking CTA ("We explain the problem and estimate the cost — you approve before we start") | CTA/Trust | Medium | High impact / Low effort | Removes the #1 price-anxiety objection at the button
6. Render the Join Our Team Gravity Form (or replace the raw shortcode) | Forms | Medium | Low impact / Low effort | Removes a visibly broken page
7. Restructure homepage flow: hero → proof → services → process → CTA | Flow | High | High impact / High effort | Every section supports one path to booking
8. Rebuild each service page to the Diagnostics pattern (benefits, process, testimonial, working CTA) | Flow/Copy | High | High impact / High effort | Service pages convert instead of dead-ending
9. Fix the broken heading hierarchy (real H1/H2s), descriptive "Learn More"→outcome link text, HTTPS BBB seal, `:focus-visible` outline, resting-button contrast | Accessibility | Medium | Low impact / Low effort | Usable document structure and visible focus for AT/keyboard users
10. Standardise "Since 1950", fix typos, write meta descriptions, delete the `hello-world` post | Copy | Low | Low impact / Low effort | Consistency polish

---

## Recommended tests

1. **CTA:** If we point the four dead service-page buttons to the booking page, then appointment starts from service pages will increase, because the highest-intent visitors currently hit a button that does nothing.
2. **Trust:** If we place the Amy H. testimonial and "Since 1950" proof line directly under the hero booking buttons, then hero booking clicks will increase, because proof answers "can I trust them?" at the exact moment of decision.
3. **Form:** If we wrap the AutoOps embed with a phone fallback and "what happens next" copy, then Appointments-page completions will increase, because visitors no longer face a bare embed with no explanation or fallback.
4. **Copy:** If we replace "Learn More" service cards with outcome-led labels and one benefit line each, then clicks into service pages will increase, because the button will state the visitor's gain instead of describing the click.

*(Low-traffic note: this is a single-location shop — treat these as prioritized recommendations and compare before/after over a fixed period (e.g. 30–60 days of booking/phone-tagged calls) rather than running a split test. No lift is promised.)*

---

## Design / Redesign Audit

*Final phase. Answers: "If this website were redesigned today, what should the new design direction be?" Not scored and excluded from the Overall CRO score. Evidence: rendered desktop (1440px) and mobile (412px) screenshots of the homepage, Tires subpage and Appointments page; theme skin CSS and builder layout CSS; Impeccable detector output; Vercel `web-design-guidelines` checks. Where CSS values are quoted they were extracted from the live stylesheets. Cross-references to CRO sections are marked (§) instead of repeating findings.*

**Overall visual impression:** A recognisable, hard-working local shop site from the Beaver Builder ("BB Theme") template family — honest and functional, but visibly assembled from template parts rather than designed as one system. The rust-orange (`#d14e1f`) + charcoal palette and tire-tread header motif date the page to a mid-2010s WordPress template (see D3/D6); the hero is the most "designed" moment on the site and everything below it reverts to stock template sections. Evidence: screenshots + skin CSS (`fl-automator-skin`, bb-theme 1.7.19.2) + builder plugin stylesheets in the document head.

**What is working visually**

- The hero actually composes a scene: dark overlay over a real workshop photograph, one clear headline, one subheadline, one strong orange button (desktop). It is the only section that reads as intentionally designed.
- The palette is disciplined — essentially one accent (rust-orange `#d14e1f`, darkened `#9c3a17` for hover/active) on white/charcoal. Where the template is followed, it looks coherent.
- Real photography (shop interior, stacked tires, cars on lifts, white fleet vans) instead of generic stock — the imagery says "this actual workshop".
- Brand colours, phone, hours and address repeat consistently in header and footer on every page checked.

**Key design issues**

| # | What is happening (evidence) | Why it weakens the website | Direction that would improve it |
|---|---|---|---|
| D1 | **The logo is shown twice above the fold, and the H1 wraps to three lines on mobile.** Evidence: mobile homepage render — header logo, then the same "SIMPSON'S AUTO REPAIR" logo again inside the hero box, then "NASHVILLE / AUTO / REPAIR" stacked over three lines before any button. | The most valuable pixels on mobile (first screen) are spent on branding the visitor already saw; the offer and actions start halfway down the screen (§8). It also reads as a template artefact, not a choice. | One logo (header only). Hero leads with the headline at a size that fits 1–2 lines on mobile. Spend the freed space on the subheadline + proof line (§1/§5). |
| D2 | **Two competing primary buttons, identical in weight.** Evidence: desktop hero shows orange Call + orange Schedule buttons of equal prominence; on mobile they stack as two full-width, identically orange buttons (§4, §8). | With no visual hierarchy the eye hesitates — and neither button carries the phone number or any reassurance. The main decision ("call now" vs "book online") is made harder, not easier. | One primary (Book online, orange) and one clearly secondary treatment for Call (outline/white with the number in the label: "Call (615) 329-2282"). Hierarchy first, then both paths remain one tap away. |
| D3 | **Template chrome from the builder era.** Evidence: semi-transparent tire-tread header band across every page; ALL-CAPS microcopy everywhere ("HOURS", "SCHEDULE APPOINTMENT", "MY GARAGE", "OUR SERVICES"); Font Awesome 5 outline icons (calendar/car) on every nav action; orange (`#428bca`-family link blue also present in the skin greys) — the classic Beaver Builder theme skin, unchanged. | Individually harmless, together they date the site instantly to a template a visitor has seen on dozens of local businesses. Perceived age → perceived "small/neglected shop" (§5: proof is already missing at the decision point, so first-impression polish carries extra weight). | Keep the one recognisable motif worth keeping (tire tread, see Redesign Direction) but rebuild everything else as a deliberate system: sentence-case labels, one icon style used sparingly, no tread-band header on every page. |
| D4 | **Type system is split and visually flat.** Evidence: builder loads Montserrat (700/500) + Raleway (400/500/700), but the theme skin sets **Helvetica, Verdana, Arial** for nav/buttons/body defaults; layout CSS sizes scatter across 11–50px with no scale; the detector reports "flat type hierarchy" (heading/body roles separated by <1.25×). Screenshots show headings, labels and body in similar weights with hierarchy carried mostly by size jumps between modules. | A flat, mixed type system is the quiet reason sections feel unrelated to each other: nothing clearly outranks anything else, so the page reads as a stack of blocks rather than an argument (§2). It also makes subpages feel built separately (see D7). | Adopt ONE deliberate pairing (see Redesign Direction) on a real scale: display / heading / body / label, each step ≥1.25×, consistently applied by the theme — not per-module builder settings. |
| D5 | **Component language changes between sections.** Evidence: hero buttons are orange pills (4px radius in builder CSS); service-card buttons are dark charcoal rectangles ("Learn More ›"); info blocks are light-grey `#f4f5f7` cards with thin borders; footer is charcoal with a solid orange bottom strip. Radius values in the skin CSS are 0 / 4px / 100% with no consistent rule; borders/shadows appear per-module. | The visitor subconsciously reads inconsistency as carelessness — the opposite of the "dependable since 1950" promise (§1). It also makes the dead service-page buttons (§4) harder to spot as *the* action, because the orange pill is not the site's only button voice. | Define one component kit: one primary button (orange), one secondary (charcoal/outline), one card style (single radius/shadow/border rule), one info-block style — used everywhere, including the rebuilt service pages. |
| D6 | **Generic-template tells a designer would remove.** Evidence: (a) the cliché italic orange wordmark with drop shadow + metallic ribbon banner (a raster logo, `main-logo.png`, alt="main-logo"); (b) "MY GARAGE" and "JOIN OUR TEAM" as equal-weight header actions (§2); (c) certification logos (ASE/ASA/Certified Auto Repair) dumped in an unstyled row mid-page; (d) the reviews block is a bare slider card ("Great people!", carousel arrows) with no photos, star treatment, or service context (§5). | Each tell lowers perceived professionalism at exactly the trust moments (§5). The raster wordmark in particular signals "logo from 2009" before a single word is read. | Replace with a clean vector wordmark in the type system; move hiring/customer-portal links to footer utility links; present certifications as one restrained trust row in the hero/footer with labels; give reviews a designed treatment (photo or initials, stars, service tag, tied to the CTA they support). |
| D7 | **Subpages are visibly less designed than the homepage.** Evidence: Tires render — breadcrumb, then a two-column block (eyebrow in ALL CAPS grey, dark heading, 2 short paragraphs, orange pill button, tire photo right); Appointments render — title, one grey info card, and then the embed area with no supporting content wells. The service pages share templates with each other but not with the homepage hero system. | Service pages are the Google landing pages (§2/§4), yet they look like the site's rough draft. First impressions from search land on the weakest-designed pages. | Give every service page the same designed shell as the redesigned homepage: eyebrow-free heading block, benefit layout, process steps (Diagnostics pattern, §2), proof, CTA kit from D5. |
| D8 | **Mobile composition wastes the first screen** (see also §8). Evidence: 412px homepage render — top action links + logo + repeated hero logo + 3-line H1 precede the buttons; headers/eyebrows repeat in caps; card buttons are full-width dark blocks. No sticky call action. | On the device most "car broke down" searches happen on, the design delays the two things that matter (what/why + call/book) and then offers no persistent path back (§8). | Mobile-first hero: no logo repeat, compact header, one-line-ish H1, primary + secondary CTA, proof line; sticky call bar after the hero. |
| D9 | **Interface-quality gaps (Vercel `web-design-guidelines`).** Evidence: `outline:none` on focus in skin CSS with no `:focus-visible` replacement; `transition: all` present; no `prefers-reduced-motion` handling anywhere; no `scroll-margin-top` (anchors are `#` placeholders anyway, §4); 1 of 10 homepage images lacks explicit width/height attributes (lazy loading is otherwise used on 8/10); white on `#d14e1f` ≈4.3:1 (estimated from CSS hexes). | These are the "implemented interface" tells: keyboard users lose their place (§9), motion-sensitive visitors get animated sliders regardless, and layout can shift as images load on slower mobile connections — the audience least able to tolerate it. | `:focus-visible` outline on all interactive elements; drop `outline:none`; list transition properties explicitly; add a reduced-motion rule that stills the slider/animations; explicit width/height (aspect-ratio) on every image; darken resting button orange one step (toward `#9c3a17`, ≈7:1) — see D5/§9. |

**Redesign Direction**

Fit to *this* business: a 75-year-old, family-run neighbourhood shop whose edge is trust, fairness and dealership-beating prices — not a tech brand. The direction below therefore keeps the shop's own assets (workshop photography, tread motif, rust-orange) and removes the template scaffolding around them. It is a recommendation, not a brand-guideline document.

- **Overall aesthetic / brand feeling:** "The dependable neighbourhood workshop, tidied up." Warm, direct, unpretentious; modern in craft (spacing, type, component discipline) without a trend-chasing skin. Nothing that would look at home on a SaaS landing page.
- **Hero & sections:** One composed hero — real workshop photo, dark overlay, single headline built from the shop's actual differentiators (§1's suggested rewrite), one-line subheadline, primary orange booking button + secondary call button showing the number, and a proof line directly beneath ("Family-owned since 1950 · BBB A+ · 4.9★ Google rating" — rating only if confirmed, §5). Sections then follow the CRO order: proof → services → how-it-works (from Diagnostics, §2) → final CTA. No repeated logo inside the hero (D1).
- **Layout & composition:** Left-aligned, width-capped content with generous white space; service cards in one consistent grid; info blocks (hours/address) as one system, not per-module one-offs (D5). Desktop keeps the two-column service layout that already works on subpages; mobile goes single-column with the CTA kit sticky (§8, D8).
- **Typography:** One pairing, applied by the theme everywhere (replacing the Montserrat/Raleway-vs-Helvetica split, D4): a sturdy grotesque for headings (Montserrat 700 is already loaded and on-brand) with Raleway/body sans for text — or a single-family system if preferred. Real scale (display ~40px+ desktop → H2 ~28 → body 16–18 → labels 13–14), sentence-case labels, no ALL-CAPS eyebrows. Heading hierarchy fixed to match (§9).
- **Colour:** Keep the rust-orange accent but as a disciplined token: primary `#d14e1f` darkened one step for button resting state (toward the existing hover `#9c3a17`, so white text clears 4.5:1, §9/D9), charcoal `#333` for text/footer, white/light-grey surfaces. Remove the stray skin blue (`#428bca`) from link/UI roles so orange is the only accent voice (D3/D5).
- **Imagery:** Keep real shop photography (it is a genuine asset, D6) with consistent treatment — same crop ratio across service cards, no mixed template frames. Use the tire-tread motif once, deliberately (e.g. a subtle tread divider above the footer or behind the certifications row) instead of as an every-page header band (D3). Replace filename alts with descriptive text (§9).
- **UI / components:** One kit, everywhere: primary orange button (booking), secondary charcoal/outline button (call/learn), one card style (single radius/shadow/border rule), one info-block style, one icon style used sparingly. Header simplifies to logo + services + reviews + one orange "Book now" action; "My Garage" and "Join Our Team" move to footer utility links (§2, D6). Focus states visible via `:focus-visible`; transitions listed explicitly; reduced-motion respected (D9).
- **Consistency:** The kit above is the consistency mechanism — same type scale, button styles, card treatment and spacing rhythm on homepage, all four service pages, reviews and appointments (fixes D7). Service pages get the full designed shell: heading block → benefits → process → proof → working CTA (§2/§4).

---

## Suggested next step

Start with items 1–3 — they are same-day fixes in the page builder (four button URLs, one phone link, one form shortcode) and they repair the path every other improvement depends on. Then item 4 (one hero edit). Everything else follows in the order above; if a redesign is proposed, tie it to the Redesign Direction in the Design / Redesign Audit.

---

## Not assessed and assumptions

- Not assessed: analytics and behaviour data (GA4, Clarity, call tracking), Search Console, page speed / Core Web Vitals, technical SEO beyond the meta-description observation in §3, competitor comparison, ROI modelling. The AutoOps portal's own confirmation experience and the SureCritic widget's rendered reviews were **not** assessed (external systems; source only). Access to booking/call data would let us confirm and size the issues above.
- Mobile is now **partially verified**: rendered 412px screenshots (homepage, Tires) in headless Chrome — layout, hierarchy and breakpoints are observed; a physical device, touch gestures, real tap-target measurement, and device contrast were **not** verified. Contrast ratios quoted (§9, D9) are computed from CSS hex values (estimated), not screenshot-measured.
- Design not verified for: the Fleet, Maintenance, Reviews and Join pages were not rendered this pass (their design claims rest on source/CSS, which matches the homepage/Tires renders); dark-mode/theming, print styles, and the AutoOps portal's internal design were not assessed. The Redesign Direction is a recommendation, not a brand-guideline document or build specification.
- Assumptions: primary goal = appointment booking (phone or online), inferred from the site's own CTAs; "My Garage" (`dg.steercrm.com`) is a Steer CRM existing-customer portal (inferred from URL + label, not opened); fleet is a secondary audience inferred from the dedicated Fleet page.
- Evidence method: all 9 sitemap pages fetched 2026-12-09/10; findings quote exact text/links as found in source. The previous audit's claim that the *header* phone button opens the Appointments page rather than dialing was **not** reproduced — header/footer numbers are genuine `tel:` links in current source; the remaining broken call link is the Fleet page's `#615-329-2282`.
- Re-audit note (2026-12-10): this version supersedes the CRO-only re-audit of 2026-12-09. Changes: §8 Mobile scored (4/10) from rendered evidence; §9 extended with CSS-based focus/contrast checks; Design / Redesign Audit added. CRO scores and findings are otherwise unchanged, and re-verified dead CTAs on Tires + Diagnostics.
