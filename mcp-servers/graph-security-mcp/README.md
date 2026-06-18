# graph-security-mcp

MCP server that exposes Microsoft Graph security endpoints (Entra sign-ins, risky users, audit, identity actions) as agent tools.

## Status

Stub. Implementation lands in a subsequent release.

## Tools exposed

| Tool ID | Description | Required scopes |
|---|---|---|
| `graph.signins` | Query Entra sign-in logs. Read-only. | `AuditLog.Read.All` |
| `graph.risky_users` | List risky users / identity protection state. Read-only. | `IdentityRiskyUser.Read.All` |
| `graph.directory_audit` | Query Entra directory audit log. Read-only. | `AuditLog.Read.All` |
| `graph.revoke_sessions` (write) | Revoke a user's refresh tokens. Gated by `confirm: true`. | `User.RevokeSessions.All` |
| `graph.disable_user` (write) | Disable a user account. Gated by `confirm: true`. | `User.ReadWrite.All` |

## Configuration

Set in `.env` at repo root (`TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`).

## See also

- [`docs/permissions-required.md`](../../docs/permissions-required.md)
- [`INTEGRATIONS.md`](../../INTEGRATIONS.md)
