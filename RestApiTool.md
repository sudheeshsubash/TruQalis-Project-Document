# REST API Builder Tool — Simple Guide

## What Is an API, and What Is This Tool?
Think of an **API** like a **restaurant waiter**:
* The **screen** a user taps on their phone or computer is the customer at the table.
* The **database** where information is saved is the kitchen.
* The **API** is the waiter carrying requests to the kitchen ("place this new order" or "show my past receipts") and bringing the right answer back.

The **REST API Builder** (`/builder/:id`) is TruQalis's 5-tab visual API contract studio where your team designs, maps, documents, and live-tests every HTTP endpoint — synced directly with your **Database Schema**, **User Flow**, **Stats**, and **AI Coding Agents (MCP)**.

---

## The 5 Workspace Tabs (+ Global API Settings)

| Tab | Default? | What You Do Here |
| :--- | :---: | :--- |
| **1. Design** | **Default** | Author complete HTTP contracts: Collections Explorer, multi-method route bar (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), clickable **4-Step Contract Strip** (`Auth → Inputs → Rules → Responses`), 5 endpoint sub-tabs, 2-way **Visual Tree \| Raw JSON** schema builder, **DB Link**, and visual/YAML Preview pane. |
| **2. API Map** | — | Visual bird's-eye architecture of your entire backend grouped into colored **Domain Frames** showing HTTP verbs, Protected/Public locks, readiness progress bars, interactive **Health Linter HUD**, **Overview \| Dev Spec** lens, **Screens & DB Flow** cross-studio lineage, inline Quick Inspector, and PNG/SVG/Mermaid export. |
| **3. Route Tree** | — | Hierarchical URL path tree branching from your API root (`/api/v1`) through collapsible namespace segments (`/auth`, `/rest`) down to individual operations in **Horizontal** or **Top-Down** layouts. |
| **4. Endpoint Flow** | — | 4-stage visual request-to-response lifecycle for the active endpoint: **1. Incoming Request** → **2. Security & Rules Gate** (with inline **Quick Auth Switch** and downward **Short-Circuit Reject** 401/400 branch) → **3. Business Logic & Linked DB Tables** → **4. Response Outcomes** (with 1-click `+ Add 400 & 401 Error Cards`). |
| **5. Tester** | — | Built-in **Live HTTP Runner & Offline Mock Simulator** with saved Environment profiles (`Localhost`, `Staging`, `Production`), Params/Auth/Headers/Body/Code tabs, live latency & CORS diagnostics, and persistent Interaction History. |

*(Click **API Settings** in the top bar anytime to configure global **Info & Servers**, **Tags**, and reusable **Models (`components.schemas`)** via the Visual Schema Tree editor.)*

---

## Key Features Explained Simply

### 1. Clean Explorer & Clickable 4-Step Contract Strip
* **Project Explorer:** Displays clean wrapped endpoint titles with colored HTTP method indicators, `+N` extra-method badges, optional **Show URL paths** toggle, and folder/tag organization.
* **4-Step Contract Strip:** Directly below the Action summary in **Design**, four clickable pills (`Auth → Inputs → Rules → Responses`) instantly surface missing authentication or missing error status codes and jump straight to the matching sub-tab.

### 2. 2-Way Visual Schema Tree (`Visual Tree | Raw JSON`) & Direct DB Link
* Inside both **Body** and **Responses**, flip losslessly between a structured **Visual Tree** (Field Name, Data Type, `OPT/REQ`, Example Value, Plain-English Description, nested objects/arrays) and **Raw JSON** (dark-mode reactive Monaco editor).
* Click **DB Link** to browse your **Database Schema Tool** tables and pull exact column names and types directly into your request/response contracts with zero typos.

### 3. Five Endpoint Sub-Tabs in Design
* **Docs:** Rich-text business rules, SLA expectations, `@ Picker` / **DB Link**, and Reference Attachments.
* **Params & Headers:** Path parameters (`:id`), query filters (`?page=&limit=`), and required headers (`Authorization`, `Idempotency-Key`).
* **Body:** Typed JSON (`Visual Tree | Raw JSON`), Multipart Form-Data, or Binary upload contracts.
* **Responses:** Multi-status response matrix (`200`, `201`, `400`, `401`, `403`, `404`, `500`) with Visual Tree or Raw JSON payloads.
* **Security & Rules:** Public vs. Bearer / API Key / OAuth2 / JWT authentication, RBAC scopes, rate limits, and optimization presets.

### 4. Built-In Live Tester & Industry-Standard Import / Export
* **Live Server Tester & Mock Mode:** Test real endpoints against Localhost, Staging, or Production with Bearer/Basic/OAuth2/JWT auth and `DELETE` body support, or return mock payloads before backend code exists.
* **1-Click cURL, OpenAPI 3.0 & Postman v2.1:** Copy ready-to-run `curl` commands for the active HTTP method, import existing OpenAPI / Postman files visually, or export standards-compliant specs anytime.

---

# Part 2: Developer Reference

