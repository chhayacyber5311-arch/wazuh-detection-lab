# Incident Report 002: SSH Login After Brute Force

| Field | Value |
|---|---|
| Date and time | Dec 29, 2026, 17:37:02 IST |
| Affected machine | Ubuntu (192.168.56.104) |
| Source IP | 192.168.56.103 |
| Account | vboxuser |
| Rules | 100002 (level 10), 100016 (level 13) |
| MITRE ATT&CK | T1110, T1078 |
| Verdict | True positive (authorised test) |

## What alerted
Rule 100016 fired because an IP that had just triggered the brute force rule (100002) then logged in successfully.

## Timeline (IST)
| Time | Event |
|---|---|
| 17:36:42 | Rule 100002: SSH brute force from 192.168.56.103 |
| 17:36:56 to 17:37:00 | Further failed passwords (100001) |
| 17:37:02 | Rule 100016: successful login from the same IP |

## What I checked
- Failed attempts: at least 7 failed passwords seen for vboxuser between about 17:36:23 and 17:37:00 IST
- Successful login (log time is UTC; 12:07:01 UTC is 17:37:01 IST): `Dec 29 12:07:01 Ubuntu sshd[2237]: Accepted password for vboxuser from 192.168.56.103 port 62154 ssh2`
- Source: 192.168.56.103 is my Windows 11 lab VM, which I used to simulate the attack. Activity from it was expected.
- Activity after login: none seen

## Conclusion
This was a true positive: repeated failed passwords followed by a successful login did happen. 
It was authorised because I ran the test myself from my own Windows 11 lab VM (192.168.56.103) against my own Ubuntu VM, using an account I know, to check rules 100002 and 100016.

## What I would do if it were not authorised
- Block the source IP
- End the active session and lock or reset the account
- Check for new users, SSH keys and sudo use after the login
- Escalate with the timeline and evidence

## Evidence
![Alert 100002](../screenshot/13-alert-100002.png)

![Alert 100016](../screenshot/14-alert-100016.png)
