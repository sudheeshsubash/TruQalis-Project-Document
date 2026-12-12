# AI Config (Visual AI Feature Planner) — Guide

## What Is This Tool?
**AI Config** (`/optimizer/:id`) is TruQalis's visual **AI Feature Planner** for human teams and AI coding agents. Instead of writing prompts blindly or tweaking low-level runtime knobs, teams visually design **every AI feature** in their application across a 5-stage architectural spine — and **AI Connection (MCP)** delivers that exact specification to coding agents (Cursor, Claude Code, Antigravity, Windsurf) so they build the feature accurately with zero guesswork.

---

## 5-Stage Visual Architecture Spine

Each AI feature in the left sidebar (`AI Features`) is planned across 5 clean stages:

1. **Trigger & Inputs:**
   - Choose an **AI Feature Archetype** (*Single AI Call*, *Chat / Copilot*, *RAG / Knowledge Q&A*, *Tool-Calling Agent*, *Multi-Step Workflow*, *Background Automation*, or *Realtime Live Voice/Video*).
   - Bind triggers (`UI Interaction`, `REST API`, `Webhook`, `Cron`, `DB / Queue`, `Live Session`), link **User Flow Modules** and **REST API Endpoints**, select unlimited **Input Modalities** (`Text`, `JSON`, `Image`, `Audio`, `Video`, `PDF / Document`, `Code`), and declare typed `{{variables}}`.
2. **Context, Memory & RAG:**
   - Attach deterministic **Database Schema** tables and **Document Slices** pre-fetched before the model call, configure **Conversation Memory**, or enable **RAG Retrieval** (hybrid search, reranking, tenant isolation filter, citations, and zero-match abstention policy).
3. **Brain, Tools & Flow:**
   - Pick any **Provider & Model** (Google Gemini, OpenAI, Anthropic, OpenRouter, Local Ollama/vLLM, or custom model ID), target SDK, fallback model, behavior preset, and system instructions.
   - Optionally attach **Agent Tools & Human-in-the-Loop (HITL) Approval Gates** (importing directly from project REST APIs) and **Multi-Step Workflow / Subagent** steps.
4. **Output & Sinks:**
   - Select unlimited **Output Modalities** (`Text`, `Strict JSON Schema`, `Choice/Score`, `Generative UI`, `Image`, `Speech/TTS`, `Video`, `File`, `Side-Effect Only`), build structured output fields visually or import from DB/API schemas, and define persistence sinks + required UI states.
5. **Guardrails & Agent Spec:**
   - Configure PII masking, prompt-injection isolation, rate limits, error fallbacks, and plain-English **Acceptance Scenarios**, with a live **Coding-Agent Readiness** check and **Preview AI Spec** modal.

---

# Part 2: Developer & MCP Reference

- **Client Page:** `client/src/pages/ApiModelOptimizerPage.jsx` + modular stage components in `client/src/components/AiConfig/`.
- **Local Dexie DB:** `db.apiModelOptimizers` (keyed by `optimizerId = projectId`).
- **Express / MongoDB:** `server/models/ApiModelOptimizer.js` & `server/controllers/apiModelOptimizerController.js` (`GET/PUT /api/model-optimizer/:id`), storing `aiFeatures[]`, `activeFeatureId`, and backward-compatible `systemPrompting.prompts[]`.
- **MCP Server:**
  - `mcp/src/writers/modelConfigWriter.js` (`writePrompts` / `writeAiConfig` / `POST /api/v1/write/model-config`) parses both `## [AI Feature] <Name>` and legacy `## Prompt: <Title>`.
  - `mcp/src/indexer/chunkers/modelOptimizer.js` & `mcp/src/retrieval/blueprint.js` (`getBlueprint` section `model_configuration`) format full multi-stage AI feature specs via `formatAiFeatureAsMarkdown`.
