# KQL snippets

Runnable KQL grouped by data plane. Each snippet is a `.kql` file with a header describing its purpose, MITRE ATT&CK mapping, intended data source, and tuning notes.

These are referenced by skills in [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) (e.g. `sentinel-detection-engineering`, `kql-hunting-pack`, `bec-investigation`).

## Folders

| Folder | Data source | Plane |
|---|---|---|
| `identity/` | `SigninLogs`, `IdentityLogonEvents`, `AADRiskyUsers`, `AADUserRiskEvents` | Sign-ins, identity protection, MDI |
| `endpoint/` | `DeviceProcessEvents`, `DeviceNetworkEvents`, `DeviceFileEvents`, `DeviceLogonEvents`, `DeviceImageLoadEvents` | MDE advanced hunting |
| `email/` | `EmailEvents`, `EmailUrlInfo`, `EmailAttachmentInfo`, `EmailPostDeliveryEvents` | MDO advanced hunting |
| `data/` | `CloudAppEvents`, `OfficeActivity`, DLP signals | MDA, Purview |

## File format

Every file follows this structure:

```kql
// Title:        <short title>
// MITRE:        T1078 (Valid Accounts)
// Data source:  SigninLogs (Entra)
// Use case:     <when to run>
// Tuning:       <known false positives, baselines>
// Author:       Microsoft Security Agent Toolkit
// License:      MIT

<KQL body>
```

The header is parsed by tooling (planned) so an agent can search snippets by MITRE technique, data source, or use case.

## Add a snippet

1. Pick the right folder (data source determines folder).
2. Use a slug-style filename: `failed-mfa-spray.kql`, not `Untitled.kql`.
3. Include the header above.
4. Validate it runs on a real workspace before committing.
5. Reference it from the matching skill if applicable.
