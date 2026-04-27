# Tips for Getting the Most Out of SOC Lab

## Before Each Session

- Complete Orientation before your first alert and revisit it after long breaks
- Read the Analyst Guide SOC Workflow tab before your first Tier 2 session
- Set a session goal: domain coverage, accuracy improvement, or depth on complex alerts
- Filter to Untriaged sorted by Critical and High severity at the start of each session

## While Working Alerts

- Use the Kill Chain Stage indicator before reading parsed event fields
- Write analysis notes as you investigate — not after you have already decided
- Review the full Subject User Profile before assessing any identity alert
- On Network Map alerts, read the Connection Timeline from the first event forward
- Always open the Detection Rule disclosure before writing your Detection Tuning assessment
- When escalating, write the handoff note as if the Tier 2 analyst has zero context on the case

## Using the IR Console

- Apply containment actions in logical order: revoke sessions before disabling the account, block IP before blocking the domain at gateway
- Watch the Live Scope Tracker — every action should transition the relevant IOC chip from ACTIVE to CONTAINED
- Read the IR Team Comms feed after each action for operationally accurate stakeholder guidance
- Do not skip recommended actions without understanding why they are recommended
- Complete all Lessons Learned sections thoroughly — Deconfliction Notes is required regardless of incident type

## Building a Portfolio Worth Showing

- Treat every investigation note as if a senior analyst will review it for peer quality assessment
- Work across all seven detection domains for full breadth of exposure
- Clear every Reinvestigation Required flag before exporting
- Check your Scorecard regularly for patterns in FP/TP misclassification