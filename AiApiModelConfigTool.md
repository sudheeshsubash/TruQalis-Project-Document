# AI Feature Planner (Visual AI Feature Studio) — Guide

## What Is This Tool?
**AI Feature Planner** (`/optimizer/:id`, formerly *AI Config*) is TruQalis's visual planner for **every in-app AI feature** inside your commercial product. Instead of writing prompts blindly or tweaking low-level runtime knobs, teams visually design **each AI feature** across a 5-stage architectural spine — and **AI Connection (MCP)** delivers that exact specification to coding agents (Cursor, Claude Code, Antigravity, Windsurf) so they build the feature accurately with zero guesswork. *(For project-wide coding-agent rules, NFRs, and `AGENTS.md` exports, use the **Agent Config** popup next to **MCP** in the project header.)*

---

## 5-Stage Visual Architecture Spine

Each AI feature in the left sidebar (`AI Features`) is planned across 5 clean stages:

1. **Trigger & Inputs:**
   - Choose an **AI Feature Archetype** (*Single AI Call*, *Chat / Copilot*, *RAG / Knowledge Q&A*, *Tool-Calling Agent*, *Multi-Step Workflow*, *Background Automation*, or *Realtime Live Voice/Video*).
   - Bind triggers (`UI Interaction`, `REST API`, `Webhook`, `Cron`, `DB / Queue`, `Live Session`), link **User Flow Modules** and **REST API Endpoints**, select unlimited **Input Modalities** (`Text`, `JSON`, `Image`, `Audio`, `Video`, `PDF / Document`, `Code`), and declare typed `{{variables}}`.
2. **Context, Memory & RAG:**
   - Attach deterministic **Database Schema** tables and **Document Slices** pre-fetched before the model call, configure **Conversation Memory** (`maxTurns`, persisted thread tables, long-term memory), or enable **RAG Retrieval** (hybrid/vector/BM25 search, custom **Embedding Model**, reranking, tenant isolation filter, citations, and zero-match abstention policy).
3. **Brain, Tools & Flow:**
   - Pick any **Provider & Model** (Google Gemini + Imagen 3 / Veo 2, OpenAI + GPT Image 1 / TTS-1, Anthropic, OpenRouter, Local Ollama/vLLM, or Custom Base URL / model ID), auto-synced vendor SDKs (while preserving framework SDKs), fallback model, behavior preset, **Context Caching** toggle, and system instructions.
   - Optionally attach **Agent Tools & Human-in-the-Loop (HITL) Approval Gates** (importing directly from project REST APIs) and **Multi-Step Workflow / Subagent** steps.
4. **Output & Sinks:**
   - Select unlimited **Output Modalities** (`Text`, `Strict JSON Schema`, `Choice/Score`, `Generative UI`, `Image`, `Speech/TTS`, `Video`, `File`, `Side-Effect Only`).
   - Build structured output fields in **Visual Fields** (including `enum` choices and numeric `minimum` / `maximum` bounds) or import from DB/API schemas, configure **Media Generation Parameters** (`aspectRatio`, `resolution`, `format`, `count`, `voice`, `speed`, `durationSec`) for image/audio/video features, and define persistence sinks + required UI states.
5. **Guardrails & Agent Spec:**
   - Configure PII masking, prompt-injection isolation, rate limits, error fallbacks, and plain-English **Acceptance Scenarios**, with a live **Coding-Agent Readiness** linter (validating sink targets, custom provider endpoints, HITL gates, and incomplete items) and lossless **Preview MCP Spec** modal with full Client ↔ MCP Markdown parity.

---

# Part 2: Developer & MCP Reference

- **Client Page:** `client/src/pages/ApiModelOptimizerPage.jsx` + modular stage components in `client/src/components/AiConfig/`.
- **Local Dexie DB:** `db.apiModelOptimizers` (keyed by `optimizerId = projectId`).
- **Express / MongoDB:** `server/models/ApiModelOptimizer.js` & `server/controllers/apiModelOptimizerController.js` (`GET/PUT /api/model-optimizer/:id`), storing `aiFeatures[]`, `activeFeatureId`, and backward-compatible `systemPrompting.prompts[]`.
- **MCP Server:**
  - `mcp/src/writers/modelConfigWriter.js` (`writePrompts` / `POST /api/v1/write/model-config`) parses both `## [AI Feature] <Name>` and legacy `## Prompt: <Title>`.
  - `mcp/src/indexer/chunkers/modelOptimizer.js` & `mcp/src/retrieval/blueprint.js` (`getBlueprint` section `model_configuration` / alias `ai_feature_planner`) format full multi-stage AI feature specs via `formatAiFeatureAsMarkdown`.
