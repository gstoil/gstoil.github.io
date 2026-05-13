---
stepsCompleted: ["step-01-init", "step-02-discovery", "step-02b-vision", "step-02c-executive-summary", "step-03-success", "step-04-journeys", "step-06-innovation-skipped", "step-07-project-type", "step-08-scoping", "step-09-functional", "step-10-nonfunctional", "step-11-polish", "step-12-complete"]
releaseMode: single-release
inputDocuments:
  - "_bmad-output/planning-artifacts/product-brief-personal_page.md"
  - "_bmad-output/planning-artifacts/product-brief-personal_page-distillate.md"
briefCount: 2
researchCount: 0
brainstormingCount: 0
projectDocsCount: 0
classification:
  projectType: web_app
  domain: general
  complexity: low
  projectContext: greenfield
workflowType: 'prd'
---

# Product Requirements Document - personal_page

**Author:** Georgios Stoilos
**Date:** 2026-05-12

## Executive Summary

`personal_page` is a static biographical website for Georgios Stoilos — researcher, knowledge-graph engineer, and competitive athlete — built to present a coherent multi-domain identity that no existing platform can assemble. The site's thesis: *the same habits that put him on the Greek national tennis team at 11 put him in a Marie Curie fellowship and on a bouldering podium at 40+.* Every page is evidence for that claim, not a separate self.

The primary visitor is someone with a reason to look Georgios up — a peer, recruiter, former teammate, or hiring manager who already knows one slice of his work and needs the fuller picture. Secondary: organic discoverers via a paper, patent, or search who decide to reach out. The site optimizes for accurate self-representation, not funnel metrics. V1 ships when Georgios is comfortable sending the URL to anyone without caveat.

### What Makes This Special

Three things distinguish this site from a polished LinkedIn or a CV with a theme:

1. **Three first-class facets, four dedicated pages.** Academia, Industry, and Sports each get their own page — not a section, not a card, not a "Hobbies" footnote. The landing page carries the thesis and a short (~150-word) self-description in Georgios's voice. Each facet page surfaces one flagship artifact (AAAI best paper / London medical knowledge graph / current bouldering podium) above supporting depth; outbound links to Scholar, LinkedIn, and ITF handle the long-list work.

2. **One thesis, zero abstract values.** The site makes one claim and lets concrete evidence carry it. No "passionate about," "lifelong learner," or values-as-adjectives copy anywhere on the site. A stranger shown the site for 60 seconds cannot rank the three facets by importance from layout alone.

3. **Bouldering is current, not nostalgic.** The Sports flagship is a present-day result (2nd place, age category 40–50). This is what makes the thesis honest — it's still compounding. The 1993 Greek U12 tennis cup lives in the Sports page's supporting timeline as an earlier chapter, not the headline.

## Project Classification

| Dimension | Value |
|---|---|
| Project Type | Static web app (SSG + GH Pages) |
| Domain | General / Personal biographical |
| Complexity | Low (technical); High (editorial) |
| Project Context | Greenfield |
| Language | English only (v1) |

## Success Criteria

### User Success

- **Primary:** Georgios sends the URL to anyone — peer, recruiter, stranger, former teammate — without caveat or disclaimer. The bar is "this is me, have a look," not "it's a work in progress."
- **Secondary:** Any inbound contact initiated by someone who discovered the site organically (via a paper, patent, or search) counts as a bonus. No volume target; any above zero is a win.
- **Editorial test:** A stranger shown the site for 60 seconds cannot rank the three facets (Academia, Industry, Sports) by importance from layout alone. All three must read as first-class.
- **Voice test:** Two named readers (to be identified before launch) read the landing essay and confirm it sounds like Georgios — not generic, not LinkedIn-flavored.

### Business Success

This is not a product with business metrics in the commercial sense. Success is accurate self-representation, not funnel performance. Explicitly **not** success criteria: traffic volume, time-on-page, follower growth, SEO ranking, conversion rate.

The one soft business signal worth watching: whether the site generates any speaking invitations, research collaboration inquiries, or industry outreach — not engineered for, but a natural downstream effect of a coherent multi-domain profile.

### Technical Success

