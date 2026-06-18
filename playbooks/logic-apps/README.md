# Logic Apps SOAR templates

ARM / Bicep templates for Microsoft Sentinel SOAR playbooks referenced by the `sentinel-soar-playbooks` skill.

## Status

Scaffold. Templates land in a subsequent release.

## Planned templates

| Template | Trigger | Action |
|---|---|---|
| `revoke-sessions-on-risky-signin.json` | Sentinel incident with `RiskLevel == 'high'` and entity = User | Call Microsoft Graph `revokeSignInSessions`, post to Teams, update incident |
| `kill-malicious-inbox-rule.json` | Sentinel incident matching `suspicious-inbox-rule.kql` | Disable inbox rule via Exchange Online connector, post to Teams |
| `isolate-device-on-malware.json` | Sentinel incident with MDE `Malware` alert | Call MDE machine isolation, post to Teams |
| `enrich-with-mdti.json` | Any Sentinel incident with public IP entity | Enrich with Microsoft Defender Threat Intelligence, attach to incident |

All templates require explicit approval before destructive action when imported into a production workspace.
