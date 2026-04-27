# Quick Reference

## Verdict Reference

| Verdict | When to Use |
|---|---|
| True Positive (TP) | Confirmed malicious. Document what evidence supports the conclusion. |
| False Positive / Benign (FP) | Legitimate activity. Document what context ruled out malicious intent. |
| Escalate to IR | Confirmed TP requiring incident-level response. Requires handoff note. |
| Needs Monitoring | Suspicious, not yet meeting escalation criteria. |

## Investigation Tab Reference

| Tab | Contents |
|---|---|
| Triage | Claim ticket, raw log, parsed fields, detection rule, kill chain stage, user profile, enrichment fields, timer |
| Investigation | Enrichment data, correlation context, investigation steps, analysis notes entry, verdict submission |
| MITRE + CTI | Full ATT&CK technique definition, sub-techniques, threat intelligence enrichment, actor attribution |
| Detection Tuning | Current detection rule, evaluation questions, tuning rationale entry, FP/TP trade-off analysis |
| Network Map | Geographic node diagram, impossible travel detection, connection details, timeline. Identity alerts only. |

## Severity Reference

| Severity | Action |
|---|---|
| Critical (Red) | Immediate investigation. Escalate if confirmed TP. |
| High (Orange) | Prioritize before Medium and Low. Handoff note required on escalation. |
| Medium (Yellow) | Investigate to confirm intent. Context is the deciding factor. |
| Low (Gray) | Still requires triage and documented verdict. |

---

*SOC Lab — Axis Security Solutions*
*Free practice. Real skills. Interview-ready portfolios.*
*https://axissecuritylabs.github.io/axis-security-soc-lab/*