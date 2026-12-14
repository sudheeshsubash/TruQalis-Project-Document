# Complete Frontend Project Approaching Techniques & Requirements Planning Handbook

> [!IMPORTANT]
> **Purpose of This Reference:** This handbook is an exhaustive, production-grade architectural taxonomy of **everything required to plan a commercial or enterprise frontend application** before writing code or delegating implementation to an IDE AI Coding Agent. It covers Web (`SPA`, `SSR`, `RSC`, `Islands`, `PWA`, `Micro-Frontends`), Cross-Platform Mobile (`React Native / Expo`, `Flutter`), Desktop (`Tauri`, `Electron`), and `AI-Native Streaming UIs`.

---

## Master Map: The 23 Pillars of Frontend Project Planning

```mermaid
flowchart TD
    Root["Frontend Project Master Plan"] --> Arch["1. Approaching & Architecture"]
    Root --> UX["2. User Flow, UI States & Design System"]
    Root --> Data["3. State, Events, API Calls & API Data"]
    Root --> Quality["4. Optimization, Lazy Loading, Security, Scalability & Stability"]
    Root --> Delivery["5. Platform, AI-Native, Testing, Observability & CI/CD"]

    Arch --> A1["Rendering Paradigm (SPA / SSR / RSC / Islands / Mobile / Desktop)"]
    Arch --> A2["Codebase Topology (FSD / Vertical Slices / Monorepo / MFE)"]
    Arch --> A3["Spec Approach (Contract-First / CDD / Statechart-First)"]

    UX --> U1["User Flow, Routing, Deep Links & Navigation Guards"]
    UX --> U2["11-State Screen & Widget Matrix"]
    UX --> U3["Colors (OKLCH), W3C Design Tokens, Dark Mode & Motion"]
    UX --> U4["Forms, Validation, WCAG 2.2 AA Accessibility & i18n/RTL"]

    Data --> D1["6-Bucket State Management Taxonomy"]
    Data --> D2["DOM, Keyboard, Rate-Controlled & Cross-Tab Events"]
    Data --> D3["API Transport, Interceptors, Token Mutex & AbortController"]
    Data --> D4["Runtime Schema Validation (Zod), DTO Adapters & Cache Purge"]

    Quality --> Q1["Lazy Loading, Code Splitting & Speculation Rules"]
    Quality --> Q2["Core Web Vitals (LCP, INP, CLS), Virtualization & Workers"]
    Quality --> Q3["OWASP Client Security, CSP, Trusted Types & BFF Auth"]
    Quality --> Q4["Code/Team/Data Scalability & ChunkLoadError Self-Healing"]

    Delivery --> P1["AI-Native Streaming, GenUI & HITL Approval UX"]
    Delivery --> P2["Mobile / Desktop Native Bridges, SEO & Web Platform APIs"]
    Delivery --> P3["OpenTelemetry RUM, Testing Trophy (MSW/Playwright) & CI Budgets"]
```

---

## 1. Frontend Project Approaching Techniques & Methodologies

Before designing individual screens, an architect must lock **three foundational decisions**: **(A) Rendering & Delivery Paradigm**, **(B) Codebase Modularity Methodology**, and **(C) Engineering Workflow Approach**.

### A. Rendering & Delivery Paradigms (Choosing the Right Runtime)

| Rendering / Platform Paradigm | How It Works | Best Fit Project Types | Key Trade-offs to Plan For |
| :--- | :--- | :--- | :--- |
| **1. Client-Side SPA (CSR)** *(Vite + React / Vue / Angular)* | Minimal HTML shell + JS bundle renders & routes entirely in browser. | Authenticated SaaS dashboards, visual editors/canvases, internal enterprise tools. | Weak public SEO without prerendering; requires strict code-splitting & `ChunkLoadError` handling. |
| **2. Server-Side Rendering (SSR)** *(Next.js, Nuxt, SvelteKit, Remix)* | HTML rendered per request on server/edge, then hydrated on client. | Dynamic public e-commerce, personalized feeds, SEO + dynamic auth hybrids. | Higher server compute cost; requires hydration-mismatch discipline & TTFB caching. |
| **3. React Server Components (RSC) + Streaming SSR** | Server-only components ship zero JS to client; interactive leaves marked `'use client'` stream via Suspense. | Full-stack web apps needing heavy data joins close to DB with small client bundles. | Strict serialization boundary between Server and Client components; third-party client libraries need leaf wrappers. |
| **4. Static Site Generation (SSG) & Incremental Static Regeneration (ISR)** | Pages pre-built at compile time or revalidated in background on TTL/webhook. | Marketing sites, documentation portals, blogs, high-read product catalogs. | Not suitable for per-user real-time authenticated views without client data islands. |
| **5. Islands Architecture** *(Astro, Fresh)* | Page is 100% static HTML by default; only isolated interactive widgets ("islands") hydrate independently. | Content-heavy commerce, media, high-conversion landing funnels needing near-zero JS. | Cross-island client state sharing requires lightweight signals/nanostores rather than one React root. |
| **6. Resumability** *(Qwik)* | Serializes execution state & listeners into HTML; zero hydration replay on boot (`O(1)` startup). | Ultra-fast mobile web funnels on low-end devices / slow networks. | Smaller ecosystem than standard React/Vue. |
| **7. Progressive Web App (PWA) / Local-First Web** | Installable web app with Service Worker app-shell cache + local IndexedDB/SQLite sync engine. | Field-service apps, POS terminals, productivity studios (Linear/Notion-style) working offline. | Complex Service Worker cache invalidation & offline conflict resolution (CRDTs / outbox). |
| **8. Micro-Frontends (MFE)** *(Module Federation 2.0, Single-SPA)* | Host shell dynamically loads independently deployed remote apps at runtime. | Large enterprises with `3+` autonomous squads needing independent release schedules. | Runtime version negotiation, cross-remote CSS/token isolation, distributed tracing overhead. |
| **9. Cross-Platform Mobile** *(React Native / Expo, Flutter)* | Native UI primitives or Skia/Impeller canvas driven by shared application logic. | Consumer & B2B iOS/Android apps needing push notifications, camera, biometrics, offline storage. | App Store review latency, OTA update policies, native navigation stacks, soft-keyboard & safe-area physics. |
| **10. Desktop Hybrid** *(Tauri v2, Electron)* | Web UI renderer paired with privileged Rust (`Tauri`) or Node.js (`Electron`) host process over IPC. | Developer tools, creative studios, local-file/hardware enterprise workstations. | **IPC security is critical** (XSS can escalate to host RCE without strict capability allowlists); code-signing & auto-update pipelines. |

---

### B. Codebase Organization & Modularity Methodologies

1. **Feature-Sliced Design (FSD — Modern Enterprise Standard):**
   - Organizes code into strict **unidirectional horizontal layers** (top imports only from layers strictly below):
     `app/` (providers, router, global styles) -> `pages/` (route views) -> `widgets/` (self-contained composite blocks) -> `features/` (user business actions like `approve-claim`, `checkout`) -> `entities/` (domain models like `claim`, `user`, `invoice`) -> `shared/` (UI kit, design tokens, HTTP client, pure helpers).
   - Inside each slice (`features/checkout/`), standardized **segments** separate concerns: `ui/`, `model/`, `api/`, `lib/`, `config/`.
   - **Rule:** Same-layer slices (`features/A` and `features/B`) **never** import each other directly; every slice exposes a strict public API (`index.ts` or explicit entry) enforced by linters (`Steiger` / `eslint-plugin-boundaries`).
2. **Vertical Domain / Feature-Based Architecture (`src/features/<domain>`):**
   - Lighter alternative to FSD for small-to-mid teams: co-locates components, hooks, API queries, types, and tests per domain feature, keeping `src/shared/` strictly business-agnostic.
3. **Atomic Design (`atoms -> molecules -> organisms -> templates -> pages`):**
   - Best used **inside the `shared/ui` Design System package** (not for business logic), composing primitive buttons/inputs (`atoms`) into form fields (`molecules`) and headers/data-tables (`organisms`).
4. **Clean / Hexagonal Frontend (Ports & Adapters):**
   - Decouples core UI/domain state from external infrastructure (`IStoragePort`, `IApiPort`, `IIpcBridge`) — essential when sharing logic across **Web + Mobile + Desktop**.
