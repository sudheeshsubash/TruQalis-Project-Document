# Enterprise Agent Config — Project Constitution & Context Engineering Guide

## Part 1: Simple Overview

**Agent Config** (accessible via the **Agent Config** button right next to **MCP** on `/project/:id`) is where teams define **how external AI coding agents (Cursor, Claude Code, Antigravity, Windsurf, VS Code) must engineer the entire codebase** to commercial enterprise standards.

* **`MCP` Button:** Connects your IDE to TruQalis (API keys, endpoints, IDE snippets).
* **`Agent Config` Button:** Defines the project's **engineering constitution**—stack locks, verification commands, `MUST` / `ASK HUMAN FIRST` / `NEVER` rules, explicit non-goals, Architecture Decision Records (ADRs), multi-tenancy/RBAC/compliance rules, NFR SLAs, UI design tokens, and 1-click export of **`AGENTS.md`**, **`CLAUDE.md`**, **`.cursor/rules/truqalis.mdc`**, and **`.specify/constitution.md`**.
* **`AI Feature Planner` Studio Card** *(formerly AI Config)*: Plans individual in-app AI features (chatbots, RAG, voice agents, tool calling).

---

## Part 2: Developer & MCP Reference

- **Client Modal:** `client/src/components/AgentConfig/AgentConfigModal.jsx` + `agentConfigDefaults.js` + 6 modular tabs (`TabStackRouter`, `TabConstitutionRules`, `TabSecurityCompliance`, `TabNfrContracts`, `TabDesignVerification`, `TabExportReadiness`), opened from `client/src/pages/RecentProjectChildPage.jsx`.
- **Storage Architecture:** Direct cloud persistence in MongoDB (no local Dexie IndexedDB storage).
- **Express / MongoDB:** `server/models/AgentConfig.js`, `server/controllers/agentConfigController.js`, `server/routes/agentConfig.js` (`GET / PUT / DELETE /api/agent-config/:id`, scoped to `req.auth.teamId`), plus `deleteProject` cascade cleanup in `server/controllers/projectController.js`.
- **MCP Server:**
  - `mcp/src/writers/agentConfigWriter.js` (`writeAgentConfig` / `POST /api/v1/write/agent-config`) & `mcp/skills/write-agent-config/SKILL.md`.
  - `mcp/src/indexer/chunkers/agentConfig.js` (indexes stack/commands, rules/ADRs, and security/NFR/verification into `mcp_chunks`).
  - `mcp/src/retrieval/blueprint.js` (`getBlueprint(section: "agent_config")` & `exportAgentFiles` via `GET /api/v1/agent-config/export`).
