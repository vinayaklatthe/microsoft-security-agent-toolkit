# purview-audit-mcp

MCP server that exposes Microsoft Purview unified audit log search as agent tools.

## Status

Stub. Implementation lands in a subsequent release.

## Tools exposed

| Tool ID | Description | Required scopes |
|---|---|---|
| `purview_audit.search` | Search the unified audit log by user, operation, time range, workload. Read-only. | `AuditLog.Read.All` + Audit Reader role |
| `purview_audit.export` | Export search results for evidence preservation. Read-only. | `AuditLog.Read.All` + Audit Reader role |

## Common operations to filter on

- **Mailbox rules:** `New-InboxRule`, `Set-InboxRule`, `Enable-InboxRule`, `Disable-InboxRule`
- **OAuth grants:** `Consent to application`, `Add app role assignment grant to user`
- **eDiscovery / hold:** `CaseCreated`, `CaseHoldCreated`, `SearchCreated`
- **File activity:** `FileAccessed`, `FileDownloaded`, `FileSyncDownloadedFull`
- **Sign-in / privileged:** `Add member to role`, `Update user`

## Configuration

Set in `.env` at repo root (`TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`).

## See also

- [`docs/permissions-required.md`](../../docs/permissions-required.md)
- [`INTEGRATIONS.md`](../../INTEGRATIONS.md)
