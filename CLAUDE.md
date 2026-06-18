# Claude Code instructions for `microsoft-security-agent-toolkit`

**Always read `HANDOFF.md` at the repo root before making any change.** It is the source of truth for design decisions, conventions, tool surface, and open work prioritization.

## Quick context

- **Repo role:** action layer (MCP servers, KQL snippets, Logic Apps templates, demos) for AI agents working on Microsoft Security.
- **Pairs with:** [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) (the knowledge layer, 88 skills, v0.2.0).
- **Status:** preview — scaffold complete, MCP implementations pending.

## Hard rules (do not violate)

1. Never log or commit a tenant secret. `.env` stays gitignored.
2. Every write tool (mutates tenant state) must take `confirm: true` and use the separate write-app registration. See `docs/permissions-required.md`.
3. Skills only declare `tools_required` — they never bundle this toolkit. The host routes.
4. No offensive (red-team) tooling — defensive and governance only.
5. No live-tenant calls in tests, demos, or samples — synthetic data only.

## Conventions

- Conventional-commit-ish (`scaffold:`, `feat(sentinel-mcp):`, `docs:`, `kql:`). Always add `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>` when AI-assisted.
- Branch off `main`. PR into `main`. One server / one snippet pack / one demo per PR.
- KQL files use the header documented in `kql-snippets/README.md`.

## Tool IDs (do not rename without cross-repo update)

`sentinel.run_kql`, `sentinel.list_incidents`, `sentinel.get_incident`, `sentinel.update_incident` (write) ·
`defender_xdr.list_alerts`, `defender_xdr.get_incident`, `defender_xdr.run_advanced_hunting`, `defender_xdr.update_incident` (write), `defender_xdr.isolate_device` (write) ·
`graph.signins`, `graph.risky_users`, `graph.directory_audit`, `graph.revoke_sessions` (write), `graph.disable_user` (write) ·
`purview_audit.search`, `purview_audit.export`

## When stuck

Pick the topmost unchecked item from "Open work" in `HANDOFF.md`. Phase 1 (`sentinel-mcp` end-to-end implementation) is the current priority.
