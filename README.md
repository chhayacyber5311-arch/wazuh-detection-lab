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
![Rule] Rule with $(srcip) and authentication_success
(screenshot/01-rule.png)

**Logtest output**
![Logtest output] Output with id: '100010'
(screenshot/02-logtest.png)

**Agent active**
![Agent active] Ubuntu agent Active
(screenshot/03-agent-active.png)

**SSH login from Windows**
![SSH login] PowerShell with the root@Ubuntu prompt
(screenshot/04-ssh-login.png)

**Alert list**
![Alert list] rule.id: 100010 results
(screenshot/05-alert-list.png)

**Alert details**
![Alert details] agent.name, data.srcip, data.dstuser
(screenshot/06-alert-details.png)

## Problems I fixed

- Dashboard not opening: wrong static IP, on a different network
- Agent not registered after snapshot restore: re-registered with agent-auth
- Defender blocked the Atomic Red Team installer: updated windows-VM temporary protection setting off
- Ubuntu had no SSH service: installed `openssh-server`
- Root SSH login denied with the correct password: `PermitRootLogin` had to be set to `yes`

## What I learned

- How VirtualBox Bridged and Host-only networks differ, and why a wrong static IP broke my dashboard access
- A running agent service doesn't mean it's connected; it also has to be registered with the server
- How a custom rule builds on a default rule with `if_sid`

## Next

- More ATT&CK techniques
- SSH brute force detection rule
