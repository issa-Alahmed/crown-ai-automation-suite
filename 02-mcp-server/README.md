# Secure HR MCP Server (PayCaptain Example)

## 🎯 Problem Solved
Every organisation has internal REST APIs but no easy way to expose them to AI clients like Claude Desktop. This workflow turns any existing API into a standards-compliant **MCP (Model Context Protocol) server** in minutes — no backend code, no hosting — while enforcing field-level security and full audit logging.

## ⚙️ How it Works
**MCP Client (e.g. Claude Desktop) → MCP Server Trigger** exposes 3 tools:
- `searchEmployees(query)` → Get Employees (Paginated HTTP) → Filter Matches (concat + lowercase) → Strip Sensitive Fields → Aggregate
- `getEmployeeById(employeeId)` → Get Employees → Filter Matching ID → Strip Sensitive Fields → Aggregate
- `updateEmployee(employeeId, values)` → Valid Fields Only (whitelist) → IF Has Valid Request? → POST Employee / Error Response

Every tool call routes through a **self-referencing `Execute Workflow` sub-workflow** via an `Operation` Switch, and all calls are logged to Google Sheets for audit.

## 🛠️ Tech Stack
- n8n
- **MCP Server Trigger** (`@n8n/n8n-nodes-langchain.mcpTrigger`)
- **Tool Workflow** nodes (self-referencing sub-workflow pattern)
- HTTP Request (PayCaptain REST API)
- Generic Header Auth (JWT token)
- Google Sheets (audit log)
- IF / Switch / Filter / Aggregate / Set (field whitelisting)

## 🚀 Setup Instructions
1. Import the `.json` file into your n8n instance.
2. Configure the following credentials:
   - **HTTP Header Auth** — PayCaptain JWT token (used by all 3 HTTP nodes)
   - **Google Sheets OAuth2** — audit log spreadsheet
3. Update:
   - The MCP Server Trigger `path` if you want a custom webhook URL
   - The Google Sheets Document ID + Sheet name in `Log Call`
   - The `company` query parameter (`paycaptain` → your tenant)
4. **Enable authentication on the MCP Server Trigger** before going to production (sticky note reminds you).
5. Connect your MCP client (Claude Desktop, Cursor, etc.) using the webhook URL from the MCP Trigger node.
6. Activate the workflow.

## 🏆 Key Architectural Feature
**Self-referencing sub-workflow pattern with defence-in-depth security** — the MCP tools point to the *same* workflow (`$workflow.id`) they live in, routing through an `Operation` Switch. This keeps tool definitions declarative while centralising all logic in one auditable path. Two security layers guard writes:
1. **`Valid Fields Only`** — a whitelist Set node that strips any field not in `[firstname, lastname, email, phone, niNumber, department, jobTitle, …]` before it ever reaches the API.
2. **`Has Valid Request?`** — an IF gate that short-circuits to a descriptive error response if the sanitised `values` object is empty, preventing no-op or malicious update attempts.

Reads are additionally protected by **`Strip Sensitive Fields`** Set nodes that explicitly rebuild the response with only whitelisted fields — never returning raw PayCaptain objects to the LLM.

## 📝 Known Pre-Upload Fix
The `Update Employee1` node's `jsonBody` contains a placeholder (`..`) that must be replaced with `...$('Valid Fields Only').item.json.values` before the workflow is functional. See project's JSON diff in the commit history.

---
*Built by M. Issa Alahmed (Crown Castle)*