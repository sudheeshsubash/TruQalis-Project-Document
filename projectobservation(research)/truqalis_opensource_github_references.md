# TruQalis — Open-Source GitHub Reference Catalog (89 Repositories)

> **Purpose:** A comprehensive, verified catalog of **89 active open-source / source-available GitHub repositories** mapped directly to **TruQalis's 7 Unified Studio Tools**, **MCP Hybrid RAG Server**, and **Client Transparency Panel**—for feature inspiration, architecture reference, or direct library/code inheritance.

---

## Summary by TruQalis Module

| TruQalis Module | Repositories Found | Top Standout References |
| :--- | :---: | :--- |
| **1. Database Schema Tool** | 15 | `drawdb-io/drawdb`, `chartdb/chartdb`, `dineug/erd-editor`, `holistics/dbml`, `liam-hq/liam` |
| **2. REST API Builder & Simulator** | 15 | `hoppscotch/hoppscotch`, `usebruno/bruno`, `Kong/insomnia`, `scalar/scalar`, `mockoon/mockoon`, `stoplightio/prism` |
| **3. Project Document, Architecture & Research** | 18 | `toeverything/AFFiNE`, `docmost/docmost`, `mermaid-js/mermaid`, `yuzutech/kroki`, `nocodb/nocodb`, `dream-num/univer` |
| **4. Project Management (Kanban, Sprint, WBS)** | 9 | `makeplane/plane`, `opf/openproject`, `Leantime/leantime`, `usekaneo/kaneo`, `plankanban/planka` |
| **5. Testing Management (QA Suites & Metrics)** | 8 | `OWASP/wstg`, `kiwitcms/kiwitcms`, `allure-framework/allure2`, `pa11y/pa11y`, `MGdaasLab/WHartTest` |
| **6. AI API Model Config & Token Cost** | 11 | `langfuse/langfuse`, `pezzolabs/pezzo`, `openlit/openlit`, `microsoft/prompty`, `Portkey-AI/models` |
| **7. MCP Hybrid RAG Server** | 7 | `headroomlabs-ai/headroom`, `xerj-org/xerj`, `MemTensor/MemOS`, `forloopcodes/contextplus`, `agentset-ai/agentset` |
| **8. Stats, Project Health & Client Portal** | 6 | `apache/devlake`, `middlewarehq/middleware`, `itflow-org/itflow`, `Panelica/pnlcs`, `Vibra-Labs/Atrium` |

---

