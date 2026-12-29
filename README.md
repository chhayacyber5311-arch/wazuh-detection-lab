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
| Windows | T1053.005 (Scheduled Task) | Ran Atomic Red Team test 1, then cleanup | [alert name, rule ID] |
| Server | Failed SSH logins | 3 wrong passwords from Windows to the server | [alert name, rule ID] |
| Ubuntu | SSH root login | Logged in as root from Windows | SSH root login success, rule 100010 (custom) |

## Custom rule: SSH root login (100010)

Rule file: [rules/local_rules.xml](rules/local_rules.xml)

It is checked after the default rule 5715 (SSH authentication success) matches, and fires only when the user is `root`.

I tested it with `wazuh-logtest`, then with a real login. Root password login was enabled temporarily for this test.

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

![Rule 100012](screenshots/11-rule-100012.png)

![Alert 100012](screenshots/12-alert-100012.png)

Rule 100012

Alert 100012

## Problems I fixed
Dashboard not opening: wrong static IP, on a different network
Agent not registered after snapshot restore: re-registered with agent-auth
Ubuntu had no SSH service: installed openssh-server
Root SSH login denied with the correct password: PermitRootLogin had to be set to yes
Source IP missing from the alert: I had typed $(scrip) instead of $(srcip)

## What I learned
How VirtualBox Bridged and Host-only networks differ, and why a wrong static IP broke my dashboard access
A running agent service doesn't mean it's connected; it also has to be registered with the server
Attack logs show up on the target machine, so filtering by the wrong agent can hide them
How a custom rule builds on a default rule with if_sid

## Next
More ATT&CK techniques
SSH brute force detection rule