5. **Monorepo Package Topology (`Turborepo` / `Nx` + `pnpm workspaces`):**
   - Splits workspace into `apps/web`, `apps/admin`, `apps/mobile` and shared internal packages (`packages/ui`, `packages/design-tokens`, `packages/api-contracts`, `packages/config-eslint`, `packages/tsconfig`).

---

### C. Engineering & Specification Approaches (How Teams Build)

- **Contract-First (API-Mock-First):** Lock OpenAPI 3.1 / GraphQL / Protobuf schemas first -> auto-generate TypeScript types (`openapi-typescript`) + **MSW (Mock Service Worker)** handlers so frontend builds and tests all edge cases (`401`, `403`, `422`, `429`, `500`, `3s latency`) in parallel with backend development.
- **Statechart-First UX Modeling:** Model complex multi-step or async flows as deterministic Finite State Machines (`XState`) *before* building UI components, making impossible boolean combinations unrepresentable.
- **Component-Driven Development (CDD / Storybook-First):** Build and visually test every UI component in isolation across all props, themes, locales, and states (`loading`, `empty`, `error`, `overflow`) in Storybook before wiring pages.
- **Design-Token-First:** Export W3C Design Tokens (`tokens.json`) as CSS variables/Tailwind config before styling a single screen.
- **Local-First / Sync-Engine-First:** Treat local IndexedDB/SQLite (`Dexie`, `PowerSync`, `ElectricSQL`, `Zero`) as the primary read/write store with zero-ms UI latency and background delta synchronization.

---

## 2. User Flow, Routing, Navigation & Screen Topology

Planning User Flow goes far beyond drawing boxes and arrows between screens. Every screen node and transition edge must specify deterministic engineering contracts:

### A. Route & Screen Topology Requirements
- **URL Hierarchy & Layout Nesting:** Persistent app shells (`PublicShell`, `AuthLayout`, `WorkspaceShell`, `SettingsSubLayout`) so sidebars/headers do not remount or lose scroll state across child navigations.
- **URL-Backed Overlays (Intercepting & Parallel Routes):** Detail drawers, quick-view modals, and multi-pane split views should reflect in the URL (`/claims?selected=clm_42` or `/claims/clm_42`) so deep-linking, browser `Back`/`Forward`, and sharing work naturally.
- **Mobile & Desktop Navigation Graphs:**
  - *Mobile:* Auth Stack vs Main Bottom-Tab Navigator vs Nested Stack vs Modal Sheet, Android hardware back-button behavior, swipe-back gesture locks during active payments/uploads.
  - *Cold & Warm Deep Linking:* Custom URI schemes (`myapp://`) and Universal/App Links (`https://app.domain.com/...`) resolving deterministically whether the app is killed (cold start) or backgrounded (warm start).

### B. Route Guards, Access Gates & Transition Rules

```mermaid
stateDiagram-v2
    [*] --> RouteRequest: Navigate to /org/:orgId/billing
    RouteRequest --> SessionCheck: Verify Auth Session
    SessionCheck --> LoginRedirect: Unauthenticated (Save ?returnTo=)
    SessionCheck --> TenantMembershipCheck: Authenticated
    TenantMembershipCheck --> NotFoundOrSwitchOrg: Invalid Tenant Access
    TenantMembershipCheck --> RoleEntitlementCheck: Valid Tenant
    RoleEntitlementCheck --> Forbidden403OrPaywall: Missing Role / Plan Tier
    RoleEntitlementCheck --> DirtyFormGuardCheck: Authorized
    DirtyFormGuardCheck --> RenderScreenSkeleton: Clean Navigation
    RenderScreenSkeleton --> ScreenReady: Data + Chunk Resolved
```

Every User Flow edge and screen must explicitly plan:
1. **Authentication & Return-URL Continuity:** Unauthenticated access redirects to `/login?returnTo=<encoded_relative_path>` (**security rule:** strictly validate `returnTo` is a same-origin relative path to block Open Redirect attacks!).
2. **RBAC / ABAC & Plan-Entitlement Behavior:** Distinguish between **Hide UI entry**, **Disable with upgrade/permission tooltip**, **Render `403 Access Denied` screen**, or **Open Upgrade Paywall modal**.
3. **Prerequisite Step / Onboarding Guards:** Redirect incomplete accounts (e.g., MFA setup required, BAA unsigned, email unverified) before entering workspace routes.
4. **Unsaved Changes / Dirty-State Navigation Blocker:** Intercept in-app route transitions, modal accidental backdrop clicks, and browser tab close (`beforeunload`) when a form or canvas has unsaved mutations.
5. **Scroll Restoration & Focus Reset:** Restore exact scroll offset on browser `Back` to virtualized lists; reset scroll to top and move screen-reader focus to `<main>`/`<h1>` on forward page transitions.

---

## 3. The 11-State UI Completeness Matrix (Per Screen & Widget)

> [!TIP]
> The #1 cause of repetitive prompting with AI coding agents is specifying only the **Populated Happy Path**. Every data-driven screen or widget in a frontend specification should define its behavior across these **11 deterministic UI states**:

| # | UI State | Visual & Behavioral Requirement to Specify |
| :-: | :--- | :--- |
| **1** | **Initial / Idle** | Default appearance before user query/trigger (e.g., search prompt, filter defaults). |
| **2** | **First-Load Skeleton** | Geometry-matched shimmer skeleton matching final layout height/grid (**zero CLS jump**; avoid full-page blocking spinners except after `>200ms` delay). |
| **3** | **Streaming / Progressive** | Partial token/chunk rendering (AI output, SSR Suspense slots) with cancel control. |
| **4** | **Zero-Data Empty (FTUE)** | First-time user empty state explaining value + primary `"Create First X"` or `"Import Data"` CTA. |
| **5** | **Zero-Match Filtered Empty** | Distinct from FTUE! Shows `"No results match your filters"` + 1-click `"Clear Filters"` button. |
| **6** | **Populated (Nominal + Edge)** | Normal layout **plus** extreme text truncation (`line-clamp`, tooltips), missing avatars, `$0.00` / huge numbers (`$999,999,999.99`), and `1` vs `10,000` items. |
| **7** | **Background Refresh / Paginating** | Subtle top progress bar or inline row spinner while keeping existing data interactive (`placeholderData: keepPreviousData`). |
| **8** | **Optimistic Pending** | Instant UI reflection on toggle/reorder/create with subtle pending opacity and double-submit button lock (`disabled` + `aria-busy="true"`). |
| **9** | **Domain / Validation Error (`400`/`409`/`422`)** | Field-mapped inline error text + summary banner; preserves all user-typed form input! |
| **10** | **System / Network Error (`5xx`/Offline/Timeout)** | Scoped widget error card (not white-screen!) with trace ID, `"Retry"` button, and offline indicator. |
| **11** | **Locked / Read-Only / Archived** | View-only mode for viewers, expired trials, archived records, or active multi-user edit locks. |

---

## 4. Colors, Design Tokens, Typography & Visual System Engineering

### A. Perceptually Uniform Color Architecture (`OKLCH` + W3C Design Tokens)
Legacy Hex/RGB/HSL color scales suffer from uneven perceived brightness (`50%` lightness yellow looks blindingly bright while `50%` blue looks dark, breaking automated contrast and dark mode). Modern enterprise frontends standardize on **OKLCH (`oklch(Lightness Chroma Hue / alpha)`)** and **3-Tier W3C Design Tokens**:

1. **Tier 1 — Primitive Palette Tokens (Raw Scales, Never Used Directly in JSX):**
   - `neutral-0`..`neutral-1000`, `brand-50`..`brand-950`, `emerald-50`..`emerald-950`, `amber-50`..`amber-950`, `rose-50`..`rose-950` authored in `oklch(...)` with uniform `L` progression.
