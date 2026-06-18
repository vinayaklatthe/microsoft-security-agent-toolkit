# Project handoff / agent context

This file is the single source of truth for any AI agent (GitHub Copilot, Claude Code, Cursor, Gemini CLI, etc.) or human contributor picking up work on this repo.

> **If you are an AI agent starting a new session in this repo, read this file first.** It captures all the design decisions, conventions, and open work that you will not be able to infer from the code alone.

---

## TL;DR — What this repo is

**Name:** `microsoft-security-agent-toolkit`
**Owner:** `vinayaklatthe`
**License:** MIT
**Status:** Preview — scaffold complete, implementations pending
**Pairs with:** [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) (v0.2.0, 88 skills)

This is the **action layer** ("hands") for the skills repo ("brain"). Skills teach an agent *how* to do Microsoft Security work; this repo lets the agent actually do it on a live Microsoft tenant.

```
microsoft-security-skills          microsoft-security-agent-toolkit
        (brain)                              (hands)
   "how to do BEC IR"           +    "run KQL, read incidents,
   "when to revoke sessions"         revoke sessions, query Audit"
```

---

## Decision log — why things are the way they are

| Decision | Why |
|---|---|
| **Sibling repo, not a folder in the skills repo** | Different audiences (analyst vs builder), different deps (Node/Python MCP vs pure markdown), different release cadence. Adding code to the knowledge repo would have polluted both. |
| **Name: `microsoft-security-agent-toolkit`** | Pairs cleanly with `microsoft-security-skills` ("skills + toolkit"). Doesn't lock to MCP — survives future REST/SDK additions. Avoids "Security Copilot" branding (would conflict with the Microsoft product). |
| **MIT license** | Matches the skills repo. |
| **MCP-first but not MCP-only** | MCP is the current best agent-tool interop. The folder is `mcp-servers/`, but `INTEGRATIONS.md` lists tool IDs abstractly so REST clients or first-party plugins can satisfy them too. |
| **Skills do not bundle the toolkit** | Skills only declare `tools_required` in front-matter. The host (Claude Code, Copilot, Cursor) routes those declarations to whichever tool provider is registered. Keeps the knowledge layer pure. |
| **Two-app-registration pattern (read vs write)** | Documented in `docs/permissions-required.md`. Read app for daily hunting/investigation; write app gated behind human approval for containment actions. |
| **`confirm: true` parameter on every write tool** | Hard interlock against autonomous destructive actions. Documented in each MCP server's README. |
| **KQL snippets are runnable text, not pseudocode** | An agent must be able to read a `.kql` file and execute it as-is via the Sentinel MCP tool. Each snippet has a structured header (Title / MITRE / Data source / Use case / Tuning) so agents can search by attribute. |
| **Three deployment shapes** | Security Copilot user (no toolkit needed), IDE-native analyst (MCP-based), Custom SOC agent (programmatic). Each one is documented with its own setup. The toolkit is most differentiated for shape 2. |
| **Stubbed MCP servers with full README contracts before any code** | The tool surface is the contract that skills depend on. Stabilizing READMEs first lets the skills repo add `tools_required` metadata in parallel without churn. |

---

## Repo layout (what is where, and why)

```
microsoft-security-agent-toolkit/
├── README.md                     <- entry point, three deployment shapes
├── INTEGRATIONS.md               <- skill ↔ tool surface contract (the API)
├── HANDOFF.md                    <- this file
├── LICENSE                       <- MIT
├── .env.example                  <- secrets template (NEVER commit .env)
├── .gitignore                    <- excludes .env, node_modules, __pycache__
├── docs/
│   ├── deployment-shapes.md      <- shape 1/2/3 setup
│   ├── permissions-required.md   <- per-server scopes + RBAC
│   └── secrets-management.md     <- runtime secret stores, rotation, revocation
├── mcp-servers/
│   ├── sentinel-mcp/             <- KQL on Log Analytics workspace
│   ├── defender-xdr-mcp/         <- incidents, alerts, advanced hunting
│   ├── graph-security-mcp/       <- Entra sign-ins, risky users, audit, revoke
│   └── purview-audit-mcp/        <- audit search, eDiscovery
├── kql-snippets/
│   ├── identity/                 <- SigninLogs, AADRiskyUsers, IdentityLogonEvents
│   ├── endpoint/                 <- DeviceProcessEvents, DeviceNetworkEvents
│   ├── email/                    <- EmailEvents, EmailUrlInfo, EmailPostDeliveryEvents
│   └── data/                     <- CloudAppEvents, OfficeActivity (DLP/MDA)
├── playbooks/
│   ├── logic-apps/               <- Sentinel SOAR ARM/Bicep templates (planned)
│   └── copilot-studio/           <- prompt-flow templates (planned)
└── samples/
    ├── bec-investigation-demo/
    ├── identity-compromise-demo/
    └── secops-modernization-demo/
```

