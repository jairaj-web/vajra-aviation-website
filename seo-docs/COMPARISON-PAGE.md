# Comparison pages: audit and plan

Site: vajraaviation.com. Prepared 2026-12-04.
Data source: Google Search Console, last 90 days, query and page level.

---

## 1. How the existing comparison pages perform

| Page | Impressions | Clicks | CTR | Avg. position | Verdict |
|---|---:|---:|---:|---:|---|
| /compare-aviation-institutes-bangalore | 4,541 | 8 | 0.18% | 42.4 | High visibility, almost no clicks. Rework it (section 3). |
| /blog-easa-b1-vs-b2-guide | 3,623 | 7 | 0.19% | 9.5 | Ranks top 10 but few clicks. Add a B1.1 vs B1.2 vs B1.3 section and rewrite the title. |
| /blog-easa-part-66-b1-vs-b2 | 857 | 1 | 0.12% | 9.5 | Already 301-redirected to the guide. Impressions are historical, so no action is needed. |
| /blog-atpl-vs-cpl-ground-school | 281 | 0 | 0% | 15.8 | Page 2. Improve the snippet and add internal links. |
| /blog-dgca-ame-vs-easa-part-66 | 146 | 0 | 0% | 19.3 | Page 2. Improve the snippet and add internal links. |
| /compare-easa-part-66-india | 50 | 0 | 0% | 29.0 | Weak. Expand it or merge it into the B1/B2 guide. |

The /compare-aviation-institutes-bangalore average position of 42 is pulled down by broad queries that Vajra can't win, such as "aviation school" (pos. 51) and "aviation courses" (pos. 73). On the queries that matter, the page already sits near page 1:

| Query | Impr. | Position |
|---|---:|---:|
| best aviation academy in bangalore | 89 | 10.1 |
| best aviation institute in bangalore | 60 | 9.8 |
| best aviation colleges in bangalore | 44 | 19.8 |
| top 10 pilot training institute in bangalore with fees | 16 | 4.8 |
| aviation academy in bangalore | 58 | 22.1 |
| cefat reviews | 12 | 10.8 |

---

## 2. Cannibalization: several pages compete for the same query

| Query | Pages ranking (position) | Owner page |
|---|---|---|
| best aviation courses after 12th in bangalore (~1,400 impr. across pages) | /courses (42.7), /aviation-courses-bangalore (18.8), /compare-… (61.7), / (70.1), checklist blog (12.1), /blog-top-aviation-courses-after-12th-bangalore (8.8, only 4 impr.) | **/blog-top-aviation-courses-after-12th-bangalore**. It is the only page written for this exact query. |
| best aviation institute / academy in bangalore | /compare-… (9.8 / 10.1), /aviation-courses-bangalore (9.5 / 8.0), / (24.9) | **/compare-aviation-institutes-bangalore**. "Best X" queries expect a comparison. |
| top 10 pilot training institute in bangalore with fees | blog-flight-training-academy (170 impr., 9.2), /aviation-courses-bangalore (117, 7.5), /compare-… (16, 4.8) | **/compare-aviation-institutes-bangalore**, once the fees exist (see 4b). |
| aviation academy in bangalore / aviation courses in bangalore | /aviation-courses-bangalore (9.5) | **/aviation-courses-bangalore**. It keeps the "courses" intent. |

Fixes:

1. **"after 12th" query.** From /courses, /aviation-courses-bangalore and the home page, link to the blog post with the anchor text "best aviation courses after 12th".
   - Remove "after 12th" from the titles and H2s of /courses and /compare-….
2. **"best institute" query.** From /aviation-courses-bangalore, link to /compare-… with the anchor text "compare aviation institutes in Bangalore".
   - Keep the word "best" out of the /aviation-courses-bangalore title.

---

## 3. Rework plan for /compare-aviation-institutes-bangalore

### 3a. Trust and accuracy fixes (do first; they protect against complaints and AI misquotes)

| # | Issue found | Fix |
|---|---|---|
| 1 | **There are no source links for any competitor fact.** This covers ratings, founding years, and "❌" cells such as "EASA ❌" and "Ex-IAF ❌". A wrong ❌ about a named competitor creates legal risk. | Link each competitor's own course page next to its column. Change any cell we can't verify to "Not publicly stated" instead of ❌. |
| 2 | Visible text says "Last updated: March 2026", but dateModified is 2026-12-04. | Change it to "Last updated: 4 December 2026". |
| 3 | There is no affiliation disclosure. | Under the H1, add: "Published by Vajra Aviation. We are one of the institutes compared; competitor details are taken from their own websites and Google listings as of [date]." |
| 4 | Google ratings have no date. | Add "Google ratings as of [date]". Re-check ratings every quarter. |
| 5 | The Vajra row claims "IATA Authorised: Via partner". The client has not confirmed this. | Remove it, or ask the client to confirm. |
| 6 | The Vajra row claims "International Career Pathway: 36 EASA countries". This count is unverified. EASA has 27 EU states plus 4 EFTA states. | Change it to "EASA member states (EU + EFTA)", or ask the client to confirm. |
| 7 | "Frequently Asked Questions" appears as an H2 twice (lines 1157 and 1239). | Keep one. Merge the two FAQ blocks. |
| 8 | Competitor founding years have no source. | Cite each source, or remove the row. |