2. **Tier 2 — Semantic Intent Tokens (Theme-Aware Contract Consumed by UI):**
   - **Surfaces:** `--bg-canvas`, `--bg-surface-1` (card), `--bg-surface-2` (raised modal/popover), `--bg-surface-sunken`, `--bg-overlay`.
   - **Typography / Foreground:** `--text-primary`, `--text-secondary`, `--text-muted`, `--text-inverse`, `--text-on-brand`, `--text-link`.
   - **Borders & Focus Rings:** `--border-subtle`, `--border-default`, `--border-strong`, `--focus-ring`.
   - **Interactive & Status Intents:** `--action-primary` (`default`, `hover`, `active`, `disabled`), `--status-success`, `--status-warning`, `--status-danger`, `--status-info` (each with `-bg`, `-border`, `-text`, `-icon` triplets!).
   - **Data Visualization Palette:** 8–12 categorical + sequential + diverging chart colors tested for color-blind distinguishability.
3. **Tier 3 — Component Tokens (Scoped Overrides):**
   - `--btn-primary-bg: var(--action-primary)`, `--table-row-hover-bg`, `--input-border-error`.

### B. Dark Mode, High-Contrast, Multi-Tenant Branding & Accessibility Rules
- **Dark Mode Is Re-Mapping, Never Inversion:** Dark mode elevates surfaces using **higher lightness** (`--bg-canvas: L=0.14` -> `--bg-surface-1: L=0.18` -> `--bg-surface-2: L=0.22`), reduces chroma slightly (`-0.02`) to prevent neon halation on OLED screens, and swaps drop-shadows for subtle `1px` top-edge specular borders.
- **Zero-FOUC Theme Boot:** Inject a tiny synchronous inline `<script>` in `<head>` reading user theme preference / `prefers-color-scheme` before first paint so dark-mode users never see a blinding white flash (Flash of Unstyled/Wrong Theme).
- **Contrast Enforcement (WCAG 2.2 + APCA):**
  - Body text `< 18pt`: **>= 4.5:1** (`7:1` for AAA / clinical / outdoor apps) and APCA **`Lc >= 75`** (`Lc >= 60` for secondary text).
  - Large text, icons, input borders, and focus rings: **>= 3.0:1** against adjacent surfaces.
- **Color-Blindness Safety (Deuteranopia / Protanopia / Tritanopia):** Never communicate status, chart series, form errors, or diff states using red/green color alone — always pair color with **iconography, text badge, or stroke pattern**.
- **Multi-Tenant White-Labeling:** Inject tenant brand hue/lightness as scoped CSS variables (`--tenant-brand-h`, `--tenant-brand-c`) with automatic contrast clamping so customer-chosen brand colors cannot render white button text unreadable.

### C. Typography, Spatial Grid, Z-Index Scale & Motion
- **Typography:** Fluid scale via `clamp()`, `tabular-nums` (`font-variant-numeric: tabular-nums`) mandatory on all KPIs, prices, timers, and table numbers so digits never jitter horizontally; WOFF2 subsetting + fallback font metric overrides (`size-adjust`, `ascent-override`) for zero font-swap CLS.
- **Spatial & Responsive System:** 4px/8px base rhythm, mobile-first breakpoints (`sm/md/lg/xl/2xl`) **plus CSS Container Queries (`@container`)** so reusable cards/tables adapt to sidebar collapse or split-pane resizing independent of viewport width.
- **Strict Z-Index Token Scale:** Never allow arbitrary `z-[99999]`. Lock tokens: `base (0)`, `sticky (10)`, `header (20)`, `drawer (30)`, `modal-backdrop (40)`, `modal (50)`, `popover/dropdown (60)`, `toast (70)`, `tooltip (80)`.
- **Motion & Micro-Interactions:** Duration tokens (`fast: 120ms`, `normal: 200ms`, `slow: 320ms`), GPU-composited properties only (`transform`, `opacity` — never animate `width`/`height`/`top`/`left`), and mandatory `@media (prefers-reduced-motion: reduce)` fallback disabling parallax/auto-motion.

---

## 5. State Management Taxonomy (The 6-Bucket Architecture)

> [!WARNING]
> Dumping API responses, URL filters, form drafts, and modal toggles into one global Redux/Zustand store causes stale-data bugs, massive boilerplate, and full-tree re-renders. Plan state strictly by **ownership and lifecycle**:

| State Bucket | Source of Truth | Examples | Recommended Tooling | Key Planning Invariant |
| :--- | :--- | :--- | :--- | :--- |
| **1. Server / Remote Cache State** | Backend DB / API | Claims list, user profile, org metrics, feature entitlements | `TanStack Query`, `SWR`, `RTK Query`, `Apollo`, `RSC` | **Never copy into global client stores**; derive views directly from query cache selectors. |
| **2. URL / Router State** | Browser Address Bar (`?query` & `/path`) | Search query, table filters, sort column, page/cursor, active tab, open detail drawer ID | Router `searchParams`, `nuqs` (type-safe URL state) | If refreshing or sharing the URL should preserve the view, it **must** live in the URL. |
| **3. Local Ephemeral UI State** | Single Component Instance | Dropdown open, tooltip hover, password visibility toggle, accordion expand | `useState`, `useReducer`, Vue `ref` | Co-locate at the lowest possible leaf component to isolate re-renders. |
| **4. Shared Global Client State** | Browser Memory Session | Sidebar collapsed, active workspace UI layout, command palette state, selection basket | `Zustand`, `Jotai`, `Signals`, `Pinia` | Subscribe via atomic selectors (`useStore(s => s.sidebarOpen)`) — never whole-store subscriptions. |
| **5. Deterministic Workflow State** | Finite State Machine / Statechart | Multi-step KYC/checkout, WebRTC call lifecycle, AI tool-approval loop, visual canvas modes | `XState`, typed `useReducer` FSM | Transitions only via explicit typed events; impossible states (`loading && success`) cannot exist. |
| **6. Persistent & Local-First State** | Disk (`IndexedDB`, `SQLite WASM`, `OPFS`, `Keychain`) | Unsaved form/doc drafts, offline data cache, collaborative CRDT docs | `Dexie.js`, `PowerSync`, `ElectricSQL`, `Yjs`, `Expo SecureStore` | Versioned schema migrations required; **purge all user/tenant stores on logout**! |

---

## 6. Events, User Interaction & Event-Driven Frontend Architecture

1. **DOM, Pointer & Gesture Discipline:**
   - Use unified **Pointer Events** (`pointerdown`, `pointermove`, `pointerup`) + `setPointerCapture` for canvas/resize/drag interactions across mouse, touch, and stylus.
   - Attach scroll, wheel, and touchmove observers with **`{ passive: true }`** so browser compositor scrolling stays locked at 60/120fps.
   - Pass an **`AbortController` `signal`** (`element.addEventListener('resize', fn, { signal })`) for deterministic multi-listener cleanup on unmount.
2. **Keyboard First & Command Architecture:**
   - Global shortcut registry (`Cmd/Ctrl+K` Command Palette, `?` shortcut cheatsheet, `Esc` layered dismissal closing top-most popover before parent modal) that automatically pauses when focus is inside `<input>`, `<textarea>`, or `[contenteditable]`.
   - Guard `Enter` key handlers with **`if (event.nativeEvent.isComposing) return;`** so CJK (Japanese/Chinese/Korean) IME users confirming character composition do not accidentally submit forms/chat messages!
3. **Rate-Controlled Event Pipelines:**
   - **Debounce (`250–350ms`):** Typeahead search, async availability checks, auto-save draft writes.
   - **Throttle / `requestAnimationFrame` (`16.6ms`):** Window resize, scroll spy, cursor presence broadcasting, canvas pan/zoom.
   - **Leading-Edge Action Lock:** Prevent double-click duplicate orders/mutations via in-flight promise lock (`isPending`) + `Idempotency-Key`.
4. **Cross-Context & Cross-Tab Event Synchronization:**
   - **`BroadcastChannel` API:** Propagate `AUTH_LOGOUT`, `TENANT_SWITCHED`, and `THEME_CHANGED` instantly across all open browser tabs (preventing Tab B from submitting mutations under Tenant A after Tab A switched to Tenant B!).
   - **`window.postMessage` (Iframes / Extensions / Workers):** Enforce strict **`event.origin === EXPECTED_ORIGIN`** + Zod payload schema validation; never use `targetOrigin: "*"`.
   - **Typed Product Telemetry Events:** Centralize analytics behind a typed `trackEvent(eventName, payload)` contract (`claim_submitted`, `filter_applied`) stripping PII before dispatch.

---