- Pages load in under 2 seconds on a standard mobile connection (no heavy JS, video backgrounds, or unoptimized assets).
- Site renders correctly on mobile and desktop without layout breakage.
- Contact form submits successfully end-to-end (Formspree or equivalent endpoint wired and tested).
- Deploys cleanly to GitHub Pages with no build errors on push.
- No broken outbound links at launch (Scholar, LinkedIn, ITF, Instagram, TikTok, video lectures).

### Measurable Outcomes — Launch Gate

The site is done when all five gates are cleared:

1. Portrait selected and uploaded (recent photograph; LinkedIn headshot explicitly disqualified)
2. Landing essay drafted and reviewed by two named readers — both confirm voice fidelity
3. All three facet pages populated: flagship artifact + supporting depth per page
4. Contact form wired and tested end-to-end
5. 60-second stranger test passed (one person, informal; confirms editorial test above)

## Product Scope

### MVP — Minimum Viable Product

Four pages, all required for v1:

- **Landing page:** Portrait, one-line positioning naming all three facets, ~150-word self-description in Georgios's voice with the thesis as the through-line
- **Academia page:** AAAI best paper as flagship; supporting depth (70+ papers, best paper nominees, Marie Curie fellowship, Google Scholar link, video lectures)
- **Industry page:** London medical knowledge graph as flagship; supporting depth (Huawei 7 years, Nearform current role, 7 patents / 4 granted, LinkedIn link)
- **Sports page:** Current bouldering podium (2nd place, age category 40–50) as flagship; supporting timeline (swimming chapter → Greek national tennis team ages 11–17 → Greek U12 cup 1993 → bouldering now); ITF page link, Instagram and TikTok links
- **Contact form** with third-party endpoint (Formspree or equivalent); persistent social rail on all pages (LinkedIn, Scholar, Instagram, TikTok)
- **Static site generator** (Astro, Hugo, or Eleventy — decided in architecture phase); hosted on GitHub Pages

### Growth Features (Post-MVP)

- Custom domain (GitHub Pages default subdomain is fine for v1)
- Longitudinal timeline visual on landing page (1993 → AAAI → Marie Curie → patents → current bouldering)
- "Conversations I'm open to" framing on contact page (research collabs / KG in healthcare / climbing meetups)
- Empty "writing" slot reserved in nav to prevent future nav churn
- Greek-language mirror (deferred indefinitely)

### Vision (Future)

- A writing or essays surface (blog-like, but not a blog by default)
- Additional life facets beyond the three (family, travel, music — all deferred post-v1)
- The site becomes the canonical landing URL that replaces "look me up on LinkedIn" — updated on major events (new best paper, granted patent, notable competition result) plus a quarterly "is this still true?" pass

## User Journeys

### Journey 1: The Referred Peer (Primary — Happy Path)

**Elena** is a knowledge-graph researcher at a German university. She received an email introducing Georgios as a potential collaborator on a healthcare ontology project. She's never heard of him. She Googles the name, the site comes up.

*Landing page.* Portrait. One line: researcher, knowledge-graph engineer, competitive athlete. She reads the ~150-word description — concrete, no filler. The AAAI mention catches her eye. She didn't expect the bouldering. She doesn't dismiss it; the date on the result does its job.

*She clicks Academia.* AAAI best paper at the top. Marie Curie fellowship. The Scholar link takes her to 70+ papers — she recognizes several venues. She's satisfied. This is a serious researcher.

*She clicks Industry.* Medical knowledge graph in London — directly relevant to the collaboration project. Patents (4 granted). She now understands the applied side.

*She comes back to the contact form.* Sends a short message about the collaboration. She leaves with a coherent picture she didn't have to assemble herself.

**Requirements revealed:** Landing page with clear thesis + all-facets positioning; facet pages each independently compelling; Scholar/LinkedIn outbound links that confirm without requiring the site to duplicate them; contact form that actually works.

---

### Journey 2: The Recruiter (Primary — Alternative Goal)

**James** is a senior tech recruiter at a London healthtech scaleup. He found Georgios's name on a granted patent related to medical knowledge graphs. He's building a shortlist for a Head of Knowledge Engineering role. He searches the name.

*Landing page.* He scans fast — portrait, three facets named. Industry is what he's here for. He clicks straight to Industry.

*Industry page.* London medical startup — directly on brief. Seven patents, four granted. Huawei seven years. Current role at Nearform. He clicks the LinkedIn link, verifies employment history, comes back.

