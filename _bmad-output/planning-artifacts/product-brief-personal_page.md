---
title: "Product Brief: personal_page"
status: "complete"
created: "2026-05-12"
updated: "2026-05-12"
inputs: []
---

# Product Brief: personal_page

## Executive Summary

`personal_page` is a single-author biographical website for Georgios Stoilos — a researcher, knowledge-graph engineer, and lifelong athlete whose career and interests span domains most personal sites flatten into a single resume. The site presents three first-class facets — **Academia**, **Industry**, and **Sports** — bound together by a single claim: *the same habits that put him on the Greek national tennis team at 11 put him in a Marie Curie fellowship and on a bouldering podium at 40+.*

Today, who Georgios is lives scattered across LinkedIn, Google Scholar, an old ITF page, video lectures, Instagram, and TikTok. No single destination conveys him as a whole person. This site is that destination: a place he can comfortably send to anyone — a peer, a recruiter, an old friend, a stranger curious enough to click — and trust they leave with a coherent picture rather than one slice.

V1 ships when the site is good enough to share without caveat. Inbound contact is a bonus, not a target.

## The Problem

Multi-domain professionals are misrepresented by the platforms that index them. LinkedIn captures industry. Scholar captures publications. An ITF page captures one chapter of a sports career. Instagram captures the current chapter. Each surface is partial, and the visitor has to do the assembly themselves — most won't.

For Georgios specifically, the gap is acute. A career with **70+ papers in top AI venues, an AAAI best paper award, a Marie Curie fellowship, 7 patents (4 granted), the Greek U12 tennis cup, six years on the Greek youth national team, and recent age-category podiums in competitive bouldering** is a story that no single existing platform can tell. The status quo — "look me up on LinkedIn and Scholar" — buries the parts that make his trajectory legible and human.

A real failure mode to guard against: the question *"isn't this just a fancy LinkedIn?"* The answer has to live in the writing, not be claimed in the brief.

## The Solution

A focused biographical site with four parts:

1. **Landing page** — portrait, one-line positioning naming all three facets, and a short (~150 word) self-description in Georgios's voice where the facets appear as evidence, not buckets.
   - **Negative constraint:** no "passionate about," "journey," "lifelong learner," "my why," or content-strategist vocabulary.
   - **Positive constraint:** one concrete anecdote does more work than three values words.
2. **Three facet pages** — Academia, Industry, Sports — sharing the same template (flagship at top, supporting depth below, outbound links to canonical sources like Scholar, LinkedIn, and the ITF page rather than re-hosted lists). Page length and density are sized to honest material, not forced into identical shape.
3. **A flagship per facet** as the legible signal: AAAI best paper (Academia), the London medical knowledge graph (Industry), the current age-category bouldering podium (Sports). The 1993 Greek U12 cup and the youth-national-team years sit in the Sports page's supporting timeline beneath — earlier chapters of the same arc, not the headline.
4. **Low-friction contact form** plus a persistent rail to LinkedIn, Scholar, Instagram, and TikTok. *(GH Pages note: a contact form requires a third-party endpoint like Formspree or a static-form service — acknowledged as a v1 dependency.)*

The site reads like Georgios — conversational on the landing and About surfaces, more formal where it should be (publications, patents). It does not duplicate his LinkedIn or CV verbatim; it adds the voice and narrative those surfaces structurally cannot.

## What Makes This Different

- **Equal presence, proportional depth.** All three facets are visible and first-class — Sports is never "Hobbies," Industry never eclipses Academia. But each facet is sized to the honest material available rather than forced into identical shape. The thesis sentence carries the equal-importance signal; the layout reflects what actually exists.
- **A single thesis, not a values list.** The site stakes one claim — that the same habits compound across decades and domains — and lets concrete evidence (a paper, a patent, a podium) carry it. No abstract values vocabulary on the page.
- **Bouldering is current, not nostalgic.** The Sports flagship is a present-day result, not a 1993 trophy. This is what makes the thesis sentence honest — and prevents the Sports page from reading as a former-athlete archive.
- **Selective depth via outbound links** keeps the site lean and high-signal. Scholar, LinkedIn, and the ITF page already do the long-list work; the site exists to add what they cannot — voice, narrative, and proportion.

## Who This Serves

**Primary visitor:** Anyone Georgios sends the link to — a peer in research or industry, a recruiter, an old teammate, a friend, a stranger who encountered him through one of his existing channels. They arrive with partial context and leave with a coherent picture.

**Secondary visitor:** Someone who discovers the site organically (via a paper, a patent, a search) and decides to reach out. Inbound contact is welcomed but not engineered for.

There is no gatekeeping target — no "hiring manager I'm trying to convert," no "follower I'm trying to grow." The site optimizes for accurate self-representation, not funnel metrics.

## Success Criteria

1. **Primary:** Georgios is comfortable sending the URL to anyone — peer, recruiter, stranger — without caveat or apology. ("This is me. Have a look.")
2. **Secondary:** Inbound contact from people who discover the site and want to talk. Any volume above zero is a bonus.
3. **Editorial test:** A *stranger* shown the site for 60 seconds cannot rank the three facets by importance from layout alone. (A friend who already knows Georgios is not a valid tester for this.)
4. **Voice test:** Two named readers (TBD) read the landing essay and confirm it sounds like Georgios — not generic, not LinkedIn-flavored.

Explicitly **not** success criteria: traffic volume, time-on-page, follower growth, SEO ranking.

## Scope

**In scope for v1:**
- Landing page with portrait (TBD source), positioning line, and ~150-word self-description in Georgios's voice
- Three facet pages (Academia, Industry, Sports) sharing the same template, each sized to honest material
- One flagship artifact surfaced per facet
- Outbound links to Scholar, LinkedIn, ITF, Instagram, TikTok, video lectures
- Contact form
- English only
- Hosted on GitHub Pages
- Static-site generator (TBD in architecture)

**Portrait spec:** A recent photograph that conveys "this is the whole person, not the LinkedIn slice." A cropped LinkedIn headshot does not pass. If a real shoot isn't feasible in time, the fallback is named explicitly (e.g., a candid from a competition or working environment).

**Static-site generator selection criteria** (resolved in architecture phase): markdown-first authoring, sub-100ms builds, minimal JS by default, deployable to GH Pages with no exotic toolchain. Candidates: Astro, Hugo, Eleventy.

**Launch gate (definition of "done" for v1):**
- Portrait selected and uploaded
- Landing essay drafted and reviewed by two named readers
- All three facet pages populated with flagship + supporting depth
- Contact form wired and tested end-to-end
- A 60-second stranger-test conducted (one person, informal)

**Out of scope for v1:**
- Additional life facets beyond the three (family, hobbies, travel, music) — defer to later
- A blog or writing feed
- Multilingual content (no Greek translation)
- A CMS or admin interface — content lives in the repo and ships via commits
- Custom domain (can be added later; GitHub Pages default suffices for launch)
- Analytics beyond what GitHub Pages provides

**Update cadence:** Major events only — a new best paper, a granted patent, a notable competition result. Plus a quarterly *"is this still true?"* pass to retire stale content.

## Vision

In 2–3 years, the site becomes the canonical landing place for anyone curious about Georgios — the URL that replaces "look me up on LinkedIn." As the bouldering chapter deepens and new patents and papers land, the site evolves with them, but its premise stays fixed: three facets given equal presence, one thesis about how habits compound across them, a portrait that says "this is the whole person, not the LinkedIn slice."

The longer-term option space — a writing surface, a fourth facet, a Greek-language mirror — stays open but is deliberately deferred. v1 earns the right to grow by being honest, proportional, and shareable from day one.