### 3b. Title and meta (the main reason for the 0.18% CTR)

| | Current | Proposed |
|---|---|---|
| Title | Best Aviation Institutes Bangalore 2026 — Compared | **Aviation Institutes in Bangalore 2026: 6 Compared (Courses, Fees, Ratings)** (≈66 chars) |
| Meta | Compare Bangalore aviation institutes 2026 for CPL, ATPL, AME & EASA Part 66… | **Side-by-side comparison of 6 Bangalore aviation institutes: courses offered, DGCA/EASA prep, Google ratings and fees. Updated Dec 2026.** (≈140) |
| H1 | Best Aviation Training Institutes in Bangalore 2026 — Compared & Ranked | **Aviation Training Institutes in Bangalore (2026), Compared** |

These titles drop the self-awarded "best / ranked" wording, which matches the client rule of no superlatives. The query word "best" can stay in one H2: "How to choose the best aviation institute in Bangalore".

### 3c. Recommended page structure (target 2,500–3,000 words; it is ~3,300 now, so tighten rather than add)

1. **H1 + disclosure line + "Last updated".** Above the fold, add a 40–60 word answer box: "Which institute fits which course?" Example: "CPL/ATPL ground school: Vajra, Wing Path, CEFAT. EASA Part 66: Vajra (Aviotrace Swiss authorised centre). Cabin crew: Frankfinn, Aptech (Vajra does not offer cabin crew)." Follow it with the primary CTA, "Talk to a Vajra counsellor".
2. **How we compared (methodology).** Keep the existing methodology box. Add the data sources and the date checked.
3. **Feature matrix** (section 3d), with a source link under each column header.
4. **CTA after the table:** "Visit Vajra in Amruthahalli / Book a free counselling session".
5. **Institute profiles.** Each gets 150–200 words, strengths, limitations, "best for", and a source link. Keep a neutral tone and use no CTAs inside competitor sections.
6. **H2: Which institute is best for CPL / for EASA Part 66 / for DGCA AME?** These short, quotable answers suit AI citation.
7. **H2: How to choose the best aviation institute in Bangalore.** A 6-point checklist that links to the existing checklist blog.
8. **Fees.** Add fees only once they are verified (see 4b). Until then, write "Ask each institute; fees not publicly listed".
9. **FAQ.** One block. The visible text must match the FAQPage JSON-LD.
10. **Related comparisons:** CPL vs ATPL, DGCA AME vs EASA Part 66, B1 vs B2, the EASA institutes comparison.

### 3d. Feature matrix (verify every competitor cell before publishing)

Key:
- ✅ / ❌ = verified from the institute's own site.
- **NPS** = not publicly stated.
- **[verify]** = the current site claims it, but no source has been checked yet.

| Feature | Vajra Aviation | Wing Path | BIA&L | CEFAT | Frankfinn |
|---|:--:|:--:|:--:|:--:|:--:|
| CPL / ATPL ground school (DGCA theory prep) | ✅ | ✅ [verify] | ✅ [verify] | ✅ [verify] | ❌ [verify] |
| EASA Part 66 (B1.1 / B1.3 / B2) | ✅ Aviotrace Swiss authorised centre | NPS | NPS | NPS | NPS |
| DGCA AME exam coaching | ✅ | NPS | ✅ [verify] | NPS | ❌ [verify] |
| Flight Operations Assistant | ✅ 9 months | NPS | [verify] | NPS | NPS |
| Cabin crew / air hostess | ❌ Not offered | ✅ [verify] | ✅ [verify] | NPS | ✅ [verify] |
| Airline ticketing | Starting soon | NPS | NPS | NPS | ✅ [verify] |
| Ex-IAF faculty | ✅ | NPS | NPS | NPS | NPS |
| ISO 9001:2015 | ✅ valid to 20 Nov 2028 | NPS | NPS | NPS | NPS |
| Flying training route | Tie-up with Flyola (CPL) | [verify] | NPS | NPS | — |
| Google rating (as of date) | [re-check] | [re-check] | [re-check] | [re-check] | [re-check] |
| Founded | 2024 | [source] | [source] | [source] | [source] |
| Fees (as of date) | Pending client | NPS | NPS | NPS | NPS |

Rule: when something can't be verified, write **NPS**, not ❌. The table should be accurate first and favourable to Vajra second.

---

## 4. New comparison-page opportunities

