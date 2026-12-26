# UserFlow Tool (`ScreenFlowPage`) — Visual User Journey Studio

The **UserFlow Tool** (`/screens/:id`) is TruQalis's multi-view visual user-journey studio. It lets founders, product managers, designers, and engineers plan every screen, modal, role handoff, and navigation trigger across **4 synchronized views** without re-drawing diagrams — while syncing cleanly with **AI Connection (MCP)** so coding agents build exact frontend routes and UI states.

---

## 1. The 4 Synchronized Visual Views

All 4 tabs in the top switcher render the exact same underlying project flows so you can switch perspectives instantly:

| Tab | Default? | What It Shows | Best Used For |
| :--- | :---: | :--- | :--- |
| **1. Behavior Diagram** | **Default** | Clean state-transition flow cards with `INITIAL` badges, explicit URL routes, orthogonal rounded connectors, transition event pills (`AUTH_SUCCESS`), and cross-flow jumps (`↗ Target Flow`) | Fast engineering flow design, state transitions, and verifying navigation events |
| **2. Wireflow** | — | Octopus.do-style miniature UI screen mockups displaying color-coded **Content Bricks** (Headers, Auth Forms, Steppers, Tables, CTAs) inside **Web**, **Mobile**, or **Neutral** frames with **Color Bricks**, **Dev Specs**, and **Auto-Arrange** controls | Communicating exact page layouts and user clicks to founders, clients, and designers without Figma |
| **3. Sitemap** | — | Bird's-eye top-down URL hierarchy uniting **All Flows** (or just **Current Flow**) into a single application tree, highlighting **Shared Routes** across flows with **Compact / Tree / Vertical** and **Spec Mode** controls | Auditing full-app navigation architecture, URL nesting, and multi-flow coverage |
| **4. Swimlane** | — | Horizontal actor/role bands (`Public / Guest`, `Onboarding`, `Member`, `Admin`, etc.) showing cross-role handoffs, inline role dropdown reassignment, drag-between-lanes ownership updates, and per-lane `+ Screen` creation | Spotting authentication boundaries, RBAC gaps, and multi-actor handoffs early |

---

## 2. Core Canvas Controls & Interactive Tools

- **Left Sidebar (`Flows` & `Modules`):** Create multiple independent User Flows (`+ New User Flow`), rename inline, delete any flow, or browse all screens/components inside the active flow.
- **Health Linter HUD (`Issues`):** Top-left audit pill flags dead-end screens, missing entry points, missing routes, or unconfigured UI states — click any issue to jump straight to that screen.
- **Spotlight Path:** Click **Spotlight Path** to dim unrelated branches and highlight the exact connected path from the selected module during reviews.
- **Auto-Arrange & Fit:** Powered by an off-thread ELK layout engine so complex graphs snap into clean orthogonal routes smoothly at 60fps.
- **Export Menu (`PNG`, `SVG`, `Mermaid`):** Export any of the 4 views as crisp high-resolution images or Mermaid flowchart syntax for presentations and pull requests.

---

## 3. 5-Layer Module Planner & Screen / Component Inheritance

Clicking the **pencil** icon on any card opens the **Module Plan** modal:

- **Screen / Page vs. Section / Component Inheritance:** Top-level **Screen / Page** modules define explicit URL routes (`/welcome`, `/onboarding`) and theme color swatches; child **Section / Component** modules (modals, drawers, popups) automatically inherit their parent screen's route and color.
- **1. Module Identity & Role:** Title, route, description, `Starting Point (Entry Module)` explanation, and Swimlane **Role / Persona**.
- **2. Visual Layout (14 Content Bricks):** Add, size (`Full` / `Half` / `Side`), and reorder UI bricks (`Header`, `Sidebar`, `Hero`, `Search / Filter`, `Form`, `Table / List`, `Card / Grid`, `Chart / KPI`, `Tabs`, `Accordion`, `Media / Image`, `Badge / Alert`, `Button Bar`, `Footer`) or write freeform layout notes with `@api` autocomplete.
- **3. Events & Transitions:** Define `onClick`, `onSubmit`, `onChange`, and system triggers mapped to `Navigate to Module`, `Open Popup / Modal`, `Call API`, `Update State`, `Show Toast / Alert`, or custom actions.
- **4. API Integration:** Link live endpoints from **REST API Builder** (`@api`) so frontend flows and backend contracts stay 1:1.
- **5. Dynamic Content & 5 UI States:** Track `Ideal`, `Loading`, `Empty`, `Error`, and `Auth / Guard` states plus lazy-loading and caching rules.

