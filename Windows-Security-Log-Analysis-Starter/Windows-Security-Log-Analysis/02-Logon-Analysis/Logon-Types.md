# Common Windows Logon Types

| Logon type | Meaning | Example context |
|---|---|---|
| 2 | Interactive | Local keyboard/console sign-in |
| 3 | Network | Access to a resource over a network |
| 5 | Service | A service starting or logging on |
| 10 | RemoteInteractive | Remote Desktop / Terminal Services |
| 11 | CachedInteractive | Sign-in using cached domain credentials |

## Investigation tips
- Interpret the logon type together with the account and process.
- A Type 5 logon for `SYSTEM` can be expected for Windows services.
- A Type 3 logon is not automatically suspicious; identify the source and accessed resource.
- Confirm whether the account and activity are expected in the environment.