Priority is based on GSC evidence (demand Vajra already sees) and how honestly Vajra can win.

| Priority | Page or section | Target keywords | Evidence | Format |
|---|---|---|---|---|
| **A** | New section in /blog-easa-b1-vs-b2-guide: **"B1.1 vs B1.2 vs B1.3: what's the difference?"** | b1.1 vs b1.2 (pos. 3.2), difference between b1.1 and b1.2 (3.2), difference between b1 and b2 aircraft engineer (5.6), is b1 or b2 better (6.8) | ~180 impr. at pos. 3–7 with 1 click. This is a snippet/table fix, not a new page. | H2 + table (aircraft type, modules, typical employers) + a 50-word direct answer |
| **A** | New section in /course-radio-telephony: **"RTR vs FRTOL: difference"** | difference between rtr and frtol (pos. 10.4) | Already on page 1–2 with no dedicated answer | H2 + 3-row table + 40-word answer |
| **B** | **Pilot training institutes in Bangalore with fees** (a section on /compare-…, not a new URL) | top 10 pilot training institute in bangalore with fees (≈300 impr. across 3 pages, pos. 4.8–9.2) | Strong demand, already top 10 | Needs Vajra's fees from the client and competitor fees from public pages. **Blocked until the fees exist.** |
| **B** | /blog-atpl-vs-cpl-ground-school snippet rewrite | cpl vs atpl, difference between cpl and atpl | 281 impr., pos. 15.8 | Title/meta rewrite + an answer box in the first 60 words |
| **B** | /blog-dgca-ame-vs-easa-part-66 snippet rewrite | dgca ame vs easa, easa vs dgca licence | 146 impr., pos. 19.3 | Same as above |
| **C** | New page: **Flight Dispatcher vs Pilot vs ATC: which career?** | flight dispatcher vs pilot, flight dispatcher vs atc | No GSC data yet (new topic). Supports the FOA course (9 months). | Comparison table: eligibility, duration, cost band, salary band, DGCA licence |
| **C** | Merge /compare-easa-part-66-india into the B1/B2 guide + /easa-exam-coaching-bangalore | best part 66 training providers (pos. 15.8) | Only 50 impr. Overlaps the pending /easa-part-147-training decision. | 301 after merging the content |

Not recommended:
- **"[Competitor] alternatives" pages** (e.g. "Frankfinn alternatives"). GSC shows no demand for them, and a named-competitor attack page is a reputational risk for a small institute.
- **Cabin crew comparisons**, because Vajra no longer offers cabin crew.

---

## 5. Keyword strategy for /compare-aviation-institutes-bangalore

- **Primary:**
  - best aviation institute in bangalore
  - best aviation academy in bangalore
- **Secondary:**
  - aviation institutes in bangalore comparison
  - best aviation colleges in bangalore
  - aviation academy in bangalore reviews
- **Long-tail:**
  - which aviation institute is best for cpl in bangalore
  - best institute for easa part 66 in bangalore
  - best dgca ground school bangalore (already pos. 6.8 on /course-cpl, so link there rather than compete)
  - cefat reviews / [institute] reviews. Handle these with a neutral profile section only. No review markup about competitors.
- **Stop targeting** (wrong intent, pos. 50–70):
  - aviation school(s)
  - aviation courses
  - best mba aviation colleges

---

## 6. Schema guidance

The file is `comparison-schema.json`.

- **Use:**
  - **WebPage** with dateModified
  - **ItemList** of the institutes compared, with each institute's own URL
  - **FAQPage**, matching the visible text
  - **BreadcrumbList**
- **Do NOT add AggregateRating:**
  - for Vajra on this page: Google treats self-serving reviews of your own business as ineligible for review rich results.
  - for competitors either: it would be a claim about them.
- **Do not use Product schema.** These are institutes, not products.

---

## 7. Conversion

- **CTA placement:**
  - Above the fold: one line plus a button ("Free counselling call").
  - After the table: "Visit the campus".
  - At the bottom: the enquiry form that already exists.
  - None inside competitor profiles.
- **Social proof:**
  - Use real, consented Vajra student stories tied to the comparison criteria, such as passing DGCA papers or the Blue Dart selection.
  - Remove any testimonial the client can't confirm.
- **Trust bar:**
  - ISO 9001:2015 (valid to Nov 2028)
  - Aviotrace Swiss authorised EASA Part-66 centre
  - 500+ students trained
  - 300+ EASA module passes

---

## 8. What to ask the client before publishing the rework

1. Course fees (CPL, ATPL, EASA, AME, FOA, Ticketing), so the fees section can go live.
2. Is "IATA authorised via partner" true? If so, who is the partner?
3. How many countries does the EASA licence pathway cover? (The current site says 36.)
4. Permission to cite named competitors. Alternatively, keep only institutes whose details can be sourced from their own sites.
