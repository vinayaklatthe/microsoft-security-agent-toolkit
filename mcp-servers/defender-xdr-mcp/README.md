# defender-xdr-mcp

MCP server that exposes Microsoft Defender XDR as agent tools.

## Status

Stub. Implementation lands in a subsequent release.

## Tools exposed

| Tool ID | Description | Required scopes |
|---|---|---|
| `defender_xdr.list_alerts` | List XDR alerts (filterable by severity, status, service source). Read-only. | `SecurityIncident.Read.All` |
| `defender_xdr.get_incident` | Fetch a Defender XDR incident with full evidence graph. Read-only. | `SecurityIncident.Read.All` |
| `defender_xdr.run_advanced_hunting` | Run a Kusto advanced-hunting query across XDR tables. Read-only. | `ThreatHunting.Read.All` |
| `defender_xdr.update_incident` (write) | Update incident status / classification. Gated by `confirm: true`. | `SecurityIncident.ReadWrite.All` |
| `defender_xdr.isolate_device` (write) | MDE network isolation. Gated by `confirm: true`. | `Machine.Isolate` |

## Configuration

Set in `.env` at repo root (`TENANT_ID`, `CLIENT_ID`, `CLIENT_SECRET`).

## See also

- [`docs/permissions-required.md`](../../docs/permissions-required.md)
- [`INTEGRATIONS.md`](../../INTEGRATIONS.md)
