# Windows Security Event ID Quick Reference

| Event ID | Meaning | What to inspect |
|---|---|---|
| 4624 | Successful logon | Account, logon type, authentication package, source |
| 4625 | Failed logon | Account, logon type, failure reason/status, source |
| 4634 | Account logged off | Account, logon ID, timestamp |
| 4647 | User-initiated logoff | Account, logon ID, timestamp |
| 4648 | Logon attempted using explicit credentials | Subject, target account, process |
| 4672 | Special privileges assigned to a new logon | Account, privileges, logon ID |
| 4720 | User account created | Creator, new account, account attributes |
| 4726 | User account deleted | Deleted account, subject/creator |
| 4740 | User account locked out | Locked account, caller computer (if present) |

## Notes
- Event availability depends on Windows audit policy and system configuration.
- Field names and displayed details can vary by Windows version and event.
- Use the event's **Details** tab/XML when a field is unclear.
- These IDs are a starting point for investigation, not proof of malicious activity.
