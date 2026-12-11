# UserFlow Tool (`ScreenFlowPage`)

The **UserFlow Tool** is TruQalis's visual user-journey designer and interactive flow simulator. It lets product teams, designers, and engineers model multiple user flows per project, plan each module in 5 structured layers, connect transitions, and simulate or preview the experience.

---

## 1. Design Mode

- **Left Sidebar (User Flows):**
  - Create multiple User Flows (`+ New User Flow`), rename them inline, or delete any flow (including the last one).
  - Each flow maintains its own independent set of modules and transition edges.
- **Infinite Canvas:**
  - Drag modules freely in any direction (including negative coordinates), pan the canvas, zoom (`- 100% +`), or click **Fit to Screen** (`Maximize2`) to frame all modules.
  - Connect modules by dragging from a module's **right output port** to another module's **left input port**.
  - Orthogonal rounded-corner connectors automatically route around modules.

---

## 2. 5-Layer Module Planner

Clicking the **pencil** icon on any module opens the **Module Plan** modal:

1. **Module Identity:** Module Name (auto-focused on creation), Module ID / route, Description, and `Starting Point (Entry Module)` toggle.
2. **Visual Layout:**
   - **Visual Layout** tab: Add UI blocks (`Header`, `Sidebar`, `Hero`, `Search / Filter`, `Form`, `Table / List`, `Card / Grid`, `Chart / KPI`, `Tabs`, `Accordion`, `Media / Image`, `Badge / Alert`, `Button Bar`, `Footer`) with `Full` / `Half` / `Side` sizing and reorder controls.
   - **Text Explanation** tab: Freeform layout notes, typography, colors, or Figma references.
3. **Events:** Define JS/UI events (`onClick`, `onSubmit`, `onChange`, etc.) and actions (`Navigate to Module`, `Open Popup / Modal`, `Call API`, `Update State`, `Show Toast / Alert`, `Run Custom JS / Package`) with optional target module links.
4. **API Integration:** Document backend endpoints consumed by the module.
5. **Dynamic Content & Performance:** Define state bindings, default UI states (*Loading Skeleton, Empty State, Error Retry, Optimistic Update*), lazy loading, and caching notes.

---

## 3. Simulate Mode

Switch to **Simulate** in the top bar to walk through the active User Flow step-by-step:

- **Current Position:** The active module displays a **`● You Are Here`** badge and a glowing emerald border.
- **Where to Click:** Outgoing clickable **Event Pills** pulse in emerald green with a `Click to go → <Target>` tooltip.
- **Focus:** Inactive modules and non-clickable transitions are dimmed so only the current step and its available actions stand out.
- **Flow Simulation Trace:** Click the **Trace** button on the right edge to expand or collapse the step-by-step transition log, or **Reset** to return to the starting module.

---

## 4. Module Play Preview Popup

Click the green **Play** icon on any `INITIAL MODULE` card to open a focused **Module Preview**:

- **Left:** Browser-frame preview showing the module's route, node type, description, visual layout blocks, and layout text description.
- **Right:** **Module Events** list. Clicking any navigation event/transition jumps to the target module, and a **Back** button lets you step backward through your navigation history.

---

---

# Part 2: Developer Reference

> **For Developers:** This section maps the **UserFlow Tool** (`ScreenFlowPage`) to its local Dexie store, MongoDB collection, Express route, and MCP writer.

- **Storage:** Saved locally in IndexedDB (`db.screenFlows`) and synced to MongoDB (`ScreenFlow` collection via `PUT /api/screenflow/:id`) with `flows: [{ id, name, modules, edges }]`.
- **MCP Tool (`writeUserFlow`):** Supports `# [flow] Flow Name`, `## [module] Title (route: /path, initial: true)`, 5-layer planner bullets (`description`, `visual`, `events`, `api`, `dynamic`, `performance`), and `## Transitions`.
