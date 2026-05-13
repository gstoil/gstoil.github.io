---
stepsCompleted: ["step-01-validate-prerequisites", "step-02-design-epics", "step-03-create-stories", "step-04-final-validation"]
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/architecture.md"
---

# personal_page - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for personal_page, decomposing the requirements from the PRD and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: Visitor can view a portrait photograph of Georgios on the landing page
FR2: Visitor can read a one-line positioning statement naming all three facets (Academia, Industry, Sports)
FR3: Visitor can read a ~150-word self-description in Georgios's voice that embodies the site thesis
FR4: Visitor can navigate to each of the three facet pages from the landing page
FR5: Visitor can access the contact form from the landing page
FR6: Visitor can access all persistent social/outbound links (LinkedIn, Scholar, Instagram, TikTok) from the landing page
FR7: Visitor can view the AAAI best paper as the flagship artifact (title, venue, year, brief description, link)
FR8: Visitor can read supporting academic depth (70+ papers summary, best paper nominations, Marie Curie fellowship)
FR9: Visitor can follow an outbound link to the Google Scholar profile
FR10: Visitor can follow outbound links to video lectures of academic talks
FR11: Visitor can view the London medical knowledge graph project as the flagship artifact (company, role, what was built, impact)
FR12: Visitor can read supporting industry depth (Huawei tenure, Nearform current role, patents summary)
FR13: Visitor can see patent credentials surfaced (7 submitted, 4 granted)
FR14: Visitor can follow an outbound link to the LinkedIn profile
FR15: Visitor can view the current bouldering podium result as the flagship artifact (result, age category, date)
FR16: Visitor can read the full sports arc as a supporting timeline (swimming chapter → Greek national tennis team ages 11–17 → Greek U12 cup 1993 → bouldering now)
FR17: Visitor can follow an outbound link to the ITF tennis profile page
FR18: Visitor can follow outbound links to Instagram and TikTok (bouldering videos)
FR19: Visitor can navigate between all four pages (landing + three facet pages) from any page
FR20: Visitor can access the persistent social/outbound rail (LinkedIn, Scholar, Instagram, TikTok) from every page
FR21: Visitor can navigate directly to any facet page without passing through the landing page first
FR22: Visitor can submit a contact message via a form (name, email, message fields minimum)
FR23: Visitor receives confirmation that the message was sent successfully
FR24: Georgios receives submitted contact messages at a configured email address
FR25: Georgios can update any page content by editing a markdown file and pushing to the repository
FR26: The site rebuilds and deploys automatically on push with no manual intervention
FR27: Georgios can update a single facet's flagship artifact without modifying other pages
FR28: Georgios can add or retire content items (papers, patents, competition results) independently

### NonFunctional Requirements

NFR1: All pages load in under 2 seconds on a standard mobile connection (3G equivalent)
NFR2: Portrait image optimised — compressed, modern format (WebP with fallback); largest single asset
NFR3: Zero blocking JavaScript on page load; any JS (e.g. contact form) is non-critical and deferred
NFR4: Static generation — no server-side render latency; build artefacts served from GH Pages CDN edge
NFR5: WCAG 2.1 AA compliance across all four pages
NFR6: All images carry descriptive `alt` text (non-empty)
NFR7: Contact form is keyboard-navigable and screen-reader accessible (labels, error states announced)
NFR8: Sufficient colour contrast for body text and headings (minimum 4.5:1 ratio)
NFR9: Semantic HTML throughout (`<nav>`, `<main>`, `<article>`, `<header>`, `<footer>`)
NFR10: Contact form submits to Formspree (or equivalent) — no server-side code required
NFR11: Form endpoint supports email delivery to a configured address and returns success/failure response
NFR12: All outbound links open in a new tab (`target="_blank"`, `rel="noopener noreferrer"`) and verified working at launch
NFR13: Content and presentation are separated — editing markdown requires no changes to templates or styles
NFR14: Build completes in under 60 seconds (sub-100ms SSG target)
NFR15: No runtime dependencies — deployed site is pure HTML/CSS/minimal JS; no third-party JS required except form endpoint

### Additional Requirements

