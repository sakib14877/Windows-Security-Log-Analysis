# Case 02 — SYSTEM Service Logon (Event ID 4624)

## Objective
Understand a successful service logon and distinguish normal system activity from suspicious activity.

## Observed evidence
| Field | Observation |
|---|---|
| Event ID | 4624 |
| Account | `SYSTEM` / `NT AUTHORITY` |
| Logon type | 5 (Service) |
| Process | `services.exe` |
| Authentication package | Negotiate |
| Source address | Not present in the observed event |

## Initial interpretation
The event records a successful Type 5 service logon for the local SYSTEM account. This is consistent with Windows service activity.

## Follow-up checks
1. Confirm the timestamp and service activity around the event.
2. Compare the process and account with expected Windows behavior.
3. Correlate the logon ID with related events when available.
4. Investigate only if the timing, account, process, or surrounding activity is unexpected.

## Conclusion
The observed event is consistent with a Windows service logon. No malicious activity can be concluded from this event alone.

## Evidence
Add a redacted screenshot in `04-Screenshots/` and link it here when available.