---

## 4. Interactive Preview & Simulation

Click **Preview** in the top-right (or the green **Play** icon on any initial screen card) to walk through your flow interactively:

- Inspect rendered layout blocks inside a browser frame alongside clickable **Module Events** on the right.
- Click outgoing transitions to advance through screens, inspect navigation history with **Back**, and verify user journeys before writing frontend code.

---

# Part 2: Developer Reference

> **For Developers:** This section maps the upgraded 4-view **UserFlow Studio** (`ScreenFlowPage`) to its React Flow + ELK Web Worker architecture, Dexie/MongoDB models, Express route, and MCP writer/chunker.

## 1. Key Codebase Files (`client/src/pages/`)

| File | Plain-English Role |
| :--- | :--- |
| `ScreenFlowPage.jsx` | Route page mounted at `/screens/:id`. Manages flow state, view-tab switching (`behavior` default, `wireflow`, `sitemap`, `swimlane`), Dexie + cloud sync, and modals. |
| `screenflow/UserFlowCanvas.jsx` | Core `@xyflow/react` (`v13.1`) zero-flicker canvas hosting all 4 views, Spotlight dimming, Health Linter HUD, Swimlane drag reassignment, and bottom floating view toolbars. |
| `screenflow/elkLayoutEngine.js` & `elkLayout.worker.js` | Off-thread `elkjs` (`v0.12`) Web Worker computing orthogonal Behavior/Wireflow graphs, Sitemap trees (`Compact`/`Tree`/`Vertical`), and Swimlane bands without blocking the main thread. |
| `screenflow/ContentBrickCard.jsx` & `wireframeParser.js` | Renders Octopus.do-style color-coded UI Content Bricks (explicit or auto-inferred from module descriptions/routes) across Web, Mobile, and Neutral frames. |
| `screenflow/CustomFlowEdges.jsx` | Custom orthogonal & bezier edge renderers with labeled event pills and cross-flow indicators. |
| `screenflow/flowHealthLinter.js` & `flowExportUtils.js` | Live structural health diagnostics (`Issues` HUD) and `html-to-image` PNG 2x / SVG / Mermaid exporters. |
| `screenflow/FlowSidebar.jsx`, `ModulePlanModal.jsx`, `ModulePreviewModal.jsx`, `LayoutSpecEditor.jsx` | Multi-flow sidebar, 5-layer Module Planner modal, interactive Preview popup, and layout brick editor. |
| `screenflow/canvasContexts.js`, `screenFlowUtils.js`, `screenflow-xyflow.css` | Memoized canvas contexts (preventing node re-renders on hover/selection), data helpers, and scoped canvas styling. |

## 2. Local Storage, Backend & MCP Sync

- **Local Dexie Store:** `db.screenFlows` (keyed by `screenFlowId = projectId`).
- **MongoDB Model (`server/models/ScreenFlow.js`) & Route (`PUT /api/screenflow/:id`):** Persists `flows: [{ id, name, modules, edges }]` alongside normalized `screens[]` (`roles`, `states`, `layoutSections`, `triggers`, `linkedEndpoints`, `linkedSlices`, `status`) and `edges[]` (`event`, `guard`, `apiEndpoint`, `uiEffect`, `label`). Note: zero React Flow runtime fields (`measured`, `selected`, `dragging`) are persisted.
- **MCP Server (`mcp/`):**
  - **Writer (`mcp/src/writers/screenFlowWriter.js` — `writeUserFlow`):** Parses `# [flow]`, `## [module]` (with `route`, `initial`, `role`, `type`, `parent`), 5-layer planner bullets (`description`, `visual` / layout bricks, `events`, `api`, `dynamic` / 5 UI states, `performance`), and `## Transitions` / `edges`.
  - **Chunker & Blueprint (`mcp/src/indexer/chunkers/screenFlow.js` & `retrieval/blueprint.js`):** Indexes and formats roles, wireframe layout bricks, UI states, linked endpoints, and transitions under `getBlueprint(section: "user_flow")`.
  - **Guidance (`mcp/src/guidance/instructions.js`):** Serves updated `writeUserFlow` syntax examples including Swimlane roles, Wireflow layout bricks, and UI states.