- **Starter**: Astro v5 initialized via `npm create astro@latest` (Empty template → TypeScript → install deps → git init); this is the first implementation story
- GH Pages base path must be confirmed before deployment story: user-page repo (`*.github.io`) = no `base`; project repo = `base: '/repo-name/'`
- Sports page `config.ts` schema requires an additional `timeline` field: `z.array(z.object({ period: z.string(), event: z.string() })).optional()`
- Self-hosted variable font (Inter or equivalent) committed to `src/assets/fonts/` — no Google Fonts requests
- All outbound links must use `target="_blank" rel="noopener noreferrer"` — no exceptions
- Contact form states: `idle` | `submitting` | `success` | `error` — managed with minimal vanilla JS in an Astro `<script>` island; no external state library
- `PUBLIC_FORMSPREE_ENDPOINT` stored as a GitHub Actions secret, injected at build time via `import.meta.env`
- No additional `src/` subdirectories beyond the canonical structure without an explicit architectural decision
- All images must use `astro:assets` `<Image />` — no raw `<img src="...">` tags
- `global.css` contains only CSS reset + design tokens (`--color-*`, `--font-*`, `--space-*`); no component-specific styles
- Component-specific styles live in `<style>` blocks within `.astro` files (Astro-scoped)
- Landing page copy lives directly in `src/pages/index.astro` (too short for a collection)
- `FlagshipCard.astro` must be used for all three facet flagship sections — no inline markup
- `BaseLayout.astro` must be used as the layout for all four pages — never duplicate `<head>` or nav

### UX Design Requirements

_No UX Design document exists for this project. UX requirements are captured within PRD user journeys and architecture accessibility constraints (NFR5–NFR9)._

### FR Coverage Map

```
FR1:  Epic 2 — Landing page portrait
FR2:  Epic 2 — Landing page positioning statement
FR3:  Epic 2 — Landing page ~150-word thesis description
FR4:  Epic 2 — Landing page navigation to facets
FR5:  Epic 2 — Landing page contact form access
FR6:  Epic 2 — Landing page social rail access
FR7:  Epic 2 — Academia flagship (AAAI best paper)
FR8:  Epic 2 — Academia supporting depth
FR9:  Epic 2 — Academia Scholar outbound link
FR10: Epic 2 — Academia video lecture links
FR11: Epic 2 — Industry flagship (medical KG)
FR12: Epic 2 — Industry supporting depth (Huawei/Nearform)
FR13: Epic 2 — Industry patent credentials
FR14: Epic 2 — Industry LinkedIn link
FR15: Epic 2 — Sports flagship (bouldering podium)
FR16: Epic 2 — Sports timeline (full arc)
FR17: Epic 2 — Sports ITF link
FR18: Epic 2 — Sports Instagram/TikTok links
FR19: Epic 2 — Global navigation (Nav on all 4 pages via BaseLayout)
FR20: Epic 2 — Persistent social rail (SocialRail on all pages via BaseLayout)
FR21: Epic 2 — Direct facet page navigation (file-based routing)
FR22: Epic 3 — Contact form submission
FR23: Epic 3 — Contact success confirmation
FR24: Epic 3 — Email delivery to Georgios
FR25: Epic 1 — Markdown content authoring (Content Collections)
FR26: Epic 1 — Auto-deploy on push (deploy.yml)
FR27: Epic 1 — Per-facet markdown updates (independent files)
FR28: Epic 1 — Independent artifact add/retire (collection entries)
```

## Epic List

### Epic 1: Live Site Foundation
A correctly-structured Astro v5 project is initialized and deployed to GitHub Pages with a proven build pipeline, consistent navigation shell, social rail, and design tokens on every page. The site skeleton is live before any content is authored.
**FRs covered:** FR25, FR26, FR27, FR28
**NFRs addressed:** NFR4, NFR13, NFR14, NFR15

### Epic 2: Complete Visitor Profile Experience
Any visitor — peer, recruiter, or former teammate — can explore Georgios's full multi-domain identity across all four pages: landing thesis with portrait, and three facet pages each with a flagship artifact, supporting depth, and verified outbound links.
**FRs covered:** FR1–FR21
**NFRs addressed:** NFR1–NFR3, NFR5–NFR9, NFR12

### Epic 3: Contact & Launch Readiness
Visitors can send Georgios a message and receive confirmation; the site passes all five launch gates (portrait live, voice test, facets populated, contact form tested end-to-end, 60-second stranger test).
**FRs covered:** FR22–FR24
**NFRs addressed:** NFR5–NFR11

---

## Epic 1: Live Site Foundation

A correctly-structured Astro v5 project is initialized and deployed to GitHub Pages with a proven build pipeline, consistent navigation shell, social rail, and design tokens on every page. The site skeleton is live before any content is authored.

### Story 1.1: Initialize Astro v5 Project with GH Pages Deployment Pipeline

