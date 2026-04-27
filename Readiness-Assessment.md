# Readiness Assessment: Trial Alert

Before accessing the live alert queue, every analyst must complete a tier-specific readiness trial. This trial appears automatically after completing the Analyst Guide and cannot be skipped. The trial must be completed with the correct triage decision before the queue unlocks.

## How the Trial Works

The trial presents a full-screen investigation modal with realistic raw log data, five structured investigation questions with hints, and coaching on the key indicators. Every question field must be answered before the decision buttons become active.

| Tier | Trial Alert | Routing on Failure |
|---|---|---|
| Tier 1 | Medium-severity phishing alert: typosquatted sender domain, high Proofpoint score (94/100), credential harvesting URL. Correct decision: Escalate. | Returns to Analyst Guide |
| Tier 2 | High-severity EDR alert: Office macro spawning encoded PowerShell at 2 AM, unsigned binary in AppData, active C2 beacon on port 4444. Correct decision: Escalate. | Routes to Tier 1 trial |

> **Routing Logic:** Tier 2 failures automatically switch to Tier 1 and launch the Tier 1 trial. Tier 1 failures return to the Analyst Guide. Completion is stored locally — the trial only appears once per tier per device.