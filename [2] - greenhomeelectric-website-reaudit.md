# Conversion Audit: Green Home Electric

**Page audited:** https://greenhomeelectric.com/ (full site — every visitor-facing page/subpage linked from the nav, footer, Service Areas page and blog archive, crawled 2026-12-10; CRO findings re-verified live 2026-12-10 in this redo)
**Date:** 2026-12-10
**Page goal:** Phone call or contact enquiry for electrical work (primary: "CALL US 24/7" `tel:`) — confirmed from hero popup and header CTAs
**Audience:** Denver-metro homeowners and businesses (Denver, Lakewood, Littleton, Centennial, Westminster, Wheat Ridge) needing an electrician; emergency callers are a primary audience
**Views reviewed:** Desktop [yes — rendered page text via fetch, plus archived renders, see below] | Mobile [partial — archived mobile-width render only; live mobile Not verified]

**Access note (evidence method — read this before quoting design/mobile findings):** Direct fetches from this machine to `greenhomeelectric.com` (160.153.0.11) are refused (`curl: (7) Failed to connect … Connection refused`, also via headless Chrome `net::ERR_CONNECTION_REFUSED` — re-confirmed 2026-12-10). So this pass used (a) the fetch service for live page text and link destinations, and (b) **Wayback Machine archived renders captured 2026-01-12** for visual/design evidence (desktop 1440px top-of-fold + full page, mobile 412px top-of-fold, Contact page top-of-fold). Consequences, stated once here and honoured throughout: **no live CSS/source was available**, so the Impeccable detector and Vercel source-level checks (focus states, transitions, contrast ratios, image dimensions) could **not** be run on this site — those items are marked Not verified, not guessed. Visual findings below describe the January 2026 archived build; the live site's CRO content (headlines, links, reviews, blog) was re-verified today and matches that build's content, so the archived design is the best available evidence of the current look — but it is still an archive, and anything it cannot show is flagged.

**Pages reviewed (37 URLs visited — every linked subpage, including the city×service layer):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (live text + archived render) |
| 2 | `/services-residential-commercial-electrician-westminster-centennial-wheat-ridge-littleton-lakewood-denver-co/` Services overview | ✅ visited |
| 3 | `/commercial-electrician-electrical-retrolift-denver-littleton-lakewood-centennial-westminster-wheat-ridge-co/` Commercial | ✅ visited |
| 4 | `/ev-charging-installation-centennial-denver-lakewood-westminster-wheat-ridge-littleton-co/` EV Charging | ✅ visited |
| 5 | `/residential-electrician-electrical-contractor-lakewood-denver-centennial-wheat-ridge-littleton-westminster-co/` Residential | ✅ visited |
| 6 | `/smart-home-electrical-installation-smart-home-installation-centennial-denver-lakewood-littleton-westminster-wheat-ridge-co/` Smart Home | ✅ visited |
| 7 | `/led-lighting-installation-denver-littleton-wheat-ridge-centennial-lakewood-westminster-co/` LED Lighting | ✅ visited |
| 8 | `/lighting-installation-centennial-denver-lakewood-littleton-westminster-wheat-ridge-co/` Lighting Installation & Repair | ✅ visited |
| 9 | `/outdoor-landscape-lighting-denver-littleton-wheat-ridge-centennial-lakewood-westminster-co/` Outdoor & Landscape | ✅ visited |
| 10 | `/specials-smart-home-electrical-installation-electrician-denver-centennial-lakewood-wheat-ridge-littleton-westminster-co/` Specials | ✅ visited |
| 11 | `/money-saving-tips-electrician-electrical-contractor-denver-wheat-ridge-centennial-lakewood-littleton-westminster-co/` Money Saving Tips | ✅ visited |
| 12 | `/money-saving-tips/` (short URL, linked from homepage "Money" card) | ✅ visited — same content |
| 13 | `/gallery-electrical-contractor-electrician-lighting-installation-lakewood-denver-littleton-westminster-wheat-ridge-centennial-co/` Gallery | ✅ visited |
| 14 | `/contact-residential-electrician-commercial-electrician-lighting-installation-denver-wheat-ridge-westminster-littleton-lakewood-centennial-co/` Contact | ✅ visited (live text + archived render) |
| 15 | `/contact/` (short URL used by several service pages) | ✅ visited — same contact page |
| 16 | `/service-areas/` | ✅ visited |
| 17 | `/blog/` Blog index | ✅ visited — see Critical issue below (re-verified live) |
| 18 | `/blog/page/2/` Blog archive page 2 | ✅ visited |
| 19 | Sample blog post (casino article, 2026-06-23) | ✅ visited — evidence check, see §5 |
| 20 | `/residential-commercial-electrician-centennial-co/` | ✅ visited |
| 21 | `/commercial-residential-electrician-lakewood-co/` | ✅ visited |
| 22 | `/commercial-residential-electrician-littleton-co/` | ✅ visited |
| 23 | `/residential-commercial-electrician-westminster-co/` | ✅ visited |
| 24 | `/electrical-contractor-electrical-retrolift-wheat-ridge-co/` | ✅ visited |
| 25 | `/smart-home-electrical-residential-electrician-denver-co/` | ✅ visited |
| 26 | `/ev-tesla-charger-installation-lakewood-co/` | ✅ visited |
| 27 | `/smart-home-electrical-installation-ev-charging-installation-lakewood-co/` | ✅ visited |
| 28 | `/lighting-installation-outdoor-lighting-littleton-co/` | ✅ visited |
| 29 | `/smart-home-electrical-installation-smart-home-installation-littleton-co/` | ✅ visited |
| 30 | `/ev-charging-installation-smart-home-installation-electrical-retrofits-westminster-co/` | ✅ visited |
| 31 | `/lighting-installation-outdoor-lighting-electrical-services-westminster-co/` | ✅ visited |
| 32 | `/residential-electrician-commercial-electricians-wheat-ridge-co/` | ✅ visited |
| 33 | `/money-saving-tip/make-your-smart-home-come-true-with-led-technology/` | ✅ visited |
| 34 | `/money-saving-tip/three-prongs-superior-two-prongs-inferior/` | ✅ visited |
| 35 | `/money-saving-tip/smoke-detection-house-fire/` | ✅ visited |
| 36 | `/our-services/` (destination of all 4 homepage "View More" cards) | ✅ visited — **404** |
| 37 | `/page/2/` (homepage pagination duplicate) | ✅ visited — duplicate homepage |