## 1. Database Schema Tool (`DbSchemaPage.jsx`)
*Target TruQalis features: Visual SQL/NoSQL ERD canvas, DBML import/export, 9-language code generation, sample data editor, query tab.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [dbeaver/dbeaver](https://github.com/dbeaver/dbeaver) | ~52.6k | Java / Apache-2.0 | ER diagrams (reverse engineering & visual editing), SQL editor, inline data editor, 350+ SQL/NoSQL drivers. |
| [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) | ~40.5k | React, Vite, Tailwind v4, IndexedDB / AGPL-3.0 | Browser-based visual ERD canvas, SQL/DBML import/export, live DB schema import, migration generation, MCP integration. |
| [chartdb/chartdb](https://github.com/chartdb/chartdb) | ~23.2k | TypeScript, React Flow (`xyflow`), Vite / AGPL-3.0 | Interactive ERD canvas, Smart Query JSON schema import, DBML export, AI-powered cross-dialect DDL migration. |
| [dbgate/dbgate](https://github.com/dbgate/dbgate) | ~7.4k | JS, Svelte, TS / GPL-3.0 | ER diagrams, visual SQL query designer, inline table data editor, schema compare/sync, SQL + NoSQL (MongoDB, Redis, Cassandra). |
| [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis) | ~5.6k | TypeScript, Rust (Tauri) / Apache-2.0 | ER diagram visualization, visual query builder, SQL Notebooks, inline Data Grid, built-in MCP server, SQL + NoSQL. |
| [liam-hq/liam](https://github.com/liam-hq/liam) | ~5.2k | TypeScript, React Flow, WASM / Apache-2.0 | Auto-generates clean interactive ER diagrams from SQL DDL, Prisma, Rails `schema.rb`, and PostgreSQL schemas. |
| [clidey/whodb](https://github.com/clidey/whodb) | ~5.1k | Go, TypeScript / Apache-2.0 | Visual schema graph, multi-cell query scratchpad, inline data grid, mock/sample data generation, text-to-SQL + MCP. |
| [k1LoW/tbls](https://github.com/k1LoW/tbls) | ~4.4k | Go / MIT | CI-friendly DB documenter & linter generating Mermaid/PlantUML/SVG ERDs and Markdown docs for SQL & DynamoDB. |
| [holistics/dbml](https://github.com/holistics/dbml) | ~3.7k | JS, TS, ANTLR / Apache-2.0 | Official DBML specification, parser, and bidirectional SQL ↔ DBML conversion libraries. |
| [nullptrlabs/pgmodeler](https://github.com/nullptrlabs/pgmodeler) | ~3.7k | C++, Qt 6 / GPL-3.0 | Drag-and-drop PostgreSQL schema designer, DDL generation, model validation, reverse engineering. |
| [schemaspy/schemaspy](https://github.com/schemaspy/schemaspy) | ~3.7k | Java, JS / LGPL-3.0 | Reverse-engineering DB metadata analyzer generating interactive HTML docs and ER diagrams. |
| [azimuttapp/azimutt](https://github.com/azimuttapp/azimutt) | ~2.2k | Elm, TypeScript, Elixir / MIT | Large-scale ERD canvas, custom AML DSL, integrated data query & FK exploration, schema linting, SQL + MongoDB. |
| [dineug/erd-editor](https://github.com/dineug/erd-editor) | ~1.8k | TypeScript, Konva, Yjs / MIT | Visual ERD canvas with auto-layout & real-time collab; imports SQL/DBML/GraphQL; exports **22 languages & ORMs** + MCP server. |
| [royalbhati/sqltoerdiagram](https://github.com/royalbhati/sqltoerdiagram) | ~727 | Vanilla JS, HTML5 Canvas, Vite / MIT | ~120fps browser canvas ERD with bidirectional live SQL DDL editing, obstacle-avoiding relationship routing, minimap. |
| [AHS12/thoth-blueprint](https://github.com/AHS12/thoth-blueprint) | ~632 | TypeScript, React, `xyflow`, IndexedDB / GPL-3.0 | Offline-first PWA ERD canvas with zones/notes, bidirectional DBML sync, and framework migration codegen. |

---

## 2. REST API Builder & Mock Simulator (`ApiBuilderPage.jsx`)
*Target TruQalis features: Visual endpoint designer, OpenAPI/Postman import/export, offline mock simulator, live HTTP tester.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch) | ~81.0k | TypeScript, Vue, Rust / MIT | Full API development suite: live HTTP/GraphQL/WebSocket tester, environments, collections, Postman/OpenAPI workflows. |
| [usebruno/bruno](https://github.com/usebruno/bruno) | ~48.7k | JS, TS, Bru DSL / MIT | Offline-first Git-native API IDE, OpenCollection YAML, Postman/OpenAPI v3 import, IntelliSense scripting, `bruno-mock`. |
| [Kong/insomnia](https://github.com/Kong/insomnia) | ~40.2k | TypeScript, Electron / Apache-2.0 | Native OpenAPI visual editor + API client side-by-side, REST/GraphQL/gRPC/WebSocket, collection runner, mock server. |
| [swagger-api/swagger-ui](https://github.com/swagger-api/swagger-ui) | ~29.1k | JS, TS, React / Apache-2.0 | Interactive OpenAPI (2.0–3.2) visual docs renderer with built-in "Try it out" live HTTP execution (`swagger-ui-react`). |
| [mountain-loop/yaak](https://github.com/mountain-loop/yaak) | ~19.6k | Rust, TypeScript (Tauri + React) / MIT | Offline-first desktop API client; REST/GraphQL/gRPC/WS/SSE; imports Postman/OpenAPI/cURL; JSONPath filtering. |
| [scalar/scalar](https://github.com/scalar/scalar) | ~16.5k | TypeScript, Vue / MIT | Modern OpenAPI/AsyncAPI platform with interactive API reference, offline-first REST client, multi-language codegen. |
| [swagger-api/swagger-editor](https://github.com/swagger-api/swagger-editor) | ~9.5k | JS, TS / Apache-2.0 | Browser-based split-pane OpenAPI & AsyncAPI visual/YAML editor with live validation and interactive preview. |
| [karatelabs/karate](https://github.com/karatelabs/karate) | ~9.0k | Java, JS, Gherkin / MIT | Unified API testing, contract testing, stateful mock servers, and performance/load testing. |
| [mockoon/mockoon](https://github.com/mockoon/mockoon) | ~8.5k | TypeScript, Electron / MIT | Visual desktop UI + headless CLI for local mock APIs: regex paths, dynamic templating/latencies, OpenAPI import. |
| [wiremock/wiremock](https://github.com/wiremock/wiremock) | ~7.4k | Java / Apache-2.0 | HTTP service mock simulator with JSON stubs, traffic recording/proxying, and Handlebars dynamic responses. |
| [stoplightio/prism](https://github.com/stoplightio/prism) | ~5.1k | TypeScript / Apache-2.0 | Turns OpenAPI (v2/v3) and Postman Collections directly into a live mock server + contract-testing proxy. |
| [mock-server/mockserver-monorepo](https://github.com/mock-server/mockserver-monorepo) | ~5.0k | Java, TypeScript / Apache-2.0 | Multi-protocol mock server & recording proxy auto-generating mocks from OpenAPI/Swagger with chaos/latency injection. |
| [foss42/apidash](https://github.com/foss42/apidash) | ~3.0k | Dart, Flutter / Apache-2.0 | AI-powered cross-platform API client importing Postman/OpenAPI/HAR with visual response preview & codegen. |
| [flawiddsouza/Restfox](https://github.com/flawiddsouza/Restfox) | ~2.8k | TS, JS, Vue / MIT | Minimalistic offline-first HTTP/GraphQL/WS testing client for web/PWA and desktop with request history. |
| [EsperoTech/yaade](https://github.com/EsperoTech/yaade) | ~2.0k | JS, TS, Java, Kotlin / MIT | Self-hosted multi-user collaborative API client with OpenAPI/Postman import and JS scripting. |

---

## 3. Project Document, Architecture & Research Tool (`DocStudio.jsx`)
*Target TruQalis features: 16-category modular Slices, Mermaid Architecture diagrams, Market Research spreadsheets, PDF/Markdown Composer.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | ~91.3k | TypeScript / MIT | Standard text-to-diagram engine for flowcharts, sequence diagrams, ERDs, and Gantt charts in Markdown. |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | ~82.0k | TypeScript, Rust / MIT | Modular block-based workspace unifying Notion-style docs, tables, and whiteboards; local-first CRDT sync + Mermaid. |
| [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | ~79.9k | Flutter, Rust / AGPL-3.0 | Modular block document editor, team wikis, relational tables/Kanban, AI summaries, local-first storage. |
| [nocodb/nocodb](https://github.com/nocodb/nocodb) | ~65.7k | TypeScript, Vue / Open-source | Airtable alternative turning relational DBs into smart spreadsheets with linked records, formulas, and grid/kanban views. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | ~47.5k | TypeScript, Go / AGPL-3.0 | Block-first knowledge architecture (granular block references & transclusion slices), Markdown-native + MCP support. |
| [logseq/logseq](https://github.com/logseq/logseq) | ~45.8k | ClojureScript / AGPL-3.0 | Block-level outliner & knowledge graph with reusable block references/slices and local-first storage. |
| [TriliumNext/Trilium](https://github.com/TriliumNext/Trilium) | ~39.3k | TypeScript / AGPL-3.0 | Hierarchical knowledge base with note cloning (reusing the same slice across multiple document trees). |
| [dream-num/univer](https://github.com/dream-num/univer) | ~32.5k | TypeScript / Apache-2.0 | Extensible Office SDK covering spreadsheets (`.xlsx`, formula engine), docs (`.docx`), canvases, and PDF processing. |
| [docmost/docmost](https://github.com/docmost/docmost) | ~22.5k | TypeScript / AGPL-3.0 | Real-time collaborative wiki with synced blocks, callouts, resizable tables, KaTeX, and built-in Mermaid/Draw.io/Excalidraw. |
| [teableio/teable](https://github.com/teableio/teable) | ~22.1k | TypeScript, PostgreSQL / AGPL-3.0 | Postgres-backed spreadsheet-simple workspace with filtering/grouping research tables and AI workflows. |
| [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram) | ~19.2k | TypeScript, Next.js / MIT | Generates interactive Mermaid architecture diagrams from codebases with MCP server integration. |
| [suitenumerique/docs](https://github.com/suitenumerique/docs) | ~17.0k | TypeScript (BlockNote.js, Yjs), Python / MIT | Structured docs/sub-docs, slash-command modular block editor, Markdown/rich-text, real-time Yjs collaboration. |
| [gristlabs/grist-core](https://github.com/gristlabs/grist-core) | ~12.2k | TypeScript, Python / Apache-2.0 | Relational spreadsheet-database hybrid with Python formulas, summary/research views, Markdown+KaTeX cells, CSV/TSV export. |
| [Milkdown/milkdown](https://github.com/Milkdown/milkdown) | ~12.1k | TypeScript, ProseMirror, Remark / MIT | Plugin-driven WYSIWYG Markdown editor framework—ideal foundation for a custom modular slice composer. |
| [mermaid-js/mermaid-live-editor](https://github.com/mermaid-js/mermaid-live-editor) | ~6.9k | TypeScript / MIT | Real-time Mermaid chart editor and SVG exporter with shareable state links. |
| [purocean/yn](https://github.com/purocean/yn) | ~6.8k | TypeScript, Vue, Monaco / AGPL-3.0 | Extensible Markdown composer supporting embedded Mermaid, PlantUML, Draw.io, mind maps, and macro replacements. |
| [baserow/baserow](https://github.com/baserow/baserow) | ~6.4k | Python (Django), Vue, Postgres / Open-source | Self-hosted Airtable alternative for structured research tables, dashboards, and REST APIs. |
| [yuzutech/kroki](https://github.com/yuzutech/kroki) | ~4.4k | Java, JS, Deno / MIT | Unified diagram-as-code HTTP rendering API (Mermaid, PlantUML, Excalidraw, C4, BPMN, DBML) for SVG/PNG/PDF export. |

---

## 4. Project Management Tool (`ManagementPage.jsx`)
*Target TruQalis features: Kanban Board, Sprint Planner, WBS Planner, TimeFrame schedule.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [makeplane/plane](https://github.com/makeplane/plane) | ~63.7k | TypeScript (React/Vite), Python (Django) / AGPL-3.0 | Open-source Jira/Linear alternative with Kanban boards, sprint cycles, roadmaps/Gantt views, and triage workflows. |
| [opf/openproject](https://github.com/opf/openproject) | ~18.0k | Ruby on Rails, Angular/TS / GPL-3.0 | Hierarchical work packages (WBS), interactive Gantt charts & TimeFrame roadmaps, Kanban/Scrum/SAFe agile boards. |
| [plankanban/planka](https://github.com/plankanban/planka) | ~12.7k | React, Node.js / Custom-Dual | Real-time Kanban boards, lists, cards, custom fields, stopwatch/due dates, REST API & webhooks. |
| [Leantime/leantime](https://github.com/Leantime/leantime) | ~12.2k | PHP, MySQL, JS / AGPL-3.0 | Strategy-to-execution PM with Kanban, Gantt, calendar/table views, sprints, unlimited subtasks & dependencies (WBS), milestones. |
| [usekaneo/kaneo](https://github.com/usekaneo/kaneo) | ~10.0k | TypeScript, React, Hono, Vite+ / MIT | Lightweight Jira/Linear alternative with Kanban boards, Gantt chart plugin, backlog/sprint management, custom roles. |
| [kanboard/kanboard](https://github.com/kanboard/kanboard) | ~10.0k | PHP (Symfony) / MIT | Pure Kanban workflow engine with swimlanes, WIP limits, subtasks, and rule-based automation. |
| [go-vikunja/vikunja](https://github.com/go-vikunja/vikunja) | ~6.3k | Go, Vue.js / AGPL-3.0 | Task/project manager supporting Kanban, Gantt, list, and table views, nested tasks/subtasks, and team permissions. |
| [croffasia/itsaplan](https://github.com/croffasia/itsaplan) | ~2.9k | TypeScript / AGPL-3.0 | Self-hosted Linear/Plane alternative with Kanban, sprint planning, Gantt roadmaps, and AI-agent task assignment. |
| [easysoft/zentaopms](https://github.com/easysoft/zentaopms) | ~1.7k | PHP, JS / Custom | All-in-one ALM supporting Scrum, Waterfall, and Kanban alongside integrated QA test cases & bug tracking. |

---

## 5. Testing Management Tool (`TestingPage.jsx`)
*Target TruQalis features: Functionality, Usability, and Security checklists, pass-rate metrics bar, AI-generated test suites.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [OWASP/wstg](https://github.com/OWASP/wstg) | ~10.6k | Markdown Checklists / CC-BY-SA-4.0 | Industry-standard Security QA test suite taxonomy (`WSTG-*` IDs) covering Auth, Session, Injection, Business Logic, API Security. |
| [allure-framework/allure2](https://github.com/allure-framework/allure2) | ~5.6k | HTML, Java, TypeScript / Apache-2.0 | Test execution reporting engine providing pass/fail/broken/skipped rate metrics, suite breakdowns, and timelines. |
| [DefectDojo/django-DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | ~5.3k | Python/Django, HTML, JS / BSD-3-Clause | Security QA & vulnerability management platform orchestrating security test runs and compliance metrics. |
| [pa11y/pa11y](https://github.com/pa11y/pa11y) | ~4.6k | Node.js / LGPL-3.0 | Automated usability & accessibility (a11y) QA runner (axe & HTML_CodeSniffer) for structured UI/usability audit reporting. |
| [reportportal/reportportal](https://github.com/reportportal/reportportal) | ~2.0k | Java, React/Redux, Python AI / Apache-2.0 | Real-time test automation reporting dashboard with pass-rate analytics and AI-assisted failure clustering. |
| [kubeshop/testkube](https://github.com/kubeshop/testkube) | ~1.7k | Go, HTML/JS / Custom Open-Source | Centralized test orchestration supporting API, E2E, Performance, and Security suites with unified metric aggregation. |
| [TestLinkOpenSourceTRMS/testlink-code](https://github.com/TestLinkOpenSourceTRMS/testlink-code) | ~1.6k | PHP 8.x / GPL-2.0 | Classic Test & Requirement Management System with hierarchical test suites, test plans, traceability, and pass-rate metrics. |
| [kiwitcms/kiwitcms](https://github.com/kiwitcms/kiwitcms) | ~1.3k | Python/Django, TS/JS / GPL-2.0 | Full-featured Test Case Management System (TCMS) with test plans, test runs, visual pass-rate telemetry, RBAC, and APIs. |
| [MGdaasLab/WHartTest](https://github.com/MGdaasLab/WHartTest) | ~1.1k | Python/Django, Vue, TS, LangGraph/MCP / Open-source | AI-assisted test case management generating structured test cases (preconditions, steps, expected results, P0–P3) from requirements. |

---

## 6. AI API Model Config Tool (`ApiModelOptimizerPage.jsx`)
*Target TruQalis features: System prompt versioning, `{{variables}}`, model parameter dials, Sandbox Eval, `js-tiktoken` cost calculator.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | ~38.2k | TypeScript / MIT core | Versioned prompt/skill management, OpenTelemetry tracing, automated evals, per-call token/cost & latency analytics. |
| [coaidev/coai](https://github.com/coaidev/coai) | ~9.3k | TypeScript / Apache-2.0 | Multi-tenant unified LLM Gateway (200+ models, 35+ providers), model caching, cost management, credit billing. |
| [katanemo/plano](https://github.com/katanemo/plano) | ~7.1k | Rust (Envoy) / Apache-2.0 | AI-native proxy server providing smart LLM routing, guardrails, observability, and agent orchestration. |
| [pezzolabs/pezzo](https://github.com/pezzolabs/pezzo) | ~3.3k | TypeScript / Apache-2.0 | Developer-first LLMOps platform for prompt design, version management, instant prompt delivery, and observability. |
| [openlit/openlit](https://github.com/openlit/openlit) | ~3.1k | TypeScript / Apache-2.0 | Self-hosted AI ROI & observability layer with prompt management, evals, guardrails, and token cost tracking. |
| [ENTERPILOT/GoModel](https://github.com/ENTERPILOT/GoModel) | ~1.4k | Go / MIT | Unified OpenAI/Anthropic-compatible AI gateway supporting OpenAI, Anthropic, Gemini, Groq, Ollama, vLLM. |
| [microsoft/prompty](https://github.com/microsoft/prompty) | ~1.3k | Rust / MIT | Portable `.prompty` asset format and tooling for authoring, configuring model parameters, debugging, and evaluating prompts. |
| [CommonstackAI/UncommonRoute](https://github.com/CommonstackAI/UncommonRoute) | ~703 | Python / MIT | Drop-in OpenAI-compatible proxy that routes prompts to cost-optimal models based on complexity. |
| [arc53/llm-price-compass](https://github.com/arc53/llm-price-compass) | ~223 | TypeScript / MIT | Compares LLM provider pricing and GPU benchmarks against fixed per-token costs. |
| [mag123c/toktrack](https://github.com/mag123c/toktrack) | ~195 | Rust / MIT | High-speed token usage and cost tracker for LLM and coding-agent sessions. |
| [Portkey-AI/models](https://github.com/Portkey-AI/models) | ~147 | JavaScript / MIT | Structured JSON catalog of LLM pricing and model config data for token cost attribution across providers. |

---

## 7. MCP Hybrid RAG Server (`mcp/`)
*Target TruQalis features: Hybrid vector + BM25 + RRF search, incremental chunking, token compression, Living Project Memory.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ~81.4k | Python / Apache-2.0 | MCP server & proxy that compresses tool outputs, logs, files, and RAG chunks before LLM ingestion (20–95% token savings). |
| [zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt) | ~57.7k | Python / Apache-2.0 | On-premise AI API layer supporting RAG, MCP integration, skills/tools, and text-to-SQL. |
| [xerj-org/xerj](https://github.com/xerj-org/xerj) | ~23.5k | Rust / Apache-2.0 | Single-binary AI search engine & MCP server indexing code/docs/PDFs for BM25, vector, and hybrid search + agent memory. |
| [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | ~12.6k | TypeScript / Apache-2.0 | Memory OS for LLMs and agents featuring persistent memory, hybrid retrieval, and cross-task skill reuse. |
| [agentset-ai/agentset](https://github.com/agentset-ai/agentset) | ~2.1k | TypeScript / MIT | Open-source RAG platform with built-in citations, 22+ file formats, multi-tenant partitions, and an MCP server. |
| [forloopcodes/contextplus](https://github.com/forloopcodes/contextplus) | ~2.0k | TypeScript / MIT | Engineering-focused MCP server combining RAG, Tree-sitter AST analysis, spectral clustering, and graph-style linking. |
| [ggozad/haiku.rag](https://github.com/ggozad/haiku.rag) | ~674 | Python (LanceDB, Docling) / MIT | Self-hosted agentic RAG with hybrid retrieval, cross-encoder reranking, multimodal parsing, and MCP server. |

---

## 8. Stats, Project Health & Client Transparency Panel (`AnalyticsPage.jsx` & `ClientPortalPage.jsx`)
*Target TruQalis features: 0–100 Health Score, DORA/velocity metrics, Ripple-Effect Impact Analysis, password-protected white-label Client Portal.*

| Repository | Stars | Tech / License | Key Features to Refer / Inherit |
| :--- | :---: | :--- | :--- |
| [apache/devlake](https://github.com/apache/devlake) | ~3.2k | Go, Grafana / Apache-2.0 | Dev data lake ingesting GitHub/Jira/GitLab/CI-CD to compute DORA metrics, delivery velocity, and project health. |
| [middlewarehq/middleware](https://github.com/middlewarehq/middleware) | ~1.6k | TypeScript / Apache-2.0 | Open-source DORA metrics & engineering intelligence dashboard (deployment frequency, lead time, MTTR, failure rate). |
| [itflow-org/itflow](https://github.com/itflow-org/itflow) | ~1.1k | PHP, MySQL / AGPL-3.0 | All-in-one PSA with dedicated client portal, ticketing, billing/invoicing, documentation, and asset tracking. |
| [ParthibanRajasekaran/delivery-intel](https://github.com/ParthibanRajasekaran/delivery-intel) | ~153 | TypeScript / MIT | CLI & dashboard analyzing repos to output DORA metrics, vulnerability scans, and a composite project health score. |
| [Panelica/pnlcs](https://github.com/Panelica/pnlcs) | ~151 | PHP (Laravel 13, Alpine.js) / MIT | MIT-licensed self-hosted client portal with invoicing, ticketing, 30 locales, and customizable themes. |
| [Vibra-Labs/Atrium](https://github.com/Vibra-Labs/Atrium) | ~91 | TypeScript (Next.js) / ELv2 | Self-hosted agency client portal for managing projects, sharing files, and branded client progress tracking. |
