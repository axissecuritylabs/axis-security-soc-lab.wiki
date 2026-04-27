# Alert Investigation: The Four-Tab Workflow

Clicking any alert row opens the investigation panel — a full-screen overlay with four tabbed sections.

## Tab 1: Triage

Starting point for every investigation. Contains the raw log, parsed event fields, detection rule disclosure, kill chain stage, subject user profile, and enrichment input fields.

> **Claim Ticket First:** The Claim Ticket button must be clicked before filling enrichment fields or accessing the decision row. This mirrors real SOC queue ownership workflows.

## Tab 2: Investigation

Your analytical work happens here. Tier 1 alerts include task-gated investigation steps with written answer requirements before each step completes. Tier 2 alerts present enrichment data without scaffolding.

**Write your analysis notes here.** A single sentence is insufficient. Notes should address what behavior was detected, what context revealed, what you ruled out, and your conclusion.

## Tab 3: MITRE + CTI

Full ATT&CK technique entry including tactic category, adversary use patterns, sub-techniques, and detection data sources. Threat intelligence context covering known threat actor groups, active campaigns, and malware families.

## Tab 4: Detection Tuning

Current detection rule in a syntax-highlighted block followed by evaluation questions: Was this signal or noise? What change prevents similar FPs while preserving TP coverage?

## Verdict Options

| Verdict | When to Use |
|---|---|
| True Positive (TP) | Confirmed malicious or verified security event requiring action |
| False Positive / Benign (FP) | Alert fired on legitimate activity with valid business explanation |
| Escalate to IR | Confirmed TP requiring incident-level response. Requires handoff note. Activates IR Console. |
| Needs Monitoring | Suspicious activity not yet meeting escalation criteria |