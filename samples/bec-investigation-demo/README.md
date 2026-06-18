# Sample: BEC investigation demo

End-to-end demo that ties together:

- The `bec-investigation` skill in [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills)
- The `defender-xdr-mcp`, `graph-security-mcp`, `purview-audit-mcp`, and `sentinel-mcp` servers in this repo
- The `email/suspicious-inbox-rule.kql` and `identity/impossible-travel-signins.kql` snippets

## Status

Scaffold. The runnable demo (sample tenant data + script + screencast) lands in a subsequent release.

## What this demo shows

> Analyst: "Defender XDR incident 12847 looks like BEC for `priya@contoso.com`. Investigate."

The agent should:

1. **Match the skill** - `bec-investigation` from front-matter routing.
2. **Pull live data** - via the MCP servers:
   - `defender_xdr.get_incident(12847)` - confirm scope
   - `purview_audit.search(user='priya@contoso.com', operations=['New-InboxRule','Set-InboxRule'])` - find malicious rule
   - `graph.signins(userPrincipalName='priya@contoso.com', last 7d)` - look for token replay
   - `sentinel.run_kql(<email/suspicious-inbox-rule.kql>)` and `sentinel.run_kql(<identity/impossible-travel-signins.kql>)`
3. **Apply skill anti-patterns** - revoke sessions before password reset.
4. **Produce a structured timeline** - first sign-in from suspect IP, rule creation, exfil candidates, recommended containment, ticket text.

## Files (planned)

| File | Purpose |
|---|---|
| `script.md` | Step-by-step narration of what the agent should do |
| `expected-output.md` | The structured timeline a correct run produces |
| `sample-data/` | Synthetic incident / sign-in / audit JSON for offline demo |
| `mcp-config.example.json` | Host MCP config to register the four servers |

Roadmap tracked in the toolkit's GitHub issues.
