# Alert Queue

The Alert Queue is the primary work surface in SOC Lab. It contains 76+ simulated alerts organized to mirror what analysts encounter in real enterprise SIEM feeds.

## Workflow Per Alert

1. **Claim the ticket** — click the Claim Ticket button at the top of the Triage tab to start the investigation timer and open the decision row
2. Read the raw log and correlated sim log timeline
3. Fill in structured enrichment fields: source IP, destination, host, user, process, analyst notes
4. Navigate four tabs: Triage, Investigation, MITRE + CTI, Detection Tuning
5. Write a mandatory escalation handoff note when escalating Critical or High severity alerts
6. Submit a verdict: Escalate, Investigating, False Positive, or Needs Monitoring
7. Receive coaching on your decision

## Queue Interactivity

| Feature | Description |
|---|---|
| Alert Ticker | Live SIEM-style feed in the topbar rotates simulated alert messages every 4 seconds |
| Alert Aging | Claimed alerts without a decision within 5 minutes display a pulsing orange OPEN badge |
| Investigation Timer | Live timer starts on ticket claim. Green under 3 minutes, orange 3–7, red beyond 7 |
| Coaching Reactions | Feedback tuned to severity — Critical incorrect decisions trigger more urgent styling |

## Filter Controls

| Filter | Description |
|---|---|
| All | Complete queue with no filtering |
| Untriaged | Alerts not yet receiving a verdict — start here each session |
| Benign/FP | Alerts closed as False Positive |
| Reinvestigate | Alerts flagged for verdict mismatch — clear before ending a session |
| CTI | Alerts with active threat intelligence enrichment |
| CS IOA | CrowdStrike Indicators of Attack behavioral detections |
| Critical / High | Severity-specific filters |
| EDR / Identity / Network / Cloud / Email / Insider | Domain-specific filters |

## Reset Controls

| Button | Action |
|---|---|
| Reset Queue | Clears alert decisions and activity only. Cases and IR data preserved. |
| Reset All Progress | Clears everything. Cannot be undone. Confirmation dialog required. |

## Alert Severity Reference

| Severity | Meaning |
|---|---|
| Critical (red) | Immediate investigation required. Escalate if confirmed TP. |
| High (orange) | High-confidence detection. Prioritize. Handoff note required on escalation. |
| Medium (yellow) | Suspicious activity requiring context to confirm intent. |
| Low (gray) | Low-confidence or low-impact. Still requires triage and documented verdict. |