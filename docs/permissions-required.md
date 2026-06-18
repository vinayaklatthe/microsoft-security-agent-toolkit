# Permissions required

The toolkit talks to your live Microsoft tenant. Use a **dedicated app registration** with least-privilege scopes for everyday agent use, and a separate app registration for write actions.

## Recommended split

| App registration | Purpose | Risk |
|---|---|---|
| `secagent-read` | Read-only hunting, triage, investigation | Low - cannot change tenant state |
| `secagent-write` | Containment actions (revoke sessions, disable users, kill mailbox rules, isolate device) | Higher - gate behind human approval |

Skills use `tools_required` to declare what they call. Map the read-only set to `secagent-read` and the write set to `secagent-write`. Most everyday investigation work uses only the read app.

## Per-server scope reference

### `mcp-servers/sentinel-mcp`

| Capability | Permission | Type | Where granted |
|---|---|---|---|
| Run KQL on workspace | `Log Analytics Reader` (Azure RBAC) on the workspace | Azure RBAC | Sentinel workspace |
| Read Sentinel incidents | `Microsoft Sentinel Reader` | Azure RBAC | Sentinel workspace |
| Update incident status (optional, write) | `Microsoft Sentinel Responder` | Azure RBAC | Sentinel workspace |

### `mcp-servers/defender-xdr-mcp`

| Capability | Permission | Type | API |
|---|---|---|---|
| Read incidents and alerts | `SecurityIncident.Read.All` | Application | Microsoft Graph |
| Run advanced hunting | `ThreatHunting.Read.All` | Application | Microsoft Graph (advanced hunting) |
| Update incident status (optional, write) | `SecurityIncident.ReadWrite.All` | Application | Microsoft Graph |

### `mcp-servers/graph-security-mcp`

| Capability | Permission | Type | API |
|---|---|---|---|
| Sign-in logs | `AuditLog.Read.All` | Application | Microsoft Graph |
| Risky users / identity protection | `IdentityRiskyUser.Read.All` | Application | Microsoft Graph |
| Audit logs | `AuditLog.Read.All` | Application | Microsoft Graph |
| Revoke sessions (write) | `User.RevokeSessions.All` | Application | Microsoft Graph |
| Disable / re-enable user (write) | `User.ReadWrite.All` | Application | Microsoft Graph |

### `mcp-servers/purview-audit-mcp`

| Capability | Permission | Type | API |
|---|---|---|---|
| Search unified audit log | `AuditLog.Read.All` | Application | Microsoft Graph |
| Audit Reader role | `Audit Reader` | Microsoft 365 role | Purview compliance portal |

## Granting scopes

1. Go to **Microsoft Entra admin center > App registrations > New registration**.
2. Name: `secagent-read` (or `secagent-write` for the write app).
3. Once created, go to **API permissions > Add a permission > Microsoft Graph > Application permissions**.
4. Add the scopes listed above for each server you intend to run.
5. Click **Grant admin consent** (requires Global Administrator or Privileged Role Administrator).
6. Go to **Certificates & secrets > New client secret**, copy it once into `.env`.
7. For Sentinel, also assign the Azure RBAC roles on the workspace (or a containing scope).

## Conditional Access

Treat the agent app registrations as **service principals** in your CA policies:

- Block from public internet ranges if the agent runs on managed infrastructure.
- Require a **named-location** match for the `secagent-write` principal.
- Enable **Workload identity** Continuous Access Evaluation if available - revoking a leaked secret should kick the agent off active sessions immediately.

## Approvals for write actions

The skills repo's containment skills (e.g. `compromise-recovery`, `bec-investigation`) explicitly require **human approval** before any destructive action. The toolkit enforces this in two ways:

1. The `secagent-write` app registration is opt-in - if it is not configured, the agent falls back to "explain what I would do" mode.
2. Each MCP server's write tools (e.g. `graph.revoke_sessions`) require an explicit `confirm: true` parameter that the host should obtain from the human before the agent issues.

Never wire write tools directly into a fully autonomous loop in production.