## 7. API Calls, Transport Protocols & Network Resilience

### A. Protocol Selection by Workload
- **REST (OpenAPI 3.1) / tRPC / ConnectRPC:** Standard CRUD, transactional mutations, CDN-cacheable reads.
- **GraphQL:** Deeply relational client-driven view graphs across multiple client form factors (with persisted queries & depth limits).
- **Server-Sent Events (SSE over `fetch` ReadableStream):** Unidirectional server-to-client streaming — **the gold standard for LLM token streaming, live job progress, and notifications** (works cleanly over HTTP/2, proxies, and corporate firewalls).
- **WebSockets:** True low-latency bidirectional messaging (multiplayer presence, collaborative cursors, trading orderbooks) with heartbeat ping/pong + exponential reconnect + sequence-number gap recovery.
- **WebRTC:** Sub-100ms peer/server media & data channels (live voice/video AI agents, screen sharing).

### B. Enterprise HTTP Client Architecture (Mandatory Blueprint)

```mermaid
sequenceDiagram
    participant UI as UI Component
    participant QC as Query / Fetch Layer
    participant Mutex as 401 Token Refresh Mutex
    participant API as Backend API / BFF

    UI->>QC: Request Data (with AbortSignal)
    QC->>API: GET /api/v1/claims (X-Request-ID, traceparent)
    API-->>QC: 401 Unauthorized (Access Token Expired)
    QC->>Mutex: Acquire Single-Flight Refresh Lock
    Note over Mutex: Concurrent 401s queue behind 1 promise
    Mutex->>API: POST /api/auth/refresh (HttpOnly Cookie)
    API-->>Mutex: 200 OK (Rotated Session / Token)
    Mutex-->>QC: Release Queue & Replay Request
    QC->>API: Retry GET /api/v1/claims
    API-->>QC: 200 OK (JSON Payload)
    QC-->>UI: Zod-Validated & Adapted ViewModel
```

Every production frontend API client must specify:
1. **Single-Flight `401` Token Refresh Mutex:** When 8 parallel requests hit an expired access token simultaneously, **exactly 1** refresh request executes while the other 7 wait on that shared Promise and replay transparently upon success (preventing refresh-token rotation lockouts).
2. **Automatic `AbortController` Cancellation:** Cancel in-flight fetches automatically when a component unmounts, a route changes, or a newer search keystroke supersedes an older query (preventing out-of-order race-condition overwrites).
3. **Idempotency-Aware Retries & Backoff:**
   - `GET` / `HEAD` / `OPTIONS`: Exponential backoff + full jitter (`300ms -> 900ms -> 2700ms`, max 3 attempts) on network drop, `429` (respecting `Retry-After` header!), `502`, `503`, `504`. Never retry `400`/`401`/`403`/`404`/`422`.
   - `POST` / `PATCH` / `DELETE`: **Never auto-retry** unless an explicit **`Idempotency-Key` (UUIDv4)** header is generated per user intent and persisted across retries!
4. **Correlation & Observability Headers:** Attach `X-Request-ID` / W3C `traceparent`, `Accept-Language`, and client `X-App-Version` (enabling backend version-deprecation warnings).
5. **Large File Upload & Download Engineering:** Direct-to-object-storage (S3/GCS presigned multipart or `tus` resumable upload) with progress bar, pause/resume, client-side MIME/magic-byte & size pre-check, and streaming downloads.

---

## 8. API Data Handling, Validation, Normalization & Cache Lifecycle

1. **Zero-Trust Runtime Schema Validation at the Boundary:**
   - TypeScript types vanish at runtime! Validate critical API responses with **`Zod` / `Valibot`** (or generated schemas from `openapi-typescript`) at the network adapter boundary.
   - Log schema mismatches to telemetry with field diffs and fall back gracefully instead of letting `undefined.map()` crash the React tree.
2. **DTO-to-ViewModel Anti-Corruption Layer (ACL):**
   - Transform raw backend DTOs into clean UI domain models at the API layer:
     - **Money & Precision Math:** Represent currency in integer minor units (`amount_cents: 149900`) or `Decimal.js` / `BigInt` — **never** IEEE-754 floating-point math (`0.1 + 0.2 !== 0.3`).
     - **Dates & Timezones:** Keep transport strictly UTC ISO-8601 (`2026-12-14T13:15:00Z`); format at render edge with `Intl.DateTimeFormat` using user/workspace timezone.
     - **Null/Optional Normalization:** Normalize nullable backend arrays/strings into predictable defaults (`items: dto.items ?? []`).
3. **Cache Key Hierarchy & Tenant Isolation:**
   - Structure query keys hierarchically starting with **`tenantId`**: `['org', orgId, 'claims', 'list', { status, cursor }]`.
   - Configure `staleTime` per resource volatility (e.g., `staleTime: 5 * 60_000` for static config/enums; `staleTime: 15_000` for active operational lists; `staleTime: 0` for financial balances).
4. **Optimistic Updates & Rollback Protocol:**
   - On mutation start (`onMutate`): cancel outgoing refetches for affected keys -> snapshot previous cache value -> apply optimistic update -> on error (`onError`), restore snapshot and show actionable toast -> on settle (`onSettled`), invalidate target query key.
5. **Security Purge on Logout / Tenant Switch:**
   - Clearing auth state alone is a critical security bug if `queryClient`, `IndexedDB`, `sessionStorage`, or Service Worker runtime API caches retain the previous user/tenant's records! Always execute an atomic `purgeAllClientCaches()` on logout or `401` session termination.

---

## 9. Lazy Loading, Code Splitting & Progressive Delivery

1. **Four Levels of Code Splitting:**
   - **Route-Level Splitting:** Every non-entry route loaded via framework lazy router (`React.lazy` / dynamic route modules) wrapped in a layout-preserving `<Suspense>` skeleton.
   - **Heavy-Component Splitting:** Defer rich editors (`Monaco`, `TipTap`, `Quill`), visualization engines (`Mermaid`, `Cytoscape`, `ECharts`, `Three.js`), and PDF/CSV exporters until their tab/drawer is activated.
   - **Below-the-Fold / On-Demand Libraries:** Dynamically `await import('xlsx')` inside the click handler of `"Export Excel"` so `0 KB` of export code loads for the 95% of sessions that never click export!
   - **Role & Feature-Flag Splitting:** Load Admin/Audit/Debug consoles dynamically only after verifying admin role so regular users neither download nor expose internal admin bundle strings.
2. **Eliminating `<Suspense>` & Network Waterfalls (*Render-as-You-Fetch*):**
   - **Anti-Pattern (Fetch-on-Render Waterfall):** Download Route JS Chunk -> Mount Component -> Start API `fetch()` -> Download Child JS Chunk -> Start Child API `fetch()`.
   - **Enterprise Pattern:** Router route-loader triggers **Code Chunk download + Primary Data fetch in parallel** on route transition (or hover/pointerdown intent!).
3. **Intelligent Prefetching & Browser Speculation Rules API:**
   - **Viewport & Intent Prefetch:** Prefetch visible sidebar/nav route chunks during idle time and trigger data prefetch on `onPointerEnter` (`>80ms` hover) or `onPointerDown`.
   - **Speculation Rules API (`<script type="speculationrules">`):** For multi-page / SSR navigations, use browser-native `prefetch` / `prerender` with `eagerness: "moderate"` on high-probability journeys, guarding analytics/WebSockets behind `document.prerendering` checks.
4. **Media & Third-Party Embed Lazy Loading Rules:**
   - **Golden LCP Rule:** **NEVER** put `loading="lazy"` on the above-the-fold Hero/LCP image! Use `fetchpriority="high"` and `decoding="sync"` on the LCP element.
   - **Below-the-Fold Media:** Use native `loading="lazy" decoding="async"` with explicit `width`, `height`, or CSS `aspect-ratio`, modern `AVIF`/`WebP` `srcset`, and BlurHash/LQIP placeholders.
   - **Third-Party Script Facades:** Replace heavy chat widgets, maps, and video players with a `2 KB` static HTML/SVG facade that loads the real 3rd-party SDK only on first hover/click (`partytown` / worker offload for analytics).

---

## 10. Performance Optimization & Core Web Vitals Engineering

### A. Quantitative Frontend Performance SLA Budgets

