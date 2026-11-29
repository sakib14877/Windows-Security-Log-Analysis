# Case 01 — Failed Logon (Event ID 4625)

## Objective
Review a previously observed failed Windows logon and record the available evidence without assuming an attack.

## Observed evidence
| Field | Observation |
|---|---|
| Event ID | 4625 |
| Logon type | 2 (Interactive) |
| Source network address | `127.0.0.1` |
| Process | `C:\\Windows\\System32\\svchost.exe` |
| Provider / authentication details | User32 / Negotiate |
| Status | `0xC000006D` |
| Substatus | `0xC0000380` |

## Initial interpretation
The event records a failed interactive logon attempt. The source address is loopback (`127.0.0.1`), indicating the event reports a local-machine context rather than identifying a remote host.

The process and authentication details are useful context, but they do not independently identify the cause or prove malicious activity.

## Follow-up checks
1. Review nearby 4624 and 4625 events around the same timestamp.
2. Confirm the target account and whether the attempt was expected.
3. Inspect the full event XML and verify the meaning of the status/substatus for this Windows context.
4. Check whether repeated failures occurred and whether account lockout (4740) followed.
5. Correlate with relevant application or service logs if the source remains unclear.

## Conclusion
A failed interactive logon was observed. The available evidence is insufficient to attribute it to an attacker. Further correlation is required.

## Evidence
Add a redacted screenshot in `04-Screenshots/` and link it here when available.
