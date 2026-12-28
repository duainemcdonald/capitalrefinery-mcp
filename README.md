# Capital Refinery — Remote MCP & Verified Deal Memory Server

[![MCP Remote Server](https://img.shields.io/badge/MCP-2025--11--25%20Streamable%20HTTP-0f172a)](https://capitalrefinery.com/integrations/claude)
[![Access](https://img.shields.io/badge/Access-Read--Only%20mcp%3Aread-15803d)](https://capitalrefinery.com/company/security)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

**Read-only Model Context Protocol (MCP) server for private equity, private credit, commercial real estate, commercial banking, and M&A advisory teams.**

Give Claude, ChatGPT, Cursor, or institutional AI agents governed, read-only access to cell-cited Deal Spines, statement tie-outs, QoE add-back bridges, covenant headroom ledgers, Stress Lab previews, package revision drift, Deal Readiness blockers, and RFC-8785 + Ed25519 signed verification receipts from [Capital Refinery](https://capitalrefinery.com)—with explicit typed refusal codes whenever required inputs are missing or unit-mismatched instead of silent zeros.

---

## Live Discovery & Endpoints

- **Remote MCP Endpoint (Streamable HTTP, 11 tools):** `https://capitalrefinery.com/api/mcp/v1`
- **Public Remote MCP Manifest (HTTP 200):** `https://capitalrefinery.com/api/mcp/v1/manifest`
- **Verified Deal Memory MCP (Authenticated, 10 tools incl. Ed25519 receipts):** `https://capitalrefinery.com/api/mcp/deal-memory/v1`
- **Well-Known Agent Discovery:** `https://capitalrefinery.com/.well-known/mcp.json`
- **Public Ed25519 JWKS (Offline Receipt Verification):** `https://capitalrefinery.com/app/api/.well-known/jwks.json`
- **Offline Receipt Verifier (Open Source, Node + Python):** [ed25519-financial-receipt-verifier](https://github.com/duainemcdonald/ed25519-financial-receipt-verifier)
- **Protocol Version:** `2025-11-25` (also supports `2025-06-18`)
- **Authentication:** Tenant-scoped `mcp:read` API key (`X-API-KEY` or `Authorization: Bearer`). OAuth 2.1 Connectors Directory packaging remains on the roadmap.
- **Documentation & Evaluation:**
  - [Claude MCP Integration](https://capitalrefinery.com/integrations/claude)
  - [ChatGPT MCP Integration](https://capitalrefinery.com/integrations/chatgpt)
  - [Integrations & Stack Co-Existence Hub](https://capitalrefinery.com/integrations)
  - [Security & Trust Architecture](https://capitalrefinery.com/trust)

---

## Core Doctrine: The Three-Way Rule

Every financial figure returned by Capital Refinery resolves to one of three explicit states inside a `truth_contract` response envelope:

1. **Document-Located:** Bound to its exact Excel sheet & cell coordinate (e.g., `Financials-Q1-2026.xlsx`, `Income Statement!F2`) or PDF page + bounding box, with declared unit and scale metadata (`$1`, `$000`, `$M`).
2. **Formula-Derived:** Computed deterministically in Python from document-located operands—zero language-model financial arithmetic.
3. **Explicitly Refused (Typed Withholding):** When a required input is missing or states an incompatible unit, the tool withholds the figure and returns a machine-readable `refusal_code` and plain reason instead of defaulting to zero.

---

## Eleven Live Read-Only Tools (`/api/mcp/v1`)

| Tool | Description |
|---|---|
| `list_deals` | List deals visible to the authenticated tenant inside your authorized deal membership scope. |
| `get_deal_spine` | Return the served Deal Spine with source provenance (workbook cell or PDF coordinate) and typed absence reasons. |
| `get_deal_timeseries` | Return tenant-scoped served time-series observations across reporting periods with source provenance. |
| `check_covenant_headroom` | Return covenant headroom and typed unavailable reasons for a deal without inventing values. |
| `run_stress_preview` | Run a read-only registered stress scenario preview for a deal over the served financial baseline. |
| `get_ira_assurance_summary` | Return the served Deal Readiness summary and its reported VDR/evidence gaps. |
| `get_spine_bridge_manifest` | Return the deterministic Deal-Spine bridge workbook manifest (`manifest_id`, `content_sha256`, cited/derived/withheld/receipt counts, and tie-out status). |
| `get_spine_statement_tieout` | Return the deterministic statement tie-out comparing live-formula derived totals against served cited lines with exact Decimal values, variances, and receipt IDs. |
| `get_package_revision_drift` | Return deterministic package revision drift and decision continuity timeline (numeric, covenant, and document drift; never coerces absent values to zero or leaks withheld values). |
| `get_covenant_headroom_ledger` | Return the provenance-carrying covenant headroom ledger with fail-closed withheld and absent states plus optional revision history. |
| `get_external_room_coverage_summary` | Return external room coverage, visible document provenance, withheld counts, and readiness blockers without disclosing restricted document names. |

> **Authenticated Verified Deal Memory Surface (`/api/mcp/deal-memory/v1`):** Exposes 10 read-only tools (`list_accessible_deals`, `get_verified_financials`, `get_addback_and_qoe_bridge`, `get_covenant_headroom_and_stress`, `get_readiness_blockers_and_gaps`, `get_metric_provenance`, `get_package_revision_drift`, `get_covenant_headroom_ledger`, `get_external_room_coverage_summary`, and RFC-8785 + Ed25519 `get_signed_verification_receipt` under `receipts:read` scope).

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
        "X-API-KEY": "${CAPITAL_REFINERY_MCP_READ_KEY}"
      }
    }
  }
}
```

### Example Institutional Prompts

- *"Pull the served Deal Spine and statement tie-out for Deal X—cite exact workbook cells and report any withheld ratios verbatim."*
- *"Query the covenant headroom ledger across our active credit portfolio and flag any borrower within 0.25x of a covenant threshold."*
- *"Show numeric, covenant, and document revision drift on Deal Y since the last IC package freeze."*

---

## Security, Privacy & Compliance Boundaries

- **Strictly Read-Only:** `mcp:read` keys are structurally blocked from mutating deal payloads, triggering ingests, exporting raw unredacted VDR bytes, or changing permissions.
- **Database-Enforced Tenant Isolation:** Every invocation runs under named agent `mcp-read-agent`, enforces PostgreSQL Row-Level Security (RLS) and deal membership, and logs a tamper-evident audit row to `mcp_tool_audit_log`.
- **Self-Hosted Core Inference:** Capital Refinery’s native platform inference runs 100% on self-hosted open-weight models with zero third-party LLM API retention. Connecting an external Claude, ChatGPT, or agent client over `/api/mcp/v1` is strictly opt-in under your external client’s own terms and controls.
- **Scope:** Capital Refinery is flat-fee underwriting and deal-readiness software. It never issues valuation opinions, never matches or introduces buyers/sellers, never charges success fees, and does not accept PHI / HIPAA data.

---

## Links

- Website: https://capitalrefinery.com
- Sample Deal Rooms (no login): https://capitalrefinery.com/sample-rooms
- Free Refusal-Aware Calculators: https://capitalrefinery.com/tools
- Offline Ed25519 Receipt Verifier: https://github.com/duainemcdonald/ed25519-financial-receipt-verifier
- Machine-readable corpus (`llms.txt`): https://capitalrefinery.com/llms.txt
- Security & Trust: https://capitalrefinery.com/trust
- Contact / Workspace Scoping: https://capitalrefinery.com/evaluation