| Metric | Good Target | Enterprise Budget | Primary Engineering Levers |
| :--- | :---: | :---: | :--- |
| **LCP** *(Largest Contentful Paint)* | `<= 2.5s` | `<= 1.8s` (p75) | SSR/SSG initial HTML, CDN edge TTFB, `fetchpriority="high"` on LCP asset, zero render-blocking CSS/JS, inline critical CSS. |
| **INP** *(Interaction to Next Paint)* | `<= 200ms` | `<= 100ms` (p75) | Zero main-thread tasks `> 50ms`, `scheduler.yield()`, Web Workers, list virtualization, lean input handlers. |
| **CLS** *(Cumulative Layout Shift)* | `<= 0.10` | `<= 0.02` (p75) | Reserved `aspect-ratio` / skeleton heights, font metric overrides, never injecting banners above existing content without reserved slot. |
| **Initial JS Bundle (Critical Path)** | `<= 170 KB` gzip | `<= 130 KB` brotli | Tree-shaking, banning barrel `index.ts` re-export chains, dynamic imports, lightweight dependencies (`date-fns`/native `Intl` over `moment`). |

### B. Main-Thread, Memory & Rendering Optimization Techniques
1. **Breaking Long Animation Frames (LoAF) for Sub-100ms INP:**
   - Paint immediate visual feedback (active state / input character) synchronously, then yield via `await scheduler.yield()` (fallback `setTimeout(0)`) or React `startTransition` before executing heavy filtering/re-renders.
2. **Web Workers & WebAssembly (WASM) Offloading:**
   - Move AST/SQL/Markdown parsing, CSV/JSON crunching (`>5 MB`), client-side search indexing, image compression, cryptographic hashing, and graph auto-layout (`ELK`/`Dagre`) off the UI thread into dedicated **Web Workers** via `Comlink`.
3. **DOM Virtualization & Canvas Culling:**
   - Any list, table, log viewer, or tree capable of exceeding **`100` rows** must use windowing (`@tanstack/react-virtual`) or CSS `content-visibility: auto; contain-intrinsic-size: ...` so DOM node count stays flat (`< 1,500` nodes per view).
   - Node-graph / whiteboard canvases exceeding `150` nodes must implement viewport frustum culling + Level-of-Detail (LOD: hiding micro-badges when zoomed out `< 0.5x`).
4. **Preventing Re-Render Storms & Barrel-File Bloat:**
   - Split high-frequency values (mouse coordinates, scroll offset, live timer) out of top-level React Contexts; use CSS variables or external store subscriptions (`useSyncExternalStore` / Zustand selectors).
   - **Ban deep barrel files (`components/index.ts` exporting 80 components):** one import pulls the entire module graph into memory, crippling Vite dev-server boot and chunk splitting.

---

## 11. Frontend Security & Client-Side Threat Mitigation

> [!CAUTION]
> **Fundamental Security Law:** Everything shipped to the browser (`HTML`, `JS` bundles, `VITE_*`/`NEXT_PUBLIC_*` env vars, local storage, hidden UI buttons, client route guards) is **100% public and inspectable/modifiable by an attacker**. Client checks are UX; server checks are security.

### Complete Client-Side Security Planning Checklist (OWASP Aligned)

1. **XSS & Dangerous DOM Sink Elimination:**
   - Never render untrusted strings, Markdown, or LLM output into `dangerouslySetInnerHTML` / `v-html` / `innerHTML` without sanitizing through **`DOMPurify`** (configured to strip `<script>`, `onload`/`onerror`, `<foreignObject>`, and `javascript:`/`data:text/html` URIs).
   - Enforce **W3C Trusted Types** (`Content-Security-Policy: require-trusted-types-for 'script'`) so accidental raw string assignment to DOM sinks throws a `TypeError` immediately.
   - Validate all dynamic `<a href={url}>` and `<img src={url}>` protocols (`https:` / `http:` / `mailto:` only).
