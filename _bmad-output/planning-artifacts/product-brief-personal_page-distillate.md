---
title: "Product Brief Distillate: personal_page"
type: llm-distillate
source: "product-brief-personal_page.md"
created: "2026-05-12"
purpose: "Token-efficient context for downstream PRD creation — all overflow detail not in the executive brief"
---

# Product Brief Distillate: personal_page

## Full Profile — Academic

- PhD in AI (fields: Description Logics, Knowledge Graphs, Semantic Web, Fuzzy Knowledge Representation and Reasoning)
- 6 years post-doctoral research
- 2 years applied research in industry (prior to startup/industry roles)
- 70+ papers in top AI and Semantic Web conferences
- AAAI best paper award (single win — treat as highest-signal academic credential)
- Best paper nominees: ESWC 2020 research track; ISWC 2018 In-Use track; ISWC 2010 research track ×2
- 4-year Marie Curie Individual Fellowship (EU competitive grant — significant prestige signal)
- Video lectures of academic talks exist and should be linked
- Google Scholar profile exists and should be linked

## Full Profile — Industry

- Role 1: Knowledge Engineer at a London medical startup — 1 year 9 months; designed the medical knowledge graph, built construction pipelines, built text-understanding services on top of the KG
- Role 2: Huawei — 7 years; engineering focus; projects across text understanding, KG construction, question answering
- Role 3: Nearform — current; Knowledge Graph engineer
- 7 patents submitted, 4 granted (patents are operator credentials, not just research — "research that shipped")
- LinkedIn profile exists and should be linked

## Full Profile — Sports

- Swimming (breaststroke): prodigy, ages ~8–10; local competitions; gold + silver medals; stopped at age 10 to focus on tennis
- Tennis: focused from age 10; Greek youth national team member consistently from ages 11–17; European tournaments (team + individual); won Greek National Cup under-12 in 1993; stopped competitive play when entering university for PhD
- Bouldering: current; started after competitive sports pause; currently competing in local competitions; 2nd place in age category 40–50 (recent)
- ITF page exists (old, tennis only) — link out
- Instagram: bouldering videos — link out
- TikTok: bouldering videos — link out

## Narrative Spine (decided)

- Thesis sentence (working draft, editable): *"The same habits that put him on the Greek national tennis team at 11 put him in a Marie Curie fellowship and on a bouldering podium at 40+"*
- This is the ONE claim the landing page makes — all three facets are evidence for it
- No values list on the page; values surface through concrete episodes (paper, patent, podium)
- Negative constraint for landing essay: no "passionate about," "journey," "lifelong learner," "my why," or content-strategist vocabulary
- Positive constraint: one concrete anecdote carries more weight than three abstract values words

## Flagship Artifacts per Facet (decided)

- Academia: AAAI best paper
- Industry: the London medical knowledge graph (the startup project — first role)
- Sports: the current age-category bouldering podium (NOT the 1993 U12 cup)
- Supporting timeline on Sports page: 1993 Greek U12 cup + Greek national team years (11–17) + swimming chapter → earlier chapters of the same arc

## Editorial Decisions Made

- Equal presence, proportional depth (not forced identical structure): all three facets are first-class and none is hidden, but each page is sized to the honest material available — Academia/Industry will naturally be denser than Sports
- Register shift by section: conversational on landing / About pages; more formal on publications and patents pages
- No abstract values list on the page anywhere — evidence carries the thesis
- Sports flagship must be current (bouldering podium), not nostalgic (1993 tennis)
- Bouldering treated matter-of-fact (date, result, photo) — do NOT write copy that argues or defends its relevance; let the date do the work

## Rejected Ideas (do not re-propose)

| Rejected | Rationale |
|---|---|
| Values list ("discipline, resilience, effort, personal growth, depth") | Generic LinkedIn-flavored; indistinguishable from any high-achiever bio; replaced by single thesis sentence |
| Identical card sizes / equal structure across all facets | "Editorial cosplay" — Sports has less material; forcing equal visual depth pads Sports or thins Academia; replaced by equal presence + proportional depth |
| 1993 Greek U12 cup as Sports flagship | 33-year-old result contradicts the "bouldering is current" differentiator; moved to supporting timeline |
| "Through-line," "values-anchored," "narrative thread" | Content-strategist vocabulary; sounds performative; removed throughout |
| "The bar for v1 is intentionally modest" | Meta-talk about the brief's own restraint; cut |
| "Values are the spine, not a forced origin story" | Defensive disclaimer; defending against a failure mode by naming it is itself the tell; cut |

## Open / Unresolved Questions (carry into PRD)

