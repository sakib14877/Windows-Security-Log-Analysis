# Windows Security Log Analysis

**Author:** Sakib Khan Rony  
**Focus:** Windows Event Viewer, authentication events, account management, and beginner SOC-style investigations.

## Project overview
This repository documents hands-on investigations of Windows Security logs. Each case records the event ID, relevant fields, observed evidence, interpretation, limitations, and recommended validation steps.

The goal is to demonstrate careful log analysis—not to label an event as malicious without sufficient evidence.

## Repository contents
- `01-Windows-Event-Logs/Event-IDs.md` — quick reference for studied Windows Security events.
- `02-Logon-Analysis/Logon-Types.md` — common Windows logon types.
- `03-Investigation-Cases/Case-01-Failed-Logon.md` — previously observed Event ID 4625.
- `03-Investigation-Cases/Case-02-Service-Logon.md` — previously observed Event ID 4624.
- `03-Investigation-Cases/Case-03-User-Creation.md` — previously observed Event ID 4720.
- `04-Screenshots/` — add your own redacted Event Viewer screenshots.
- `05-Lessons-Learned/Key-Findings.md` — investigation takeaways.

## Lab environment
- Operating system: Microsoft Windows
- Log source: Event Viewer → Windows Logs → Security
- Tool used: Windows Event Viewer (`eventvwr.msc`)

## How to reproduce
1. Press `Win + R`.
2. Run `eventvwr.msc`.
3. Open **Windows Logs → Security**.
4. Select **Filter Current Log...**.
5. Enter an event ID such as `4624`, `4625`, or `4720`.
6. Review the **General** and **Details** tabs.
7. Record the timestamp, account, logon type, process, source address (if present), and status fields where relevant.

## Evidence and privacy
Add screenshots that you captured yourself. Before publishing, redact usernames, computer names, domain names, IP addresses, and other personal information where appropriate. Never upload passwords, tokens, or private organizational logs.

## Important analysis principle
A failed logon, service logon, or account-creation event is not automatically evidence of an attack. Correlate timestamps, account context, process information, surrounding events, and system configuration before drawing conclusions.

## Current status
Initial case studies are documented from prior lab observations. More cases, screenshots, and detection queries will be added as the lab progresses.
