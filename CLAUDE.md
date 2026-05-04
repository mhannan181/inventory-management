# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded into memory at startup via `server/mock_data.py`

## Commands

**Backend** (from `server/`):
```bash
uv run python main.py
```

**Frontend** (from `client/`):
```bash
npm install && npm run dev
```

**Run all backend tests** (from repo root):
```bash
cd tests && uv run pytest backend/ -v
```

**Run a single test file:**
```bash
cd tests && uv run pytest backend/test_inventory.py -v
```

**Run a single test by name:**
```bash
cd tests && uv run pytest backend/test_inventory.py::test_function_name -v
```

## Architecture

### Filter System
The 4 filters (Time Period, Warehouse, Category, Order Status) are managed as a **module-level singleton** in `client/src/composables/useFilters.js` — refs declared outside the exported function so all components share the same state. `FilterBar.vue` writes to them; views read via `getCurrentFilters()` and pass the result as query params to `client/src/api.js`.

On the backend, `apply_filters()` and `filter_by_month()` in `server/main.py` handle all filtering. Important constraint: **inventory endpoint does not support month filtering** (inventory has no time dimension).

### Data Flow
```
FilterBar (useFilters composable)
  → view calls getCurrentFilters()
  → api.js builds URLSearchParams, calls FastAPI
  → FastAPI apply_filters() / filter_by_month()
  → Pydantic model validation
  → JSON response
  → view stores raw data in ref(), derived values in computed()
```

### Data Loading
All JSON files in `server/data/` are loaded once at startup in `mock_data.py` as module-level globals. Filtering never mutates these globals — endpoints always filter on copies. **Data changes don't persist across restarts.**

### Backlog ↔ Purchase Orders
`GET /api/backlog` dynamically computes `has_purchase_order` by cross-referencing `purchase_orders` list at request time. The `BacklogItem` Pydantic model includes this as `Optional[bool] = False`.

### Key Constraints
- Revenue goals: $800K/month single, $9.6M YTD all months
- Quarter mapping is hardcoded to 2025 in `QUARTER_MAP` in `main.py`
- `api.js` includes task and purchase-order methods (`getTasks`, `createTask`, etc.) — these endpoints must exist in `main.py` or calls will 404

## File Locations
- Views: `client/src/views/*.vue`
- Shared filter state: `client/src/composables/useFilters.js`
- API client: `client/src/api.js`
- Backend endpoints: `server/main.py`
- Data loading: `server/mock_data.py`
- Mock data: `server/data/*.json`
- Global styles/design tokens: `client/src/App.vue`
- Tests: `tests/backend/`

## Design System
- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI

## Code Style
- Always document non-obvious logic changes with comments

## Common Issues
1. Use unique keys in v-for (not `index`) — use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
