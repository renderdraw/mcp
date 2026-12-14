# RenderDraw Official MCP Server (`com.renderdraw/mcp`)

Official Model Context Protocol (MCP) connector documentation and registry manifest for **RenderDraw** (`https://mcp.renderdraw.com/mcp`).

RenderDraw connects engineering drawings, CAD files, RFP packages, and product catalogs to:
1. **AI Construction Takeoffs & RFP Workflow Automation** — Estimator-reviewed PDF plan takeoffs, drawing revision tracking, and multi-step RFP/proposal workflows with configured human review gates.
2. **Salesforce & Enterprise 2D/3D Visual CPQ** — Interactive 2D/3D visual product configuration (`glTF`/`GLB` CAD pipelines and technical drawing validation) embedded natively in Salesforce CPQ and Salesforce Revenue Cloud.

---

## Connection Summary

| Property | Value |
|---|---|
| **Official MCP Registry Name** | `com.renderdraw/mcp` |
| **Streamable HTTP Endpoint** | `https://mcp.renderdraw.com/mcp` |
| **Health Endpoint** | `https://mcp.renderdraw.com/health` |
| **Protected Resource Metadata (RFC 9728)** | `https://mcp.renderdraw.com/.well-known/oauth-protected-resource/mcp` |
| **Authorization Server Metadata (RFC 8414)** | `https://platform.renderdraw.com/.well-known/oauth-authorization-server` |
| **Authentication** | OAuth 2.1 with PKCE (`S256`), Client ID Metadata Documents (CIMD), and Dynamic Client Registration (DCR) |
| **Supported Scopes** | `mcp:read`, `mcp:write`, `mcp:admin`, `offline_access` |
| **Documentation** | [https://renderdraw.com/mcp](https://renderdraw.com/mcp) |
| **Pricing** | [https://renderdraw.com/pricing](https://renderdraw.com/pricing) |
| **Support** | [https://renderdraw.com/support](https://renderdraw.com/support) · `support@renderdraw.com` |
| **Privacy Policy** | [https://renderdraw.com/privacy](https://renderdraw.com/privacy) |
| **Terms of Service** | [https://renderdraw.com/tos](https://renderdraw.com/tos) |

---

## Quick Setup by Client

### Claude (Web & Desktop)
1. Open **Settings → Connectors → Add custom connector** (or search **RenderDraw** in the Claude Connectors Directory).
2. Enter URL: `https://mcp.renderdraw.com/mcp`
3. Complete the OAuth 2.1 browser sign-in against your RenderDraw workspace.

### Claude Code CLI
```bash
claude mcp add --transport http renderdraw https://mcp.renderdraw.com/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "renderdraw": {
      "type": "http",
      "url": "https://mcp.renderdraw.com/mcp"
    }
  }
}
```

---

## Capabilities & Tool Families

All actions execute inside your authenticated RenderDraw tenant boundary using your existing account permissions and enforce MCP tool safety annotations (`readOnlyHint`, `destructiveHint`):

- **Workflow Automation:** List configured workflows, inspect required input schemas, trigger workflow runs, and monitor run progress while preserving configured human approval checkpoints.
- **Resources, Interactions & Catalogs:** Search and inspect tenant resources, product catalogs, Visual CPQ interactions, datasources, and spare-parts references.
- **Takeoff, CAD & Proposal Pipelines:** Monitor drawing takeoff ingestion status, 3D CAD conversion jobs, and proposal section drafts without leaving your assistant.

### Example Prompts
- *"List the active RenderDraw workflows in my workspace and show the input schema for our takeoff workflow."*
- *"Search my RenderDraw resources and catalogs for recent electrical or structural steel items."*
- *"Check the current status of my latest RenderDraw workflow runs, takeoff ingestions, and CAD conversions."*
- *"List recent interactions and proposals in my RenderDraw tenant so I can review open items."*

---

## Data Handling & Security

- **Scoped Tenant Access:** OAuth 2.1 tokens are scoped strictly to the RenderDraw tenant authorized during consent and can be revoked at any time.
- **No Foundation Model Training:** RenderDraw does not use customer drawings, project files, commercial pricing data, or MCP connector payloads to train foundation models or third-party AI models.
- **Full Details:** Review the MCP Connector Data Handling, Subprocessors, and Retention sections at [https://renderdraw.com/privacy](https://renderdraw.com/privacy).