As Georgios (the site author),
I want the Astro v5 project initialized with a working GitHub Pages deployment pipeline,
So that every `git push` to `main` automatically publishes the site without manual steps.

**Acceptance Criteria:**

**Given** an empty repository, **When** `npm create astro@latest` is run with Empty template + TypeScript + install deps + git init, **Then** the resulting project structure matches the canonical layout (`src/assets/`, `src/components/`, `src/content/`, `src/layouts/`, `src/pages/`, `src/styles/`, `public/`)

**Given** the GH Pages repository name is confirmed (user-page vs. project repo), **When** `astro.config.mjs` is written, **Then** `site` is set to the GH Pages URL and `base` is set correctly (empty for `*.github.io` repo, `/repo-name/` for project repo)

**Given** `.github/workflows/deploy.yml` exists using `withastro/action`, **When** code is pushed to `main`, **Then** `astro build` runs, `dist/` output is deployed to the `gh-pages` branch, and the site is accessible at the GH Pages URL with no build errors

**Given** `.env.example` is committed to the repository, **When** a developer clones the repo, **Then** the file documents `PUBLIC_FORMSPREE_ENDPOINT` so the required env var is discoverable

**Given** `astro build` completes locally, **When** build time is measured, **Then** it completes in under 60 seconds

---

### Story 1.2: BaseLayout, Design Tokens, Navigation & Social Rail

As a visitor,
I want consistent navigation and social links available on every page,
So that I can move between facet pages and reach Georgios's external profiles from anywhere on the site.

**Acceptance Criteria:**

**Given** `src/styles/global.css` is the sole global stylesheet, **When** the file is inspected, **Then** it contains only a CSS reset and design tokens (`--color-*`, `--font-*`, `--space-*`) — no component-specific styles

**Given** the Inter variable font file committed to `src/assets/fonts/inter-variable.woff2`, **When** any page loads in the browser, **Then** no external font requests are made (no Google Fonts or CDN calls)

**Given** `BaseLayout.astro` imports `global.css` and renders `Nav`, `SocialRail`, and `<slot />`, **When** used as the layout for all four placeholder page stubs, **Then** `<head>`, nav markup, and social rail markup are defined in exactly one place — not duplicated across page templates

**Given** `Nav.astro` renders links to all four pages (Landing, Academia, Industry, Sports), **When** a visitor clicks any nav link from any page, **Then** they are taken to the correct page URL

**Given** `SocialRail.astro` renders LinkedIn, Scholar, Instagram, and TikTok links, **When** inspected, **Then** every link has `target="_blank"` and `rel="noopener noreferrer"` — no exceptions

**Given** `src/content/config.ts` defines the `facets` collection schema (`flagship: {title, description, link?}`, `outbound: [{label, url}]`, `timeline?: [{period, event}]`), **When** empty facet markdown files are added, **Then** the schema validates at build time with no TypeScript errors

**Given** placeholder `index.astro`, `academia.astro`, `industry.astro`, `sports.astro` exist using `BaseLayout`, **When** the site builds and deploys, **Then** all four URLs resolve without 404 errors and nav is visible on each

---

## Epic 2: Complete Visitor Profile Experience

Any visitor — peer, recruiter, or former teammate — can explore Georgios's full multi-domain identity across all four pages: landing thesis with portrait, and three facet pages each with a flagship artifact, supporting depth, and verified outbound links.

### Story 2.1: Landing Page — Portrait, Thesis & Facet Navigation

As a visitor,
I want to see Georgios's portrait, a clear one-line positioning statement naming all three facets, and his ~150-word thesis self-description on the landing page,
So that I immediately understand who he is and can navigate to any facet.

**Acceptance Criteria:**

**Given** `src/assets/images/portrait.jpg` exists, **When** `index.astro` renders, **Then** the portrait is output via `astro:assets` `<Image />` with `format="webp"`, a fallback, and a non-empty `alt` attribute — no raw `<img src>` tag is used

**Given** the positioning statement in `index.astro`, **When** a visitor loads the landing page, **Then** a single visible line explicitly names all three facets: Academia, Industry, and Sports

**Given** the ~150-word self-description copy inline in `index.astro`, **When** a visitor reads it, **Then** it contains the thesis (that the same habits drove national tennis selection, Marie Curie fellowship, and bouldering podium) and contains no generic filler language ("passionate about", "lifelong learner", or similar)

**Given** `Nav.astro` is rendered via `BaseLayout`, **When** a visitor clicks each facet link on the landing page, **Then** they reach the correct facet page (FR4)

