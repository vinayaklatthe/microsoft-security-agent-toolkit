# Deployment shapes

The toolkit supports three deployment shapes. Pick the one that matches your audience and existing licensing.

## Shape 1 - Security Copilot user (lowest effort)

**You have:** Microsoft Security Copilot license, an AI agent host (VS Code Copilot, Claude Code, Cursor, etc.).

**You install:**
- [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) into your agent host.
- Nothing from this toolkit.

**How it works:**
- Skills give the agent **the workflow**.
- Microsoft Security Copilot's first-party plugins (Defender, Sentinel, Entra, Purview, Intune) provide **the live data layer**.
- The agent reasons over the skill workflow and asks Security Copilot for live signals.

**When to choose this:** You already pay for Security Copilot and your analysts use the Security Copilot portal. Lowest effort, no infrastructure.

## Shape 2 - IDE-native analyst (most flexible)

**You have:** An MCP-aware AI host (Claude Code, Cursor, Copilot CLI, Gemini CLI, etc.) and read access to your Microsoft tenant.

**You install:**
- [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) into your agent host.
- One or more MCP servers from this toolkit (`mcp-servers/sentinel-mcp`, `mcp-servers/defender-xdr-mcp`, etc.).
- Configure your host to point at the MCP servers.

**How it works:**
- Skills give the agent the workflow.
- MCP servers expose live tenant data as agent tools.
- The agent walks the skill workflow, calls MCP tools as it goes, and produces a structured result.

**When to choose this:** Your analysts live in an IDE or CLI, not the Defender / Sentinel portal. Most differentiated use of the toolkit.

## Shape 3 - Custom SOC agent (programmatic)

**You have:** A custom-built SOC agent on Copilot Studio, AutoGen, LangGraph, Semantic Kernel, or similar.

**You install:**
- [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills) as the agent's system-prompt knowledge layer (load skill markdown into the prompt context).
- The MCP servers from this toolkit, **or** the underlying REST APIs (Defender XDR REST, Sentinel REST, Microsoft Graph, Purview) as tool definitions in your framework.

**How it works:**
- Same as Shape 2, but the agent is custom-built rather than a desktop AI host.
- You control routing, observability, RBAC, and approval gates.

**When to choose this:** Enterprise SOC modernization. Highest leverage, longest sell cycle.

## Comparison

| Dimension | Shape 1 | Shape 2 | Shape 3 |
|---|---|---|---|
| Setup effort | Lowest | Medium | Highest |
| Cost | Security Copilot license | Free | Engineering time |
| Data plane | Security Copilot plugins | MCP servers | MCP or REST |
| Where analysts work | Security Copilot portal + IDE | IDE / CLI | Custom UI |
| Best for | Existing Security Copilot customers | Engineering-heavy SOCs | Large enterprise SOCs |
| Toolkit needed | No | Yes | Yes |
