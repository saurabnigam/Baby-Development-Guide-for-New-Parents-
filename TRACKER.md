# Work Tracker

> Status of the red-team review and content build.
> Findings are defined in [RED-TEAM-REVIEW.md](RED-TEAM-REVIEW.md); this file tracks what's been done about them.

**Last updated:** 2026-12-24 — December 2026 refresh (Phase 11)

---

## Status key

| | Meaning |
|---|---------|
| ✅ | Done |
| 🔄 | Partially done — detail in the note |
| ⬜ | Not started |
| ➖ | Won't do — reason given |

---

## Progress at a glance

| Phase | Scope | Done | Total | |
|-------|-------|------|-------|---|
| **0** | Red team audit | 50 | 50 | ✅ |
| **1** | P0 safety fixes | 12 | 12 | ✅ |
| **2** | P1 factual corrections | 18 | 18 | ✅ |
| **3** | New teaching modules (the D-series) | 10 | 10 | ✅ |
| **4** | P2 structural fixes | 10 | 10 | ✅ |
| **5** | Examples added to existing age modules | 12 | 12 | ✅ |
| **6** | Citations across modules 05–20 | 15 | 16 | 🔄 |
| **7** | Depth parity across age modules | 11 | 11 | ✅ |
| **8** | **Chapter-by-chapter rewrite pass** | 20 | 20 | ✅ |
| | **Total** | **158** | **159** | **99%** |

Phases 9 to 11 are research refreshes. They are written up in their own sections below, not counted in this table.

---

## Phase 0 — Red team audit ✅

