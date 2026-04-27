# Portfolio Builder

Converts every alert investigation into a structured portfolio entry with STAR-format story generation.

## Portfolio Entry Components

| Component | Description |
|---|---|
| Alert Title and Metadata | Name, MITRE technique ID, source category, tier, investigation date |
| Your Verdict vs. Correct Verdict | Side-by-side. Match = green. Mismatch = red + Reinvestigation Required. |
| Assessment Rating | Quality rating based on verdict accuracy, note depth, and enrichment completion |
| Enrichment Captured | Source IP, destination, hostname, user account |
| Investigation Notes | Full text of analysis notes written before verdict submission |
| Why This Verdict | Explanation of the expected correct verdict and reasoning |

## Reinvestigation Required

Alerts where your verdict did not match appear with a Reinvestigation Required label. Return to the alert, revise your notes based on coaching feedback, and resubmit. Portfolio accuracy score updates on correction.

> **Before Exporting:** Clear all Reinvestigation Required entries. Unresolved mismatch flags signal to a reviewer that you submitted verdicts without fully investigating.