# Wazuh Detection Lab

A home lab to simulate attacks on Windows and Linux and detect them with Wazuh SIEM.

## Setup

| Machine | Role |
|---|---|
| Wazuh v4.14.11 server (OVA) | Manager and dashboard |
| Windows 11 endpoint | Wazuh agent and Sysmon; runs Atomic Red Team; source of SSH logins |
| Ubuntu Server 24.04.5 endpoint | Wazuh agent and SSH server; target of SSH logins |

- All machines run on VirtualBox
- Network: Host-only (lab traffic) + second adapter (internet)

## Tests

| Endpoint | Test | What I did | What Wazuh showed |
|---|---|---|---|
| Ubuntu | SSH root login | Logged in as root over SSH from the Ubuntu VM itself | SSH root login success, rule 100010 (custom) |
| Ubuntu | Repeated invalid users | Tried `fakeuser` from Windows | Rule 100011 (custom) |
| Ubuntu | New user | `sudo useradd demo_user` | Rule 100012 (custom) |
| Ubuntu | Login after brute force | Wrong passwords, then the correct one, from Windows | Rules 100002 and 100016 (custom) |

## Custom rule: SSH root login (100010)

Rule file: [rules/local_rules.xml](rules/local_rules.xml)

It is checked after the default rule 5715 (SSH authentication success) matches, and fires only when the user is `root`.

I tested it with `wazuh-logtest`, then with a real login. Root password login was enabled temporarily for this test.

The 100010 alert shown here is from a login on the Ubuntu VM itself (source `127.0.0.1`). My root login from Windows followed several failed attempts, and Wazuh's default rule 40112 (multiple authentication failures followed by a success) matched it instead.

**Possible false positives:** approved admin or backup jobs that log in as `root`.

### Screenshots

**Rule**
![Rule](screenshot/01-rule.png)

**Logtest output**
![Logtest output](screenshot/02-logtest.png)

**Agent active**
![Agent active](screenshot/03-agent-active.png)

**SSH login from Windows**
![SSH login](screenshot/04-ssh-login.png)

**Alert list**
![Alert list](screenshot/05-alert-list.png)

**Alert details**
![Alert details](screenshot/06-alert-details.png)

## Custom rule: repeated invalid SSH users (100011)

Rule file: [rules/local_rules.xml](rules/local_rules.xml)

Raises an alert when one source IP repeatedly tries to log in with usernames that don't exist. It counts matches of the default rule 5710 (login attempt with a non-existent user) from the same IP within 120 seconds.

| Setting | Value |
|---|---|
| Level | 10 |
| MITRE ATT&CK | T1110 (Brute Force) |

**Test:** ran `ssh fakeuser@<ubuntu-ip>` several times from Windows-vm with wrong passwords, then searched `rule.id: 100011` in Threat Hunting.

**Possible false positives:** a user or script repeatedly using a mistyped username.

![Rule 100011](screenshot/07-rule-100011.png)
![Alert 100011](screenshot/08-alert-100011.png)
![Alert 100011](screenshot/09-alert-100011.png)

## Custom rule: new Linux user created (100012)

Raises an alert when a new account is created on the Ubuntu endpoint. It builds on the default rule 5902. MITRE ATT&CK: T1136.001 (Create Account: Local Account).

**Test:** ran `sudo useradd demo_user` on Ubuntu.

Incident report: [New Linux user created](reports/incident-001-new-user.md)

![Rule 100012](screenshot/11-rule-100012.png)

![Alert 100012](screenshot/12-alert-100012.png)

Rule 100012

Alert 100012

## Custom rules: login after SSH brute force (100001, 100002, 100016)

These three rules work together to spot a password attack that succeeds.

| Rule | Level | Job |
|---|---|---|
| 100001 | 5 | Catches each failed SSH password (default rule 5760) |
| 100002 | 10 | Fires on repeated failures from one IP within 120 seconds |
| 100016 | 13 | Fires when that IP then logs in successfully within 300 seconds |

MITRE ATT&CK: T1110 (Brute Force), T1078 (Valid Accounts).

**Test:** from Windows, entered several wrong passwords for `vboxuser` on Ubuntu, then the correct one.

Incident report: [SSH login after brute force](reports/incident-002-ssh-bruteforce.md)

![Alert 100002](screenshot/13-alert-100002.png)

![Alert 100016](screenshot/14-alert-100016.png)

## Problems I fixed

- Dashboard not opening: wrong static IP, on a different network
- Agent not registered after snapshot restore: re-registered with agent-auth
- Ubuntu had no SSH service: installed `openssh-server`
- Root SSH login denied with the correct password: `PermitRootLogin` had to be set to `yes`
- Source IP missing from the alert: I had typed `$(scrip)` instead of `$(srcip)`

## What I learned

- How VirtualBox Bridged and Host-only networks differ, and why a wrong static IP broke my dashboard access
- A running agent service doesn't mean it's connected; it also has to be registered with the server
- Attack logs show up on the target machine, so filtering by the wrong agent can hide them
- How a custom rule builds on a default rule with `if_sid`

## Next

- More ATT&CK techniques
- Rules for sudo use, critical file changes and web scanning
