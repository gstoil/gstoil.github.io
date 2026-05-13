---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
lastStep: 8
status: 'complete'
completedAt: '2026-05-13'
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/product-brief-personal_page.md"
  - "_bmad-output/planning-artifacts/product-brief-personal_page-distillate.md"
workflowType: 'architecture'
project_name: 'personal_page'
user_name: 'Georgios Stoilos'
date: '2026-05-13'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:** 28 FRs across 6 areas — Landing page, Academia, Industry, Sports, Navigation, Contact, Content Authoring. All visitor-facing FRs are read-only display; no authenticated interactions, no real-time data, no user-generated content. Contact form (FR22–FR24) is the only stateful operation, handled entirely by a third-party endpoint. Author FRs (FR25–FR28) are satisfied by the git + GH Pages pipeline, not by runtime application code.

**Non-Functional Requirements:**

- Performance: <2s page load on 3G → enforced by static generation; zero runtime server latency; portrait image is the primary optimisation target
- Accessibility: WCAG 2.1 AA across all pages → semantic HTML, alt text, keyboard-navigable form, minimum 4.5:1 contrast
- Integration: single third-party dependency (Formspree or equivalent) for contact form; all other outbound links are static `<a>` elements
- Maintainability: <60s build, markdown-first content model, no runtime dependencies beyond the form endpoint

**Scale & Complexity:**

- Primary domain: Static web (MPA, SSG, GH Pages)
- Complexity level: Low — 4 pages, 1 author, 0 backend, 0 auth, 0 database
- Estimated architectural components: shared layout, 4 page templates, 1 contact form component, image optimisation pipeline, GH Pages CI config

### Technical Constraints & Dependencies

- **Hosting:** GitHub Pages — static files only, no server-side execution
- **SSG candidates:** Astro, Hugo, Eleventy (decision required this session)
- **Contact form:** Third-party endpoint (Formspree or equivalent) — v1 dependency
- **Custom domain:** Deferred post-v1; GH Pages default subdomain at launch
- **No CMS:** Content lives in the repository as markdown files
- **No analytics:** Beyond what GH Pages natively provides in v1

### Cross-Cutting Concerns Identified

- **Shared layout component** — nav + social rail must appear consistently on all 4 pages; single source of truth, not duplicated per template
- **Image optimisation** — portrait must be build-time processed (compressed, WebP with fallback); not a runtime concern
- **Outbound link pattern** — 8 external destinations across all pages; consistent `rel="noopener noreferrer"` and `target="_blank"` treatment
- **Accessibility baseline** — WCAG 2.1 AA requirements apply uniformly; semantic HTML and contrast are build-time concerns, form keyboard navigation is a component concern

## Starter Template Evaluation

### Primary Technology Domain

Static web application — MPA, SSG, GH Pages. No runtime server, no database, no auth.

### Starter Options Considered

| Option | Build Speed | Image Opt. | GH Pages | Template Language |
|---|---|---|---|---|
| Astro v5 | <1s | ✅ native | ✅ official action | Astro components |
| Hugo v0.156+ | <0.1s | ❌ plugin | ✅ documented | Go templates |
| Eleventy 3.x | <1s | ❌ plugin | ✅ | Nunjucks / Liquid |

### Selected Starter: Astro v5

**Rationale:** Native `<Image />` component handles portrait WebP/fallback at build time — the primary image optimisation requirement — with zero plugin configuration. Component model gives the shared layout (nav + social rail) a clean single-source-of-truth. Official `withastro/action` makes GH Pages CI plug-and-play. Zero JS shipped by default satisfies the NFR.

**Initialization Command:**
```bash
npm create astro@latest
# Prompts: project name → Empty template → TypeScript → install deps → git init
```

**Architectural Decisions Provided by Starter:**

