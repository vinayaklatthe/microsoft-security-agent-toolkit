# Sample: identity compromise investigation demo

End-to-end demo for the `identity-compromise-investigation` workflow skill.

## Status

Scaffold. Runnable demo lands in a subsequent release.

## What this demo shows

> Analyst: "Entra Identity Protection flagged user `marco@contoso.com` as high risk. Investigate and contain."

The agent walks the `identity-compromise-investigation` workflow:

1. `graph.risky_users(upn='marco@contoso.com')` - confirm risk state and signals
2. `graph.signins(upn='marco@contoso.com', last 7d)` + `identity/impossible-travel-signins.kql`
3. `defender_xdr.list_alerts(serviceSource='MicrosoftDefenderForIdentity', user='marco')`
4. `purview_audit.search(user='marco@contoso.com')` - look for OAuth grants, role changes
5. **Containment** (gated by approval):
   - `graph.revoke_sessions(upn='marco@contoso.com', confirm=true)`
   - Force password reset and MFA re-registration via the skill's runbook
6. Produce timeline + suggested CA / IdP policy adjustments