2. **Strict HTTP Security Headers & CSP:**
   - **Nonce/Hash CSP:** `default-src 'self'; script-src 'self' 'nonce-<per-request>' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; connect-src 'self' https://api.yourdomain.com;`
   - Pair with `Strict-Transport-Security` (HSTS), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()` (enabling only what the app explicitly uses), and **Subresource Integrity (`integrity="sha384-..."`)** on any external CDN asset.
3. **Authentication, Token Storage & CSRF Defense:**
   - **Preferred Enterprise Pattern (BFF + `HttpOnly` Cookies):** Browser talks to same-site Backend-for-Frontend using `HttpOnly; Secure; SameSite=Lax` session cookies — JavaScript can **never** read or exfiltrate tokens during an XSS incident!
   - **SPA Alternative:** Keep short-lived (`5–15m`) access tokens **in JavaScript closure memory only** (never `localStorage` or `sessionStorage`!) paired with an `HttpOnly` refresh-token cookie on `/api/auth/refresh`, OAuth 2.1 + **PKCE**, and CSRF protection (`Sec-Fetch-Site` check + anti-CSRF token / custom JSON header).
4. **Zero Client Bundle Secrets & Source-Map Hygiene:**
   - CI check blocking any private API key (`OPENAI_API_KEY`, `STRIPE_SECRET_KEY`, DB URI) from `VITE_*` / `NEXT_PUBLIC_*`.
   - Upload `.js.map` source maps privately to Sentry/Datadog during CI and **delete `.map` files from public CDN deployments** so proprietary business logic is not trivially reconstructed.
5. **Multi-Tenant & Shared-Device Data Hygiene:**
   - Wipe memory stores, TanStack Query cache, IndexedDB, `localStorage`/`sessionStorage`, and Service Worker caches on logout; clear clipboard sensitive copies after timeout where applicable; add `Cache-Control: no-store` on PII/PHI responses.
6. **Supply-Chain & Dependency Hardening:**
   - Commit deterministic lockfiles (`pnpm-lock.yaml`), pin GitHub Actions/build tools, run `pnpm audit` / Socket.dev / Snyk in CI, and disable arbitrary postinstall scripts (`ignore-scripts=true` with explicit allowlist).

---

## 12. Scalability (Codebase, Multi-Team, Runtime Data & Multi-Tenant Scale)

Frontend scalability is **not** just server traffic — a frontend fails to scale in **four distinct ways**:

### A. The 4 Dimensions of Frontend Scalability

| Scalability Dimension | What Breaks at Scale | Architectural Solution to Plan |
| :--- | :--- | :--- |
| **1. Codebase Scale** *(50 -> 2,000+ components)* | Circular imports, `"spaghetti utils"`, fear of deleting CSS/components, 40s HMR builds. | Feature-Sliced Design (FSD) or Vertical Slices, linter-enforced unidirectional imports (`eslint-plugin-boundaries`), strict TypeScript (`noUncheckedIndexedAccess`), zero barrel-file chains. |
| **2. Team / Org Scale** *(1 -> 8+ parallel squads)* | Merge conflicts on shared routes/stores, blocked release trains, inconsistent UI patterns. | Monorepo (`Turborepo` / `Nx` affected builds) + `CODEOWNERS` + versioned `packages/ui` design system; adopt **Module Federation 2.0** only when `3+` squads require independent runtime deployments. |
| **3. Runtime Data Scale** *(100 -> 250,000+ records / high-rate streams)* | Browser tab freezes (`> 1 GB` RAM), GC pauses, dropped frames on live WebSocket tickers. | Cursor/keyset server pagination, virtualized lists/grids, Web Worker stream aggregation + `60fps` `requestAnimationFrame` ring-buffer flushing, bounded LRU cache eviction (`gcTime`). |
| **4. Multi-Tenant / Global Scale** *(1 -> 10,000 enterprise orgs across regions)* | Per-tenant forks, hardcoded brand/feature logic, CDN cross-tenant cache leaks. | Build-once runtime tenant configuration, tenant-prefixed cache keys, OpenFeature entitlement flags, Multi-CDN immutable static assets + regional API routing. |

### B. Choosing Between Modular Monolith, Monorepo, Islands & Micro-Frontends
- **Modular Monolith (Single Repo, Feature-Sliced):** Best default for `1–15` frontend engineers. Zero distributed-frontend operational tax.
- **Monorepo (`Turborepo` / `Nx`):** Best when sharing a Design System, API client, and Design Tokens across multiple apps (`web-app`, `admin-portal`, `marketing-site`, `mobile-app`) with atomic type-checking.
- **Islands Architecture:** Best when **page load speed & Core Web Vitals** on content/commerce pages are the #1 bottleneck.
- **Micro-Frontends (`Module Federation 2.0`):** Reserve strictly for **organizational decoupling** (`20+` engineers across autonomous domain squads needing independent deploy pipelines). Enforce a shared host contract for Auth, Router events, OpenTelemetry context, and CSS variable tokens.

---

## 13. Stability, Resilience, Fault Tolerance & Self-Healing UI

A commercial frontend must survive **bad API payloads, mid-session deployments, flaky mobile Wi-Fi, browser extensions, and crashed widgets** without losing the user's work.

### A. 3-Tier Error Boundary Hierarchy
Never rely on a single root error boundary (which turns one crashed chart widget into a full-app white screen of death):
1. **Tier 1 — App Shell Error Boundary:** Catches catastrophic boot failures; renders branded emergency recovery page with `"Reload App"`, `"Clear Local Cache & Reload"`, and correlation support ID.
2. **Tier 2 — Route / Page Error Boundary:** Isolates a broken page while keeping the **Sidebar, Header, Workspace Switcher, and Navigation** alive so the user can click away to another route.
3. **Tier 3 — Widget / Panel Error Boundary:** Wraps independent dashboard charts, AI sidebars, Mermaid previews, and 3rd-party embeds so a single widget failure renders an inline `"Widget unavailable — Retry"` card.

### B. Deployment Version Skew & `ChunkLoadError` Self-Healing
- **The Production Trap:** User opens Tab v1.4 at 9:00 AM. Team deploys v1.5 at 10:00 AM (new chunk hashes; old chunks purged or HTML shell updated). User clicks `"Billing"` lazy route at 10:05 AM -> `Failed to fetch dynamically imported module` / `ChunkLoadError`!
- **Mandatory Recovery Protocol:**
  1. Keep `N-1` previous hashed static chunks live on CDN for `24–72 hours` after every deploy.
  2. Intercept `vite:preloadError` / `ChunkLoadError` in the route Error Boundary: persist any dirty form draft to `sessionStorage`, set a one-time `sessionStorage` reload guard (`chunk_reload_attempted_v1.5` to prevent infinite reload loops!), and seamlessly hard-navigate to the target URL so the browser loads the fresh `index.html`.
  3. Poll `/version.json` (or inspect `X-App-Version` API response header) in the background and show a non-intrusive `"New version available — Refresh to update"` toast on next route navigation.

### C. Draft Preservation, Kill Switches & Hydration Stability
- **Zero-Data-Loss Draft Auto-Save:** Persist long forms, rich-text documents, and visual canvas edits locally (`IndexedDB` / `sessionStorage` keyed by `[userId, tenantId, entityId]`) with a `"Restored unsaved draft from 2m ago (Discard)"` banner after crashes or accidental reloads.
- **Runtime Kill Switches (`OpenFeature`):** Wrap risky new UI flows, heavy WebSocket streams, and AI features behind server-togglable feature flags so incidents can be mitigated in **< 10 seconds** without waiting for a rebuild/redeploy.
- **SSR Hydration & Extension Resilience:** Avoid `new Date()`, `Math.random()`, or `window` reads during initial SSR render pass; guard root hydration against DOM mutations injected by password managers, Grammarly, and Google Translate extensions.

---

## 14. Forms, Complex Data Entry & Validation Architecture

Forms are where enterprise revenue and operational accuracy live or die:
1. **Schema-First Single Source of Truth:** Share or mirror `Zod` / `Valibot` schemas with backend contracts paired with headless form controllers (`React Hook Form`, `TanStack Form`, `VeeValidate`) using uncontrolled/fine-grained subscriptions so typing in a 60-field enterprise form causes **zero** whole-form re-renders.
2. **Validation Timing UX (*Reward Early, Punish Late*):**
   - Do **not** show red `"Invalid email"` errors on the very first keystroke!
   - Validate field first on **`onBlur`** (or `onSubmit`), and once a field is marked invalid, switch that field to **`onChange`** re-validation so the red error clears *immediately* as soon as the user fixes it.
3. **Async & Server-Side (`422` / `409`) Error Mapping:**
   - Debounce async uniqueness checks (`slug`, `email`, `NPI`) with `AbortController`.
   - Map structured backend `422` field errors (`{ fieldErrors: { "lineItems.2.amount": "Exceeds plan cap" } }`) directly onto nested array fields and auto-scroll/focus the first invalid input (`shouldFocusError: true`).
4. **Multi-Step Wizards & Complex Inputs:**
   - Persist step payloads across reloads; allow non-destructive backward step navigation; validate per-step schemas before advancing; support paste/CSV-import for repeatable line-item tables; format masked inputs (currency, phone E.164, IBAN, dates) without breaking cursor caret position.

---

## 15. Component Architecture, Headless Primitives & Accessibility (WCAG 2.2 AA)

### A. Component Engineering Rules
- **Separate Behavior/Accessibility from Visual Styling:** Build interactive primitives (`Dialog`, `Combobox`, `Select`, `Tabs`, `Menu`, `Tooltip`, `DatePicker`) on battle-tested **Headless UI primitives** (`Radix UI`, `React Aria`, `Ark UI`) styled via semantic tokens — never hand-roll naive `<div onClick>` dropdowns lacking keyboard/ARIA semantics.
- **Composition over Prop Explosion:** Prefer compound components (`<Card><Card.Header /><Card.Body /></Card>`) over 35 boolean props (`hasHeaderButton`, `hideFooterDivider`, `isCompactSecondary`).
- **Portal, Stacking & Focus Containment:** Render modals/popovers in portals using the locked z-index scale, lock background scroll (`overscroll-behavior: contain`), trap `Tab` focus inside active modals, and restore focus to the exact trigger button upon close.

### B. Mandatory WCAG 2.2 Level AA Planning Checklist
- **Semantic Landmarks & Headings:** `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, logical `<h1> -> <h2> -> <h3>` outline, and a `"Skip to main content"` link as the first focusable element.
- **Target Size Minimum (`SC 2.5.8` — New in WCAG 2.2):** Every pointer target (icon buttons, close `X`, pagination, tag chips) has a clickable hit box of at least **`24 x 24 CSS px`** (`44 x 44 px` recommended on mobile touch) or equivalent non-overlapping spacing.
- **Focus Not Obscured (`SC 2.4.11` — New in WCAG 2.2):** High-contrast `:focus-visible` ring (`>= 3:1`) is never hidden behind sticky headers, sticky footers, or floating chat widgets (configure CSS `scroll-padding-top` / `scroll-padding-bottom` matching sticky bar heights!).
- **Single-Pointer Alternative to Dragging (`SC 2.5.7` — New in WCAG 2.2):** Every drag-and-drop interaction (Kanban cards, sortable lists, canvas wires, sliders) provides a single-click/keyboard alternative (`Move Up/Down`, `"Move to column..."` menu, direct track click / `+/-` buttons).
- **Accessible Authentication (`SC 3.3.8` — New in WCAG 2.2):** Never block password paste! Set explicit `autocomplete="username"`, `autocomplete="current-password"`, `autocomplete="new-password"`, and `autocomplete="one-time-code"`, and support Passkeys / SSO / Magic Links.
- **Dynamic Live Announcements:** Announce async toast feedback, form error summaries, and streaming AI status completions via `aria-live="polite"` / `role="status"` (and `role="alert"` for critical errors).
- **Zoom & Reflow (`SC 1.4.10`):** Layout reflows cleanly at **`200%` and `400%` browser zoom** (`320px` effective width) without two-dimensional horizontal scrolling or clipped controls.

---

## 16. Internationalization (i18n), Localization (l10n) & Bidirectional RTL Layout