*He glances at Academia.* Marie Curie fellowship, AAAI best paper — signals depth, not just execution. He notes the Google Scholar link but doesn't follow it.

*He sees Sports in the nav.* Clicks out of curiosity. Bouldering podium, current, age 40–50. 1993 tennis national team. He doesn't need to understand it — the date says "this person is still competing." He moves on.

*Contact form.* Reaches out about the role.

**Requirements revealed:** Each facet page independently navigable without reading landing first; Industry page leads with the most operator-relevant credential (medical KG / patents); Sports page must not require explanation — result + date does the work; outbound links to LinkedIn open reliably.

---

### Journey 3: The Former Teammate (Secondary — Emotional Arc)

**Nikos** played tennis with Georgios on the Greek youth national team in the 1990s. He sees a bouldering video on Instagram, tagged by someone he follows. He recognizes the name in the caption and clicks through to the profile. Bio has a link to the site.

*Landing page.* He reads slowly. The thesis sentence lands differently for him — he was *there* for the tennis chapter. He reads the self-description. It sounds like Georgios.

*He goes to Sports.* 1993 Greek U12 cup. National team ages 11–17. He scrolls through the timeline and sees his own years reflected back. Then bouldering, current, 40+. He's moved.

*He goes to Academia out of curiosity.* He had no idea. Seventy papers. AAAI best paper. Marie Curie fellowship. He sits with this for a moment.

*He uses the contact form.* Writes a personal message — not a professional inquiry, just reconnecting.

**Requirements revealed:** Sports page timeline must honor the full arc (swimming → tennis national team → bouldering), not just the current chapter; landing essay must sound like a person, not a brand; contact form must be low-friction enough for personal messages, not just business inquiries.

---

### Journey 4: Georgios — Content Update (Author)

**The trigger:** A new paper is accepted at ISWC. Or a patent is granted. Or Georgios places in a local bouldering competition.

*The update:* He opens the repo. Edits the relevant markdown file — one facet page, a few lines. Commits. Pushes. GitHub Pages rebuilds in under a minute. Done.

*The quarterly pass:* He opens each page and reads it as a stranger would. Is the bouldering result still current, or has a newer one superseded it? Is the patent count right? Has a role changed? He retires stale content, updates numbers, commits.

**Requirements revealed:** Markdown-first content authoring; no CMS or admin interface; fast builds; content structured so individual artifacts can be updated in isolation; GH Pages deploy pipeline reliable with no manual steps beyond `git push`.

---

### Journey Requirements Summary

| Capability | Journeys That Require It |
|---|---|
| Landing page with thesis + all-facets positioning | 1, 2, 3 |
| Three separate, independently navigable facet pages | 1, 2, 3 |
| Outbound links (Scholar, LinkedIn, ITF, Instagram, TikTok) | 1, 2, 3 |
| Contact form (functional, low-friction) | 1, 2, 3 |
| Sports page timeline (full arc, not just current chapter) | 3 |
| Landing essay in Georgios's voice (not generic) | 3 |
| Markdown-first authoring, fast GH Pages build | 4 |
| Modular content structure (update one artifact without full rewrite) | 4 |

## Technical Architecture

Decisions constrained by the GH Pages + static SSG deployment target. Quality targets (performance, accessibility) are in Non-Functional Requirements.

### Architecture

- **Rendering:** Multi-page application (MPA) — four discrete pages, each independently navigable with no client-side routing dependency
- **Site generator:** TBD in architecture phase (Astro, Hugo, or Eleventy); criteria: markdown-first authoring, sub-100ms builds, minimal JS by default, deployable to GH Pages without exotic toolchain
- **Hosting:** GitHub Pages (free tier, default subdomain); custom domain deferred post-v1
- **Build pipeline:** Git push → GH Pages CI → deploy; no manual steps, no external CI required

### Browser Support

Modern evergreen browsers: Chrome, Firefox, Safari, Edge. No Internet Explorer support required.

### Responsive Design

Mobile-first CSS approach — audience mix skews recruiters on mobile, researchers on desktop. Site must render correctly at all common viewport sizes without layout breakage.

### SEO

Basic implementation — clean URLs, descriptive `<title>` and `<meta description>` per page, semantic HTML. SEO is not a primary goal; organic discoverability is a secondary benefit, not an engineered outcome.