**Given** a link or button to the contact form is present on the landing page (FR5), **When** a visitor clicks it, **Then** they reach the contact form without requiring additional navigation

**Given** `SocialRail.astro` is rendered via `BaseLayout`, **When** a visitor is on the landing page, **Then** LinkedIn, Scholar, Instagram, and TikTok links are all present and functional (FR6)

**Given** the landing page is loaded under Lighthouse 3G throttling, **When** performance is measured, **Then** the page loads in under 2 seconds with no render-blocking resources (NFR1, NFR3)

---

### Story 2.2: FlagshipCard Component + Academia Page

As a visitor,
I want to view the AAAI best paper as the flagship artifact on the Academia page, with supporting academic depth and a link to the Google Scholar profile,
So that I can assess Georgios's research credentials in under 60 seconds.

**Acceptance Criteria:**

**Given** `FlagshipCard.astro` accepts `flagship` props (`title`, `description`, `link?`), **When** `link` is provided, **Then** it renders as `<a href={link} target="_blank" rel="noopener noreferrer">` — no exceptions to the outbound link pattern

**Given** `src/content/facets/academia.md` with `flagship` frontmatter (AAAI best paper: title, venue, year, brief description, link), **When** `academia.astro` reads the collection entry and renders `FlagshipCard`, **Then** the AAAI best paper appears at the top of the page above all supporting content (FR7)

**Given** the body of `academia.md` contains supporting depth prose, **When** the Academia page renders, **Then** the page includes: 70+ papers summary, best paper nominations, and Marie Curie fellowship (FR8)

**Given** the `outbound` frontmatter array includes the Google Scholar URL and video lecture URLs, **When** the Academia page renders, **Then** each link is visible with its label, opens in a new tab, and uses `rel="noopener noreferrer"` (FR9, FR10)

**Given** `academia.astro` uses `BaseLayout`, **When** a visitor loads the Academia page directly via URL (FR21), **Then** the full nav and social rail are present without needing to visit the landing page first

**Given** WCAG 2.1 AA requirements, **When** the Academia page is audited, **Then** the page has exactly one `<h1>`, sections use `<h2>` without skipping levels, all images have non-empty `alt` text, and colour contrast meets 4.5:1 minimum (NFR5–NFR9)

---

### Story 2.3: Industry Page

As a visitor,
I want to view the London medical knowledge graph project as the flagship artifact, with Georgios's full industry depth including patent credentials and a LinkedIn link,
So that I can evaluate his industry experience and decide whether to reach out.

**Acceptance Criteria:**

**Given** `src/content/facets/industry.md` with `flagship` frontmatter (London medical KG: company, role, what was built, impact), **When** `industry.astro` reads the collection entry and renders `FlagshipCard`, **Then** the medical KG project appears at the top of the page (FR11)

**Given** the body of `industry.md` contains supporting depth prose, **When** the Industry page renders, **Then** the page includes: Huawei 7-year tenure, Nearform current role, and a patents summary showing 7 submitted and 4 granted (FR12, FR13)

**Given** the `outbound` frontmatter includes the LinkedIn URL, **When** the Industry page renders, **Then** the LinkedIn link is visible, opens in a new tab, and uses `rel="noopener noreferrer"` (FR14)

**Given** `industry.astro` uses `BaseLayout`, **When** a visitor loads the Industry page directly via URL (FR21), **Then** the full nav and social rail are present

**Given** WCAG 2.1 AA requirements, **When** the Industry page is audited, **Then** heading hierarchy, alt text, and colour contrast all pass (NFR5–NFR9)

---

### Story 2.4: Sports Page with Full Timeline

As a visitor,
I want to view Georgios's current bouldering podium result as the flagship artifact and read his full sports arc timeline from swimming through national tennis to current bouldering,
So that I understand the ongoing competitive thread that gives the site's thesis its credibility.

**Acceptance Criteria:**

**Given** `src/content/config.ts` includes `timeline: z.array(z.object({ period: z.string(), event: z.string() })).optional()`, **When** `sports.md` frontmatter includes a `timeline` array, **Then** the Astro build validates the schema with no TypeScript errors

**Given** `src/content/facets/sports.md` with `flagship` frontmatter (result: "2nd place", age category: "40–50", date: current year), **When** `sports.astro` renders `FlagshipCard`, **Then** the bouldering result, age category, and date are all visible at the top of the page, reading as current — not nostalgic (FR15)

