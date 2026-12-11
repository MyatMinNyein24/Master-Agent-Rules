# Conversion Audit: Elemental Electric

**Page audited:** https://elemental-electric.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Service booking — the Elementor "Book Service" form embedded on homepage/About/service pages, plus phone (720) 912-3322 and `book@elemental-electric.com`
**Audience:** Denver businesses (new construction, tenant improvements, preventive maintenance) and homeowners evaluating a licensed electrical contractor
**Views reviewed:** Desktop [yes — headless-Chrome renders + curl-fetched DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl reaches this host reliably, so this pass used curl fetches (21 pages dumped in full), headless-Chrome screenshots (desktop top-of-fold home/projects, mobile 412px home), a custom extraction pass over the DOMs (titles/metas/H1–H6 outlines, forms/fields/labels, image alt/dimension/lazy counts, tel/mailto, CTA text), and the Impeccable detector on the dumped homepage. No `/contact/`, `/book/`, `/reviews/`, `/faq/` or `/service-area/` page exists (all probed 404) — conversion runs through the embedded form and the phone number. No scores invented for anything not rendered or measured.

**Pages reviewed (current site structure — 21 dumped in full, blog inventoried):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/about-us/` | ✅ visited (DOM) |
| 3 | `/projects/` | ✅ visited (render + DOM) |
| 4 | `/electrical/` (hub) | ✅ visited (DOM) |
| 5 | `/electrical/commercial-services/` | ✅ visited (DOM) |
| 6 | `/electrical/emergency-electrical/` | ✅ visited (DOM) |
| 7 | `/electrical/electrical-repair/` | ✅ visited (DOM) |
| 8 | `/electrical/generators/` | ✅ visited (DOM) |
| 9 | `/electrical/ev-chargers/` | ✅ visited (DOM) |
| 10 | `/electrical-panels/` | ✅ visited (DOM) |
| 11 | `/electrical/wiring/` | ✅ visited (DOM) |
| 12 | `/electrical/smoke-detectors/` | ✅ visited (DOM) |
| 13 | `/electrical/fan-installation/` | ✅ visited (DOM) |
| 14 | `/electrical/inspections/` | ✅ visited (DOM) |
| 15 | `/electrical/patio-heaters/` | ✅ visited (DOM) |
| 16 | `/lighting/` | ✅ visited (DOM) |
| 17 | `/careers/` (3 open roles: Commercial Foreman, Journeyman, Residential Wireman) | ✅ visited (DOM) — in main nav, not blocking the funnel |
| 18 | `/referrals/` (referral-reward form) | ✅ visited (DOM) |
| 19 | `/blog/` (EV-charger SEO cluster, ~13 posts) | ✅ visited (DOM) — inventoried from index titles; individual posts not dumped |
| 20 | `/privacy-policy/`, `/terms-conditions/` | ✅ visited (DOM) |

*No contact page, booking/calendar page, reviews page, FAQ page (FAQs live inside `/electrical/` and `/electrical/ev-chargers/`), or service-area page exists — all probed and 404. There is no prior December audit for this site; this is a fresh first audit. No page exists for the "We're now Elemental Electric… Read the announcement →" link target check — announcement link destination not verified in this pass.*

---

## Summary (one page)

**First impression (5-second test):** A credible Denver electrical contractor in one line — "Quality Commercial and Residential Electrical Services in Denver, CO" — over a real electrician photo, followed by a long B2B positioning paragraph (new construction, tenant improvements, preventive maintenance), a rename announcement, and a pill phone button. The blue trust bar under the hero ("Licensed Colorado Electrical Contractor EC.0103030 · Bonded and Insured · 14-Electrician In-House Crew") is the strongest credibility strip in the 50-site set so far. The catch: the booking form ("We'd Love to Hear from You / Book Service") sits right under the hero on the homepage, but on service pages the same form hides below dense SEO prose — and at 412px the hero text physically runs off the right edge of the screen.

**What is working**

- **Real licence credentials, printed twice:** "Licensed Colorado Electrical Contractor EC.0103030 · Bonded and Insured" and "14-Electrician In-House Crew · The Same Crew from Start to Finish" — specific, verifiable, exactly what a Denver commercial buyer checks first.
- **The booking form is everywhere it should be:** the same Elementor form (First/Last Name, Email, Phone, Message, SMS-consent checkbox) renders on the homepage, About, and all 13 service pages; the phone number is a real `tel:` link in the top bar, nav pill, and hero.
- **Google reviews actually render:** a Trustindex widget ("What Our Customers Say About Us … Posted on Google … Trustindex verifies that the original source of the review is Google") with named reviews (William Gustashaw, Bob Hunt) including a speed quote ("got back to us within 24 hours, then completed the job less than a week later").
- **Project proof with real scope text:** `/projects/` "Project Spotlight" cards describe actual work (recessed lighting, receptacle remodel, sparking dryer receptacle resolved, patio circuit tripping breaker diagnosed) — not stock captions.
- **Hygiene is clean:** 0 missing alts on all 21 dumps, lazy-loading on 78/84 homepage images, skip-to-content present, zoom allowed, no legacy UA analytics, current WordPress 7.1.5.
- **Careers is a proper page** (three named open roles, benefits, apprentice program) sitting in the nav without interrupting the prospect funnel — the opposite of Green Envy's modal.

**Top 3 issues to fix first**

1. **Mobile hero text overflows off-screen.** Evidence: the 412px render shows the H1 ("…Residential Electrical Servic"), the positioning paragraph, the announcement line, and the trust bar all clipped at the right edge — words are physically unreadable on the exact screen a homeowner uses to call an electrician. (Severity: Critical.) The desktop hero looks professional; the mobile hero is broken, and mobile is where ~most emergency/repair searches happen.
2. **No prices, no price-shape, and no service-area page — a commercial buyer can licence-check the firm but cannot shortlist it on scope or cost.** Evidence: only two dollar amounts exist site-wide ($10,000 and $500, inside testimonials/projects context), no "from $X" figures, no per-service scope tables, and no list of cities served beyond "Denver, CO" repeated in every title. The copy promises "on budget" results while giving a facilities manager nothing to budget with. (Severity: High.)
3. **The rename announcement is unexplained at the decision point.** Evidence: hero subline "We're now Elemental Electric. Same team, same license, new name. Read the announcement →" — combined with a header logo that renders tiny over the nav bar (desktop render: logo card overlaps the top bar, text small) — a cold visitor's first questions ("renamed from what? is this the same firm?") go unanswered in the first screen. Repetition of "EC.0103030" helps, but the announcement text itself is a banner, not an explanation. (Severity: Medium.)

**Quick wins (can be done this week)**

- Fix the mobile hero overflow (right-edge clipping) and re-test at 412px/390px — this is likely one Elementor container/padding setting.
- Add `autocomplete="given-name|family-name|email|tel"` to the booking form fields (currently absent on all fields) and visible labels — labels exist but are screen-reader-only (`elementor-screen-only`), so sighted users rely on placeholders alone.
- Put one price-shape line per service page ("Panel upgrades from $X — scoped after a free walk-through," only if true) and a one-line service-area statement ("Serving the Denver metro: Denver, Aurora, Lakewood…") in the footer.
- Shrink the hero paragraph by half on mobile and lead the hero with the two audiences + licence bar (already the strongest asset — move it into the hero, above the fold on mobile too).
- Add a `tel:`-sticky mobile action ("Call (720) 912-3322" / "Book service" anchor to the form) — none verified in the mobile render.

**Scores**

| Section | Score |
|---|---|
| Positioning | 5/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 4/10 |
| Trust | 6/10 |
| Pricing | 1/10 |
| Forms | 4/10 |
| Mobile | 2/10 |
| Accessibility | 4/10 |

**Overall: 3.9/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Trust is the best score in the batch so far — a printed licence number, bonded/insured, in-house crew size, and rendered Google reviews are genuinely more proof than the first six sites showed. Mobile is the worst score, and it is earned by the clipped-hero evidence, not by opinion.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Elemental at **Performance 26/100, LCP 11.9 s, page weight 2 650 KB** — slow LCP, but the DOM tells a different structural story than the number suggests: only **~19–21 script tags and 1–2 stylesheets per page**, lazy-loading on nearly all images, and a current stack (WP 7.1.5, Elementor). The remaining weight is likely the hero image/video-treatment and the 84-image homepage. Treat 26/11.9 s/2.65 MB as a snapshot to re-verify with a fresh run before quoting — the site is structurally far lighter than Green Envy's 111-script homepage, and a fresh measurement may land better than October's sheet claims.

---

## Detailed findings

### 1. Positioning (5/10)

**What I checked:** Homepage hero (desktop + mobile renders), title/H1 sets for all 21 dumps, service-page intros, About headings.

**What is working**

- H1 is a real promise with geography: "Quality Commercial and Residential Electrical Services in Denver, CO" — the two audiences and the metro in one line.
- The sub-paragraph actually differentiates: "From new construction and tenant improvements to preventive maintenance and system upgrades, Elemental ensures every project is completed on time, on budget…" — a commercial buyer hears their own job types named.
- Licence specificity ("EC.0103030", "14-Electrician In-House Crew", "The Same Crew from Start to Finish") is ownable positioning, not boilerplate.

**Findings**

- **Audiences are named but not separated** (Severity: Medium). Evidence: a single H1 and one paragraph serve both a homeowner with a sparking outlet and a GC doing tenant improvements; the page never tells each reader "start here." The 13 service pages partially fix this (separate commercial/emergency/repair entries exist), but the homepage asks both audiences to self-sort from one paragraph. Why it matters: B2B and B2C buyers shortlist on different proof (crew size/licence vs response time/reviews); a split hero (two cards under the H1) would serve both in the first screen.
- **Rename unexplained** (Severity: Medium). Evidence: §Summary #3. The announcement link itself was not opened this pass (destination Not verified); regardless, the hero banner creates a question it doesn't answer above the fold. Why it matters: "new name" + a small logo = momentary uncertainty about legitimacy, at the exact moment trust should peak.
- **Titles are SEO-templated to the point of sameness** (Severity: Low). Evidence: every service title is "[Service] in Denver, CO" (e.g., "Best Electrical Panel Inspection in Denver, CO," "Best Smoke Detector Installation In Denver, CO") — including superlative "Best" claims on inspection/smoke-detector/repair titles that the page body must then carry. Why it matters: in search results the firm looks like every other directory-optimized electrician; the genuinely differentiating licence/crew proof never reaches the snippet.

**Recommended fix:** Split hero into audience paths ("For businesses: crews, licence, project types" / "For homeowners: same-day repair, reviews, booking"); one sentence under the rename line ("Formerly [old name — owner to confirm]; same licence EC.0103030, same crew, same phone") or remove the banner once the rename is stale; de-"Best"-ify titles.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (render + DOM), service-page templates, Projects, About, Referrals, Careers.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Header (address/phone/email bar + nav + phone pill) | Keep | Phone is a real tel: link in three places; nav complete |
| 2 | Hero (H1 + B2B paragraph + rename line + phone pill) | Fix | Right content, broken on mobile (§8); no form anchor in hero |
| 3 | Trust bar (licence/bonded/crew/apprenticeship) | Keep (promote) | Strongest proof block; should sit inside/above the hero on mobile |
| 4 | "We'd Love to Hear from You / Book Service" form | Keep (promote) | The conversion surface — currently below the hero script |
| 5 | Services grid + Service Locations | Keep | Scannable; "Service Locations" is a text block, not a page (§6) |
| 6 | About teaser ("Building Trust Through Quality and Care") | Keep | Credentials repeated with evidence |
| 7 | "Why Choose Us" (Built on Trust, Driven by Quality + 4 cards) | Fix | Generic 4-card boilerplate appears on nearly every service page too — repetition dilutes it |
| 8 | Projects / testimonials (Trustindex Google reviews) | Keep | Real proof; the "24 hours" quote is gold (see §5) |
| 9 | Careers teaser ("Apply Now") | Keep (footer weight) | Legitimate, and after proof — correct placement |

**Findings**

- **Primary action depth varies by page type** (Severity: Medium). Evidence: homepage puts the booking form immediately under the hero (~screen 2); service pages bury the same form after multiple SEO paragraphs ("Built on Trust" boilerplate first). Why it matters: the highest-intent pages (emergency, repair) make the ready buyer scroll past education to act.
- **No contact page concentrates risk** (Severity: Medium). Evidence: `/contact/` 404; the embedded form + phone + email are the entire contact surface. That's workable — but it means the form *is* the contact page, and its delivery/confirmation copy was not testable from markup (Not verified). Why it matters: if the form silently fails (spam folder, plugin break), the firm has no fallback page and no visible "we reply within X" reassurance (§7).
- **"Service Locations" exists as a heading, not a resource** (Severity: Low). Evidence: homepage text includes a "Service Locations" block; no `/service-area(s)/` page (probed 404). Why it matters: see §6 — the buyer can't confirm coverage from the site.

**Recommended fix:** Anchor hero CTA to the on-page form ("Book service ↓") and repeat the form (or a condensed Name/Phone/Problem version) at the top of emergency/repair pages; add a coverage line + cities list in the footer; verify form delivery end-to-end and mirror the confirmation promise ("we reply within one business day") next to the submit button.
**Impact / Effort:** High / Low.

### 3. Copy (5/10)

**What I checked:** Hero copy, service-page intros and bodies, About, Projects cards, testimonials, meta descriptions, heading sets.

**What is working**

- Testimonial copy sells speed without the firm claiming it: "…coming out to our property to give a quote which they got back to us within 24 hours, then completed the job less than a week later. Everyone was professional and friendly."
- Project cards are written like work orders, not marketing: "installing four 6-inch recessed motion light fixtures… adding conduit to neatly route low-voltage wiring from below the window to above the fireplace…" — aGC/PM reads this as competence.
- Service intros name the buyer's situation ("Signs Your Panel Needs Immediate Attention," "When is it Time for an Electrical Panel Upgrade?") — useful, scannable.

**Findings**

- **SEO bulk crowds out buyer copy on service pages** (Severity: High). Evidence: service pages run long templated prose blocks (multiple H5/H2/H3 layers, repeated "Built on Trust, Driven by Quality" + 4 cards on nearly every page) before the form. Why it matters: a property manager with a tripping breaker doesn't need lighting-by-room essays; they need scope, response time, and the form. The EV-charger blog cluster (~13 near-identical posts: "How Do You Install an EV Charger Safely?" etc.) is the same pattern at blog scale — volume aimed at Google, thin for a human comparing firms.
- **Title grammar debris** (Severity: Low). Evidence: homepage title "…Services in Denver,Co" (missing space); "Best Smoke Detector Installation In Denver, CO" (stray capital I); several "Best…" superlatives. Why it matters: small, but the firm is selling precision work; typos in titles contradict the craft claim.
- **No service-area or "who we serve" specifics in copy** (Severity: Medium). Evidence: "Denver, CO" repeated everywhere; no city list, no "we serve X counties," no commercial-vs-residential routing in text. Why it matters: see §6.

**Recommended fix:** Cut service-page prose by ~50% (keep the "signs you need…" hooks, move essays behind details/FAQ accordions); differentiate the repeated boilerplate per service or drop it from service pages entirely; fix the two title typos; add a coverage sentence to the footer and About.
**Impact / Effort:** Medium / Medium.

### 4. CTAs (4/10)

**What I checked:** Every CTA on homepage renders, header/footer, service pages, Projects, Contact paths (form submit, tel:, mailto:).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | (720) 912-3322 (nav pill) | Header nav, every page | `tel:` button | Works — real link, correctly emphasized | Keep |
| 2 | (720) 912-3322 (hero pill, outline) | Homepage hero | `tel:` button | Call-only hero; the booking form is 30 seconds below | Primary: "Book service" (anchor to form) + secondary call pill |
| 3 | Book Service | Form heading + nav-adjacent blocks | Heading/anchor | Correct verb, but placement varies by page depth (§2) | Keep verb; standardize placement above the fold on service pages |
| 4 | Submit Message | Booking form submit | Submit button | Fine verb, no expectation-setting microcopy beside it | "Book my service call" + "We reply within one business day" |
| 5 | Read the announcement → | Hero subline | Text link | Destination/content Not verified; raises a question (§1) | Link to a short rename note with licence continuity, or remove banner |
| 6 | Let's Talk | Hero-adjacent block | Button | Vague; scrolls to the same form | Merge into "Book service" — one verb |
| 7 | More about us / Apply Now | About/Careers teasers | Buttons | Correctly deprioritized after proof | Keep |
| 8 | book@elemental-electric.com | Top bar / footer | `mailto:` | Real and consistent | Keep |

**Findings**

- **Two primary verbs compete** (Severity: Medium). Evidence: "Let's Talk," "Book Service," "Submit Message," and the call pill all point at the same conversion; a visitor must decode which is the door. Why it matters: familiar from Kalina/Green Envy — one verb ("Book service") should own the form everywhere.
- **Hero is call-only** (Severity: Medium). Evidence: hero CTA = phone pill only (desktop render); the form requires a scroll. Why it matters: after-hours and text-preferring buyers (the emergency page itself says "Call or text") get a dead end at the top of the highest-traffic page.
- **Emergency intent isn't honored in the CTA set** (Severity: Medium). Evidence: emergency page meta promises "Call or text (720) 912-3322, Monday–Saturday 7 AM–6 PM," but no SMS link (`sms:`) was found in extracts, and the CTA hierarchy doesn't change by urgency. Why it matters: the firm sells emergency speed; the button set should reflect it (text-us option, hours line).

**Recommended fix:** One verb sitewide ("Book service"); hero gets form-anchor primary + call secondary; add `sms:` link on emergency/repair pages with the hours line; submit microcopy with reply-time promise.
**Impact / Effort:** High / Low.

### 5. Trust (6/10)

**What I checked:** Licence/insurance claims site-wide, Trustindex widget markup + rendered reviews, Projects cards, About credentials, Careers/Referrals, header/footer signals.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| "Licensed Colorado Electrical Contractor EC.0103030" | Credential (numbered) | Homepage trust bar + hero area | Strong — verifiable licence number, not a vague "licensed" claim |
| "Bonded and Insured" | Credential | Trust bar, About, most service pages | Medium-strong — repeated consistently |
| "14-Electrician In-House Crew · The Same Crew from Start to Finish" | Capacity proof | Trust bar, About | Strong — specific crew size + continuity promise, rare in this set |
| Trustindex Google reviews (named: William Gustashaw, Bob Hunt; "Trustindex verifies… Google") | Social proof | Homepage ("What Our Customers Say About Us"), About | Strong — real third-party widget, named reviewers, speed quote included |
| Projects with work-order scope text (8 spotlights) | Work proof | `/projects/` | Medium-strong — specific tasks named; locations generic ("Project in Denver, CO") |
| Address 1040 S Gaylord St Ste 2 + phone + `book@` email in header/footer | Business reality | Every page's header | Medium — consistent, real |
| Apprenticeship program / careers (3 open roles, benefits) | Capacity proof | Careers page, hero trust bar | Medium — signals a real, hiring operation |
| BBB mention | Accreditation | 2 dumps (commercial-services, lighting) | Weak/unverified — appears inside page content, not as a rendered badge system; grade/accreditation Not verified |
| Aggregate rating display (e.g. "4.9★ · 66 reviews") | Rating | **Not found as text** in extracts (lead sheet claims 4.9/66) | Absent on-page — firm should print the number it has earned |

**Findings**

- **Best trust stack in the 50-site batch to date** — and the gap is presentation, not substance. The licence number, crew size, and named Google reviews are exactly the proof the first six sites lacked; they're just not assembled into one "why trust us" surface (no reviews page, no aggregate-rating line, projects locations generic).
- **Aggregate rating never printed** (Severity: Medium). Evidence: extracts found no "4.9" or review-count text on-page; lead-sheet data (4.9★, 66 reviews) is owner-side data, marked verify-before-publishing. Why it matters: the single most scannable trust number in local services is missing from a site that has earned a good one.
- **Projects are credible but anonymous** (Severity: Low). Evidence: cards say "Project in Denver, CO" + task list, no client/property type/city precision. Why it matters: a PM comparing crews wants "120-unit apartment rewire, Aurora" — the task detail is there, the context isn't.

**Recommended fix:** Print the aggregate line ("4.9★ on Google · 66 reviews — verify current count") beside the licence bar and above the form; add property-type + city to each project card; keep the licence number everywhere it already is.
**Impact / Effort:** High / Low.

### 6. Pricing (1/10)

**What I checked:** All 21 dumps for dollar amounts, scope/contract/response signals, service-area statements.

**Findings**

- **No commercial pricing surface** (Severity: Critical). Evidence: exactly two dollar amounts site-wide — "$10,000" and "$500" — both inside testimonial/project context, not as offers; no "from $X" figures, no service-call/diagnostic fee statement, no scope tables, no estimat* language with price-shape. The hero promises work "on budget" while giving the buyer no budget input. Why it matters: December-pattern leak, fully present here: a buyer comparing three electricians shortlists on licence (✓ Elemental wins) then on scope/price (✗ nothing to compare) — "call for a quote" is the entire commercial model.
- **No service-area page or city list** (Severity: High). Evidence: `/service-area/` and `/service-areas/` probed 404; copy repeats "Denver, CO" only; "Service Locations" is a homepage heading block without a verifiable city list in extracts. Why it matters: coverage uncertainty is a silent disqualifier for both homeowners (outside Denver?) and PMs (multi-property portfolios across the metro?).

**Recommended fix:** Per-service price-shape lines ("Service calls from $X; panel upgrades scoped free after walk-through" — only figures the owner confirms); a real Service Area section (cities/counties actually served); the same two lines in the footer. If the firm genuinely won't publish numbers, publish *process* pricing instead (free estimates, flat diagnostic fee credited to repair — only if true).
**Impact / Effort:** Critical / Medium (needs owner's real numbers).

### 7. Forms (4/10)

**What I checked:** Homepage/About/service-page Elementor form markup (fields, labels, required states, autocomplete, consent checkbox), Referrals form, submit text, `tel:`/`mailto:` fallbacks.

**Field audit (booking form — homepage variant):**

| Field | Type / required | Label? | Evidence |
|---|---|---|---|
| First Name | text, required | Screen-reader-only `<label>` + placeholder | `class="elementor-screen-only"`, placeholder "First Name" |
| Last Name | text, optional | Screen-reader-only `<label>` + placeholder | Same pattern |
| Email Address | email, required | Screen-reader-only `<label>` + placeholder | `type="email"` ✓ |
| Phone Number | tel, required | Screen-reader-only `<label>` + placeholder | `type="tel"`, pattern `[0-9()#&+*-=.]+` |
| Message | textarea, optional | Screen-reader-only `<label>` + placeholder | `rows="4"` |
| SMS consent | acceptance checkbox, required | Full legal text visible (autodialer consent, STOP/HELP) | Proper TCPA-style disclosure — commendable |
| Submit | — | "Submit Message" | No reply-time microcopy adjacent in markup |

> Caveat: field counts/behaviour are from rendered form markup. Submission/delivery not tested this pass (no test enquiry sent) — delivery, spam handling, and confirmation copy are **Not verified**. Form presence site-wide: homepage ✓, About ✓, all 13 service pages ✓, Projects ✗ (0 forms), Careers ✗, Blog ✗, Privacy/Terms ✗. The Referrals form is a separate 10-field variant (referrer + referee name/email/phone) — appropriate for its job.

**Findings**

- **Structure is right; presentation is placeholder-dependent** (Severity: Medium). Evidence: labels exist in markup (better than Green Envy's empty `<label>` shells) but are visually hidden (`elementor-screen-only`), so sighted users get placeholders that vanish on typing; `autocomplete` absent on every field (`autocomplete: none` in extraction). Why it matters: this is the firm's only booking surface (no contact page) — friction here has nowhere else to go.
- **Consent copy is thorough but heavy** (Severity: Low). Evidence: full autodialer/SMS disclosure sits inside the form. Why it matters: legally prudent; visually it reads as a wall of legal text before the submit button — a shorter visible line + expandable detail would keep the compliance and cut the friction.
- **No expectation-setting microcopy** (Severity: Medium). Evidence: no "we reply within…" text adjacent to submit in markup. Why it matters: the firm's own testimonial proves a 24-hour quote turnaround — saying so at the button converts the proof into a promise.

**Reduced-friction version (same fields, fixed presentation):** visible labels (First name / Last name (optional) / Email / Mobile phone / Message (optional)), `autocomplete="given-name|family-name|email|tel"` on the four contact fields, keep `type="email"`/`type="tel"` and the phone pattern, short consent line ("By submitting, you agree to texts about your booking — reply STOP to opt out. Details in Privacy Policy") with the full disclosure one click away, microcopy above submit: "Free booking · We reply within one business day," submit: "Book my service call." Then test delivery end-to-end (owner inbox + confirmation state) before quoting conversion claims.
**Impact / Effort:** Medium / Low.

### 8. Mobile (2/10)

**What I checked:** 412px headless homepage render; DOM nav/script counts; desktop render for comparison.

**What is working**

- Header stack (logo, address/phone/email bar) renders legibly at 412px; the phone/email are real links.
- DOM hygiene is good: 0 missing alts, 78/84 images lazy on the homepage, zoom allowed, skip link present.

**Findings**

- **Hero text bleeds off the right edge — words are unreadable** (Severity: Critical). Evidence: 412px render — H1 clipped mid-word ("…Residential Electrical Servic"), positioning paragraph lines run past the viewport edge, announcement line cut, trust bar text clipped ("…nsed Colorado Electrical Contr…"). Why it matters: the first screen on mobile currently *hides* the firm's best proof and the offer itself; a homeowner on a phone sees a broken page before they see a phone number. Likely an Elementor container width/overflow setting — cheap to fix, embarrassing to leave.
- **No sticky mobile action found** (Severity: Medium). Evidence: none in render/DOM extracts; scroll-triggered header/sticky behaviour Not verified from static captures. Why it matters: 13 service pages deep + no persistent Call/Book = the action is always one scroll away.
- **Speed snapshot is mediocre but structurally lighter than peers** (Severity: Medium). Evidence: §Summary snapshot (26 / 11.9 s / 2 650 KB) vs today's DOM (~21 scripts, 1–2 stylesheets, lazy images) — the gap suggests the LCP cost concentrates in the hero media treatment, not framework bloat. Re-run before quoting; structural cause = hero image/overlay treatment + 84-image homepage, not plugin accretion.

**Recommended fix:** Fix the overflow first (test 412/390/360px), shorten hero paragraph on mobile, move the trust bar into the visible hero, add sticky bottom [Call] [Book service] bar; re-measure LCP after the hero image treatment is checked.
**Impact / Effort:** Critical / Low (overflow) → High / Medium (full mobile pass).

### 9. Accessibility (4/10)

**What I checked:** Heading order (DOM + detector), alt/dimension/lazy counts (21 dumps), skip link, viewport, inline-CSS focus/motion/tracking rules, form label markup.

**What is working**

- **Best image hygiene in the batch:** 0 missing alts on every dump; homepage 78/84 lazy; 0 missing width/height on most pages (homepage/About have 9 dimension-less images, the rest 0).
- Skip-to-content present site-wide; viewport allows zoom (`width=device-width, initial-scale=1`, no `maximum-scale`); real `<label for>` elements exist in the form markup (even if visually hidden).
- Detector found **no contrast failures** on the homepage (only hierarchy findings below) — the dark-blue/white system passes the sampled pairs.

**Findings**

- **Heading outline skips levels throughout** (Severity: Medium). Evidence: homepage opens H1 → H3 ("We'd Love to Hear from You"); service pages run H1 → H4 ("Contact us!") → H2/H5/H3 mixes; Projects goes H2 "Project Spotlight" → H5 cards. Detector: skipped-heading ×3 instances on the homepage dump alone. Why it matters: AT users get a flattened, confusing outline on every page type — the exact pages a stressed homeowner navigates by ear.
- **Flat type hierarchy (detector-measured)** (Severity: Medium). Evidence: detector reports body/H1/H2/H3/H4/H5 all at 16px computed role sizes (largest adjacent step 1.00:1 vs 1.25:1 target) in the dumped CSS context — reported as a detector finding on dumped styles; the desktop render shows visual hierarchy carried by weight/colour/section bands rather than size steps. Why it matters: hierarchy-by-styling-only fails low-vision users and flattens scanning.
- **Form labels are SR-only; no autocomplete; no focus/motion rules in inline CSS** (Severity: Medium). Evidence: `elementor-screen-only` labels (§7); `autocomplete: none`; inline CSS (12 945 bytes, identical across pages) contains no `:focus-visible`, no `prefers-reduced-motion`, and 0 `transition: all` occurrences (a credit). Linked Elementor CSS behaviour **Not verified** — detector findings above are from dumped inline styles.

**Recommended fix:** Repair heading order per template (H1 → H2 sections → H3 cards; demote "Contact us!" H4s); introduce a real size scale (≥1.25 steps) instead of styling-only hierarchy; visible labels + autocomplete on the form; `:focus-visible` and `prefers-reduced-motion` in the rebuild/customizer spec.
**Impact / Effort:** Medium / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: fix mobile hero overflow; autocomplete + visible labels on booking form; hero form-anchor CTA + one verb ("Book service"); aggregate rating line by licence bar; reply-time microcopy at submit; title typo fixes; footer coverage line | Major projects: service-page prose diet (scope-first templates); price-shape lines per service (owner numbers); rebuilt mobile hero + sticky Call/Book bar; project cards with property type/city |
| **Low impact** | Fill-ins: rename explanation sentence (or banner removal); de-"Best" titles; consent-line shortening; emergency `sms:` link + hours line | Later: EV-ESS blog consolidation; careers depth; referral program promotion |

### Ordered action list

1. Fix mobile hero overflow (test 412/390/360px) | Mobile | Critical | High impact / Low effort | First screen renders the offer instead of clipping it
2. Publish price-shape + coverage: per-service "from $X" lines (owner-confirmed only), cities-counties served list in footer + About | Pricing | Critical | High impact / Medium effort | Buyers can shortlist without a call; coverage uncertainty removed
3. Form presentation pass: visible labels, `autocomplete`, short consent line, reply-time microcopy, "Book my service call" submit; verify delivery + confirmation | Forms | High | High impact / Low effort | The only booking surface becomes frictionless and trustworthy
4. Hero CTA pair + one verb sitewide ("Book service" → form anchor; call pill secondary); repeat condensed form/CTA at top of emergency + repair pages | CTAs/Flow | High | High impact / Low effort | Ready buyers act in screen one, on every page type
5. Print the earned rating: aggregate Google line (verify current count) beside licence bar + above form; property-type/city on project cards | Trust | Medium | High impact / Low effort | Best proof is finally assembled in one surface
6. Mobile pass: shorten hero paragraph on mobile, trust bar into visible hero, sticky bottom [Call] [Book service] | Mobile | High | High impact / Medium effort | Phone-first buyers can act from anywhere
7. Service-page diet: cut templated prose ~50%, differentiate or drop repeated boilerplate, scope/response content first, form early | Copy/Flow | High | Medium impact / Medium effort | Highest-intent pages stop educating and start booking
8. Heading/type repair: H1→H2→H3 order sitewide, real size scale ≥1.25 steps, `focus-visible` + reduced-motion spec | Accessibility | Medium | Medium impact / Low effort | AT/low-vision users get a navigable site
9. Rename hygiene: one explanatory sentence under the banner (old name owner-confirmed) or remove the banner; de-"Best" titles; fix "Denver,Co" | Positioning/Copy | Medium | Medium impact / Low effort | First-screen legitimacy question closed
10. Rebuild pitch: lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP targets verified by fresh Lighthouse; static hero media treatment, scope-table services, captioned projects, printed rating, visible-label form, sticky mobile bar | Mobile/Speed | High | High impact / High effort | Structural fix for LCP 11.9 s snapshot + mobile overflow class of bugs |

---

## Recommended tests

1. **Mobile hero:** If we fix the 412px overflow and move the licence bar into the visible hero, then mobile call/button taps will increase, because the first screen will finally show the offer and the proof instead of clipped words.
2. **Pricing:** If service pages show owner-confirmed price-shape lines and a coverage list, then booking-form submissions will increase, because managers and homeowners can shortlist without first enduring a quote call.
3. **Form:** If the booking form gets visible labels, autocomplete, and a reply-time promise at the submit button, then form completion will increase, because the only booking surface stops relying on placeholders.
4. **Flow:** If emergency/repair pages lead with the form (condensed) and an `sms:` option, then after-hours enquiries captured will increase, because urgent buyers get an action that matches their intent in screen one.

*(Low-traffic note: single-metro firm — treat as prioritized recommendations; compare before/after over 60 days of form submissions and call-tagged calls. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop top-of-fold home/projects, mobile 412px home) + curl DOM dumps for 21 pages + Impeccable detector on the dumped homepage + inline-CSS checks. Detector findings (measured on dumped styles): flat type hierarchy (all roles 16px, step 1.00:1 vs 1.25:1 target), skipped headings ×3; **no contrast failures flagged** on sampled pairs. Brand facts from renders: dark-blue (`#0B4385`-family) top bar, near-black nav, white "e" mark logo card overlapping the header, Inter typeface, pill buttons, photo heroes with dark overlays, blue trust bar.

**What is working (design):** the bones are better than most Elementor builds — a coherent blue/black/white system, real electrician photography instead of stock, a proper pill-button language, and a trust bar that looks like an credential strip rather than a badge farm. The desktop hero is genuinely professional. Keep the blue system, the pill language, the real photography, and the trust-bar concept; fix the mobile rendering, the hierarchy, and the template repetition.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Mobile hero overflows the viewport** (412px render): H1, paragraph, announcement, and trust bar all clipped at the right edge — text is cut mid-word | The redesign's first duty is that the page renders: a cropped hero reads as broken competence to exactly the buyers searching on phones. CRO cost in §8 | Fix container/overflow at 412/390/360px; re-render proof shots at each width before sign-off; mobile hero gets shorter copy by design, not by accident |
| D2 | **Hierarchy is styling, not scale** (detector: flat-type-hierarchy 1.00:1; render: weight/colour/bands carry the order) | Scanning relies on colour contrast between bands; low-vision and hurried readers get one long shout. A11y cost in §9 | One specified scale (≥1.25 steps: display/H2/H3/body/small), sentence case, hierarchy that survives grayscale printing |
| D3 | **Heading outline ≠ visual order** (DOM + detector ×3): H1→H3 hero form, H1→H4 "Contact us!", H2→H5 project cards | The document lies to AT and to outline-scraping search/answer engines; visual order says one thing, structure another | Template-level heading discipline: H1 page promise, H2 sections, H3 cards; presentational sizes via classes, never by skipping levels |
| D4 | **Logo presentation undersells the brand** (desktop render): white logo card overlaps the top bar with small type; the mark is cramped against the blue bar | The one element that should feel established reads as a sticker; combined with the rename banner, first-screen legitimacy is weaker than the licence bar deserves | Give the logo its own header zone at full size on desktop, stacked lockup on mobile; rename note below the H1 in body text while it remains necessary |
| D5 | **Service pages are one template sixteen times** (renders/DOM): same hero band, same prose rhythm, same "Built on Trust" boilerplate, same form at the bottom | Template saturation (§§2–3): the visitor re-learns the page 13 times; the eye learns to skip to the form — and eventually skips the page | One service template with variable modules (scope table, signs-you-need strip, process steps, FAQ) instead of essay-then-boilerplate; identical chrome, differentiated content |
| D6 | **Projects prove work, anonymously** (render + DOM): strong task-detail cards ("four 6-inch recessed motion light fixtures…") under generic "Project in Denver, CO" tags, H5 headings | Visual proof without context (§5): a PM can't map "home electrical upgrade" onto a 120-unit portfolio | Caption pattern: property type · city · scope · crew-days where true; promote cards to H3; keep the work-order voice |
| D7 | **Reviews render as a widget, not a voice** (DOM): Trustindex names/quotes exist (Gustashaw, Hunt) but no aggregate line, no star summary in text extracts | The widget proves reviews exist; without the number beside the licence bar, the proof doesn't compound | Static aggregate line ("4.9★ · 66 Google reviews" — verify current) in the trust system; widget stays as detail |
| D8 | **Form visuals ask for placeholders to do a label's job** (markup: `elementor-screen-only` labels, no autocomplete) | Sighted users lose field names on typing; mobile keyboards get no autocomplete help (§7) | Visible labels above fields, autocomplete attributes, error text tied to fields — standard Elementor label settings, no custom code needed |
| D9 | **Interface-quality debt is concentrated, not diffuse** (DOM/Vercel checks): ~19–21 scripts + 1–2 sheets (light for Elementor ✓), but hero media treatment drives LCP; inline CSS has no `:focus-visible`/`prefers-reduced-motion`; no sticky mobile action in render | The stack is comparatively clean — the defects are the hero image weight, keyboard focus invisibility, and mobile action absence, all fixable without a rebuild | Rebuild spec (if pitched): sized/priority hero image, visible focus, reduced-motion, sticky mobile bar, current versions, metadata stripped; detector re-run post-build |

### Redesign Direction

**Concept: "Licence on the wall"** — Elemental already behaves like the firm whose licence is framed in the lobby: numbered licence, named crew, real reviews. The redesign takes that lobby-wall credibility and makes it the first screen on every device: licence bar high, real work captioned, one booking verb. Explicitly **not** a lead-gen funnel template (no countdown timers/quiz widgets), not a directory-listing clone, not a dark "energy tech" startup look.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep deep blue/black/white + electrician photography; tighten spacing rhythm, increase white space, let the licence bar do the shouting. Direction B (client's choice): bolder "crew-first" variant — larger display type, full-bleed crew-at-work photography, trust bar as a persistent header strip |
| Typography | Inter retained only if a stepped scale is enforced (display/H2/H3/body/small ≥1.25); sentence case; tabular numerals for licence/phone/hours; retire styling-only hierarchy |
| Layout | Left-aligned bands: Header (logo zone + full nav + call pill) → Hero (H1, audience-split subheads, CTA pair, trust bar) → Booking band (form early) → Services (scope cards) → Projects (captioned) → Reviews (aggregate + widget) → Careers/Referrals (footer weight) |
| Colour | Deep blue primary, near-black nav, white grounds; pill buttons white-on-blue / blue-on-white consistent; trust bar keeps its blue field with white text (detector-clean today — keep it that way, re-verify after any change) |
| Imagery | Real crew/project photography (already strong); every project captioned type · city · scope; hero image sized/priority-loaded for LCP; no stock handshakes |
| UI / components | One kit: [Book service] filled pill (single verb) + tel: secondary + `sms:` on emergency; scope-card per service; captioned project card; form with visible labels/autocomplete/full-width mobile fields; sticky mobile bottom bar [Call] [Book] |
| Hero / sections | H1 pattern: "Licensed electrical contractor in Denver — commercial crews & home service" + subheads split by audience; under CTAs: "EC.0103030 · Bonded & Insured · 4.9★ Google (verify)" + hours line |
| Brand feeling | "The licence is on the wall": established, crew-backed, bookable from any device. Success test: 5 seconds at 412px → who (Denver commercial + residential), proof (licence/crew/reviews), action (call/book) — nothing clipped |

*Direction fitted to this business (Denver B2B+B2C electrical; existing blue identity, licence number, review widget, project photography); proposed from rendered evidence, not quoted as existing brand guidelines — confirm aggregate rating count, price-shape figures, coverage cities, and rename history with the client before publishing.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1–5, 8, 9 are settings/copy inside the current Elementor stack — mobile overflow fix, form presentation, hero CTA pair + one verb, rating/coverage/price-shape lines, heading order, title hygiene. A day or two of work; the Critical mobile defect and the High pricing gap close without touching the builder.

**Then pitch the rebuild:** the snapshot LCP (11.9 s) is mostly a hero-media problem, and the template repetition across 13 service pages is structural Elementor-essay accretion — both beyond copy fixes. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): two design directions to choose/tweak — (A) evolved-brand modernisation per above (kept blue system, licence-bar hero, scope-table services), (B) bolder crew-first variant — both on the same fast, conversion-structured skeleton (unclipped hero + CTA pair, early booking band, captioned projects, printed rating, visible-label form, sticky mobile bar). The licence bar, review widget content, project photography, and careers/referrals apparatus carry straight over; the 13 essay pages become scope pages.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (none verified on-page this pass; no GA ID found in dumps), Search Console, fresh Lighthouse/Core Web Vitals (snapshot figures from `50-wordpress-leads.xlsx` only — re-run before quoting), form delivery/confirmation and the announcement link's destination (markup verified; no test submission sent, link not opened), BBB accreditation grade/status (mentioned in content on 2 pages; badge system Not verified), individual blog posts beyond index titles (13-post EV cluster inventoried, not dumped), competitor comparison, ROI modelling. Behaviour depending on linked Elementor CSS/JS (focus rings when tabbing, sticky-header on scroll, sticky mobile bar presence) is flagged Not verified from static renders/DOM.
- Evidence notes: curl fetches used because this host serves reliably; screenshots are headless-Chrome renders (desktop 1440px, mobile 412px) — mobile overflow findings are from the 412px render and should be re-shot at 390/360px after the fix. The detector's flat-hierarchy/heading findings are reported as computed on dumped inline styles; linked-stylesheet rules were not fetched. Image/script counts are from the rendered DOM dumps; testimonials' "$500/$10,000" mentions are context quotes, not price offers.
- Assumptions: primary goal = booking-form submissions + calls (inferred from the site's own CTA hierarchy — no analytics verified); lead-sheet figures (4.9★/66 reviews, Perf 26/LCP 11.9 s) are owner-side snapshots to re-verify before publishing; price-shape figures, coverage cities, hours-for-texting, and the rename history ("formerly…") are the client's to confirm — this report specifies the slots, not the claims. There is no December audit for this site to supersede; findings here are first-pass and should be re-verified live at pitch time.