> **For Developers:** This section maps the upgraded 5-tab **REST API Builder** to its frontend components, visual canvas engine, local Dexie store, Express endpoints, MongoDB model, and MCP adapters.

## 1. End-to-End Data Flow

```mermaid
flowchart LR
    Cross["UserFlow + DB Schema + QA\n(Dexie useLiveQuery)"] -.->|"Cross-Studio Lineage\n& DB Link"| UI["ApiBuilderPage.jsx\n(Workspace: Design | Map |\nTree | Flow | Tester)"]
    UI <-->|"Transactional Reads & Edits"| Dexie["Local Dexie DB\n(apiDesigns)"]
    Dexie <-->|"/api/apidesign"| API["Express Server\n(apiDesignController.js)"]
    API <-->|"Mongoose"| Mongo[("MongoDB\n(ApiDesign)")]
    Mongo <-->|"Chunker & API Writer"| MCP["MCP Server\n(api.js & apiDocWriter.js)"]
```

## 2. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/ApiBuilderPage.jsx` | Route page mounted at `/builder/:id`. Sets/restores `document.title` and mounts `ApiStudioProvider` + `Workspace` cleanly (without unused DB diagram providers). |
| `client/src/components/ApiBuilder/Workspace.jsx` | Top-level 5-tab controller (`design` default, `api_map`, `route_tree`, `endpoint_flow`, `tester`), resizable Explorer drag handle, `API Settings` trigger, and live Dexie cross-studio lineage hydration. |
| `client/src/components/ApiBuilder/ApiStudioContext.jsx` | Holds active endpoints (`widgets`), tags, `apiInfo`, `components.schemas`, escaped search regex filtering, transactional Dexie sync, toast notifications, and `saveDesign` (preserving object-map `optimizations`). |
| `client/src/components/ApiBuilder/ProjectExplorer.jsx` | Left sidebar with memoized `dirtyWidgetIds`, sanitized wrapped titles, colored method dots, `+N` badges, and `Show URL paths` toggle. |
| `client/src/components/ApiBuilder/EndpointWidget/` | Modular contract editors: `EndpointHeader.jsx` (bound to `activeMethodIndex` for cURL/spec copy), `EndpointWidget.jsx` (4-step Contract Strip), `VisualSchemaTreeEditor.jsx` (lossless 2-way Visual Tree ↔ JSON), `DocTab.jsx` (Quill `'api'`/`'silent'` dirty guard), `ParamsTab.jsx`, `BodyTab.jsx`, `ResponsesTab.jsx`, `OptimizationTab.jsx`, `JsonCodeEditor.jsx` (dark-mode `MutationObserver`). |
| `client/src/components/ApiBuilder/visual/` | Visual planning suite: `apiVisualEngine.js` (title sanitizer, auth normalizer, lossless payload tree extractor/serializer, cross-studio lineage, health linter, Mermaid & PNG/SVG export), `apiElkLayout.js` (reusing `elkLayout.worker.js`), `ApiVisualCanvas.jsx` + `ApiVisualNodes.jsx` (`API Map` & `Route Tree`), `EndpointFlowView.jsx`, and `ApiGlobalSettingsModal.jsx`. |
| `client/src/components/ApiBuilder/DatabaseFieldSelector.jsx` & `importExportUtils.js` | Leaf-column DB field picker and **OpenAPI 3.0 / Swagger 2.0 / Postman v2.1** converters. |
| `client/src/components/Simulator/RealApiTester.jsx` | Built-in HTTP runner & mock simulator (`RequestPanel.jsx`, `ResponsePanel.jsx`, `EnvironmentManager.jsx`, `HistoryPanel.jsx`), supporting `?selectedMethod=`, hoisted status/duration handling, CORS guidance, and multi-auth headers. |

## 3. Local Storage, Cloud Models & Express Routes

* **Local Browser DB (`client/src/data/db.js`):** `db.apiDesigns` (`_c_asset_05`), keyed by `apiDesignId = projectId`. Zero React Flow runtime fields are persisted.
* **MongoDB Model (`server/models/ApiDesign.js`):** Stores `apiDesignId`, `projectId`, `teamId`, `title`, `apiInfo`, `tags[]`, `widgets[]`, `components` (`schemas`, `securitySchemes`), and `compiledSchema`.
* **Express Routes (`/api/apidesign`, 25 MB `bulkJson`):** `GET /:projectId`, `POST /:projectId`, `DELETE /:projectId/:apiDesignId` (`server/controllers/apiDesignController.js`).

## 4. MCP Server Connection (`mcp/`)

* **Search Indexing (`mcp/src/indexer/chunkers/api.js`):** Indexes every `api_endpoint` and `api_schema`.
* **Blueprint Reader (`mcp/src/retrieval/blueprint.js`):** `getBlueprint(section: "api")` returns compact `apidoc` Markdown.
* **AI Write Tool (`mcp/src/writers/apiDocWriter.js`):** `writeApi` (`POST /api/v1/write/apidoc`) accepts `apidoc` Markdown or OpenAPI 3.0 JSON, merges by verb + path, rebuilds `widgets` + `compiledSchema`, and re-indexes automatically.