**Given** the `timeline` frontmatter array contains all four chapters in order (swimming chapter → Greek national tennis team ages 11–17 → Greek U12 cup 1993 → bouldering now), **When** the Sports page renders, **Then** all four timeline entries appear in chronological order below the flagship (FR16)

**Given** the `outbound` frontmatter includes ITF, Instagram, and TikTok URLs, **When** the Sports page renders, **Then** all three links are visible with correct labels, open in new tabs, and use `rel="noopener noreferrer"` (FR17, FR18)

**Given** `sports.astro` uses `BaseLayout`, **When** a visitor loads the Sports page directly via URL (FR21), **Then** the full nav and social rail are present

**Given** the 60-second stranger test, **When** a visitor sees only the bouldering flagship card (result + age category + date), **Then** the result is legible and its currency is self-evident without requiring the surrounding timeline for context

---

## Epic 3: Contact & Launch Readiness

Visitors can send Georgios a message and receive confirmation; the site passes all five launch gates (portrait live, voice test, facets populated, contact form tested end-to-end, 60-second stranger test).

### Story 3.1: Contact Form with Formspree Integration

As a visitor,
I want to submit a contact message via a form and receive immediate confirmation that my message was sent,
So that I can reach Georgios with minimal friction regardless of whether my purpose is professional or personal.

**Acceptance Criteria:**

**Given** `ContactForm.astro` renders name, email, and message fields, **When** the form is inspected, **Then** every field has an associated `<label>` element (not just a placeholder), and the form is keyboard-navigable in logical tab order with visible focus styles (FR22, NFR7)

**Given** the form is in `idle` state and a visitor submits with all fields filled, **When** the submit button is clicked, **Then** the form transitions to `submitting` state — button is disabled and an inline spinner is shown — while the `fetch` POST is in progress

**Given** `PUBLIC_FORMSPREE_ENDPOINT` is injected at build time via `import.meta.env`, **When** the form submits, **Then** a `fetch` POST is made to the Formspree endpoint with name, email, and message; no raw endpoint URL is hard-coded in the source

**Given** the Formspree endpoint returns a success response, **When** submission completes, **Then** the form is replaced with a confirmation message (no page reload), the visitor sees clear success feedback (FR23), and Georgios receives the message at his configured email address (FR24)

**Given** the Formspree endpoint returns an error, **When** submission fails, **Then** an inline error message appears below the form, the submit button is re-enabled, and no raw Formspree error text or status code is exposed to the visitor

**Given** all form state logic lives in `ContactForm.astro`'s `<script>` island, **When** the component is inspected, **Then** no form markup or state JS exists in any page file, and no external state library is imported

**Given** `ContactForm.astro` is accessible from the landing page (FR5), **When** a visitor reaches it, **Then** no intermediate navigation step is required beyond the landing page itself

---

### Story 3.2: Accessibility Audit, Outbound Link Verification & Launch Gate Clearance

As Georgios (the site author),
I want the site to pass a full accessibility and outbound link audit and clear all five launch gates,
So that I can send the URL to anyone — peer, recruiter, former teammate — without caveat or disclaimer.

**Acceptance Criteria:**

**Given** all four pages, **When** audited with Lighthouse or axe, **Then** zero critical WCAG 2.1 AA violations are reported and every page scores green on accessibility (NFR5)

**Given** all four pages, **When** heading structure is inspected, **Then** each page has exactly one `<h1>`, all sections use `<h2>`, and no heading levels are skipped (NFR9)

**Given** all four pages, **When** colour contrast is checked for body text and headings, **Then** every text element meets the 4.5:1 minimum ratio against its background (NFR8)

**Given** all outbound links across the site (Scholar, LinkedIn, ITF, Instagram, TikTok, video lectures), **When** each is tested, **Then** all resolve without 404 or redirect errors and every `<a>` element has `target="_blank"` and `rel="noopener noreferrer"` (NFR12)

**Given** the contact form, **When** a real test message is submitted end-to-end, **Then** Georgios receives the email at his configured address and the success confirmation state displays correctly (FR24)

**Given** the landing page portrait, **When** loaded under Lighthouse 3G throttling, **Then** the page loads in under 2 seconds (NFR1, NFR2)

**Given** all five launch gates, **When** each is checked: (1) portrait selected and live, (2) landing essay reviewed for voice fidelity, (3) all three facet pages populated with flagship + supporting depth, (4) contact form tested end-to-end, (5) 60-second stranger test passed — **Then** all five gates are cleared and the site is launch-ready