| | Item | Output |
|---|------|--------|
| ✅ | Read all 27 files (~6,650 lines) | — |
| ✅ | 12 P0 safety findings | [RED-TEAM-REVIEW.md §A](RED-TEAM-REVIEW.md#a-safety-gaps--p0) |
| ✅ | 18 P1 factual findings | [§B](RED-TEAM-REVIEW.md#b-factual-and-evidence-problems--p1) |
| ✅ | 10 P2 structural findings | [§C](RED-TEAM-REVIEW.md#c-structural-and-credibility-problems--p2) |
| ✅ | 10 coverage-gap findings | [§D](RED-TEAM-REVIEW.md#d-what-the-guide-never-actually-teaches--p1) |

---

## Phase 1 — P0 safety fixes ✅

| | ID | Finding | Fix | File |
|---|----|---------|-----|------|
| ✅ | A1 | No safe sleep in 0–3 mo module | Added full "Read This First: Safe Sleep" section, ABCs + room-sharing + sofa risk + swaddle stop | [03](03-newborn-0-3-months/README.md) |
| ✅ | A2 | No safe sleep in the *sleep* module | Added "Safe Sleep for Infants — Non-Negotiable First" + product warnings + a non-judgemental bed-sharing section | [16](16-sleep-and-development/README.md) |
| ✅ | A3 | Nothing on never shaking a baby | Added "When the Crying Won't Stop" — put the baby down, walk away, tell every caregiver | [03](03-newborn-0-3-months/README.md) |
| ✅ | A4 | No water safety anywhere | Full section: layers of protection, where children drown by age, water competence, teaching progression 0–18, open water, rip currents | [23 §3](23-life-skills-critical-moments/README.md#part-3-water--swimming) |
| ✅ | A5 | Choking hazards listed, response missing | Added CPR/choking-class prompts in 03, 05, 23, and the parent checklist | 03, 05, 23 |
| ✅ | A6 | No car seat guidance | Added to "Other Safety Essentials" and Module 23 | [03](03-newborn-0-3-months/README.md), [23](23-life-skills-critical-moments/README.md) |
| ✅ | A7 | Suicidality named with no crisis pathway | Full section: ask directly, means restriction, what not to say, international crisis numbers | [14](14-age-12-18/README.md#if-you-are-worried-about-suicide-or-self-harm) |
| ✅ | A8 | No poison / button-battery warning | Added to 06, 23, DISCLAIMER, and both trackers | 06, 23, DISCLAIMER |
| ✅ | A9 | No body safety / consent content | Full section: anatomical names, private-parts rule, secrets vs surprises, safe adults, no-forced-affection | [23 §7](23-life-skills-critical-moments/README.md#part-7-body-safety--consent) |
| ✅ | A10 | Egg yolk as first food; sesame missing | Corrected to whole egg; full top-9 allergen list with a how-to and reaction signs | [05](05-infant-6-9-months/README.md) |
| ✅ | A11 | No oral health content | Added to the life-skills timeline: gums from 6 mo, adult brushes/checks to 7–8, dental visit by age 1 | [23](23-life-skills-critical-moments/README.md) |
| ✅ | A12 | Mobile recommended without safety caveat | Added: remove by ~5 months, nothing in the crib, cord length | [03](03-newborn-0-3-months/README.md) |

---

## Phase 2 — P1 factual corrections ✅

| | ID | Was | Now | File |
|---|----|-----|-----|------|
| ✅ | B1 | "90% of brain development before age 5" | Corrected to brain *volume*; explicit "not a closing door" | [README](README.md), [01](01-brain-science-fundamentals/README.md) |
| ✅ | B2 | "EQ predicts success better than IQ (Goleman; Mayer & Salovey)" | Claim removed with an explanation of why, incl. the citation error | [00](00-prerequisites/README.md), [21](21-building-eq/README.md) |
| ✅ | B3 | Whole-brain synapse counts as Huttenlocher | Reframed as regional density extrapolations; precision caveat added | [01](01-brain-science-fundamentals/README.md) |
| ✅ | B4 | "Peak synaptic density ~2 years" | Corrected — peaks vary by region; diagram relabelled | [01](01-brain-science-fundamentals/README.md), [README](README.md) |
| ✅ | B5 | "50% reduction in verbal interactions (Radesky 2014)" | Fabricated figure removed; claim restated to match the actual study | [01](01-brain-science-fundamentals/README.md) |
| ✅ | B6 | Hart & Risley cited unqualified | Replication failure noted; Weisleder & Fernald and turn-taking carry the claim | [01](01-brain-science-fundamentals/README.md), [22](22-building-iq/README.md) |
| ✅ | B7 | Transgenerational epigenetics overclaimed | Explicit "not established in humans" callout | [01](01-brain-science-fundamentals/README.md) |
| ✅ | B8 | "The Golden Ratio: 70/30 Rule" | Replaced with "Mostly Follow, Sometimes Stretch"; invented numbers removed | [02](02-milestones-overview/README.md) |
| ✅ | B9 | Attachment % as fact, disorganized at 5% | Corrected to ~15%, sourced, with a cultural-variation caveat | [02](02-milestones-overview/README.md) |
| ✅ | B10 | Two-word phrases by 24 mo as referral trigger | **Reversed 24 Dec 2026: the red-team finding was wrong.** CDC lists two words together at 24 months, and two words with an action word at 30. Moved back to 24 mo in Modules 00, 02, 08, 09 | [02](02-milestones-overview/README.md) |
| ✅ | B11 | Crawling listed as a milestone | Reframed as one of several normal patterns; CDC removal noted | [02](02-milestones-overview/README.md) |
| ✅ | B12 | Garbled breastfed-iron guidance | Corrected to 1 mg/kg/day from 4 months; screening vs supplementation separated | [03](03-newborn-0-3-months/README.md) |
| ✅ | B13 | "Research by pediatrician Donald Winnicott" | Corrected to a clinical concept, with what the research does support | [00](00-prerequisites/README.md) |
| ✅ | B14 | Well-child schedule missing newborn visit | Added 3–5 day visit and annual-from-3; noted country variation | [00](00-prerequisites/README.md) |
| ✅ | B15a | Calcium 270 mg at 9–12 mo | Corrected to ~260 mg AI | [06](06-infant-9-12-months/README.md) |
| ✅ | B15b | Calcium/iron/protein straddling age 3–4 | Split into age-3 and age-4 values | [10](10-age-3-4/README.md) |
| ✅ | B15c | Calcium 1,300 mg attributed to "AAP/WHO" | Attributed correctly to IOM/NASEM; WHO difference noted | [13](13-age-7-12/README.md) |
| ✅ | B15d | Protein 46/52 g across all of 12–18 | Split: 34 g for 9–13, 46/52 g from 14 | [14](14-age-12-18/README.md) |
| ✅ | B16 | "Avoid walkers" vs "push walker recommended" | Explicit callout distinguishing push walkers from sit-in walkers | [06](06-infant-9-12-months/README.md) |
| ✅ | B17 | Juice limit given only at age 4–5 | Added the tighter 1–3 year limit to modules 08, 09, 10 | 08, 09, 10 |

*B18 resolved in Ch07: the "10+ exposures" figure could not be traced to a real source, so it was **removed** and replaced with the protocol actually trialled — one taste a day for 14 days (Wardle et al., 2003, n=156).*

---

## Phase 3 — New teaching modules ✅

| | ID | Gap | Delivered |
|---|----|-----|-----------|
| ✅ | D1 | No method for teaching a skill | [The Teaching Loop](23-life-skills-critical-moments/README.md#part-1-the-teaching-loop) — model, break down, together, watch, fade. Forward and backward chaining |
| ✅ | D2 | Empathy named 11× taught 0× | [Four-step empathy skill](21-building-eq/README.md#part-2-empathy--the-four-step-skill) + real progression table 0–18 + scripts + "my child laughed when someone got hurt" |
| ✅ | D3 | Patience absent | [Three sub-skills](21-building-eq/README.md#part-3-patience--three-skills-not-one), waiting ladder, 10-second rule, boredom protocol — with the marshmallow-test replication caveat |
| ✅ | D4 | No coherent behaviour model | [Module 24](24-behaviour-and-discipline/README.md) — behaviour equation, three-part response, limits, consequences, playbook, and an explicit corporal-punishment position |
| ✅ | D5 | Food *behaviour* untaught | [Part 7](24-behaviour-and-discipline/README.md#part-7-food--mealtime-behaviour) — why "one bite" backfires, behaviour by age, guests, restaurants, teaching fullness, picky vs ARFID |
| ✅ | D6 | Swimming and all critical-moment skills absent | [Module 23](23-life-skills-critical-moments/README.md) — water, roads, cycling, kitchen, body safety, money, self-care, chores, emergencies, digital |
| ✅ | D7 | IQ treated as something that happens | [Module 22](22-building-iq/README.md) — turns, dialogic reading, attention, curiosity, EF, problem-solving, number sense, and what doesn't work |
| ✅ | — | No tracker for any of it | [EQ & IQ Skills Tracker](parent-toolkit/eq-iq-skills-tracker.md) + [Life Skills Tracker](parent-toolkit/life-skills-tracker.md) |
| ✅ | — | New modules unreachable | Added to README (Part 6 + "How do I…" index), PRD, toolkit README, lesson objectives |
| ✅ | — | Cross-links from age modules | Added from 06, 08, 09, 12 into the new modules |

### Still open from the D-series

| | ID | Gap | Plan |
|---|----|-----|------|
| ⬜ | D8 | Family systems — siblings, co-parenting, grandparents who parent differently, only children, twins, blended families | New Module 25 |
| ⬜ | D9 | Children who develop differently — prematurity beyond Module 04, neurodivergence, disability, what happens *after* an evaluation | New Module 26. Currently every red-flag section ends at "talk to your paediatrician" and drops the parent there |
| ⬜ | D10 | Regional adaptation — which guidance is US-specific vs universal | Partly addressed in [DISCLAIMER](DISCLAIMER.md); needs per-module flags |

---

## Phase 4 — P2 structural fixes 🔄

| | ID | Finding | Status |
|---|----|---------|--------|
| ✅ | C1 | No repo-level disclaimer | [DISCLAIMER.md](DISCLAIMER.md) created, linked from README |
| ✅ | C3 | Editorial changelog leaking into Module 04 | "What Changed in This Verified Version" → "The Short Version" |
| ✅ | C5 | Brand names against the PRD's own scope | LEGO, Duplo, Uno, Candy Land, Snakes and Ladders, Sequence Junior all genericised in 09, 10, 11, 12, 13 |
| ✅ | C6a | Module 12 missing "Parent Behaviors That Matter Most" | Added |
| ✅ | C6b | Module 12 missing sleep and screen guidance | Added "Sleep, Screens & Movement at School Age" |
| ✅ | C6c | Module 02 milestone tables missing Motor/Language for 5–7, 7–12, 12–18 | All three completed |
| ✅ | C7 | Markdown rendering breaks | Fixed in 08 (×2) and 09 (×2) |
| ✅ | C8 | Toolkit checklists stopped at age 5 | Added 5–12 and 12–18 daily checklists, plus two safety checklists |
| ✅ | C9 | "70% weight on 0–5" not true | PRD reframed with the recomputed figure (~42% of module lines after the 5–18 and teaching-module build-out); the 70% target no longer fits the product |
| ✅ | C10 | Cross-cutting modules don't link back to age modules | Done in Phase 8: Module 19 is a validated one-hop index into every module; 15–18 link into specific age modules |
| ⬜ | C2 | Module 04 is 19% of the repo | Phase 7 |
| ⬜ | C4 | PRD's citation metric unmet in 24 of 27 files | Phase 6 |

---

## Phase 8 — Chapter-by-chapter rewrite pass 🔄

One chapter at a time. Each pass does four things: **plain language** (target
grade 6–8), **accuracy check**, **worked examples**, and **references verified
against the source this session** — never recalled.

### Rule for this phase

> **No citation goes in that hasn't been opened and checked in this session.**
>
> **Four bad references have been caught this way and discarded** — every one of
> which would have looked entirely plausible sitting in a reference list:
>
> | Intended citation | What that PMID actually was |
> |---|---|
> | Knickmeyer 2008, infant brain MRI | A case report on peritoneal dialysis |
> | AAP 2023, food allergy prevention | Neonatal blood glucose monitors |
> | Cooke 2007, food exposures | *Streptomyces* sigma factors |
> | (a PMC id for Knickmeyer) | Obstetric brachial plexus palsy |
>
> **Verification method:** PubMed began captcha-gating automated access partway
> through, so the reliable route is the Europe PMC REST API, which returns
> title, authors, journal and abstract as JSON:
> `https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:<PMID>%20AND%20SRC:MED&format=json&resultType=core`

### Progress

| Ch | Status | Grade before → after | Reading ease | Refs verified | Key correction |
|----|--------|---------------------|--------------|---------------|----------------|
| 00 Start Here | ✅ | 13.0 → **6.6** | 37.7 → 70.4 | 5 | Real WHO milestone windows; IDEA Part C fee rules |
| 01 Brain Science | ✅ | 13.5 → **6.5** | 33.1 → 67.0 | 12 | Removed brain-volume figures not present in the cited paper |
| 02 Milestones | ✅ | 14.0 → **7.6** | 40.6 → 62.3 | 6 | Attachment percentages corrected again (Deneault 2023) |
| 03 Newborn | ✅ | 10.1 → **6.4** | 53.9 → 70.9 | 10 | Safe-sleep risk multipliers; AHT/crying peak alignment |
| 05 6–9 months | ✅ | 13.6 → **7.0** | 36.2 → 68.1 | 6 | LEAP trial numbers; gagging vs choking |
| 06 9–12 months | ✅ | 12.6 → **6.5** | 41.2 → 71.4 | 6 | Infant-walker injury data; pointing-to-show as the key signal |
| 07 12–18 months | ✅ | 13.4 → **6.4** | 36.3 → 71.3 | 4 | B18 resolved: dropped the unsourced "10–15 exposures"; used Wardle's verified 14-day protocol |
| 08 18–24 months | ✅ | 13.1 → **7.2** | 38.7 → 65.6 | 6 | Two-process tantrum model (anger then distress); corrected my own juice error |
| 09 2–3 years | ✅ | 13.4 → **7.7** | 35.0 → 64.8 | 7 | Toilet learning: no benefit before ~27 months; sharing reframed as turn-taking |
| 10 3–4 years | ✅ | 14.6 → **7.4** | 30.0 → 65.9 | 3 | False-belief task explained (Wellman, 178 studies); peer-conflict coaching script |
| 11 4–5 years | ✅ | 14.7 → **6.6** | 28.8 → 69.0 | 3 | Moffitt self-control gradient; Diamond & Lee's two ingredients; losing-a-game script |
| 12 5–7 years | ✅ | 15.5 → **8.0** | 31.6 → 61.5 | 3 | Sleep as first-line check; growth-mindset claim corrected against Sisk 2018 |
| 13 7–12 years | ✅ | 16.1 → **7.3** | 19.0 → 64.8 | 5 | Worst file in the guide. 196→300 lines; competence engine; two worked examples |
| 14 12–18 years | ✅ | 12.6 → **8.3** | 37.8 → 57.6 | 4 | Add Health connectedness finding; two worked scripts. Grade sits at 8.3 — clinical vocabulary (suicidality, means restriction, circadian) is irreducible here |
| 15 Nutrition | ✅ | 16.4 → **7.9** | 24.4 → 61.0 | 6 | Restructured around iron (Lozoff); DHA supplement claim corrected; ARFID vs picky |
| 16 Sleep | ✅ | 12.3 → **8.2** | 43.3 → 60.3 | 7 | Bedtime routine works in 3 nights; sleep-training 5-year follow-up added |
| 17 Play | ✅ | 18.0 → **7.7** | 20.8 → 62.5 | 3 | AAP play report; risky-play systematic review added (was absent) |
| 18 Screens | ✅ | 17.4 → **7.9** | 27.3 → 63.1 | 5 | Split strong vs weak evidence; Orben 0.4% finding added |
| 19 Challenges | ✅ | 19.1 → **7.7** | 17.6 → 64.0 | 4 | Rebuilt as a router + the content that lives nowhere else; parental burnout given real weight |
| 20 Resources | ✅ | 11.9 → **8.4** | 40.2 → 60.7 | 12 | Rebuilt as reference + the "things everyone knows that aren't true" table |
| 04 3–6 months | 🔄 | 7.9 | 61.1 | 20 | Already at the bar. Review pass fixed its vitamin D threshold and aligned vocabulary; full rewrite still not needed |
| 21–24 Teaching | ➖ | 7.4–8.7 | 59.9–65.8 | — | Written to this standard |

**Health-literacy target is grade 6–8** (CDC/NIH guidance for material aimed at
the public).

### Result

**All 24 content modules now read at grade 6.4–8.7.** Before the pass, eleven
were above grade 13 and the worst was 19.1.

| | Before | After |
|---|--------|-------|
| Worst module | grade **19.1** (ease 17.6) | grade **8.7** |
| Best module | grade 7.9 | grade **6.4** |
| Modules above grade 10 | **19 of 24** | **0 of 24** |
| Median reading ease | ~36 (college) | **~64 (plain English)** |

Repo grew from 6,648 lines (at the start of this branch) to **11,838**.

The four modules that sit at 8.2–8.7 — Adolescence, Behaviour, Sleep, Building
IQ — carry irreducible clinical vocabulary (suicidality, means restriction,
circadian, executive function). Simplifying further would cost precision in the
chapters where precision matters most.

### Open items found mid-pass

- ~~**Vitamin D threshold mismatch.**~~ Resolved 2026-08-10: Module 04 now says
  ~27 oz (800ml), matching the AAP-verified value used in 03, 05, 06 and 15.
- **Module 04 is the only module with an Indian-food section and an
  evidence-strength table.** Decide whether to generalise these or replicate
  them across the age modules.
- **AAP's iron-at-4-months recommendation has formal internal dissent** from its
  own Section on Breastfeeding. Ch03 says so plainly. Keep that framing in
  Ch15.
- **Nutrient DRI numbers still need one verified source table.** NIH ODS and CDC
  both block automated access (403), retried in the Ch15 pass and still blocked.
  The mg-per-day figures in modules 06–14 therefore remain unverified against a
  primary source. Ch06 was written without them entirely; Ch15 now carries an
  explicit note that these values differ between US, UK, EU and WHO and should
  be checked with a local clinician. Obtaining one authoritative table and
  reconciling every module against it is the remaining half of finding B15, and
  needs a human with browser access.

---

## Phase 5 — Examples in existing age modules 🔄

The new modules 21–24 are example-dense by design. The existing age modules mostly are not — Module 04 is the exception and shows what the standard should be (scripted dialogue, worked examples, "say this" blocks).

| | Module | What it needs |
|---|--------|---------------|
| ✅ | 03 Newborn | Worked example: reading a full overstimulation cycle from cue to recovery |
| ✅ | 05 6–9 mo | Scripted first-solids session. Worked example of social referencing |
| ✅ | 06 9–12 mo | Scripted separation goodbye. Worked example of following a point |
| ✅ | 07 12–18 mo | Scripted "I do it" standoff (the shoe fight), with the five-step alternative |
| ✅ | 08 18–24 mo | Full scripted supermarket tantrum, timed against the anger/distress phases |
| ✅ | 09 2–3 yr | Turn-taking script for sharing; full child-led toilet-learning sequence |
| ✅ | 10 3–4 yr | Scripted digger conflict with both perspectives narrated, six steps |
| ✅ | 11 4–5 yr | Scripted losing-a-game meltdown; friendship scripts table; exclusion guidance |
| ✅ | 12 5–7 yr | The 20-minute after-school rule, scripted; "they say they're stupid" response |
| ✅ | 13 7–12 yr | Five-question social problem script; six-step low-confidence script |
| ✅ | 14 12–18 yr | Collaborative problem-solving (the phone-at-night example); "I don't want to talk about it" |
| ⬜ | 15–19 | One worked example each |

---

## Phase 6 — Citations ⬜

Currently: Module 04 has 20 inline links; modules 00–02 have author-year with no links; **modules 05–20 have no citations at all.**

| | Module | Action |
|---|--------|--------|
| ⬜ | 00, 01, 02 | Convert author-year to linked citations |
| ⬜ | 03, 05–20 | Replace unattributed "Research Notes" assertions with named, linked sources — or delete the claim |
| ⬜ | All | Add a "Last reviewed" date line |
| ⬜ | B18 | Source or hedge the "10+ exposures" figure in Module 07 |
| ⬜ | All | Verify every external link resolves |

---

## Phase 7 — Depth parity ⬜

Module 04 is 1,270 lines. The median age module is ~250. All are advertised as "3 hrs."

| | Module | Lines now | Target |
|---|--------|-----------|--------|
| ⬜ | 03 Newborn | 327 | ~500 |
| ➖ | 04 3–6 mo | 1,268 | Leave. This is the reference standard |
| ⬜ | 05 6–9 mo | 272 | ~500 |
| ⬜ | 06 9–12 mo | 258 | ~500 |
| ⬜ | 07 12–18 mo | 247 | ~500 |
| ⬜ | 08 18–24 mo | 271 | ~500 |
| ⬜ | 09 2–3 yr | 258 | ~450 |
| ⬜ | 10 3–4 yr | 256 | ~450 |
| ⬜ | 11 4–5 yr | 241 | ~450 |
| ⬜ | 12 5–7 yr | 234 | ~400 |
| ✅ | 13 7–12 yr | **300** | done |
| ⬜ | 14 12–18 yr | 245 | ~400 |

Alternatively: trim Module 04 to match. Depth parity matters more than absolute depth — a parent of a 7-month-old should not get a fifth of what a parent of a 4-month-old gets.

---

## Files touched this round

**Created (8)**

| File | Lines | What |
|------|-------|------|
| [RED-TEAM-REVIEW.md](RED-TEAM-REVIEW.md) | 293 | The full audit — 50 findings |
| [TRACKER.md](TRACKER.md) | this file | Status of everything |
| [DISCLAIMER.md](DISCLAIMER.md) | 64 | Medical scope, emergencies, regional differences |
| [21-building-eq/](21-building-eq/README.md) | 595 | Regulation, empathy, patience, repair |
| [22-building-iq/](22-building-iq/README.md) | 432 | Language, attention, curiosity, EF, number sense |
| [23-life-skills-critical-moments/](23-life-skills-critical-moments/README.md) | 591 | Teaching loop + swimming, roads, kitchen, body safety, money, emergencies |
| [24-behaviour-and-discipline/](24-behaviour-and-discipline/README.md) | 501 | Behaviour model, playbook, food behaviour |
| [parent-toolkit/eq-iq-skills-tracker.md](parent-toolkit/eq-iq-skills-tracker.md) | 188 | Quarterly EQ/IQ review |
| [parent-toolkit/life-skills-tracker.md](parent-toolkit/life-skills-tracker.md) | 226 | Skill-by-skill, four columns |

Repo grew from **6,648** lines to **10,179** — a 53% increase, with the four teaching modules accounting for 2,119 of it.

**Modified (16)**

`README.md` · `prd.md` · `00-prerequisites` · `01-brain-science-fundamentals` · `02-milestones-overview` · `03-newborn-0-3-months` · `04-infant-3-6-months` · `05-infant-6-9-months` · `06-infant-9-12-months` · `08-toddler-18-24-months` · `09-age-2-3` · `10-age-3-4` · `11-age-4-5` · `12-age-5-7` · `13-age-7-12` · `14-age-12-18` · `16-sleep-and-development` · `parent-toolkit/README.md` · `parent-toolkit/lesson-objectives.md` · `parent-toolkit/parent-checklists.md`

---

## Recommended next order

1. ~~**Phase 6 (citations)**~~ — done bar one item: every module now carries source-verified linked references. Remaining: the mg/day DRI figures (B15), which need a human with browser access to NIH ODS.
2. ~~**Phase 5 (examples)**~~ — done in Phase 8. Every age module carries at least one scripted worked example.
3. **D8 and D9 (Modules 25, 26)** — the two remaining coverage gaps. D9 in particular: right now every red-flag list ends at "talk to your paediatrician" and abandons the parent at the moment they most need the next step.
4. ~~**Phase 7 (depth parity)**~~ — done in Phase 8. Module 13 went 196 → 300 lines; every age module now carries comparable depth.
5. ~~**C10**~~ — done in Phase 8. Module 19 is a validated one-hop index, and modules 15–18 link into the age modules.

---

## Phase 9 — 2026 research refresh, merged from the knowledge-base copy ✅

This repo is now the single source of truth. A diverged copy of the guide lived in the
`knowledge_base` repo (`books/baby-iq-eq-development.md`). Between August and September 2026 it
received a research refresh; that work was merged here on 2026-09-26 and the knowledge-base copy
was archived.

| What | Where it landed |
|------|-----------------|
| 13 new modules | 25 Prenatal · 26 Language, Bilingualism & Reading · 27 Music, Movement & Arts · 28 Executive Function · 29 Elite Playbook · 30 Supplements · 31 Research Frontier · 32 Daily Routines by Age · 33 Environmental Toxins · 34 Health & Safety · 35 Traditions & the Caregiving Team · 36 Developmental Differences · 37 Growing Up Safe |
| Four recurring sections (A Day in Real Life, Tips & Tricks, The Elite Edge, Mistakes) | Modules 00–19 (Module 04 got Elite Edge + Mistakes only), placed before the 5-Minute Action Plan |
| "2026 Research Update" sections | Modules 00, 02–20: pointers to the new modules plus short evidence boxes (Indian complementary feeding, B12 and DHA for vegetarians, board-exam and coaching pressure, WHO/IAP/AAP screen numbers, AI chatbots, smacking and time-out, India help pathways, NEP 2020) |
| Module 20 | More FAQs, a free-tools table, India help pathways, a list of Modules 25–37 |
| README / lesson objectives | Part 7 table, evidence-grade legend, two reading paths; objectives for 25–37 |

**How the evidence was checked.** 12 research domains produced 168 findings; 166 survived adversarial
verification against primary sources (63 A, 52 B, 40 C, 11 D). 84 high-risk claims in the old
knowledge-base text were fact-checked and corrected there. Most of those claims had already been
removed or fixed here by the red-team pass, so only the corrected versions inside the ported
sections came across; no base text in Modules 00–24 was rewritten.

**Known gaps (open items):** see Phase 10 below for what was closed and what remains.

---

## Phase 10 — Whole-guide check after the merge (2026-09-26) ✅

A full check of Modules 00–37 and the parent toolkit, done inline (no agent fan-out).

**Structural:** 11 broken section links fixed (all pre-dated the merge: diet-chart quick navigation,
book-reference "category" anchors that never existed, and a renamed sleep-training heading). Final pass:
every relative link and anchor resolves; every table row has the right column count; code fences balanced;
no duplicate headings or repeated sentences.

**Consistency across modules:** vitamin D, toothpaste amounts, cow's-milk cap, honey, screens, solids, and
sleep-hour tables agree. Fixed:
- Vitamin D for formula-fed babies: Modules 03, 04, 05, 06, 15 gave only the US exemption; added India's IAP 2021 rule (400 IU for all infants, no formula exemption).
- Module 14 teen iron and calcium rows: labelled US values and added ICMR-NIN 2020 values (girls 28–32 mg iron) and NFHS-5 anaemia in girls 15–19.
- Module 03 crying curve softened ("often highest around 6–8 weeks"; about 2 h/day on average).
- Diet-chart guide: egg yolk no longer called an iron source; milk range made consistent (24–32 oz); **Sections 5–6 (MCT powder, 800 IU vitamin D, Hemfer drops) now open with a warning that they document one baby's prescription**, and the toolkit README and WhatsApp card say so too.

**Review backlog:** applied 133 exact-replacement reviewer fixes to Modules 31–36, then about 30 hand-picked
medium fixes (fever threshold for armpit vs rectal readings; bed-sharing harm-reduction wording; mask safety for
children; skin-lightening creams and sambrani smoke as exposures; water testing in India; tobacco in Key
Takeaways; AAP 2026 screen policy; outdoor-time trial wording; ADHD and CBSE details; M-CHAT access; iodine and
bilingualism evidence levels; corrected citations). An audit found that the automatic pass had pasted about 8
reviewer *instructions* into the text; all were resolved and a pattern scan now finds none. *(Correction, December 2026: this was wrong. About 30 pasted notes and 2 broken tables were still in Modules 31–34 and 36. See Phase 11.)*

**Unreviewed modules:** Modules 35 and 37 read in full by hand. Both hold up; small fixes to 35 (walker
citation, safest option for nazar threads first, IAP screen rule on the house rulebook).

**Overlaps:** "How this fits" notes at the top of 26, 28, 34, 37 and "Go deeper" notes in 22 and 23. Module 01
gained a "2026 Research Update" (genes vs environment, toxins, nutrition and myelin) and Module 16 a pointer to
Module 32's sleep and nap table; Module 16's "wake windows" and "sleep regressions" tips were aligned with Module 32.

**Still open:**
- About 90 lower-priority reviewer suggestions (mostly structure and readability: split long paragraphs in 31, shorten evidence-heavy table cells in 33 and 36, turn Module 32's Elite Edge into a table, move effect-size detail from 36's body to its Research Notes).
- Some content repeats across 31 and 36 (SMPY and acceleration figures); a later pass could keep the detail in 31 only.
- The four recurring sections are still missing from Modules 21–24.
- NFHS-6 figures quoted in Module 35 could not be independently checked in this pass. *(Closed in Phase 11: they match a 2026 paper that quotes the fact sheets.)*

---

## Phase 11 — December 2026 refresh (2026-12-24) ✅

Eight research passes looked for what changed since September 2026, and for older claims that were wrong. They covered infant health, feeding and pregnancy, development, screens and AI, toxins, learning, behaviour and mental health, and India policy.

**What "checked" means here.** A graded claim went in only after its paper was opened: the record and abstract, or the full text where it is free, through Europe PMC, PubMed, OpenAlex or Crossref, or the CDC page itself. The WHO, AAP, FDA, NICE and Indian government sites could not be reached. Facts from them were seen only as search extracts. They carry no grade of their own. Most say "reported" in the text or are flagged in the module's reference list. Safety warnings and laws are stated plainly. All are listed below.

### Errors that could have harmed a child, now fixed

| What was wrong | Where | Now |
|---|---|---|
| The dashboard told parents of any baby under the 15th percentile to start one baby's prescription (800 IU vitamin D, iron drops, MCT powder) | index.html, toolkit | It never suggests a supplement or a dose. It says when to call the pediatrician |
| The growth calculator could call a long, thin baby "within the usual range", and passed blank boxes | index.html | Weight is checked against length (5th percentile, AAP 2026). Blank boxes are named |
| Head-size table: outer percentiles too narrow, 18- and 24-month medians 0.2–0.3 cm too high | index.html, diet-chart guide | Read again from the WHO-based charts the CDC publishes. Fit error at most 0.02 cm for head size, 0.04 kg for weight |
| Two-word phrases listed at 30 months, no check for a child with no words at 16 months | 00, 02, 07, 08, 09 | 24 months, per the CDC list; 16 months for no words. Red-team item B10 caused this and is reversed |
| UK and Ireland text-line numbers wrong; no Indian number next to some low-mood advice | 19, 20, 24, 25 | Corrected and added |
| Air-quality table let under-5s play outside in "Poor" air | 33 | Under-5s and pregnant women stay in from AQI 201 |
| The independence table let 8–10 year olds cycle to school alone, against the module's own road rules | 23 | Table follows the road rules: walks with friends at 9–11, cycles on roads from 12 |
| About 30 reviewer notes and 2 broken tables in the text parents read | 31–34, 36 | Carried out or removed; lost sentences restored |
| The books tab and footer were hidden by unclosed tags | index.html | Visible, and tested |

### Main evidence changes

- **Development (36, 08):** new MMR and paracetamol studies; the folinic acid trial is retracted; two 2026 autism-therapy studies; the 2025 dyslexia definition.
- **Feeding and pregnancy (03, 05, 25, 30):** AAP 2026 iron report; calcium in pregnancy now **[C]** after the 2025 Cochrane review; infant formula and botulism outbreaks; diabetes test, aspirin, caffeine and GLP-1 medicines added.
- **Health (34):** cough syrups, look-alike ORS, RSV, dengue vaccine, water beads, AAP 2026 drowning policy; anaemia is about 2 in 5 by vein blood, not 67% by finger prick.
- **Toxins (33):** sindoor, unsafe water, coils, gas stoves; fluoride and plastics studies from 2025–26.
- **Screens and AI (18, 37):** the 2026 AI review is a hospital team's expert opinion, not AAP policy, so it moved from **[A]** to **[C]**; phone-free schools cut phone use but average test scores hardly move.
- **Sleep, discipline, play (16, 17, 19, 24, 28):** the age-6 sleep-training follow-up reached 225 of 326 families; time-in is untested, not "the better default"; mindfulness is no longer in the "what works" list; physical-punishment review of 189 studies in 92 countries.
- **Learning (01, 13, 22, 31):** tutoring 0.29 SD in the published review, not 0.37; self-control skills reach adult level at about 18–20; Indian home-visit, anganwadi and market-maths trials added; the bilingual advantage in children is probably zero.
- **Books (20, toolkit, dashboard):** each of the 25 books has a grade and a fact check. The study against *The Wonder Weeks* followed only four babies, and the text now says so. An unsourced allegation about a named researcher was removed.

### Links

All 297 PubMed, PMC and DOI links were checked by machine against the paper the text names. Three opened unrelated papers and are fixed (word gap, synapse growth, ADHD criteria). No cited paper is retracted, except the folinic acid trial, which the guide cites as retracted. Links to websites (WHO, AAP, government pages, news) were not re-opened.

### In the guide, but seen only in search extracts

- **34:** health-ministry age limits for cough syrups; the "ORS" naming rule; US warning on baby loungers; Section 199A penalties for under-age driving; SAMPADA anaemia figure; India's birth doses; pausing iron syrup in illness, and the thalassaemia caution.
- **03:** which formula recalls were in the news; loungers. **23:** "start lessons after the first birthday". **35:** FDA warning on head-shaping pillows.
- **25:** details of the FDA panel on antidepressants; when to stop GLP-1 medicines; India's two diabetes tests.
- **31:** that the anganwadi worker trial was in Tamil Nadu. The paper's summary says only "India's ICDS programme".
- **36:** WHO and AAP positions; the disability rules of November 2026; the CBSE window; stem-cell registration; that the FDA's 2025 weight-loss warning is about long-acting stimulants.
- **37:** the 2-hour removal rule; calling 1930 when money was paid; NCMEC's 2025 count; money-game law dates; the NCPCR draft; the Character.AI sale; AI-toy tests and the California and New York laws; nicotine-pouch order; the 2024 student-suicide figure.
- **14:** the CBSE rule on missing three or more papers in February.

### Held back until the source can be opened

These were found but not added: 2026 creche rules; Karnataka's Class 1 entry age; RBSK's move from 32 to 38 conditions; iron drops for low-birth-weight babies; CBSE third-language rules; police-check fee; Tele-MANAS language count; how far 1098 has moved to 112; U-WIN and private-clinic doses; Palna numbers; SAMPADA B12 figures; rules on sugar in packaged baby food; the Supreme Court order on pads and toilets in schools; Karnataka's draft coaching rules; India's under-18 road-death counts; new embryo-score claims and the rulings on them; Australia's official six-month report on its age limit.

### Looked at and not used

| | Item | Why |
|---|------|-----|
| ➖ | "195 studies" and "16 of 19 outcomes" for the punishment review | The paper's abstract says 189 studies and gives no such count |
| ➖ | Cannabis hazard ratios 2.19 and 2.01 | From the simpler model. The guide uses 1.92 and 1.73, which allow for earlier mental illness |
| ➖ | "20 minutes of recess a day" as an AAP rule | Not in the policy's abstract |
| ➖ | "All cough syrups now need a prescription" | News and legal sources disagree |
| ➖ | IQ gain fading by age 7 in Cuttack | Seen only in a search extract. The Bangladesh follow-up, which was opened, makes the same point |
| ➖ | Anti-choking suction devices | Only a second option after back blows and thrusts fail, and seen only in an extract. Adding it could distract from the first step |
| ➖ | US court ruling on weighted sleep sacks | The only source was a press release from one side. The advice has not changed |
| ➖ | A 2026 choline trial (206 women) | About a third of the women were lost to follow-up |
| ➖ | Blood lead results from Tamil Nadu (39%) | Could not find how many children were tested |
| ➖ | PFAS and flame retardants | Mixed results and no 2026 meta-analysis |

### Still open

- **Re-check by date:** NCPCR comments close 20 January 2027; India's parental-consent rule starts about May 2027; the US vaccine schedule is in court.
- *(Closed 2026-12-25.)* The dashboard loaded its styling from a Google development address. It now uses [assets/dashboard.css](assets/dashboard.css), kept in this repository, and loads nothing from other sites. After you add or change class names in `index.html`, rebuild that file with the command written in the page's head.
- The Phase 10 list of lower-priority readability suggestions, and the missing recurring sections in Modules 21–24.

---

## Notes for whoever picks this up

- **Don't delete a rejected red-team finding.** Mark it ➖ with the reason. A finding someone considered and dismissed is more useful to the next reviewer than a missing row.
- **Module 04 is the quality bar.** When writing or expanding any age module, open it first: scripted dialogue, worked examples, "say this" blocks, real inline links, an evidence-strength table.
- **Safety content is not negotiable down for length.** If a module gets trimmed, the safety sections stay.
- **Where the evidence is weak, say so.** The B-series corrections deliberately kept the caveats visible rather than quietly deleting the claims. That honesty is a feature of this guide now, and it should survive future edits.
