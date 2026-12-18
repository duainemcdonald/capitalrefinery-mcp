# Capital Refinery — Verified Deal Memory MCP Server

[![MCP Remote Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f172a)](https://capitalrefinery.com/integrations/claude)
[![Access](https://img.shields.io/badge/Access-Read--Only%20mcp%3Aread-15803d)](https://capitalrefinery.com/company/security)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**Read-only Model Context Protocol (MCP) server for private equity, private credit, commercial real estate, commercial banking, and M&A advisory teams.**

Give Claude, ChatGPT, Cursor, or institutional AI agents governed, read-only access to cell-cited financial statements, QoE add-back bridges, covenant headroom, Stress Lab outputs, and Institutional Readiness blockers from [Capital Refinery](https://capitalrefinery.com)—with explicit typed refusal codes whenever required inputs are missing or unit-mismatched instead of silent zeros.

---

## Remote Server Endpoint

- **Canonical URL (Streamable HTTP):** `https://capitalrefinery.com/api/mcp/v1`
- **Transport:** Remote Streamable HTTP (Read-Only)
- **Authentication:** Tenant-scoped `mcp:read` API key (Bearer token). OAuth 2.1 Connectors Directory packaging is on the roadmap.
- **Documentation & Evaluation:**
  - [Claude MCP Integration](https://capitalrefinery.com/integrations/claude)
  - [ChatGPT MCP Integration](https://capitalrefinery.com/integrations/chatgpt)
  - [Integrations & Stack Co-Existence Hub](https://capitalrefinery.com/integrations)
  - [Security & Data Handling](https://capitalrefinery.com/company/security)

---

## Core Doctrine: The Three-Way Rule

Every financial figure returned by Capital Refinery’s Verified Deal Memory MCP resolves to one of three explicit states inside a `truth_contract` response envelope:

1. **Document-Located:** Bound to its exact Excel sheet & cell coordinate (e.g., `Financials-Q1-2026.xlsx`, `Income Statement!E2`) or PDF page + bounding box, with declared unit and scale metadata (`$1`, `$000`, `$M`).
2. **Formula-Derived:** Computed deterministically in Python from document-located operands—zero language-model financial arithmetic.
3. **Explicitly Refused (Typed Withholding):** When a required input is missing or states an incompatible unit (e.g., facility count rather than currency), the tool withholds the figure and returns a machine-readable `refusal_code` and plain reason instead of defaulting to zero.

---

## Live Read-Only Tools (`/api/mcp/v1`)

| Tool | Description |
|---|---|
| `list_accessible_deals` | List authorized deals inside the authenticated tenant and deal-membership scope with bounded cursor pagination and immutable ingest run IDs. |
| `get_verified_financials` | Read served P&L, Balance Sheet, Cash Flow, Working Capital, and CRE Rent Roll rows with unit, currency, standing grade, and exact source locators. |
| `get_addback_and_qoe_bridge` | Read Reported vs. Normalized EBITDA add-back bridges, historical recurrence flags, and proof-of-cash tie-out status. |
| `get_covenant_headroom_and_stress` | Read covenant health, legal clause flags, and latest persisted deterministic & Monte Carlo Stress Lab runs (strictly read-only). |
| `get_readiness_blockers_and_gaps` | Read Institutional Readiness Assessment (IRA) named blockers, VDR completeness gaps, and data-quality warnings without exposing raw unredacted bytes. |
| `get_metric_provenance` | Trace a served metric back to its SHA-256 document, Excel sheet/cell, or PDF page + canonical bounding box (subject to document-name refusal gates). |

---

## Quick Configuration

Issue a tenant-scoped `mcp:read` key inside your Capital Refinery workspace (`Admin & Governance → API Keys`), then configure your MCP client:

### Generic Streamable HTTP Client (`mcp.json` / Cursor / Claude Code)

```json
{
  "mcpServers": {
    "capital-refinery": {
      "type": "http",
      "url": "https://capitalrefinery.com/api/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${CAPITAL_REFINERY_MCP_READ_KEY}"
      }
    }
  }
}
```

### Example Institutional Prompts

- *"Pull verified LTM revenue, reported EBITDA, and normalized EBITDA for Deal X—cite exact workbook cells and report any withheld add-backs verbatim."*
- *"Check current senior leverage and fixed-charge coverage headroom across our active direct lending portfolio and list any borrower within 0.25x of a covenant threshold."*
- *"What named readiness blockers remain open on Deal Y before we open Stage 2 LOI access?"*

---

## Security, Privacy & Compliance Boundaries

- **Strictly Read-Only:** `mcp:read` keys are structurally blocked from mutating deal payloads, triggering ingests, exporting raw unredacted VDR bytes, or changing permissions.
- **Database-Enforced Tenant Isolation:** Every invocation runs under named agent `mcp-read-agent`, enforces PostgreSQL Row-Level Security (RLS) and deal membership, and logs an immutable row to `mcp_tool_audit_log`.
- **Self-Hosted Core Inference:** Capital Refinery’s native platform inference runs 100% on self-hosted open-weight models with zero third-party LLM API retention. Connecting an external Claude, ChatGPT, or agent client over `/api/mcp/v1` is strictly opt-in under your external client’s own terms and controls.
- **Scope:** Capital Refinery is flat-fee underwriting and readiness software. It never issues valuation opinions, never matches or introduces buyers/sellers, never charges success fees, and does not accept PHI / HIPAA data.

---

## Links

- Website: https://capitalrefinery.com
- Sample Deal Rooms (no login): https://capitalrefinery.com/sample-rooms
- Machine-readable corpus (`llms.txt`): https://capitalrefinery.com/llms.txt
- Security & Trust: https://capitalrefinery.com/company/security
- Contact / Workspace Scoping: https://capitalrefinery.com/evaluation