*Excluded, deliberately: the remaining dozens of spam blog posts beyond the sample opened (same casino pattern on archive pages 1–2; opening each one would add no new finding — see §5, but they must all be deleted); the Facebook page and the two external credit links in the footer (GTG Marketing, American Creative); the author archive pages. No visitor-facing business page was skipped: nav, footer, homepage cards, Service Areas ("Local Resources") and Money Saving Tips lists were all followed to their destinations.*

---

## Summary (one page)

**First impression (5-second test):** A Denver electrician that answers 24/7. The first thing a visitor meets is an emergency hero (white "Emergency Service?" over a dining-room photo, bright-green "CALL US 24/7 >>") with a quote form card beside it — and below it a city-stuffed headline naming six suburbs. What it is and the phone number are unmistakable — but *why these electricians over the next result* depends on copy further down the page, and the homepage's own service buttons don't work (see Top 3). *(Design note: the hero/photo/form description is from the archived Jan 2026 render; live text verified today matches.)*

**What is working**

- The phone number is everywhere and always tappable: header, hero, every footer, `tel:+17206219780` — correct for an emergency trade whose customers search from their phones.
- Real, named, specific homepage reviews with 5-star rows: Mark R. (recessed basement lighting, "Greg and his team were courteous, clean and on time"), Ashlee L., Raygina C. First names + job details, not "Great service!".
- One concrete offer on the homepage: "$300 Off Electrical Panel Upgrade … Call Now".
- The seven service pages are genuinely written (not lorem): each has a proper H1, service-specific sections, a bullet list of what's included, and a closing call to action. The EV/Tesla and LED pages are the strongest.
- An unusually thorough city×service layer (13 pages linked from `/service-areas/`) — each is real, locally written copy, not a spun duplicate.
- Two honest contact emails (Greg / Melissa at gmail.com addresses), a Facebook link, and descriptive image alt text throughout the body copy.
- A working-looking enquiry form exists in the archived build (hero + Contact page: Name, Email, Phone, "Are you contacting for" dropdown, Description, Submit) — see §7 caveat before quoting either way.

**Top 3 issues to fix first**

1. **The blog has been taken over by online-casino spam — on the business's own domain.** Evidence (re-verified live today): `/blog/` page 1 leads with "Vincere in un Lampo – Come i Giocatori Ottengono Cashback e Pagamenti Immediati nei Casinò Online più Veloci" (Italian, June 23 2026, about online-casino fast payouts); the next posts are French ("L'essor des paris combinés…", June 19 2026), Italian Pai Gow (June 13), French slots/RTP (June 12), Dutch B7 Casino (May 24), LuckyWave Casino (May 16), Newgioco Casino (May 15), Vinci Spin Casino (May 14), Betclic Casino (May 6) — all gambling content under an electrician domain, posted under accounts including `hung@gtgplus.com`. One sampled post carries the electrician site title over pure gambling content. This destroys trust with any visitor or Google reviewer who opens the blog, risks the domain's search visibility, and signals the WordPress install is compromised or the credentials leaked. (Severity: Critical — fix before anything else. Delete the posts, reset all passwords/salts, update WP/plugins/theme, scan for backdoors, and re-check the footer credits.)
2. **All four homepage service "View More" buttons lead to a 404.** Evidence (re-verified live today): the Residential Electrician, Commercial Electrician, Residential and Commercial cards on `/` all link to `/our-services/`; visiting it returns HTTP 404. The site has perfectly good service pages — the homepage just doesn't point at them. Two of the four cards are also near-duplicates of each other (same copy, titles "Residential Electrician"/"Residential" and "Commercial electrician"/"Commercial"). (Severity: Critical.)
3. **The enquiry path is a phone call, with a form whose live status cannot be verified from here.** Evidence: the archived build shows a real form (Name/Email/Phone/dropdown/Description/Submit) on the homepage hero and Contact page; the live fetch service returns only the selector line "Are you contacting for Residential Services / Commercial Services" and phone/email blocks — form fields do not appear in live page text. Direct connection to the host is refused from this machine, so whether the form is live, broken, or JS-only **must be verified in a real browser** before quoting (see §7). Either way there is no second, verified way to enquire besides phoning. (Severity: Critical/High.)

**Quick wins (can be done this week)**

- Point the 4 homepage "View More" cards at the real service pages, and delete the two duplicate cards (keep one Residential, one Commercial, one Smart Home/EV card).
- Remove the leftover "Bootstrap Example" text and the duplicated review block from the homepage.
- Put the "$300" amount into the Specials page body text (currently only "any New Electrical Panel Upgrade" appears as text) with terms and one "Claim" button.
- Replace the staging share URLs (`hieup59.sg-host.com`) in the Money Saving Tips share links with the business domain.
- Verify the existing form actually submits (test enquiry end-to-end), then put the short version beside the phone number on the Contact page with "we reply within one business day" microcopy.

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 4/10 |
| Pricing | 3/10 |
| Forms | 2/10 |
| Mobile | Not verified |
| Accessibility | 4/10 |