## Functional Requirements

### Landing Page

- **FR1:** Visitor can view a portrait photograph of Georgios on the landing page
- **FR2:** Visitor can read a one-line positioning statement naming all three facets (Academia, Industry, Sports)
- **FR3:** Visitor can read a ~150-word self-description in Georgios's voice that embodies the site thesis
- **FR4:** Visitor can navigate to each of the three facet pages from the landing page
- **FR5:** Visitor can access the contact form from the landing page
- **FR6:** Visitor can access all persistent social/outbound links (LinkedIn, Scholar, Instagram, TikTok) from the landing page

### Academia Facet Page

- **FR7:** Visitor can view the AAAI best paper as the flagship artifact (title, venue, year, brief description, link)
- **FR8:** Visitor can read supporting academic depth (70+ papers summary, best paper nominations, Marie Curie fellowship)
- **FR9:** Visitor can follow an outbound link to the Google Scholar profile
- **FR10:** Visitor can follow outbound links to video lectures of academic talks

### Industry Facet Page

- **FR11:** Visitor can view the London medical knowledge graph project as the flagship artifact (company, role, what was built, impact)
- **FR12:** Visitor can read supporting industry depth (Huawei tenure, Nearform current role, patents summary)
- **FR13:** Visitor can see patent credentials surfaced (7 submitted, 4 granted)
- **FR14:** Visitor can follow an outbound link to the LinkedIn profile

### Sports Facet Page

- **FR15:** Visitor can view the current bouldering podium result as the flagship artifact (result, age category, date)
- **FR16:** Visitor can read the full sports arc as a supporting timeline (swimming chapter → Greek national tennis team ages 11–17 → Greek U12 cup 1993 → bouldering now)
- **FR17:** Visitor can follow an outbound link to the ITF tennis profile page
- **FR18:** Visitor can follow outbound links to Instagram and TikTok (bouldering videos)

### Navigation & Persistent Elements

- **FR19:** Visitor can navigate between all four pages (landing + three facet pages) from any page
- **FR20:** Visitor can access the persistent social/outbound rail (LinkedIn, Scholar, Instagram, TikTok) from every page
- **FR21:** Visitor can navigate directly to any facet page without passing through the landing page first

### Contact

- **FR22:** Visitor can submit a contact message via a form (name, email, message fields minimum)
- **FR23:** Visitor receives confirmation that the message was sent successfully
- **FR24:** Georgios receives submitted contact messages at a configured email address

### Content Authoring

- **FR25:** Georgios can update any page content by editing a markdown file and pushing to the repository
- **FR26:** The site rebuilds and deploys automatically on push with no manual intervention
- **FR27:** Georgios can update a single facet's flagship artifact without modifying other pages
- **FR28:** Georgios can add or retire content items (papers, patents, competition results) independently

## Non-Functional Requirements

### Performance

- All pages load in under 2 seconds on a standard mobile connection (3G equivalent)
- Portrait image optimised (compressed, modern format such as WebP with fallback) — largest single asset on the site
- Zero blocking JavaScript on page load; any JS (e.g. contact form enhancement) is non-critical and deferred
- Static generation means no server-side render latency; build artefacts served directly from CDN edge (GH Pages)

### Accessibility

- WCAG 2.1 AA compliance target across all four pages
- Portrait and any other images carry descriptive `alt` text
- Contact form is keyboard-navigable and screen-reader accessible (labels, error states announced)
- Sufficient colour contrast for body text and headings (minimum 4.5:1 ratio)
- Semantic HTML throughout (`<nav>`, `<main>`, `<article>`, `<header>`, `<footer>`)

### Integration

- Contact form submits to a third-party static form endpoint (Formspree or equivalent); no server-side code required
- Form endpoint must support email delivery to a configured address and return a success/failure response the frontend can display
- All outbound links (Scholar, LinkedIn, ITF, Instagram, TikTok, video lectures) open in a new tab and are verified working at launch

### Maintainability

- Content and presentation are separated — Georgios can update any page by editing a markdown file without touching templates or styles
- Build completes in under 60 seconds on a standard machine (sub-100ms target for the SSG itself)
- No runtime dependencies — the deployed site is pure HTML/CSS/minimal JS; nothing breaks if a third-party JS library goes offline (except the form endpoint)
