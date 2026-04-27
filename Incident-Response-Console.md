# Incident Response Console

The IR Console activates when a high or critical alert is escalated to full incident status. Follows the NIST SP 800-61 Computer Security Incident Handling framework across four sequential phases.

## NIST SP 800-61 Lifecycle

| Phase | Description |
|---|---|
| Containment | Stop the spread. Isolate hosts, disable accounts, block IPs and domains, block hashes, revoke sessions, preserve evidence. Preserve forensic evidence before attempting removal. |
| Eradication | Remove the threat. Remove scheduled tasks, rotate KRBTGT (double-reset required, minimum 10-hour interval), reset credentials, apply blocks. |
| Recovery | Restore operations. Reverse containment actions individually as systems are validated. Rebuild from image and apply patches. Monitor 48–72 hours post-recovery. |
| Lessons Learned | Six required sections with enforced minimum word counts. Closes the IR case on submission. |

## Interactive IR Features

| Feature | Description |
|---|---|
| IR Severity Clock | Live elapsed timer color-coded against breach notification windows: 1 hour Critical, 4 hours High, 24 hours Medium |
| Live Scope Tracker | IOC chips update in real time — ACTIVE (red, pulsing) or CONTAINED (green) as actions are applied |
| Visual Case Timeline | Chronological dot timeline colored by phase. Reversed actions shown as strikethrough. |
| IR Team Comms | Simulated messages from IR Lead, CISO, Legal, HR, IT Ops, and Threat Intel triggered by actions and phase transitions |
| Phase Completion Summary | Shows completed actions and flags skipped recommendations before allowing phase advance |
| Endpoint Monitor Cross-Update | IR containment actions update Endpoint Monitor status in real time |

## Reversible vs Irreversible Actions

| Action | Reversible |
|---|---|
| Isolate Host | Yes — Uncontain Host |
| Block IP / Domain | Yes — Unblock |
| Block Hash | Yes — Remove Hash Block |
| Reset Credentials / Disable Account | Yes — Re-enable Account |
| Block Domain at Gateway | Yes — Unblock Domain |
| Revoke All Sessions | No |
| Preserve Evidence | No |
| Remove Scheduled Task | No |
| Rebuild from Image | No |
| Rotate KRBTGT (x2) | No — must be performed twice with minimum 10-hour interval |
| Apply Patch / Hotfix | No |

## Lessons Learned: Required Sections

| Section | Minimum Word Count |
|---|---|
| 1. Incident Timeline | 50 words |
| 2. Root Cause Analysis | 40 words |
| 3. Detection Gap Assessment | 40 words |
| 4. Containment and Eradication Actions Taken | 40 words |
| 5. Deconfliction Notes | 30 words — mandatory regardless of incident type |
| 6. Recommendations and Remediation | 40 words |