# Sample: SecOps modernization demo

Reference walkthrough of the `secops-modernization-90d` scenario pack (planned in [`microsoft-security-skills`](https://github.com/vinayaklatthe/microsoft-security-skills)).

## Status

Scaffold. The scenario pack itself ships in the next skills release; this demo wires it to live tooling.

## What this demo shows

A 90-day phased rollout plan a SOC lead can run alongside the agent:

1. **Discover** - `unified-secops-platform` skill + `defender_xdr.list_alerts` and `sentinel.run_kql` to inventory current detections, MTTR, false-positive rate.
2. **Migrate** - `sentinel-detection-engineering` + `detection-as-code` skills to bring legacy SIEM rules to Sentinel content hub.
3. **Tune** - `analytics-rule-tuning` skill + Sentinel API to suppress top FPs.
4. **Automate** - `sentinel-soar-playbooks` skill + Logic Apps templates from `playbooks/logic-apps/`.
5. **Augment** - integrate `security-copilot` for analyst assistance.

Each phase has exit criteria and a concrete agent prompt that drives the toolkit to verify completion.
