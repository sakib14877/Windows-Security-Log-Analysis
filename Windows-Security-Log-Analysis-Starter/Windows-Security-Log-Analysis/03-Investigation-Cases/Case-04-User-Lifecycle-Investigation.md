# Case 04: Windows User Account Lifecycle Investigation

## Objective
Investigate Windows Security logs to identify user account creation, deletion, and successful logon activity.

## Evidence Collected

| Event ID | Event Description | Observation |
|---|---|---|
| 4720 | A user account was created | Account creation event detected |
| 4726 | A user account was deleted | Account deletion event detected |
| 4624 | An account was successfully logged on | Successful logon event detected |

## Investigation Findings
- Windows recorded a user account creation event (4720).
- A user account deletion event (4726) was recorded afterward.
- Successful logon activity (4624) was also observed.
- The events demonstrate how Windows Security logs can support account lifecycle monitoring.

## Conclusion
Windows Security Event IDs 4720, 4726, and 4624 provide useful evidence for monitoring account management and authentication activities.

## Tools Used
- Windows Event Viewer
- Windows Security Logs
- GitHub
