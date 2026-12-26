# Public Website & Getting Started Portal — Simple Guide

## What Is the TruQalis Public Website?
The **Public Website** (`d:\TruQalis\website`) is the welcoming front door to the entire TruQalis ecosystem. Anyone can open it in any phone, tablet, or computer web browser to:
* Understand what TruQalis does in plain language,
* Explore how all **8 Studio tools**, **Agent Config**, **AI Connection (MCP)**, and 16 profit-protection guardrails work,
* Browse the **Visual-First Documentation Center** with 34 cropped, numbered, annotated screenshots straight from the live PWA,
* Explore specialist engineering squads, and
* **Create a new team workspace completely free — no payment method or cost required!**

---

## Tour of Every Section on the Website

### 1. Main Home Page (Quick Visual Walkthrough)
* Introduces TruQalis clearly for both **Business Founders** and **Technical Teams**.
* Walks visitors through the simple journey from raw idea → structured visual planning → grounded AI building → transparent client delivery.
* Showcases the core pillars of the ecosystem: **Unified Execution Studio**, **AI Grounding (MCP)**, and **Domain Specialist Squads**.

### 2. Unified SDLC Guardrails Page ("Stopping the 16 Project Traps")
* Explains the **16 everyday problems** that cause software projects to run late or lose money and shows how TruQalis guards against every single one, alongside **18 highlight capabilities**.

### 3. AI Connectivity Page (How AI Plugs In)
* Gives a clear, visual explanation of how TruQalis turns your project's databases, APIs, slices, flows, AI specs, and tasks into deterministic, searchable context for 16+ AI coding editors and chat tools.

### 4. Visual-First Public Documentation Center (`/document`)
* An uncompressed, image-first learning hub designed so **even brand-new users can understand every studio tool and inner tab just by looking at annotated screenshots**:
  * **34 Cropped & Annotated Visual Guide Graphics** (`website/public/docs/01-*.png` through `34-*.png`) featuring numbered dashed highlight boxes (`①`–`④`), studio/tab header banners, and plain-English visual legends baked into every graphic.
  * **Click-to-Zoom Full-Screen Lightbox:** Clicking any visual guide opens a high-resolution modal viewer (`Escape` or backdrop click to close).
  * **Dedicated Standalone Guide per Tool (Uncompressed):**
    - **Main & Start Here:** Visual Platform Overview (`/document`) & Main Workspace Hub (`/document/project-hub`)
    - **All 8 Studio Tools:** `1. Project Document` (`planning-requirements` — 4 inner tabs), `2. User Flow Studio` (`user-flows` — 4 views), `3. Database Schema` (`data-and-apis` — 3 tabs), `4. REST API Builder` (`rest-api-builder` — 5 tabs), `5. AI Feature Planner` (`ai-feature-planner` — 3 tabs), `6. Testing Management` (`testing-studio`), `7. Project Maintenance` (`project-maintenance` — 3 tabs), `8. Stats & Analytics` (`project-stats` — 5 tabs)
    - **AI Rules, MCP & Delivery:** `Agent Config & Rules` (`agent-config`), `MCP Server & Memory` (`connect-ai-tools`), `Client Portal & Team RBAC` (`client-portal`), plus legacy `tasks-and-testing` quick-index route for backwards compatibility.

### 5. 100% Free Access, About, Help Center & Legal Pages
* Clearly confirms that TruQalis is **completely free to use** with no payment method, credit card, or subscription fees, alongside About, Help/Support, Privacy Policy, and Terms of Service pages.

---

# Part 2: Developer Reference

> **For Developers:** The `website/` workspace (`d:\TruQalis\website`) is a **Next.js 16.2 (App Router + Turbopack) + React 19 + TypeScript 5.7 + Tailwind CSS 4.2** application running on port `3000` in local development.

## 1. Team Onboarding & Registration Flow

```mermaid
sequenceDiagram
    participant Visitor as "Browser (website /register)"
    participant Server as "Express Server (Port 5000)"
    participant Mongo as "MongoDB (User, Team, TeamMembership, OTP)"
    participant PWA as "TruQalis Studio PWA (/download)"

    Visitor->>Server: "POST /api/auth/check-workspace (validates unique slug)"
    Visitor->>Server: "POST /api/auth/send-otp & /verify-otp"
    Visitor->>Server: "POST /api/auth/register-team (owner + workspaceType)"
    Server->>Mongo: "Creates User, Team, TeamMembership"
    Server-->>Visitor: "Success + Redirects to /register-success"
    Visitor->>PWA: "Installs Studio Desktop/Mobile PWA"
```

## 2. Next.js App Router Map (`d:\TruQalis\website\`)

| Route | Source File | Plain-English Role |
| :--- | :--- | :--- |
| `/` | `app/page.tsx` | Main marketing landing page (hero, 4-stage workflow, platform pillars, business impact). |
| `/sdlcplatform` | `app/sdlcplatform/page.tsx` | Showcases the **16 Challenges Guarding** matrix and **18 Key Features**. |
| `/ai-connectivity` | `app/ai-connectivity/page.tsx` | Visualizes the MCP chunking → embedding → hybrid vector/keyword search pipeline and supported IDEs. |
| `/document` & `/document/[slug]` | `app/document/page.tsx` & `[slug]/page.tsx` | Visual-first public documentation portal (`generateStaticParams` pre-renders all 13 SSG guide routes) backed by 34 annotated PNGs in `public/docs/`. |
| `/register` & `/register-success` | `app/register/page.tsx` & `register-success/page.tsx` | Multi-step workspace registration (`organization` vs. `creator`) and post-signup PWA install guide. |
| `/about`, `/help`, `/policy`, `/terms` | `app/about/...`, `app/help/...` | Company story, FAQ/support center, privacy policy, and terms of service. |
| `/sitemap.xml` & `/robots.txt` | `app/sitemap.ts` & `app/robots.ts` | Dynamic SEO metadata routes generated automatically from `ALL_DOCUMENTS`. |

## 3. Documentation System & Shared Components (`website/`)

* `lib/document-data.ts` — Defines `DocumentVisual`, `DocumentSection` (`visual` / `visuals`, `table`, `steps`, `bullets`, `codeSnippet`, `callout`), and `ALL_DOCUMENTS` (all 13 guide slugs).
* `components/document-detail-client.tsx` — Renders article sections, non-overlapping visual guide card headers, captions, copyable code snippets, right-hand TOC, and a **full-screen click-to-zoom Lightbox** (`Escape` / backdrop close).
* `components/document-sidebar.tsx` — Uncompressed left navigation listing Main Hub, all 8 Studio Tools individually with tab-count badges, and AI Rules/MCP/Clients.
* `public/docs/*.png` — 34 high-res cropped & annotated PWA screenshots (`sharp` composited).
* `components/navigation-bar.tsx`, `footer.tsx`, `cta-section.tsx`, `text-carousel.tsx`, `enquiry-modal.tsx` — Shared site chrome and animated Framer Motion sections.

## 4. Where to Make Changes (Developer Tips)

* **Adding or updating a documentation guide:** Edit `website/lib/document-data.ts` (and place any new annotated visuals inside `website/public/docs/`) — `/document/[slug]` and `/sitemap.xml` update automatically on `pnpm build`.
* **Environment URLs:** Optional public URLs (`NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_STUDIO_URL`) configure cross-links between the marketing site and the deployed Studio PWA.
