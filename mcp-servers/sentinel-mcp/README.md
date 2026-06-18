# sentinel-mcp

MCP server that exposes a Microsoft Sentinel / Log Analytics workspace as agent tools.

## Status

Stub. Implementation lands in a subsequent release. This README defines the contract so skills in [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) can declare `tools_required` against a stable surface.

## Tools exposed

| Tool ID | Description | Required scopes |
|---|---|---|
| `sentinel.run_kql` | Run a KQL query against the configured workspace and return rows. Read-only. | `Log Analytics Reader` on workspace |
| `sentinel.list_incidents` | List Sentinel incidents (filterable by severity, status, time range). Read-only. | `Microsoft Sentinel Reader` |
| `sentinel.get_incident` | Get a single Sentinel incident with related entities and alerts. Read-only. | `Microsoft Sentinel Reader` |
| `sentinel.update_incident` (write) | Update incident status / classification. Gated by `confirm: true`. | `Microsoft Sentinel Responder` |

## Configuration

Set in `.env` at repo root:

```
TENANT_ID=
CLIENT_ID=
CLIENT_SECRET=
SENTINEL_SUBSCRIPTION_ID=
SENTINEL_RESOURCE_GROUP=
SENTINEL_WORKSPACE_ID=
SENTINEL_WORKSPACE_NAME=
```

## Alternatives

If you do not want to self-host this server, point your agent at the **Microsoft Sentinel MCP** server (Microsoft, public preview) - the tool surface is compatible.

## See also

- [`docs/permissions-required.md`](../../docs/permissions-required.md)
- [`INTEGRATIONS.md`](../../INTEGRATIONS.md)
- [`kql-snippets/`](../../kql-snippets/) - runnable KQL referenced by skills