- **Language & Runtime:** TypeScript, Node 24, no browser runtime JS by default
- **Styling:** Bring your own — plain CSS or Tailwind (decision in Step 4)
- **Build Tooling:** Vite under the hood; `astro build` outputs static HTML/CSS to `dist/`
- **Routing:** File-based — `src/pages/index.astro`, `src/pages/academia.astro`, etc.
- **Content:** Astro Content Collections for typed markdown frontmatter per facet
- **Image Optimisation:** `astro:assets` — `<Image src={portrait} alt="..." />` outputs WebP + fallback at build time
- **Deployment:** `.github/workflows/deploy.yml` using `withastro/action`; triggers on push to `main`

**Note:** Project initialisation using this command is the first implementation story.

## Implementation Patterns & Consistency Rules

### Naming Patterns

**File & Directory Naming:**
- Astro components: `PascalCase.astro` — `BaseLayout.astro`, `FlagshipCard.astro`, `SocialRail.astro`, `Nav.astro`, `ContactForm.astro`
- Page files: `lowercase.astro` — `index.astro`, `academia.astro`, `industry.astro`, `sports.astro`
- Content files: `kebab-case.md` — `academia.md`, `industry.md`, `sports.md`
- Asset files: `kebab-case.ext` — `portrait.jpg`, `inter-variable.woff2`

**CSS Custom Property Naming:**
- Design tokens: `--color-{name}`, `--font-{name}`, `--space-{size}`, `--radius-{name}`
- Examples: `--color-text`, `--color-accent`, `--font-body`, `--space-lg`, `--radius-sm`
- No component-scoped tokens — only global tokens in `global.css`; component styles use tokens directly

**TypeScript/Astro Code:**
- Variables and functions: `camelCase`
- Types and interfaces: `PascalCase`
- Constants: `SCREAMING_SNAKE_CASE` (compile-time constants only)
- Frontmatter props in `.astro` files: destructured at top, typed inline

### Structure Patterns

**Canonical Project Structure — all agents must follow:**
```
src/
  assets/
    fonts/          # self-hosted font files (woff2)
    images/         # portrait and any other static images
  components/
    Nav.astro
    SocialRail.astro
    FlagshipCard.astro
    ContactForm.astro
  content/
    facets/
      academia.md
      industry.md
      sports.md
    config.ts       # Astro collection schema definition
  layouts/
    BaseLayout.astro
  pages/
    index.astro
    academia.astro
    industry.astro
    sports.astro
  styles/
    global.css      # design tokens + CSS reset only
.github/
  workflows/
    deploy.yml
```

**Rules:**
- No additional `src/` subdirectories without explicit architectural decision
- No co-located `.css` files — component styles live in `<style>` blocks within `.astro` files
- `global.css` contains only reset + design tokens — no component-specific styles

### Format Patterns

**Content Collection Frontmatter Schema (canonical):**
```typescript
// src/content/config.ts
flagship: z.object({
  title: z.string(),
  description: z.string(),
  link: z.string().url().optional(),
})
outbound: z.array(z.object({
  label: z.string(),
  url: z.string().url(),
}))
```
All three facet markdown files must conform to this schema — no additional frontmatter fields without updating `config.ts`.

**Outbound Link Pattern (applied everywhere):**
```astro
<a href={url} target="_blank" rel="noopener noreferrer">{label}</a>
```
No outbound link may omit `rel="noopener noreferrer"`.

### Process Patterns

**Contact Form States:** `idle` | `submitting` | `success` | `error`
- On submit: disable button + show inline spinner (no page navigation)
- On success: replace form with confirmation message (no page reload)
- On error: show inline error below form, re-enable button; never expose raw Formspree error
- Managed with minimal vanilla JS in an Astro `<script>` island — no external state library

**Image Pattern:**
```astro
import { Image } from 'astro:assets'
import portrait from '../assets/images/portrait.jpg'

<Image src={portrait} alt="Georgios Stoilos" width={800} format="webp" />
```
All images must go through `astro:assets` — no raw `<img src="...">` tags.

