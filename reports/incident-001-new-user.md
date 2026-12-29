# Incident Report 001: New Linux User Created

| Field | Value |
|---|---|
| Date and time | Dec 29, 2026 @ 13:12:11.426 |
| Affected machine | Ubuntu |
| Rule | 100012, level 8 |
| MITRE ATT&CK | T1136.001 (Create Account: Local Account) |
| Verdict | True positive (authorised test) |

## What alerted
Rule 100012 (New Linux user created) fired because a new account, demo_user, was created on the Ubuntu VM.

## What I checked
- Log line: `Dec 29 07:42:11 Ubuntu useradd[2628]: new user: name=demo_user, UID=1001, GID=1001, home=/home/demo_user, shell=/bin/sh, from=/dev/pts/0`
- Who ran the command: Ubuntu sudo[2626]: vboxuser : TTY=tty1 ; PWD=/home/vboxuser ; USER=root ; COMMAND=/usr/sbin/useradd demo_user
- Whether the account was expected: Yes. I created it myself to test rule 100012.
- Other activity around that time: 
  - Other activity around that time: At 13:12:11, a successful sudo to root, PAM session opened and closed, and a new group (demo_user) added.
  - AppArmor "DENIED mknod" events appeared earlier at 13:09:41;
  - I have not investigated them. I saw no login alerts in the events I reviewed.

## Conclusion
        This was harmless. The alert was a true positive because a new account really was created, but it was authorised activity. I created demo_user myself to test rule 100012. The sudo log shows vboxuser ran the useradd command from the VM console (tty1). I saw no login by demo_user in the events I reviewed.

## What I would do if it were not authorised
- Lock the account and check for active sessions
- Find out who created it and from which source IP
- Check the new account's groups and SSH keys
- Escalate with the evidence

## Evidence
![Alert](../screenshot/10-alert-100012.png)
