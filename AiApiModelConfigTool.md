# AI Feature Planner (Visual AI Feature Studio) — Guide

## What Is This Tool?
**AI Feature Planner** (`/optimizer/:id`, formerly *AI Config*) is TruQalis's 3-tab visual planning and governance studio for **every in-app AI feature** inside your commercial product. Instead of guessing prompts, model choices, or monthly API costs, teams design each AI feature across **Configure**, **Feature Blueprint**, and **Models & Safety** — and **AI Connection (MCP)** delivers that exact lossless Markdown spec to coding agents (Cursor, Claude Code, Antigravity, Windsurf). *(For project-wide coding-agent rules, tech-stack locks, and `AGENTS.md` exports, use the **Agent Config** popup next to **MCP** in the Project Hub header.)*

---

## The 3 Purpose-Built Workspace Tabs

| Tab | Default? | What You Do Here |
| :--- | :---: | :--- |
| **1. Configure** | **Default** | Full 5-stage architectural configurator (`Trigger & Inputs → Context & RAG → Brain, Tools & Flow → Output & Sinks → Guardrails & Spec`) paired with a collapsible right-hand **`Live Spec`** Markdown split pane showing real-time MCP output. |
| **2. Feature Blueprint** | — | Executive-friendly 4-stage visual blueprint of the active AI feature with 1-click **Input Shield** toggles (`PII Masking`, `Prompt Injection Guard`), downward **Short-Circuit Reject** (`400`/`429`) branch, **AI Brain** Anthropic micro-pattern pills, n8n-style bottom-docked **Model/Fallback**, **Knowledge/RAG**, and **Tools/Workflow** spokes, 1-click **Planned UX States**, **Overview \| Dev Spec** lens, and Mermaid export. |
| **3. Models & Safety** | — | Project-wide AI financial & safety studio featuring the **Monthly Spend Estimator** (`1k`–`100k` runs/mo + **Prompt Caching** simulator + per-feature input/output cost bars), **Model Trade-Off Studio** (Quality/Speed/Cost priority sliders + pure-SVG **Pareto Quadrant** with green **Best-Value Zone** & 1-click Primary/Fallback assignment), and clickable **Traffic-Light Guardrail & Readiness Matrix**. |

---

## Inside the 5-Stage Configure Spine

1. **Trigger & Inputs:**
   - Choose from **9 AI Feature Archetypes**: *Single AI Call*, *Chat / Copilot*, *RAG / Knowledge Q&A*, *Tool-Calling Agent*, *Multi-Step Workflow*, *Background Automation*, *Realtime Live Voice/Video*, *Predictive / Classical ML*, and *Computer Use / Code Sandbox*.
   - Bind triggers (`UI Interaction`, `REST API` with synced HTTP method, `Webhook`, `Cron`, `DB / Queue`, `Live Session`), link **User Flow Modules** and **REST API Endpoints**, select unlimited **Input Modalities** (`Text`, `JSON`, `Image`, `Audio`, `Video`, `PDF`, `Code`, `Tabular`, `Time-Series`), and declare typed `{{variables}}`.
2. **Context, Memory & RAG:**
   - Attach deterministic **Database Schema** tables (SQL + NoSQL) and **Document Slices**, configure **Conversation Memory** (`maxTurns`, persisted thread tables), or enable **RAG Retrieval** (hybrid/vector/BM25, custom embedding model, reranking, tenant isolation filter, citations, and zero-match abstention).
3. **Brain, Tools & Flow:**
   - Pick any **Provider & Model** (Google Gemini + Imagen 3 / Veo 2, OpenAI including `gpt-4.1` / `gpt-4o` / `gpt-4o-mini` / Realtime, Anthropic Claude, OpenRouter, Local Ollama/vLLM, Classical ML runtimes, or Custom Base URL / unrecognized MCP model preservation).
   - Tune behavior visually via a Langflow-style **`Precise ↔ Creative`** temperature slider, **`Short / Medium / Long`** output token pills, fallback model, Context Caching toggle, and static/cacheable system instructions.
   - Attach **Agent Tools & Human-in-the-Loop (HITL) Approval Gates** (importing directly from project REST APIs) and **Multi-Step Workflow** steps.
