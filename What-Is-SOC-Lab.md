# What Is SOC Lab?

SOC Lab is a free, browser-based security operations center simulation platform built and maintained by Axis Security Solutions. It gives aspiring and working security analysts realistic, structured, hands-on experience with the decisions, tools, and workflows that define daily work inside a modern SOC.

Everything runs inside a single HTML file hosted on GitHub Pages. There is nothing to install, no account to create, and no backend required.

## What You Can Practice

- Alert triage and severity prioritization across 76+ simulated SIEM alerts spanning seven detection domains
- Structured investigations using raw log data, parsed event fields, kill chain staging, and user behavioral profiling
- MITRE ATT&CK technique mapping and threat intelligence enrichment for every investigated alert
- Detection rule writing and tuning in the Detection Engineering module
- Threat hunting using hypothesis-driven hunt plans with supporting log telemetry
- Full incident response through the NIST SP 800-61 lifecycle: containment, eradication, recovery, and lessons learned
- Digital forensics evidence analysis in the Forensics Lab module
- Portfolio building with STAR-format interview story generation tied to your actual investigation work

## Alert Coverage by Detection Domain

| Domain | Description |
|---|---|
| Email | Phishing, business email compromise, credential harvesting via email, and spoofing scenarios |
| Identity | Authentication anomalies, impossible travel, brute force, legacy auth bypass, MFA fatigue, and account compromise chains |
| Network | Port scans, C2 beaconing, DNS-based exfiltration, lateral movement, and traffic anomaly detection |
| Cloud | IAM role escalation, S3 policy misconfiguration, cloud resource abuse, and multi-stage cloud attack chains |
| EDR | PowerShell encoded command execution, LSASS memory dumping, ProcDump abuse, malicious parent-child process chains |
| Insider | Large file exports to personal cloud storage, USB mass storage on restricted accounts, anomalous data access patterns |
| Threat Intel | DNS lookups to known IOCs, connections to sinkholed C2 infrastructure, threat intel feed correlation scenarios |

## Who SOC Lab Is For

| Analyst Type | Description |
|---|---|
| Tier 1 (Entry Level) | First 0 to 18 months in a SOC. Guided investigations, scaffolded steps, template-assisted detection writing |
| Tier 2 (Mid Level) | 18+ months SOC exposure. Correlated multi-stage alerts, open-ended threat hunts, blank-canvas detection engineering |
| Career Transitioners | Professionals pivoting into cybersecurity who need demonstrable hands-on experience |
| Bootcamp Participants | Students needing simulation hours and documented investigation output |
| Hiring Managers | Professionals assessing candidate investigation quality via exported portfolio |