Every folder has a README that defines its contract even when implementation is still a stub. **Do not add code without first reading the folder README** — it documents the conventions for that surface.

---

## Conventions

### KQL snippets

Every `.kql` file in `kql-snippets/` MUST have this header:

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

Filename is slug-style (`failed-mfa-spray.kql`, not `Untitled.kql`). The header is parsed by tooling so an agent can search by MITRE technique.

### MCP server READMEs

Every `mcp-servers/<name>/README.md` MUST document:

1. **Tool ID table** — `tool_id`, description, required scopes, read vs write.
2. **Configuration** — which env vars from `.env` it reads.
3. **Alternatives** — if a Microsoft-shipped MCP server can satisfy the same surface.
4. **Cross-links** — to `docs/permissions-required.md` and `INTEGRATIONS.md`.

### Write tool gating

Every write tool (any tool that mutates tenant state — revoke sessions, isolate device, disable user, kill mailbox rule, update incident) MUST:

- Take a `confirm: true` parameter explicitly.
- Be listed separately in the server README's tool table with the `(write)` marker.
- Require a separate, opt-in app registration (`secagent-write` per `docs/permissions-required.md`).
- Have a corresponding skill in `microsoft-security-skills` that explicitly requires human approval before invocation.

### Secrets

- Never log raw `CLIENT_SECRET`, access tokens, or refresh tokens. Each server must redact them in log output by default.
- `.env` is gitignored. Do not add it back.
- For Azure-hosted runtimes, prefer Workload Identity Federation over a stored client secret.

### Commit messages

Conventional-commit-ish: `scaffold:`, `feat(sentinel-mcp):`, `docs:`, `fix:`, `kql:`. Always include the `Co-authored-by: Copilot` trailer when an AI agent contributed.

### Branches and PRs

- Branch off `main`.
- Open a PR against `main`. Do not merge directly.
- One server / one snippet pack / one demo per PR. Avoid mega-PRs.

---

## Companion repo: `microsoft-security-skills`

| Thing | Value |
|---|---|
| URL | https://github.com/vinayaklatthe/microsoft-security-skills |
| Version | 0.2.0 |
| Skills | 88 |
| Validators | `validation/check-structure.mjs` (offline), `validation/check-links.mjs` (network), `validation/run-evals.mjs` (model-dependent) |
| Skill template | YAML front-matter (`name`, `description` with WHEN / DO NOT USE), then required H2s in order: `## When to use`, `## Approach`, `## Guardrails`, `## Common anti-patterns`, `## Example prompts`, `## Microsoft Learn` |
| Validator quirk | `## Approach` must match literally — variants like `## Approach (OT)` will fail. Use `### Subsection` underneath instead. |
| `tools_required` metadata | **Not yet added.** Tier-3 work — see open work below. |

The skills repo's `INTEGRATIONS.md` cross-links to this toolkit. When this toolkit changes its tool surface, update `INTEGRATIONS.md` in **both** repos.

---

## Open work (priority order)

When you start a new session, pick the topmost unchecked item.

### Phase 1 — Wire one server end-to-end (highest ROI)

- [ ] **Implement `mcp-servers/sentinel-mcp/`** in Python (FastMCP) or Node.
  - Tools to implement first: `sentinel.run_kql`, `sentinel.list_incidents`, `sentinel.get_incident`.
  - Auth: `azure-identity` `ClientSecretCredential` from `.env`; future-proof for `WorkloadIdentityCredential`.
  - Output: structured JSON rows with column metadata (so the agent can reason about types).
  - Tests: at least one offline test using a recorded workspace response.
  - Document the exact host config snippet (Claude Code `mcp.json`, VS Code MCP, Cursor) in the server README.

### Phase 2 — Make existing skills self-routing

- [ ] **Add `tools_required` front-matter** to every applicable skill in `microsoft-security-skills`. Use the matrix in `INTEGRATIONS.md` as the seed.
- [ ] Extend `validation/check-structure.mjs` to (a) accept the new field, (b) validate every declared tool ID exists in this toolkit's `INTEGRATIONS.md` (via a fetched manifest or vendored copy).

