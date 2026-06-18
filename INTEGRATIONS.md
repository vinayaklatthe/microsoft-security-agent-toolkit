# Integrations: skill <-> tool mapping

This document maps each skill in [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) to the **tools / MCP servers** in this toolkit that it can call to operate on live tenant data.

Skills declare what they need via `tools_required` in front-matter (Tier-3 onward). Hosts that support tool routing - Claude Code, GitHub Copilot, Cursor, Copilot CLI, Gemini CLI - resolve those declarations to whichever MCP server, plugin, or REST client is mounted in that environment.

## Tool inventory

| Tool ID | What it does | Server / API |
|---|---|---|
| `sentinel.run_kql` | Run KQL on a Microsoft Sentinel / Log Analytics workspace | `mcp-servers/sentinel-mcp` or Microsoft Sentinel MCP (preview) |
| `defender_xdr.get_incident` | Fetch a Defender XDR incident with evidence | `mcp-servers/defender-xdr-mcp` or Defender XDR REST |
| `defender_xdr.list_alerts` | List alerts (filterable by service source, severity, status) | `mcp-servers/defender-xdr-mcp` |
| `defender_xdr.run_advanced_hunting` | Run advanced hunting query across XDR tables | `mcp-servers/defender-xdr-mcp` |
| `graph.signins` | Query Entra sign-in logs | `mcp-servers/graph-security-mcp` or Microsoft Graph |
| `graph.risky_users` | List risky users / identity protection state | `mcp-servers/graph-security-mcp` |
| `graph.revoke_sessions` | Revoke a user's refresh tokens / sessions (write) | `mcp-servers/graph-security-mcp` |
| `purview_audit.search` | Search the unified audit log | `mcp-servers/purview-audit-mcp` or Audit Log Search API |
| `purview_audit.export` | Export audit results for evidence preservation | `mcp-servers/purview-audit-mcp` |

## Skill -> tools matrix (selected)

The skills below are the most operationally heavy ones in `microsoft-security-skills`. The full list will be generated automatically once `tools_required` metadata is added to every skill.

### Threat protection / SecOps

| Skill | Tools required |
|---|---|
| `defender-xdr` | `defender_xdr.get_incident`, `defender_xdr.list_alerts`, `defender_xdr.run_advanced_hunting` |
| `defender-for-endpoint` | `defender_xdr.get_incident`, `defender_xdr.run_advanced_hunting` |
| `defender-for-identity` | `defender_xdr.list_alerts`, `graph.signins`, `defender_xdr.run_advanced_hunting` |
| `sentinel` | `sentinel.run_kql` |
| `sentinel-detection-engineering` | `sentinel.run_kql` |
| `unified-secops-platform` | `defender_xdr.list_alerts`, `sentinel.run_kql` |
| `compromise-recovery` | `graph.revoke_sessions`, `defender_xdr.get_incident`, `purview_audit.search` |
| `defender-tvm` | `defender_xdr.run_advanced_hunting` |

### Identity & access

| Skill | Tools required |
|---|---|
| `entra-id-protection` | `graph.risky_users`, `graph.signins`, `graph.revoke_sessions` |
| `conditional-access-mfa` | `graph.signins` |
| `azure-pim` | `graph.signins` |
| `entra-id-governance` | `graph.signins` |

### Compliance & data

| Skill | Tools required |
|---|---|
| `purview-audit` | `purview_audit.search`, `purview_audit.export` |
| `purview-ediscovery` | `purview_audit.search`, `purview_audit.export` |
| `purview-insider-risk-management` | `purview_audit.search` |
| `purview-communication-compliance` | `purview_audit.search` |

### AI / Copilot

| Skill | Tools required |
|---|---|
| `copilot-for-m365-readiness` | `purview_audit.search`, `graph.signins` |
| `purview-ai-hub` | `purview_audit.search` |

## Tier-3 SOC operator skills (planned in the skills repo)

These are **workflow** skills that orchestrate multiple tools per invocation. They drive the design of the MCP servers in this toolkit.

| Skill | Tools required |
|---|---|
| `incident-triage-xdr` | `defender_xdr.list_alerts`, `defender_xdr.get_incident` |
| `identity-compromise-investigation` | `defender_xdr.get_incident`, `graph.signins`, `graph.risky_users`, `purview_audit.search`, `graph.revoke_sessions` |
| `bec-investigation` | `defender_xdr.get_incident`, `purview_audit.search`, `graph.signins`, `defender_xdr.run_advanced_hunting`, `graph.revoke_sessions` |
| `data-exfil-investigation` | `purview_audit.search`, `defender_xdr.run_advanced_hunting`, `sentinel.run_kql` |
| `endpoint-incident-investigation` | `defender_xdr.get_incident`, `defender_xdr.run_advanced_hunting` |
| `kql-hunting-pack` | `sentinel.run_kql`, `defender_xdr.run_advanced_hunting` |

## How a host resolves `tools_required`

Skills do **not** import or bundle any of the servers above. They only declare intent. Resolution happens at the host level:

| Host | How tools resolve |
|---|---|
| Claude Code | MCP server registry (`~/.config/claude/mcp.json`) |
| GitHub Copilot in VS Code | MCP servers configured in VS Code MCP settings |
| Cursor | MCP servers configured in Cursor settings |
| Copilot CLI / Gemini CLI | MCP server registry per host |
| Custom (Copilot Studio, AutoGen, LangGraph) | Tools wired by the agent author; this manifest is the contract |

If a tool is not registered in the host, the agent should **fall back to read-only knowledge mode** for that skill - explain what it would do, list the queries it would run, and stop. It must not invent data.

## Roadmap

- [ ] Generate this matrix automatically from `tools_required` front-matter once added to every skill
- [ ] Add a `validate-tool-coverage` script in the skills repo that fails CI if a skill declares a tool not listed here
- [ ] Publish a manifest endpoint (`tools.json`) that hosts can fetch to auto-discover tool surface