4. **Output & Sinks:**
   - Select unlimited **Output Modalities** (`Text`, `Strict JSON Schema`, `Choice/Score`, `Generative UI`, `Image`, `Speech/TTS`, `Video`, `Music`, `File`, `Side-Effect Only`), edit schemas visually or with live JSON syntax validation, configure **Media Generation Parameters**, and set persistence sinks + **Planned UX States**.
5. **Guardrails & Agent Spec:**
   - Configure PII masking, prompt-injection isolation, schema auto-retry, rate limits, token budgets, plain-English **Acceptance Scenarios**, live **Agent Readiness** scoring, and full-screen **Preview AI Spec** modal.

---

# Part 2: Developer & MCP Reference

## 1. Key Codebase Files (`client/`)

| File / Folder | Plain-English Role |
| :--- | :--- |
| `client/src/pages/ApiModelOptimizerPage.jsx` | Main 3-tab studio mounted at `/optimizer/:id` (`configure` default, `blueprint`, `governance`). Implements atomic single-row Dexie `upsertLocalOptimizerDoc`, timestamp-safe remote sync, 350ms debounced writes, `Ctrl+S` + `beforeunload` guard, collapsible `Live Spec` split pane, and cross-studio SQL/NoSQL/API/UserFlow/QA lineage hydration. |
| `client/src/components/AiConfig/aiConfigDefaults.js` | Provider/model catalog (with pricing, `qualityTier`, `speedTier`, `capabilities`, accent colors), `computeAgentReadiness`, `formatFeatureSpecMarkdown`, and `syncFeaturesToLegacyPrompts` (filtering blank `variables[].key` to prevent Mongoose validation errors). |
| `client/src/components/AiConfig/Stage*.jsx` & `AiFeatureSidebar.jsx`, `AiArchitectureSpine.jsx`, `AiSpecPreviewModal.jsx` | Modular 5-stage editor panels, sidebar with sanitized titles/archetype badges, horizontal spine, and selectable `<pre>` spec preview modal. |
| `client/src/components/AiConfig/visual/aiVisualEngine.js` | Archetype normalizer, `sanitizeAiText`, cross-studio lineage builder, live token/caching cost estimator (`estimateFeatureCost`), weighted model scorer (`scoreModelsForPreferences`), health linter, and Mermaid serializer. |
| `client/src/components/AiConfig/visual/AiFeatureBlueprintView.jsx` | 4-stage interactive visual blueprint with Short-Circuit Reject, bottom-docked Capability Spokes, and 1-click shield/UX toggles. |
| `client/src/components/AiConfig/visual/AiModelsGovernanceView.jsx` | Monthly Spend Estimator, collision-free pure-SVG Pareto Quadrant, and clickable Traffic-Light Safety & Readiness Matrix. |

## 2. Storage, Backend & MCP Sync

- **Local Dexie DB:** `db.apiModelOptimizers` (`_c_asset_20`), atomically upserted as a single row per `optimizerId = projectId`.
- **Express / MongoDB:** `server/models/ApiModelOptimizer.js` & `server/controllers/apiModelOptimizerController.js` (`GET/PUT /api/model-optimizer/:id`), storing `aiFeatures[]`, `activeFeatureId`, and backward-compatible `systemPrompting.prompts[]`.
- **MCP Server:**
  - `mcp/src/writers/modelConfigWriter.js` (`writePrompts` / `POST /api/v1/write/model-config`) parses both `## [AI Feature] <Name>` and legacy `## Prompt: <Title>`.
  - `mcp/src/indexer/chunkers/modelOptimizer.js` & `mcp/src/retrieval/blueprint.js` (`getBlueprint` section `model_configuration` / alias `ai_feature_planner`) format full multi-stage AI feature specs via `formatAiFeatureAsMarkdown`.