- **AAAI best paper on landing page:** Opportunity reviewer flagged it as a once-in-many-careers signal worth a single sentence on the landing itself, not just inside Academia. Currently deferred to Academia page only. PRD should decide: one mention on landing yes/no?
- **Portrait:** Needs a real recent photograph — a candid from a competition or working environment. LinkedIn headshot explicitly disqualified. Not yet sourced; blocks launch gate.
- **Two named readers for voice test:** Not yet identified. Needed before "done."
- **Exact thesis sentence wording:** Current version is a working draft. Editable at content phase.
- **Optional v1 adds (not committed, not ruled out):**
  - A longitudinal timeline visual on landing (1993 tennis cup → AAAI → Marie Curie → patents → current bouldering) — high signal/effort ratio
  - A short "what conversations I'm open to" framing on contact page (research collabs / KG industry / climbing meetups) — raises quality of inbound
  - An empty "writing" slot reserved in the nav (defers commitment but prevents future nav churn)

## Technical Constraints

- Hosting: GitHub Pages (free tier; default subdomain; custom domain deferred post-v1)
- Contact form: GH Pages is static — requires third-party endpoint (Formspree or equivalent); this is a v1 dependency
- Static-site generator (TBD in architecture): criteria are markdown-first authoring, sub-100ms builds, minimal JS by default, deployable to GH Pages without exotic toolchain; candidates: Astro, Hugo, Eleventy
- No CMS — content lives in the repo, shipped via commits
- No analytics beyond what GH Pages natively provides in v1
- No Greek translation in v1 (English only)

## Scope Signals

**In for v1:** landing page, three facet pages (Academia / Industry / Sports), one flagship per facet, outbound links (Scholar, LinkedIn, ITF, Instagram, TikTok, video lectures), contact form, English, GH Pages, static SSG

**Out for v1 (decided):** blog/writing feed, multilingual content, CMS, custom domain, analytics, additional life facets (family, hobbies, travel, music)

**Update cadence:** Major events only (new best paper, granted patent, notable competition result) + quarterly "is this still true?" pass to retire stale content

**Launch gate (definition of done):**
1. Portrait selected and uploaded
2. Landing essay drafted and reviewed by two named readers
3. All three facet pages populated: flagship + supporting depth
4. Contact form wired and tested end-to-end
5. 60-second stranger test passed (one person, informal)

## Audience Nuance

- Primary: someone who already has a reason to look Georgios up and wants the fuller picture (peer, recruiter, former teammate, hiring manager who half-knows him from a paper/patent)
- Secondary: organic discoverers via paper/patent/search who decide to reach out
- No funnel target; site optimizes for accurate self-representation, not metrics
- Warm but un-targeted audiences surfaced in research (not committed): Greek diaspora / Greek tech-research community; KG / Semantic Web community as collaboration surface; masters-athlete bouldering community
- Speaking invitations / podcast bookings flagged as natural downstream effect of the multi-domain profile (not engineered for, but a "available for talks on KG in healthcare / resilience in research careers" line would cost nothing)

## Research Findings (biography-site patterns)

**Patterns to follow:**
- Above-the-fold identity hook: portrait + one-sentence positioning that names ALL facets up front
- One signature artifact per facet elevated above long lists — keeps the story legible
- Selective depth via outbound links (lean and high-signal; Scholar / LinkedIn do the long-list work)
- Persistent contact/social rail accessible from every page
- Consistent voice and typography across facets — through-line felt before it is read

**Anti-patterns to avoid:**
- Hero section as humble-brag wall of awards/logos — performative, says nothing about the person
- Duplicating LinkedIn/CV verbatim — site has no reason to exist
- Burying one facet under "Hobbies" — breaks equal-presence premise
- Forcing unifying narrative via declaration ("I've always been about X") — audiences detect retrofitted narratives
- Heavy JS animations, hover-only menus, video backgrounds — hurt mobile and performance
- Writing copy that argues or defends the bouldering chapter's relevance — the date on a result does the work

**Exemplars noted during research (illustrative, not prescriptive):**
- Patrick Manser — short welcoming video establishes mission in first 10 seconds
- Meg Mindlin — multidisciplinary template (science + art) as parallel domains in one coherent self
- Hira Javed — color-coded multi-domain CV framing for a non-linear trajectory

## Key Failure Modes (guard against)

- Site reads as a personal monument / self-serious vanity page — especially risky given the credential density
- "Isn't this just a fancy LinkedIn?" — answer must live in the writing voice, not be claimed in copy
- Five abstract values words on the page — already decided against; do not reintroduce
- Bouldering copy that argues its own relevance (matter-of-fact treatment only)
- Sports page reading as a former-athlete archive — current chapter (bouldering) must be visually prominent
- Equal-depth padding — do not force Sports page to match Academia page length; size to honest material