**WCAG 2.1 AA Enforcement Rules:**
- Every `<Image />` must have a non-empty `alt`
- Every form `<input>` must have an associated `<label>` (not just a placeholder)
- Focus styles must be visible — never `outline: none` without a replacement
- Heading hierarchy: `<h1>` once per page, `<h2>` for sections — no skipped levels

### Enforcement Guidelines

**All agents MUST:**
- Follow the canonical project structure — no new directories without a decision record
- Use `FlagshipCard.astro` for all three facet flagship sections — not inline markup
- Use `BaseLayout.astro` as the layout for all four pages — never duplicate `<head>` or nav
- Process all images through `astro:assets` — never raw `<img>` tags
- Apply the outbound link pattern on every external link — no exceptions

## Project Structure & Boundaries

### Complete Project Directory Structure

```
personal-page/
├── README.md
├── package.json
├── astro.config.mjs          # site URL + GH Pages base path config
├── tsconfig.json
├── .gitignore
├── .env.example              # documents PUBLIC_FORMSPREE_ENDPOINT
├── .github/
│   └── workflows/
│       └── deploy.yml        # withastro/action → gh-pages branch
├── public/
│   └── favicon.svg
└── src/
    ├── assets/
    │   ├── fonts/
    │   │   └── inter-variable.woff2
    │   └── images/
    │       └── portrait.jpg
    ├── components/
    │   ├── Nav.astro           # site navigation (all 4 pages)
    │   ├── SocialRail.astro    # persistent LinkedIn/Scholar/Instagram/TikTok links
    │   ├── FlagshipCard.astro  # flagship artifact display (reused on all 3 facet pages)
    │   └── ContactForm.astro   # Formspree-wired contact form with 4-state JS
    ├── content/
    │   ├── config.ts           # Astro collection schema (z.object flagship + outbound)
    │   └── facets/
    │       ├── academia.md     # FR7–FR10 content
    │       ├── industry.md     # FR11–FR14 content
    │       └── sports.md       # FR15–FR18 content + timeline array
    ├── layouts/
    │   └── BaseLayout.astro    # <head>, Nav, SocialRail, <slot />, global CSS import
    ├── pages/
    │   ├── index.astro         # FR1–FR6: portrait, thesis, description, nav
    │   ├── academia.astro      # FR7–FR10: renders academia collection entry
    │   ├── industry.astro      # FR11–FR14: renders industry collection entry
    │   └── sports.astro        # FR15–FR18: renders sports collection entry + timeline
    └── styles/
        └── global.css          # CSS reset + design tokens (--color-*, --font-*, --space-*)
```

### Requirements to Structure Mapping

| FR Group | Location |
|---|---|
| FR1–FR6 Landing page | `src/pages/index.astro` |
| FR7–FR10 Academia | `src/pages/academia.astro` + `src/content/facets/academia.md` |
| FR11–FR14 Industry | `src/pages/industry.astro` + `src/content/facets/industry.md` |
| FR15–FR18 Sports | `src/pages/sports.astro` + `src/content/facets/sports.md` |
| FR19–FR21 Navigation | `src/components/Nav.astro` → `src/layouts/BaseLayout.astro` |
| FR20 Social rail | `src/components/SocialRail.astro` → `src/layouts/BaseLayout.astro` |
| FR22–FR24 Contact form | `src/components/ContactForm.astro` |
| FR25–FR28 Content authoring | `src/content/facets/*.md` + `.github/workflows/deploy.yml` |

### Architectural Boundaries

**Component Boundaries:**
- `BaseLayout.astro` owns `<head>`, `Nav`, `SocialRail`, and the `<slot />` — no page template duplicates any of these
- `FlagshipCard.astro` receives `flagship` frontmatter as props — facet pages do not inline flagship markup
- `ContactForm.astro` owns all form state logic — no form markup or JS lives in page files

**Content Boundary:**
- Facet pages read from Content Collections only — no hard-coded content in `.astro` files
- Exception: `index.astro` contains landing copy inline (~150 words; too short for a collection)

