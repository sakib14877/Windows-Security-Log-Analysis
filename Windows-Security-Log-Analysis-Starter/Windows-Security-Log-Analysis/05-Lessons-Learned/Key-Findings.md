# Key Findings — Initial Windows Log Review

1. Event ID 4624 records successful logons; 4625 records failed logons.
2. Logon type provides context about how a logon occurred.
3. Type 5 commonly relates to service logons; a SYSTEM service logon can be normal.
4. A loopback source address (`127.0.0.1`) is local context, not evidence of a remote attacker.
5. Event ID 4720 records account creation. Review the creator and new account attributes.
6. One event rarely tells the whole story. Correlation and environmental context matter.
7. Good analyst notes separate **observed evidence**, **interpretation**, and **conclusion**.