### Phase 3 — Hero demo

- [ ] **`samples/bec-investigation-demo/` end-to-end**:
  - `sample-data/incident-12847.json` (synthetic Defender XDR incident)
  - `sample-data/audit-priya.json` (synthetic Purview Audit results)
  - `script.md` (the agent prompt + expected tool calls)
  - `expected-output.md` (the timeline / IoCs / containment plan a correct run produces)
  - `mcp-config.example.json` (Claude Code config registering all four servers in mock mode)
  - 2-minute screencast (link from README once recorded)

### Phase 4 — Remaining MCP servers

- [ ] `defender-xdr-mcp` — same shape as sentinel-mcp, target `SecurityIncident.Read.All` + `ThreatHunting.Read.All` Graph scopes.
- [ ] `graph-security-mcp` — sign-ins + risky users + audit; revoke-sessions write tool gated.
- [ ] `purview-audit-mcp` — wraps the unified audit log search API.

### Phase 5 — KQL pack expansion

- [ ] Add 5–10 more snippets per data plane (target ~30 total). Mapped to MITRE ATT&CK matrix rows for easy navigation.

### Phase 6 — Logic Apps + Copilot Studio templates

- [ ] Logic Apps: revoke-sessions playbook, kill-malicious-inbox-rule playbook, isolate-device-on-malware playbook, MDTI enrichment playbook (per the planned matrix in `playbooks/logic-apps/README.md`).
- [ ] Copilot Studio: BEC investigator topic, incident triage topic, KQL runner topic.

---

## Tier-3 SOC operator skills (planned in skills repo, drives this toolkit's design)

These workflow skills are not yet authored, but their `tools_required` already drove the MCP server tool surface. When they ship in the skills repo, this toolkit will already be able to execute them.

| Skill | Tools required |
|---|---|
| `incident-triage-xdr` | `defender_xdr.list_alerts`, `defender_xdr.get_incident` |
| `identity-compromise-investigation` | `defender_xdr.get_incident`, `graph.signins`, `graph.risky_users`, `purview_audit.search`, `graph.revoke_sessions` |
| `bec-investigation` | `defender_xdr.get_incident`, `purview_audit.search`, `graph.signins`, `defender_xdr.run_advanced_hunting`, `graph.revoke_sessions` |
| `data-exfil-investigation` | `purview_audit.search`, `defender_xdr.run_advanced_hunting`, `sentinel.run_kql` |
| `endpoint-incident-investigation` | `defender_xdr.get_incident`, `defender_xdr.run_advanced_hunting` |
| `kql-hunting-pack` | `sentinel.run_kql`, `defender_xdr.run_advanced_hunting` |

---

## Things NOT to do

- **Do not** add code that calls live tenant APIs to the skills repo. Skills are knowledge only.
- **Do not** bundle a Microsoft tenant secret in any sample, demo, or test fixture. Use synthetic data.
- **Do not** wire write tools into a fully autonomous loop in samples or docs. Human-approval gating is non-negotiable.
- **Do not** rename tool IDs (`sentinel.run_kql`, etc.) without updating `INTEGRATIONS.md` in **both** repos at the same time.
- **Do not** create offensive (red-team) tooling. This is a defensive-and-governance toolkit. Generic offensive content lives elsewhere on GitHub.
- **Do not** add framework-specific (LangGraph, AutoGen, Semantic Kernel) wrappers to the core MCP servers. Keep the servers framework-neutral; framework wrappers belong in `samples/`.

---

## Where prior context lives

If you need more historical context than this file provides:

- **PR history on the skills repo** — design rationale for many decisions (PR #5 = Tier-2 expansion 58→88; PR #6 = INTEGRATIONS.md cross-link).
- **Skills repo README** — overall positioning vs other agent-skills repos (e.g. mukul975/Anthropic-Cybersecurity-Skills), the three-deployment-shapes story.
- **`docs/deployment-shapes.md`** in this repo — full setup detail per shape.

---

## How to resume an agent session against this repo

If you are an AI agent in a fresh VS Code / Claude Code / Cursor / Copilot CLI session:

1. Read this file (`HANDOFF.md`) end-to-end first.
2. Read `INTEGRATIONS.md` to understand the tool surface contract you are building toward.
3. Read the README of whichever folder you are about to touch — it has the conventions for that surface.
4. Pick the topmost unchecked item from "Open work" above.
5. Branch off `main`, do the work, open a PR.

If you are a human, same — except you can ignore step 1 and skim it. ;-)