**Style Boundary:**
- `global.css` → design tokens + reset only; imported once in `BaseLayout.astro`
- Component-specific styles → `<style>` blocks inside each `.astro` file (Astro-scoped)
- No style duplication between global and component scopes

### Integration Points

**Formspree (contact form):**
```
ContactForm.astro (browser) → POST https://formspree.io/f/{id} → JSON response → UI state update
```
Endpoint URL from `import.meta.env.PUBLIC_FORMSPREE_ENDPOINT` (GH Actions secret)

**GH Pages Deployment:**
```
git push main → GitHub Actions (deploy.yml) → withastro/action → astro build → dist/ → gh-pages branch → CDN
```

**Image Optimisation (build-time):**
```
src/assets/images/portrait.jpg → astro:assets <Image /> → dist/_astro/portrait.[hash].webp + .jpg fallback
```

### Data Flow

**Read path (visitor):** Request → GH Pages CDN → static HTML/CSS → browser renders → no JS except ContactForm island

**Write path (content update):** Edit `src/content/facets/*.md` → git commit → git push → deploy.yml → astro build → redeploy

**Contact submission:** Visitor fills form → JS fetch → Formspree → email to Georgios → UI shows success state

## Architecture Validation Results

### Coherence Validation ✅

All technology choices are compatible. Astro v5, TypeScript, Content Collections, `astro:assets`, and `withastro/action` are first-party and co-versioned. Plain CSS with scoped component styles is Astro's native model — no tooling conflicts. Formspree integration via a minimal Astro `<script>` island is the correct pattern for a zero-JS static site that needs one stateful interaction.

### Requirements Coverage Validation ✅

All 28 FRs are architecturally supported. All 4 NFR categories (Performance, Accessibility, Integration, Maintainability) are addressed by specific architectural decisions. No FR is left without a file, component, or pattern to implement it.

### Implementation Readiness Validation ✅

All critical decisions documented with versions. Project structure is specific and complete. All potential agent conflict points are addressed with explicit naming, structure, and process rules.

### Gap Analysis Results

**Minor Gaps (non-blocking):**

1. **Sports page timeline** — `config.ts` schema needs a `timeline` array field. Add `timeline: z.array(z.object({ period: z.string(), event: z.string() })).optional()` when implementing the sports page story.

2. **GH Pages base path** — `astro.config.mjs` `base` value depends on repository name. Confirm before the deployment story: user-page repo (`*.github.io`) = no base path; project repo = `base: '/repo-name/'`.

### Architecture Completeness Checklist

**Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped

**Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Performance considerations addressed

**Implementation Patterns**
- [x] Naming conventions established
- [x] Structure patterns defined
- [x] Communication patterns specified
- [x] Process patterns documented

**Project Structure**
- [x] Complete directory structure defined
- [x] Component boundaries established
- [x] Integration points mapped
- [x] Requirements to structure mapping complete

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High

**Key Strengths:** Minimal moving parts; every decision traces to a PRD requirement; no technology mismatch; shared layout pattern prevents drift across facet pages; Content Collections enforce content structure at build time.

**Areas for Future Enhancement:** Custom domain configuration (post-v1); analytics integration (post-v1); optional timeline visual on landing page (growth feature).

### Implementation Handoff

**AI Agent Guidelines:**
- Follow the canonical project structure — no new directories without a decision record
- Use `BaseLayout.astro` for all four pages — never duplicate `<head>` or nav
- Use `FlagshipCard.astro` for all facet flagship sections
- Process all images through `astro:assets`
- Apply the outbound link pattern (`rel="noopener noreferrer"`) on every external link
- Resolve GH Pages repo name / base path before implementing the deployment story

**First Implementation Priority:**
```bash
npm create astro@latest
```
Then: configure `astro.config.mjs` with `site` and `base` values based on repository name.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- Styling: Plain CSS + CSS custom properties (scoped Astro component styles + global design tokens)
- Typography: Self-hosted variable font (Inter or equivalent) — no external font requests
- Contact form endpoint: Formspree free tier (50 submissions/month; sufficient for personal site)
- Content model: Astro Content Collections with typed frontmatter schema per facet