Even if v1 launches in English, retrofitting i18n/RTL later costs `10x` more than locking three low-cost rules upfront:
1. **Externalized ICU MessageFormat Strings:** Zero concatenated UI strings (`"You have " + count + " items"` breaks plural rules in Polish/Arabic/Japanese). Use ICU plurals/selects (`{count, plural, =0 {No items} one {# item} other {# items}}`) with lazy-loaded per-locale JSON chunks.
2. **CSS Logical Properties Everywhere (Automatic RTL Readiness):**
   - Replace physical `margin-left`/`padding-right`/`left`/`text-align: left` with **CSS Logical Properties** (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, Tailwind `ms-*` / `pe-*` / `start-*`). Setting `<html dir="rtl" lang="ar">` then mirrors the entire UI layout automatically!
   - Mirror directional icons (back/forward arrows, chevrons) in RTL while keeping universal icons (checkmarks, clocks, media play) un-mirrored.
3. **Locale-Native Formatting & Text Expansion Buffer:**
   - Format all numbers, currencies, units, relative times, and sort collations via native **`Intl`** APIs (`Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.Collator`).
   - Design buttons, tabs, and table headers to tolerate **`+35%` text length expansion** (German/French/Spanish) and taller line-heights (Thai/Devanagari/Arabic) without fixed-pixel clipping.

---

## 17. AI-Native, Generative UI & Real-Time Streaming Patterns

Modern applications increasingly embed AI copilots, structured extractors, and autonomous tool-calling agents directly into the frontend workflow:

1. **Three Generative UI (GenUI) Tiers:**
   - **Controlled GenUI (Recommended for Enterprise):** Backend LLM calls typed tools whose structured outputs map `1:1` to pre-built, design-system-verified UI components (`<ClaimAppealDiffCard />`, `<SqlPreviewWidget />`).
   - **Declarative Schema GenUI:** Agent emits constrained UI layout JSON rendered by a safe whitelisted component registry.
   - **Sandboxed Open GenUI (`MCP Apps` / Artifacts):** Untrusted dynamic HTML/charts/widgets render inside a CSP-locked, sandboxed `<iframe>` communicating over typed JSON-RPC `postMessage`.
2. **Streaming UX & Scroll Physics:**
   - Stream tokens/events over SSE (`AG-UI` / Vercel AI SDK data stream) showing immediate phase indicators (`Searching schema...` -> `Drafting appeal...`) before the first token arrives.
   - **Smart Auto-Scroll Lock:** Auto-scroll during streaming *only* while the user is pinned near the bottom; the instant the user scrolls upward to read earlier lines, disengage auto-scroll and display a floating `"Jump to live output ↓"` pill.
   - Always expose an instant **`Stop Generating`** button wired to `AbortController.abort()`, plus `Retry` and `Edit / Branch` controls.
3. **Human-in-the-Loop (HITL) Approval & Grounding UX:**
   - Any mutating or destructive AI tool call must pause in a `PENDING_APPROVAL` UI card displaying a **human-readable before/after diff** of affected records, explicit `Approve` / `Edit Parameters` / `Reject` actions, and source citation chips linking every AI claim back to the underlying document/record.

---

## 18. Cross-Platform Frontend Specifics (PWA, Mobile & Desktop)

When the frontend target extends beyond desktop browsers, plan these platform-specific requirements upfront:

| Requirement Area | Mobile (`React Native / Expo`, `Flutter`) | Desktop (`Tauri v2`, `Electron`) | PWA / Installable Web |
| :--- | :--- | :--- | :--- |
| **Viewport & Input Physics** | Safe-area insets (notch / home indicator), `KeyboardAvoidingView` so virtual keyboard never covers submit buttons, haptic feedback, pull-to-refresh. | Multi-window state sync, native OS menu bar & system tray, window bounds restore, file-system drag-in/out. | `display: standalone` manifest, iOS/Android install prompt UX, touch overscroll containment. |
| **Secure Credential Storage** | Hardware-backed **iOS Keychain / Android Keystore** (`expo-secure-store`) + FaceID/TouchID/Biometric gate. | OS Credential Locker / Keychain plugin (never plaintext JSON in app data folder). | `HttpOnly` cookies; WebAuthn Passkeys for biometric re-auth. |
| **Native Bridge / IPC Security** | Abstract native modules behind typed domain ports; audit Expo config plugins & permissions (`NSCameraUsageDescription`). | **Zero-Trust IPC:** `contextIsolation: true`, `nodeIntegration: false`, Tauri Capability JSON allowlists, Zod validation on both sides of IPC commands. | Service Worker scope restrictions & strict HTTPS requirement. |
| **Updates & Distribution** | App Store / Play Store binary releases + signed OTA JS bundle hotfixes (respecting store policy boundaries) + `minSupportedAppVersion` force-upgrade modal. | Code-signed & notarized binaries (`DMG`/`MSI`/`AppImage`) + cryptographic signature-verified auto-updater. | Service Worker `skipWaiting` prompt (`"Update ready — Reload"`), never silently mid-session! |

---

## 19. SEO, Metadata, Social Discovery & Modern Web Platform APIs

*(Required whenever any route is public, shareable, or marketing/marketplace-facing; omit for strictly private internal workstations.)*
- **Crawlable HTML & Dynamic Metadata:** Server/static render public pages with unique `<title>`, `<meta name="description">`, canonical `<link rel="canonical">`, `hreflang` alternates, and dynamic OpenGraph / Twitter Card preview images (`og:image`).
- **Structured Data (`JSON-LD`):** Emit Schema.org `Organization`, `Product`, `SoftwareApplication`, `Article`, or `BreadcrumbList` JSON-LD blocks.
- **Crawl Governance:** Automated `sitemap.xml`, environment-aware `robots.txt` (forcing `X-Robots-Tag: noindex, nofollow` on all `staging` / PR preview URLs so staging never pollutes Google search!).
- **Progressive Web Platform Capabilities:** View Transitions API (`document.startViewTransition` for smooth morphing), Web Share API, Async Clipboard API, File System Access API, Badging & Web Push Notifications (requested contextually on user action, never on cold page load!).

---

## 20. Observability, OpenTelemetry RUM, Analytics & Privacy

You cannot optimize or stabilize what you cannot observe in real users' browsers:
1. **Real User Monitoring (RUM) & Field Web Vitals:** Collect p75/p95 `LCP`, `INP` (with LoAF attribution scripts), `CLS`, and `TTFB` segmented by route, device memory/CPU class, country, and app release version.
2. **Distributed End-to-End Tracing (`OpenTelemetry`):** Propagate W3C `traceparent` headers from frontend user interactions (`button_click:submit_claim`) through API gateways to backend DB spans, using head/tail sampling on high-frequency events while capturing `100%` of error traces.
3. **Structured Error & Crash Reporting:** Capture unhandled promise rejections, React Error Boundary stacks, network `5xx`s, and Zod contract drift errors with **private CI-uploaded source maps**, release tags, and last-20 user interaction breadcrumbs.
4. **Privacy-Safe Session Replay & Consent Governance:** Default DOM text/inputs in session replay tools to **`maskAllInputs: true`** plus explicit `.pii-redact` / `data-sentry-mask` attributes for PHI/financial fields; gate non-essential analytics/replay cookies behind region-aware GDPR/CCPA consent banners.

---

## 21. Frontend Testing Strategy (The Testing Trophy) & CI Gates

```mermaid
flowchart LR
    S["1. Static Gate (TypeScript strict + ESLint Boundaries + Contrast)"] --> U["2. Unit Tests (Vitest: Domain Logic, FSMs, DTO Adapters)"]
    U --> I["3. Integration Tests (Testing Library + MSW: All 11 UI States)"]
    I --> V["4. Visual & A11y Audits (Playwright Snapshots + axe-core)"]
    V --> E["5. Critical E2E (Playwright: Auth, Revenue Flows, Mobile, Offline)"]
```

- **Test User-Visible Behavior, Never Internal Implementation:** Query elements by accessible role/label (`getByRole('button', { name: /submit claim/i })`), never brittle CSS classes or internal React state.
- **Network-Boundary Mocking via `MSW` (Mock Service Worker):** Intercept actual `fetch` requests using OpenAPI-aligned fixtures to deterministically test all **11 UI states** (`200`, empty `[]`, `401` token refresh mutex, `403`, `422` field errors, `500` retry, `3000ms` skeleton).
- **Automated Quality Gates in CI:** Block PR merge if `tsc --noEmit` fails, architectural layer boundaries are violated, `axe-core` finds WCAG 2.2 AA violations, critical Playwright journeys fail, or initial JS bundle exceeds its `size-limit` budget.

