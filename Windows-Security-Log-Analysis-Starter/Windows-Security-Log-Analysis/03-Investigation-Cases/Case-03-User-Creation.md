# Case 03 — Local User Account Created (Event ID 4720)

## Objective
Review a local account-creation event and identify account attributes that should be validated.

## Observed evidence
| Field | Observation |
|---|---|
| Event ID | 4720 |
| Creator | `[REDACTED-HOST]\\ASUS` |
| New account | `CyberLabUser` |
| Password last set | `<never>` |
| Account expires | `<never>` |
| New UAC value | `0x15` |
| Reported attributes | Account Disabled; Password Not Required; Normal Account |

## Initial interpretation
A local user account named `CyberLabUser` was created by the ASUS account. The observed attributes included a disabled account and a password-not-required flag.

These attributes deserve validation, but the event alone does not establish whether the account was unauthorized or malicious.

## Follow-up checks
1. Confirm whether the account was intentionally created for a lab.
2. Check the account's current enabled/disabled state and group memberships.
3. Review nearby 4722 (account enabled), 4724 (password reset), and 4732 (member added to a local security group), if present.
4. Confirm the account's permissions and whether it is still needed.
5. Remove or disable test accounts only through an authorized administrative process.

## Conclusion
A local account-creation event was observed. The account attributes should be checked against the lab's intended configuration before deciding whether action is needed.

## Evidence
Add a redacted screenshot in `04-Screenshots/` and link it here when available.