**Decisions Provided by Starter (Not Re-decided):**
- Framework: Astro v5
- Language: TypeScript
- Routing: File-based (`src/pages/`)
- Image optimisation: `astro:assets` `<Image />` component
- Build tooling: Vite
- Deployment: `withastro/action` → GH Pages

**Deferred Decisions (Post-MVP):**
- Custom domain configuration
- Analytics integration

### Frontend Architecture

**Styling Solution:** Plain CSS with CSS custom properties

- Global design tokens in `src/styles/global.css` — `--color-*`, `--font-*`, `--space-*` variables
- Scoped `<style>` blocks within each `.astro` component — no style leakage between components
- No CSS framework; no Tailwind build step
- Rationale: 4 pages, solo author, minimal UI complexity — plain CSS has lower tooling overhead and is trivially maintainable

**Typography:** Self-hosted variable font

- Font file committed to repository (`src/assets/fonts/`)
- `@font-face` declaration in `global.css`; no Google Fonts request
- Rationale: Consistent rendering across systems, no privacy/latency tradeoff of external font CDN

**Component Architecture:** Astro components only

- Shared layout: `src/layouts/BaseLayout.astro` — nav, social rail, `<head>` meta, `<slot />`
- Page templates: `src/pages/index.astro`, `academia.astro`, `industry.astro`, `sports.astro`
- Reusable components: `src/components/FlagshipCard.astro`, `SocialRail.astro`, `Nav.astro`, `ContactForm.astro`
- No JavaScript framework (React/Vue/Svelte) — zero client-side JS bundle

**State Management:** None required — fully static, no client state

### Data Architecture

No database. Content lives in the repository as markdown files.

**Content Model — Astro Content Collections:**

```
src/content/
  facets/
    academia.md      # body: supporting depth prose
    industry.md
    sports.md
```

Shared frontmatter schema (typed via Astro `defineCollection`):

```typescript
// src/content/config.ts
flagship: { title: string, description: string, link?: string }
outbound: Array<{ label: string, url: string }>
```

Landing page copy lives directly in `src/pages/index.astro` (too short to warrant a collection).

### Authentication & Security

No authentication required. No user data stored server-side.

Contact form data flows: visitor browser → Formspree HTTPS endpoint → Georgios's email. Formspree handles spam filtering and data retention. No PII touches the repository or GH Pages infrastructure.

### Infrastructure & Deployment

**Hosting:** GitHub Pages — static file serving from `dist/` output of `astro build`

**CI/CD Pipeline:**
```
git push main → GitHub Actions → withastro/action → deploy to gh-pages branch
```

Workflow file: `.github/workflows/deploy.yml`

**Environment configuration:** Single env var — `PUBLIC_FORMSPREE_ENDPOINT` stored as GitHub Actions secret, injected at build time via `import.meta.env`

**Monitoring:** None beyond GH Pages native traffic stats (v1)

**Scaling:** Implicit — GH Pages CDN handles load automatically for a static site

### Decision Impact Analysis

**Implementation Sequence:**
1. Initialise Astro project + configure GH Pages deployment
2. Create `BaseLayout.astro` with nav, social rail, and global CSS tokens
3. Define Content Collections schema and author facet markdown files
4. Build landing page (`index.astro`) with portrait, thesis, self-description
5. Build three facet pages consuming Content Collections
6. Build `ContactForm.astro` wired to Formspree endpoint
7. Portrait optimisation — import via `astro:assets`, verify WebP output
8. Accessibility audit — WCAG 2.1 AA check across all pages
9. Outbound link audit — verify all 8+ external links resolve correctly
10. End-to-end contact form test

**Cross-Component Dependencies:**
- `BaseLayout.astro` is a dependency of all four page templates — build it first
- Content Collections schema must be stable before facet pages are authored
- Formspree endpoint URL must be confirmed before `ContactForm.astro` is wired