---

## 22. Build Tooling, Environment Governance & Deployment Architecture

1. **Build-Time vs Runtime Environment Validation:** Validate every `VITE_*` / `NEXT_PUBLIC_*` variable at build/startup using a strict Zod schema (`@t3-oss/env` pattern) so missing or malformed URLs fail the build immediately rather than breaking in production.
2. **Two-Tier HTTP Caching Architecture (Zero Stale Deploys):**
   - `index.html`, `sw.js`, `version.json`: **`Cache-Control: no-cache, no-store, must-revalidate`** (always serves latest release pointer).
   - Content-hashed static assets (`/assets/index-CQSolyUZ.js`, `.css`, `.woff2`): **`Cache-Control: public, max-age=31536000, immutable`** (1-year edge/browser cache, zero revalidation latency).
3. **Ephemeral PR Previews & Progressive Rollouts:** Every pull request deploys an isolated preview URL (with mocked or isolated branch backend) for automated Playwright + stakeholder design review, followed by canary / feature-flagged production activation.

---

## 23. Actionable Planning Template & TruQalis Studio Gap Matrix

### A. Master Frontend Project Requirements Checklist (Use Before Coding)

| Planning Category | Key Questions / Specs Every Frontend Plan Must Lock |
| :--- | :--- |
| **1. Runtime & Topology** | Target platforms (`Web SPA/SSR/RSC/Islands`, `Mobile`, `Desktop`)? Folder methodology (`FSD` / `Vertical Slices` / `Monorepo` / `MFE`)? |
| **2. Navigation & Guards** | Route tree & nested shells? URL-backed modals/drawers? Auth/RBAC/Entitlement guards? `?returnTo=` safe redirect? Unsaved-form blocker? Deep links? |
| **3. 11-State UX Contract** | For each screen: Skeleton geometry? FTUE empty vs Filtered empty? Optimistic actions? `422` field errors vs `500` widget retry card? Read-only state? |
| **4. Design System & Colors** | W3C 3-tier semantic tokens? `OKLCH` scales? Light/Dark/High-Contrast/Tenant themes? WCAG 2.2 (`4.5:1`) + APCA contrast? Z-index scale? `@container` rules? |
| **5. State & Forms** | Which data lives in Server Cache (`TanStack Query`), URL (`searchParams`), Local UI, Global Store (`Zustand`), Statechart (`XState`), or Local-First DB (`Dexie`)? Form `Zod` schemas & draft auto-save? |
| **6. Events & Shortcuts** | Keyboard shortcuts (`Cmd+K`, `Esc` stack)? IME `isComposing` guard? Debounce/rAF throttle limits? `BroadcastChannel` multi-tab logout/tenant sync? Analytics event schema? |
| **7. API Transport & Data** | Protocol (`REST`/`GraphQL`/`SSE`/`WS`)? Single-flight `401` refresh mutex? `AbortController` cleanup? `Idempotency-Key` retries? `Zod` response validation? `amount_cents` / UTC `Intl` adapters? Logout cache purge? |
| **8. Lazy Loading & CWV** | Route + heavy-widget + on-click library splitting? LCP `fetchpriority="high"` (not lazy!)? Speculation Rules / hover prefetch? Virtualization (`>100` rows) & Web Worker offloads? Budgets (`LCP<=1.8s`, `INP<=100ms`, `CLS<=0.02`)? |
| **9. Security & Privacy** | CSP nonces + Trusted Types + `DOMPurify`? `HttpOnly` BFF cookies / memory-only tokens (zero `localStorage` JWTs)? Zero client secrets? Public source maps stripped? Replay PII masking? Desktop IPC capability allowlists? |
| **10. Stability & Verification** | 3-tier Error Boundaries? `ChunkLoadError` skew recovery? OpenFeature kill switches? OpenTelemetry `traceparent` RUM? `Vitest` + `MSW` + `axe-core` + `Playwright` CI gates? |

---

### B. Direct Mapping to TruQalis Studio (Current Coverage vs. Future `75%+` Upgrade Opportunities)

Cross-checking this complete 23-pillar frontend taxonomy against TruQalis's current [screenFlowUtils.js](file:///d:/TruQalis/client/src/pages/screenflow/screenFlowUtils.js), [FrontendStackModal.jsx](file:///d:/TruQalis/client/src/pages/screenflow/FrontendStackModal.jsx), and [AgentConfigModal.jsx](file:///d:/TruQalis/client/src/components/AgentConfig/AgentConfigModal.jsx):

| Frontend Pillar | Already Covered in TruQalis Today | High-Impact Additions for Your Future `75%+` Upgrade |
| :--- | :--- | :--- |
| **Stack, Folder & Barrel Rules** | **Strong:** 6 stack presets (`React`, `Next.js RSC`, `Vue/Nuxt`, `Angular Signals`, `Flutter`, `React Native`), folder structure, SSR boundary, barrel-file ban, CLI build/test commands in `Agent Config`. | Add `Feature-Sliced Design (FSD)`, `Islands (Astro)`, `Desktop (Tauri/Electron)`, and `Micro-Frontend (Module Federation 2.0)` presets + automatic sync between `Agent Config` and `User Flow -> Stack & Style`. |
| **User Flow, Guards & Screen Layers** | **Good:** Visual screen graph, route paths, `LayoutWrapper`, `authRequired`, `allowedRoles`, `unauthorizedRedirect`, transitions (`trigger`, `guard`), and 5 module layers (`visualLayout`, `events`, `apiIntegration`, `dynamicContent`, `performance`). | Add **URL State schema** (`?queryParams` owned by screen), **Dirty-Form Navigation Blocker** flag, **Mobile/Desktop Navigation Type** (`Stack`/`Tab`/`Sheet`/`DeepLink`), and **Intercepting Modal/Drawer Route** mode. |
| **UI State Matrix** | **Partial (4 of 11 states):** Checkboxes for `loadingSkeleton`, `emptyState`, `errorBoundary`, `optimisticUpdates`. | Expand to cover **Filtered-Empty**, **Streaming/Partial**, **422 Field Validation vs 500 Retry Card**, and **Read-Only / Permission-Locked** states. |
| **Colors & Design Tokens** | **Basic free-text:** `visualLayout.colors`, `visualLayout.typography`, `figmaRef`, and `designTokensPath` in `Agent Config`. | Structured **Semantic Design Token & OKLCH Theme Builder** (Light/Dark/Tenant palette, status triplets, typography scale, z-index scale, WCAG/APCA contrast auto-check, exportable `tokens.css` / `tokens.json`). |
| **State Management & Forms** | **Basic free-text:** `dynamicContent.bindingRules` & `formStepPreserve`. | Explicit **6-Bucket State Assignment** per screen (`Server Query Keys`, `URL Params`, `Global Store Slice`, `XState Machine`, `Offline Draft Persistence`) + **Form Schema Linker** bound to `Database` / `API` fields. |
| **API Calls, Data & Resilience** | **Good endpoint linking:** Screen -> `apiIntegration.endpoints`, plus `Idempotency-Key` & error envelope in `Agent Config`. | Per-project **Frontend Network Client Contract** (`Auth Mode: BFF HttpOnly Cookie vs Memory Token`, `Single-Flight 401 Mutex`, `AbortController`, `Zod Boundary Validation`, `Logout Cache Purge`). |
| **Lazy Loading, CWV & Stability** | **Basic free-text:** `performance.rules` + global p95/WCAG targets in `Agent Config`. | Per-screen **Lazy Split & LCP Priority** toggle (`Eager Entry` vs `Lazy Chunk` vs `Prefetch on Hover`, `Virtualize List > 100 rows`, `Web Worker Offload`) + project-wide **`ChunkLoadError` Skew Recovery & 3-Tier Error Boundary** contract. |
| **Client Security & Observability** | **Good baseline in `Agent Config`:** PII redaction, `traceId` header, WCAG target, Playwright/Vitest locks. | Explicit **Frontend Security & RUM Profile** (`CSP Nonce + Trusted Types`, `DOMPurify for Markdown/AI`, `BroadcastChannel Multi-Tab Logout`, `Session Replay PII Masking`, `Initial JS Bundle KB Budget`). |
