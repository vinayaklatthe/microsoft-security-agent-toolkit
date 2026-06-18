# Secrets management

The toolkit needs tenant secrets to authenticate. This file documents how to manage them safely across the three deployment shapes.

## Rules

1. **Never commit `.env` or any tenant secret.** `.gitignore` excludes `.env` by default - do not add it back.
2. **Use Workload Identity Federation when possible.** No client secret on disk; the platform brokers the token.
3. **Separate read and write app registrations.** See [`permissions-required.md`](permissions-required.md).
4. **Rotate client secrets quarterly.** Set Entra to expire them - never use the "never expires" option.
5. **Treat the agent's runtime as untrusted.** Anyone with shell access on the runtime can read in-process secrets.

## Storage by environment

| Where the agent runs | Recommended store |
|---|---|
| Developer laptop | OS keychain (macOS Keychain, Windows Credential Manager) via a launcher script |
| Shared analyst workstation | Avoid - use a per-user app registration or run on managed infra |
| GitHub Codespaces / Dev Container | Codespaces Secrets |
| Azure VM / Container Apps / AKS | **Workload Identity Federation** (no secret); fall back to Key Vault |
| Copilot Studio / Power Platform | Connection references + Microsoft-managed secret store |
| Custom Kubernetes | External Secrets Operator + Key Vault, never plain `Secret` resources |

## Local development

```bash
# 1. Copy template
cp .env.example .env

# 2. Fill in TENANT_ID / CLIENT_ID / CLIENT_SECRET / workspace details
# 3. Verify .env is gitignored
git check-ignore -v .env
# expected: .gitignore:1:.env  .env

# 4. Load before running an MCP server
# (per-server README documents the exact command)
```

## CI / automation

- Use **GitHub Actions Secrets** or your CI's secret store - never hardcode in workflow files.
- Use **OIDC federation** to Azure / Entra rather than long-lived client secrets where supported.
- For destructive workflows, require **environment protection rules** (manual approval) before the secret is materialized.

## Detection

The agent must never log raw `CLIENT_SECRET`, access tokens, or refresh tokens. Each MCP server in this repo redacts these in its log output by default. If you fork an MCP server, keep the redaction in place.

To audit, run:

```bash
# Find any potential secret leak in logs / code
git grep -nE 'eyJ[A-Za-z0-9_-]{20,}' || echo "no JWT-shaped strings found"
git grep -nE 'CLIENT_SECRET\s*=\s*[A-Za-z0-9~._-]{8,}' || echo "no inline secrets found"
```

## Revocation runbook

If a client secret leaks:

1. **Entra admin center > App registrations > [your app] > Certificates & secrets** - delete the leaked secret.
2. **Sign-in logs** - filter by service principal, last 24h, look for unfamiliar IPs / scopes.
3. **Audit logs** - filter on `Update application - Certificates and secrets management` to confirm the rotation.
4. If write scopes were granted to the leaked credential, run an investigation for any tenant-state changes (use the `compromise-recovery` and `purview-audit` skills to scope it).

This is itself a SOC scenario the skills cover - eat your own cooking.