**Overall: 3.6/10** — simple average of the 8 scored sections, used only as a communication aid. (CTAs, Trust and Forms are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and does not change this number (per workflow — see `audit-rules/02-scoring-prioritization.md` §6).

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Green Home Electric at **Performance 8/100, LCP 10.0 s, page weight 2 399 KB**, on the Avada child theme + Elementor. This re-audit could not re-run Lighthouse (direct connection to the host is refused from this machine), so treat 8/10 s/2.4 MB as a recent snapshot to re-verify before quoting — but it matches the 2018-era page-builder build visible in the page filenames and markup. A rebuild on a lightweight custom theme is the structural fix; see "Suggested next step".

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage H1/title, Services overview H1, all 7 service-page H1s, Specials H1, city-page headlines.
**Score reason:** Trade, cities and 24/7 availability are clear in 5 seconds, but the headline is a keyword list, not a reason to choose this company — it fails the swap test against every other Denver electrician.

**What is working**

- The emergency framing is right for the trade: "Emergency Service?" + "CALL US 24/7" is exactly the message a customer with a tripped panel at midnight needs.
- "Winning the trust of thousands of families for over 20 years" and "first-choice … for over 20 years" (Residential page) give a tenure claim most competitors can't copy.

**Findings**

- **Headline is a city list, not a value proposition** (Severity: High). Evidence: homepage H1 "Commercial Electrician, Residential Electrician, Smart Home and Lighting Installation in Lakewood, Westminster, Denver, Centennial, Littleton, Wheat Ridge, CO, and Surrounding Areas" — the same six-city string repeats in nearly every H1 on the site. Why it matters: a visitor scanning results can't tell what makes Green Home different (20 years? 24/7? $300 panel offer?) because the headline spends itself on geography. Fix: keep one city mention, lead with outcome + proof.
- **Duplicate service cards blur the offer** (Severity: Medium). Evidence: homepage shows "Residential Electrician" and "Residential" cards with identical copy, and "Commercial electrician"/"Commercial" likewise. Why it matters: looks unfinished and wastes the four most valuable slots on the page.

**Recommended fix:** H1 pattern: outcome + proof + city, e.g. "Denver electricians trusted for 20+ years — 24/7 emergency service, upfront panel-upgrade special". Keep the city pages for local search; the homepage should sell the reason.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order; each service page's path hero → content → CTA; contact route length from each page type.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Emergency hero + CALL US 24/7 + quote form card | Keep (verify form submits) | Right message for the trade; form beside the call is the correct pair |
| 2 | H1 + intro copy ("thousands of families… over 20 years") | Fix | Proof is buried in paragraph 2; raise tenure/24-7 into the hero |
| 3 | 4 service cards | **Fix — broken** | All 4 "View More" → `/our-services/` (404); 2 pairs duplicated |
| 4 | $300 panel-upgrade banner + Call Now | Keep | Best offer-led block on the page; add terms + claim path |
| 5 | Reviews (×2 — same 3 reviews repeated) | Fix | Duplication + stray "Bootstrap Example" text undermines credibility |
| 6 | "Money" section | Fix | Heading is a fragment ("Money") with a View More to tips; rename as a benefit |
| 7 | "There is no job too small or too big" + Phone/Email | Keep | Clean closing contact block, repeated site-wide |

**Findings**

- **Homepage service path is a dead end** (Severity: Critical). Evidence: §Summary #2. Why it matters: the highest-traffic page sends its only service links to a 404; visitors must fall back to the header menu.
- **Service pages end with a text link, not a button** (Severity: High). Evidence: Commercial, EV, Residential and Smart Home pages each close with one inline sentence link ("[Contact](…/contact/) Green Home Electric…") — no button, no phone prompt, no recap of the offer. LED/Lighting/Outdoor pages are better (two "Contact us" links, one to the long contact slug) but still text links. Why it matters: the moment of highest intent gets the weakest control on the page.
- **Two contact URLs and two tips URLs for the same pages** (Severity: Low). Evidence: most pages link the long contact slug; several city/service pages link `/contact/`, which resolves to the same page; homepage links `/money-saving-tips/` while nav links the long slug. Why it matters: maintenance confusion (edit one, miss the other) more than conversion.

**Recommended fix:** Rebuild each service page ending as: recap line → button ("Call (720) 621-9780" or "Request a quote") → one-line reassurance ("Licensed · 24/7 emergency · Serving [city]"). Point homepage cards at the real pages.
**Impact / Effort:** High / Low–Medium.

### 3. Copy (5/10)

**What I checked:** Homepage intro, Services overview lists, all 7 service pages, 13 city pages, 3 Money Saving Tips articles, Specials.
**Score reason:** The underlying writing is better than most local-trade sites — specific, code-aware, benefit-led in places — but it's diluted by repetition, keyword stuffing in headings, and template leftovers.

**What is working**

- Service pages name specifics a homeowner can judge: "Service Upgrades – Fuses to Circuit Breakers", "Violations Corrections", Tesla Gen3 wall charger, Level 1 vs Level 2 explained in plain terms.
- LED page quantifies: "up to 80% less [energy]", "last up to 25 times longer".
- City pages contain real local colour (Littleton's historic downtown, Wheat Ridge "Carnation City", Westminster Castle) rather than spun text.

**Findings**

- **Keyword-stuffed H1s repeat the six cities everywhere** (Severity: Medium). Evidence: e.g. Outdoor page H1 lists all six cities + "and Surrounding Areas"; the Residential H1 ("…In Lakewood, Denver, Centennial, Wheat Ridge, Littleton, Westminster, CO…") differs from the Commercial H1 only by city order. Why it matters: reads as SEO filler to humans, and buries the service in the headline.
- **Template leftovers visible to visitors** (Severity: Medium). Evidence: homepage literally prints "Bootstrap Example" above the second review carousel; homepage heading "## Money" is a fragment; one city H1 is truncated mid-phrase ("Residential Electrician & Commercial Electricians in" — Wheat Ridge page). Why it matters: each leftover says "nobody has looked at this page in years" — poison for a trust trade.
- **Near-identical intros across service pages** (Severity: Low). Evidence: Residential and Commercial homepage cards share word-for-word copy; several pages open with the same "Whatever your electrical issue…" shape. Why it matters: visitors comparing services can't tell them apart quickly.

**Recommended fix:** One editing pass: shorten H1s to service + one city, delete "Bootstrap Example", finish or drop the "Money" heading and the truncated Wheat Ridge H2, and give each service page a distinct opening line (the EV page's Tesla/Level-2 angle is the model).
**Impact / Effort:** Medium / Low.

### 4. CTAs (3/10)

**What I checked:** Every button/link CTA on all 37 URLs (type, text, destination, working or not).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | CALL US 24/7 >> | Homepage hero | `tel:` button (bright green) | Works | Keep text; drop ">>" decoration |
| 2 | 720.621.9780 | Header + every footer | `tel:` button/link | Works, always visible | Keep |
| 3 | View More ×4 | Homepage service cards | Link → `/our-services/` | **404 — all four** | Card-specific "See residential services →" to real pages |
| 4 | Call Now | Homepage $300 banner | `tel:` | Works | Keep; add "mention this offer" microcopy |
| 5 | Contact / Contact us | End of 7 service pages | Inline text link | Weakest possible control at highest intent | Button: "Call (720) 621-9780" + "Request a quote" |
| 6 | Contact Us to Claim This Special Offer | Lighting page offer block | Link to contact page | Amount missing ("any New Electrical Panel Upgrade") | "Claim $300 off — call (720) 621-9780" |
| 7 | View More | Money Saving Tips cards/index | Link to articles | OK | Keep |

**Findings**

- **Primary homepage CTAs are broken** (Severity: Critical). Evidence: 4/4 "View More" cards → 404 `/our-services/`. Why it matters: see §2.
- **No quote/request CTA exists as a verified working button path** (Severity: High). Evidence: the archived hero/Contact form exists visually, but every non-phone CTA in live page text resolves to the contact page (long slug or `/contact/`), and whether the form submits cannot be verified from this machine (§7). Why it matters: callers who can't talk now (at work, at night, hearing-impaired) have no *verified* low-friction path.
- **The one strong offer is undersold** (Severity: Medium). Evidence: homepage banner states "$300 Off Electrical Panel Upgrade…" then "any New Electrical Panel / Upgrade / Call Now"; the Specials page body never states the $300 figure in text. Why it matters: the number is the hook — it must survive on the page built for it.

**Recommended fix:** Sitewide CTA pair in the header/hero and at the foot of every service page: **Call (720) 621-9780** (tel) + **Request a free quote** (to a working form). Fix the 4 homepage cards today.
**Impact / Effort:** High / Low.

### 5. Trust (4/10)

**What I checked:** Review inventory and placement, tenure claims, licensing/standards mentions, badges, the blog (as a trust surface), footer credits.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| Mark R., Ashlee L., Raygina C. — named, job-specific reviews, 5 green stars each | Testimonials | Homepage (twice — duplicated) | Medium-strong content, weakened by duplication |
| "over 20 years" / "thousands of families" | Tenure claim | Homepage, Residential, city pages | Medium |
| "$300 Off Electrical Panel Upgrade" | Offer | Homepage banner, Lighting page, Specials | Medium (terms/$ missing on Specials — §6) |
| "National Electrical Contractors Association", "National Electric Code", "licensed electricians" | Credentials (text) | Service pages | Medium — no licence number, no badges |
| "highest ratings on Google and Facebook" | Rating claim | Centennial page | Weak — no platform, count or stars shown |
| 10-photo Gallery (2021 uploads) | Work proof | Gallery page | Weak — no captions, project names or before/after |
| Blog | Credibility surface | `/blog/` | **Negative — casino spam takeover (Critical)** |
| Footer: "Created by GTG Marketing \| SEO by American Creative" | Vendor credits | Every page | Neutral; note one spam author is `hung@gtgplus.com` |

**Findings**

- **Blog spam takeover** (Severity: Critical). Evidence: §Summary #1 — dozens of multilingual online-casino articles dated 2026, one sampled in full: pure gambling content (cashback, RTP, Skrill/Bitcoin withdrawals) under an electrician page title. Why it matters: trust, search visibility and basic site safety. This is the single most urgent item in this report.
- **Reviews duplicated, unprovenanced** (Severity: High). Evidence: the same three reviews appear twice on the homepage (a carousel and a stacked block separated by "Bootstrap Example"), with no dates, cities or source (Google/Yelp) shown. The leads sheet records a 5.0 Google rating with 42 reviews — none of that proof is on the site. Why it matters: duplication is visible to every homepage visitor and converts the site's best asset into a credibility doubt.
- **Credentials are claims, not proof** (Severity: Medium). Evidence: NEC/NECA/licensing mentioned in prose; no licence number, BBB, insurance or guarantee/warranty statement found on any page. Why it matters: for in-home electrical work, the licence number and a workmanship guarantee are the two things that close the sale.

**Recommended fix:** (1) Remediate the blog compromise and delete every spam post. (2) Show the three reviews once, with stars, city and source; add the Google rating line ("5.0 ★ from 42 Google reviews" — verify current count first). (3) Add a footer/header trust line: licence #, insured, workmanship warranty. (4) Caption gallery photos by city/job.
**Impact / Effort:** High / Low (blog cleanup is urgent housekeeping, not a redesign).

### 6. Pricing (3/10)

**What I checked:** Specials page, homepage offer banner, Lighting-page offer block, all service/city pages for any price signal.

**Findings**

- **One real offer, inconsistently presented** (Severity: Medium). Evidence: homepage "$300 Off Electrical Panel Upgrade in Denver, Centennial, Lakewood, Littleton, Westminster, Wheat Ridge, CO" + "any New Electrical Panel Upgrade" + Call Now; the dedicated Specials page repeats "any New Electrical Panel Upgrade" with the $300 figure absent from its body text and no terms, expiry, or eligibility. Why it matters: a visitor who follows the Specials nav link — the highest-intent pricing page — gets less information than the homepage banner.
- **No other price signals anywhere** (Severity: Low). Evidence: 0 prices, ranges, "free quote" promises with substance, or financing mentions across 37 pages (the words "free quote" appear as copy on a few city pages, e.g. Littleton/Lakewood, but no verified-working form captures the request — §7). For quote-based electrical work, hidden pricing is legitimate; the gap is the missing *reassurance pattern* ("fixed-price quote before work starts", "panel upgrades from $X") next to the CTAs.

**Recommended fix:** Restate "$300 off any new electrical panel upgrade" on the Specials page with 3–4 term bullets and a claim button; add one reassurance line under every phone CTA ("Free written quote before any work starts").
**Impact / Effort:** Medium / Low.

### 7. Forms (2/10)

**What I checked:** The Contact page (both the long slug and `/contact/`), the homepage hero, and every other page for form fields — via live rendered-text fetch **and** archived renders (Jan 2026 capture).

**Field audit:**

| Page | Form present? | Evidence |
|---|---|---|
| Homepage hero (archived render) | **Yes — visible** | White card with green border: Name, Email, Phone, "Are you contacting for" dropdown, Description textarea, green SUBMIT button |
| Contact page (archived render) | **Yes — visible** | Same fields in a green-bordered box under the "Contact Us" heading (Name/Email/Phone visible above the fold; dropdown begins below) |
| Contact page (live fetch text) | **No fields visible** | Live content = H1, the selector line "Are you contacting for Residential Services / Commercial Services", then Phone/Email blocks. No name/phone/message/submit control appears in captured live text |
| Emergency hero (live text) | Selector only | "Are you contacting for Residential Services / Commercial Services" — routes to a call, captures nothing in text form |
| Homepage + 7 service pages + 13 city pages + Gallery + Specials + Tips | No form in live text | Conversion = `tel:` or `mailto:` only |

> Caveat (unchanged in kind, narrowed by the archive evidence): a form **does exist in the archived build**, so the earlier "no form anywhere" reading was an artefact of text-only fetch. What remains unverified — because direct connection to the host is refused from this machine — is whether the **live** form loads and **actually submits** (destination inbox, spam handling, success message). §7 stays at 2/10 until that end-to-end check is done in a real browser; if the form works, this section's score should be revised up and the finding becomes "form exists but is buried/unpromoted", not "no form".

**Findings**

- **No verified low-friction enquiry path** (Severity: Critical/High). Evidence: above. Why it matters: every non-caller is lost while the form's status is unknown; the business cannot rely on capturing a lead at night, from a commercial procurement inbox, or from anyone who finds typing easier than calling — despite "free quote" copy on city pages that promises a path that isn't proven.
- **The residential/commercial selector captures nothing in live text** (Severity: Medium). Evidence: the hero/popup asks the visitor to choose a service type, then offers only a phone call. Why it matters: a wasted interaction — the answer evaporates instead of becoming a lead with a phone number attached. (In the archived render the same selector is a dropdown inside the working-looking form — another reason the live end-to-end check matters.)

**Reduced-friction version (Contact page + service-page footers):** Name · Mobile number · City/ZIP · Job in one line ("Panel upgrade, no power to kitchen…") · [Request my free quote]. Microcopy under the button: "We reply within one business day — or call (720) 621-9780 for 24/7 emergencies." Keep the phone number as the equal primary option.
**Impact / Effort:** High / Low–Medium.

### 8. Mobile (Not verified)

No live phone/device emulation was possible for this re-audit (direct connection from this machine is refused), so per the rules this section is **Not verified**, not scored. What can be stated:

- The phone number is a genuine `tel:` link/button in the header/footer of every page — tapping dials (the single most important mobile pattern for this trade).
- An **archived mobile-width render** (412px, Jan 2026 capture) shows the header logo row and the "Emergency Service?" hero with the green CALL US 24/7 button in the first screen; the quote-form card is **below** that first screen at mobile width. That is the limit of what the archive proves — it does not show tap-target sizes, popup behaviour, or how the six-city H1 wraps live.
- An issues sheet snapshot exists in `50-wordpress-leads.xlsx`: mobile-emulated Lighthouse **Performance 8/100, LCP 10.0 s, page weight 2 399 KB** (Avada + Elementor), Tier A. Re-run Lighthouse on the live site before quoting these numbers — but if accurate, the first screen on a phone takes ~10 s to become readable, which for emergency searches is functionally broken. Whether tap targets meet 44 px and whether the hero form is reachable without a long scroll **must be checked on a real device** — this is the highest-priority verification follow-up, not a formality.

### 9. Accessibility (4/10)

**What I checked:** Heading structure, alt text, link/share semantics, leftover template text — from rendered page text and archived renders. Contrast ratios, focus states and motion preferences were **not measured** (no live source access) and are not claimed.

**What is working**

- Pages have real heading hierarchies (H1 → H2 → H3) with descriptive section titles on the service pages.
- Body imagery carries descriptive alt text (e.g. "Residential Electrician in Littleton, CO Checking a Lighting Installation"); the Gallery's 10 photos link to full-size files.
- Hero form fields carry text labels/placeholders (Name, Email, Phone…) in the archived render, rather than icon-only inputs.

**Findings**

- **Stale staging URLs in share links** (Severity: Medium). Evidence: Money Saving Tips share links point to `http://hieup59.sg-host.com/money-saving-tips/…` (a staging host), so social sharing is broken and exposes an unfinished domain. Why it matters: broken share + sloppy first impression; also a hygiene signal alongside §5.
- **Template debris in the document** (Severity: Medium). Evidence: "Bootstrap Example" printed above the duplicated reviews; "Toggle Navigation" repeated as menu text; a truncated H2 on the Wheat Ridge residential page ("…& Commercial Electricians in"). Why it matters: screen-reader and sighted users alike hit nonsense structure.
- **Gallery images have no captions or text alternative context** (Severity: Low). Evidence: 10 bare image links (1.jpg…g3.jpg), no captions or project labels. Why it matters: the proof photos say nothing to a visitor (or AT user) about where/what/city.

**Recommended fix:** Fix share URLs to the production domain; remove the Bootstrap leftover and duplicate review block; finish the truncated heading; caption gallery photos ("Recessed lighting — Lakewood"). A contrast/keyboard pass needs live source/device tooling — see Not assessed.
**Impact / Effort:** Medium / Low.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: fix 4 homepage cards → real service pages (404); delete spam blog + secure the site; verify the existing form submits end-to-end and promote it on Contact; restate $300 offer on Specials with claim button; de-duplicate reviews + "Bootstrap Example"; add licence/warranty trust line; fix staging share URLs | Major projects: lightweight custom-theme rebuild (kills the Avada/Elementor weight behind Perf 8 / LCP 10 s — see Suggested next step); rebuild each service-page ending (button CTA + reassurance); homepage hero rewrite (outcome + proof, one city) |
| **Low impact** | Fill-ins: remove duplicate homepage cards; finish truncated Wheat Ridge heading; rename "Money" section; caption gallery; unify `/contact/` vs long-slug links; delete `/page/2/` homepage duplicate | Later: expand city×service coverage; Money Saving Tips → lead-magnet content with forms |

### Ordered action list

1. Remediate the blog compromise: delete all casino posts, reset passwords/salts, update WP/plugins/theme, scan for backdoors, verify no other spam (footer author `hung@gtgplus.com`) remains | Trust | Critical | High impact / Low effort | Stops the trust/SEO/security bleed on the business's own domain
2. Point the 4 homepage "View More" cards to the real service pages (and delete the 2 duplicate cards) | CTAs | Critical | High impact / Low effort | Homepage's main path works again
3. Test the existing quote form end-to-end in a real browser (submit → inbox → confirmation); fix or rebuild it if broken, and surface the short version on the Contact page with reply-time microcopy; keep 24/7 phone as equal primary | Forms | Critical | High impact / Low effort | Non-callers become leads instead of lost visitors — and the claim becomes verifiable |
4. Add button CTAs at the foot of all 7 service pages: "Call (720) 621-9780" + "Request a free quote" with licence/warranty reassurance line | CTAs/Trust | High | High impact / Low effort | Highest-intent pages end with a real action |
5. De-duplicate homepage reviews (show once, with stars/city/source), delete "Bootstrap Example", add Google rating line and licence/warranty trust line site-wide | Trust | High | High impact / Low effort | Proof becomes credible instead of duplicated |
6. Restate "$300 off any new panel upgrade" on the Specials page with terms + claim button; add "free written quote before work starts" under phone CTAs | Pricing | Medium | High impact / Low effort | The offer survives to the pricing page |
7. Fix share links to production domain, finish truncated Wheat Ridge heading, rename "Money" section, caption gallery photos | Accessibility/Copy | Medium | Low impact / Low effort | Removes visible neglect signals |
8. Rewrite homepage hero H1 (outcome + 20 years + 24/7, one city) and shorten six-city H1s site-wide | Positioning | High | High impact / Med effort | Visitor understands why this company in 5 seconds |
9. Rebuild on a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): target <500 KB page weight and <2.5 s mobile LCP, verified by a fresh Lighthouse run | Mobile/Speed | High | High impact / High effort | Fixes the structural cause of Perf 8 / LCP 10 s that no patching removes |

---

## Recommended tests

1. **CTA:** If we point the four homepage cards to the real service pages, then clicks from homepage to service pages will increase, because the highest-traffic page currently sends its main links to a 404.
2. **Form:** If we verify the quote form submits and place a 4-field version beside the phone number on the Contact page, then after-hours enquiries captured will increase, because visitors who won't call get a low-friction way to leave a job description and a callback number.
3. **Trust:** If we show the three reviews once with stars, city and Google source under the hero, then call clicks will increase, because proof that isn't duplicated reads as evidence instead of filler.
4. **Pricing:** If the Specials page states "$300 off" with terms and a claim button, then calls mentioning the offer will increase, because the number — the reason to act now — currently disappears on the pricing page itself.

*(Low-traffic note: this is a single-metro trade business — treat these as prioritized recommendations and compare before/after over a fixed period (e.g. 30–60 days of call-tagged and form/enquiry counts) rather than running a split test. No lift is promised.)*

---

## Design / Redesign Audit

*This section is deliberately **not scored** and is excluded from the Overall CRO score above (workflow rule: design direction is guidance for a rebuild, not a tenth CRO section; the trust/clarity *effect* of weak design is already counted once in CRO §§1–5, so it is cross-referenced here rather than double-counted).*

**Evidence basis — read first:** the live host refuses direct connections from this machine (`curl (7)`, headless Chrome `ERR_CONNECTION_REFUSED`, re-confirmed today), so **no live CSS/source was available**: the Impeccable detector and Vercel source-level rules (focus-visible, `transition: all`, `prefers-reduced-motion`, contrast ratios, image dimensions) could not be run and are marked Not verified below — nothing is invented in their place. Visual evidence is the **Wayback Machine capture of 2026-01-12** (desktop 1440px: hero, full page, Contact page; mobile-width 412px: hero). Live text verified today matches that capture's content, so these findings describe the current build's design with high confidence — but any claim the archive cannot support is flagged. Brand facts used: logo lockup "Green Home Electric / Honest & Affordable" (green house-and-leaf mark), dark/bright green palette, 20+ years, 24/7 emergency, Greg & Melissa by name, Denver-metro suburbs.

**What is working (design):** the green identity is consistent and memorable (logo, header phone pill, hero CTA, form border, footer band all one green family); the hero pairs the emergency message with the quote form in one viewport on desktop; real interior photography (dining room, kitchen, pendant light + smart-home phone) shows finished work instead of stock vans; review cards carry 5-star rows; sections alternate photo bands and white content so the page has rhythm.

### Issues (material only — cosmetic nits omitted)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Template chrome everywhere** (archived renders): watermark mega-words behind sections ("SERVICES", "REVIEW", "MONEY SAVING TIPS"), boxed hero text with a thin white outline frame, "CALL US 24/7 >>" with chevron decoration, ALL-CAPS section labels ("BEST SOLUTIONS FOR YOUR ELECTRICAL CONCERNS", "SUBMIT", "VIEW MORE"), carousel arrow squares flanking thumbnails under the hero | These are 2018 Avada/builder tells that read as "template" before a word is read; the ">>" and watermark words spend the design budget on decoration while the headline itself is a keyword list (§1). Trust cost already counted in §5 — this is the visual half of the same finding | Keep the green brand and the real photos; drop every watermark word, outline box and ">>". One confident hero: outcome headline, one city, phone pill + form. Section labels become plain sentence-case headings that say something |
| D2 | **Hero promises two jobs at once, then the page repeats the proof** (desktop render): emergency headline + quote form side by side; below, a thumbnail carousel of interiors, then the six-city H1 intro, then services, then the $300 banner, then reviews twice | The first screen is actually well-paired (call *or* write), but the carousel under the hero shows the same rooms the hero photo already showed — motion/decoration with no information — and the duplicated reviews (§5) make the page feel assembled rather than written | Hero = headline + proof line ("Trusted for 20+ years · 24/7 emergency") + Call/Form pair. Delete the thumbnail carousel; spend that slot on the three reviews, shown once, directly under the hero |
| D3 | **Type system is inconsistent** (renders + live heading order): serif display headings (intro H1/H2 set in a serif face) over sans body, ALL-CAPS bold subheads, and a fragment heading ("Money") — three voices competing on one page | Hierarchy comes from shouting (caps, size) rather than a scale, so nothing ranks: the city-list H1 outweighs the tenure proof, and "Money" reads as a placeholder that escaped (§3) | One pairing, honestly ranked: a sturdy sans for headings (the brand's green already carries personality — type can stay quiet), sentence case, a real size/weight scale. Headline hierarchy by size/weight only; caps reserved for the phone number/tabular data if anywhere |
| D4 | **Green is doing four different jobs** (renders): dark green logo text/header phone pill, bright green hero CTA + SUBMIT, green borders on form and review cards, solid green footer band — same hue, unrelated roles, no visible hover/active differentiation in the archive | When everything green is equally loud, the eye doesn't know the *action* green from the *decoration* green; the header phone pill and the hero CTA compete instead of the hero winning | Keep the brand green; assign it one job: **action**. Phone pill, hero CTA, submit, card buttons = one green, one shape, one label style. Borders/cards/footer go quiet (white/near-black/light-grey) so the action colour means "tap this" |
| D5 | **Component styles shift section to section** (full-page render): outlined hero text box, bright-green rectangular CTA, white form card with green border, grey placeholder thumbnails, green-on-white "VIEW MORE" card buttons, dark photo banner with $300 OFF, bordered review cards, solid green footer | Each section looks like a different template demo; repeated style-switching is what makes the page feel old even though individual blocks are presentable. Consistency effect on trust is counted in §5; here it's a build-quality issue | One component kit for the rebuild: one button (shape, padding, label case), one card (border/radius/shadow rule), one form style, one section rhythm. If a block can't be expressed in the kit, it doesn't ship |
| D6 | **Generic stock-room imagery instead of proof-of-work** (renders): hero and carousel show staged dining/kitchen interiors and a hand holding a phone with a generic smart-app screen; the $300 banner uses a tablet-in-kitchen stock-style photo; the real Gallery (10 photos) is uncaptioned (§5/§9) | A homeowner hiring someone into their walls needs to see *this company's* finished panels, lighting runs and clean work — staged rooms prove lighting looks nice generally, not that Green Home did it | Lead with real job photos (panel after-upgrade, recessed-lit basement from Mark R.'s review, EV charger install) with city + one-line captions; keep one warm interior hero shot. Retire the tablet-stock banner in favour of the actual panel work behind the $300 offer |
| D7 | **Subpages are thinner than the homepage** (Contact render + §2): Contact hero is a bathroom banner + "CONTACT US", then a serif heading, the six-city subhead, and the form box; service pages (§2) end in inline text links, not buttons | The pages a convinced visitor lands on are the least designed: no recap, no button, no reassurance at the exact moment of decision (CRO cost in §2/§4; this is its visual side) | Every service/city page gets the same designed shell: hero band with service + city, proof line, content, then the standard ending block (recap → Call / Request-a-quote buttons → licence·24/7·city reassurance). Contact page: form first, phone/email beside it, not under a banner photo |
| D8 | **Mobile first screen: form is below the fold** (archived 412px render): logo header + "Emergency Service?" + green call button fill screen one; the quote form card starts below | For the non-calling visitor (the exact person the form exists for), mobile's first screen offers only the phone — the write-instead option requires a scroll past a full-screen photo hero | Mobile hero: headline + proof line + Call button + compact form (or a "Request a quote" button that opens it inline), sticky bottom call bar. Photo becomes a band behind reduced content, not a full screen |
| D9 | **Interface-quality checks not runnable here** (Vercel guidelines applied to available evidence only) | — | **Not verified:** focus-visible states, `transition: all`, reduced-motion handling, exact contrast ratios (bright-green buttons with white text are aplausible risk — compute before rebuild, don't quote a ratio), image width/height attributes, tap-target sizes. All must be checked on the live build or specified in the rebuild (visible focus, ≥44px targets, reduced-motion respected, alt text + dimensions on every image) |

### Redesign Direction

**Concept: "The neighbour who answers at 2 a.m."** — Greg-and-Melissa-scale trust (named owners, "Honest & Affordable", 20 years, thousands of families) made visible: warm, plain-spoken, unmistakably *this* Denver company, with the emergency number never more than one tap away. Deliberately **not** a SaaS/dashboard look, not a dark acid-green "tech" look, and not a generic blue-trades template — the existing green-and-house identity is the brand's one real asset and the redesign evolves it rather than replacing it.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep the green house-and-leaf mark and "Honest & Affordable" tagline; remove all builder chrome (watermarks, outline boxes, chevrons, ALL-CAPS shouting). "(B) bolder redesign" alternative for the client to choose: same skeleton, deeper green + warm timber tones from the job photos, larger display type |
| Typography | One family (sturdy humanist sans) with a real scale: display headline → section heads → body → small print, sentence case throughout. Serif display type retired unless the client picks direction B's warmer variant |
| Layout | Left-aligned, generous white space, one idea per band: Hero (headline/proof + Call/Form) → reviews once → services (3 real cards, not 4 duplicated) → $300 panel offer with terms → service-page shell ×7 → captioned real-work gallery → city layer → closing contact band. No carousels without content reason |
| Colour | Brand green as the single action colour (darkened one step for white-text contrast — verify ratio ≥4.5:1 on the final hex); warm off-white background, near-black text, light warm-grey dividers. Footer quiet (near-black or deep green), not a full-bleed bright band |
| Imagery | Real Green Home job photos first (panels, recessed lighting, EV chargers, smart switches), captioned by city/job; one warm finished-room hero image; stock tablet/smart-phone shots retired. Gallery becomes proof, with captions |
| UI / components | One kit: pill or softly-rounded buttons (one shape), header phone pill = hero button = submit; bordered cards with one radius/shadow rule; form with visible labels (not placeholder-only), ≥44px targets, visible focus, error text beside fields; sticky mobile call bar; `prefers-reduced-motion` respected |
| Hero / sections | Hero headline pattern: outcome + proof + one city ("Denver electricians trusted for 20+ years — 24/7 emergency service"). Proof line under CTAs: stars + "5.0 from 42 Google reviews" (verify count) · Licensed & insured · $300 panel special. Every service page ends: recap → Call / Request-a-quote → reassurance line |
| Brand feeling | "The people you already trust, finally looking like it": neighbours-and-20-years warmth, trades-plain confidence, zero template residue. Success test: a visitor can say what Green Home is, why trust them, and how to reach them in 5 seconds — on desktop *and* on a phone at midnight |

*Direction fitted to this business/audience (Denver-metro homeowners + small commercial, emergency-led); generic SaaS patterns explicitly rejected. No invented brand guidelines: palette/type above are *proposed* from the rendered evidence and the existing mark, to be confirmed with the client, not quoted as existing standards.*

---

## Suggested next step

**Today (no rebuild needed):** items 1–3 — secure/delete the spam blog, fix the four 404 card links, and verify the existing form submits end-to-end (fix/promote it if broken). These are hours of work and remove the three issues that actively lose customers or damage trust.

**Then pitch the rebuild, not patches:** the leads-sheet snapshot (Perf 8/100, LCP 10 s, 2.4 MB on Avada + Elementor) is a foundation problem — no copy fix makes a 2018 page-builder stack load instantly on a phone. The sellable offer is a lightweight custom WordPress theme (mobile-first, ACF/CPT editing so the owner keeps full control from wp-admin), presented as two design directions the client can choose or tweak — e.g. (A) evolved-brand modernisation (the direction above), (B) bolder redesign — both on the same fast, conversion-structured skeleton built from items 4–9 above. Re-run mobile Lighthouse first so the speed claim is quoted from fresh numbers.

---

## Not assessed and assumptions

- Not assessed: analytics and behaviour data (GA4, Clarity, call tracking), Search Console, fresh page-speed/Core Web Vitals run, technical SEO beyond the heading/duplicate observations in §3/§9, competitor comparison, ROI modelling. Mobile rendering is **Not verified live** (§8; archived mobile render only); the Perf 8 / LCP 10 s / 2 399 KB figures are from the owner's `50-wordpress-leads.xlsx` snapshot (mobile emulation 412×823) and were not re-measured in this pass because direct connection to the host (160.153.0.11) is refused from this machine (`curl (7) Connection refused`; headless Chrome likewise). Contrast values, focus states, motion preferences and image-dimension attributes are unmeasured and unclaimed (§9, Design D9) — no live CSS/source was available.
- Design evidence limits: visual findings rest on Wayback Machine captures dated 2026-01-12 (61 homepage captures on file; desktop top-of-fold + full page, mobile-width top-of-fold, Contact top-of-fold). Live page text/links re-verified 2026-12-10 match that capture's content, but if the live theme changed after January 2026 without changing content, §Design/D1–D8 should be re-checked against fresh renders before being quoted as the live look. The Impeccable detector was not run (no fetchable source); findings instead follow its critique approach on the archived renders (hierarchy, consistency, template tells) — no detector output is claimed.
- Assumptions: primary goal = phone call or enquiry (inferred from the site's own CTAs); the casino articles are unauthorised spam/compromise, not intentional content (inferred from language, topic vs. trade, volume, and the `hung@gtgplus.com` author — the owner should confirm and treat credentials as leaked until proven otherwise); `/contact/` and the long contact slug are the same page (verified by visit); the remaining spam posts beyond the sampled ones follow the same pattern (verified on archive pages 1–2, not opened individually); the archived form's fields (Name/Email/Phone/dropdown/Description) imply a working-looking enquiry form in the Jan 2026 build, but its live submission path is assumed nothing until tested per §7.
- Evidence method: 37 URLs visited 2026-12-10 via rendered-text fetch (nav, footer, homepage cards, Service Areas "Local Resources", Tips index and blog archive all followed); homepage, `/blog/` and the Contact page re-fetched live for this redo; design evidence from archived renders as stated. Form-field findings (§7) carry the live-submission caveat stated there and should be re-checked in a real browser before quoting. The previous audit's "Forms 1/10, phone-only" verdict is **superseded in wording** by this pass: a form exists in the archived build; what is confirmed is that no *verified-working* form path could be established from here.
