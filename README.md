# Wazuh Detection Lab

A home lab to simulate attacks on Windows and detect them with Wazuh SIEM.

## Setup
- Wazuh server (OVA) on VirtualBox
- Windows 11 endpoint with Wazuh agent and Sysmon
- Network: Host-only (lab traffic) + second adapter (internet)
- Atomic Red Team for attack simulation

## Tests
| Test | What I did | What Wazuh showed |
|---|---|---|
| T1053.005 (Scheduled Task) | Ran test 1, then cleanup | [alert name, rule ID] |
| Failed SSH logins | 3 wrong passwords from Windows to the server | [alert name, rule ID] |

## Problems I fixed
- Dashboard not opening: wrong static IP, on a different network
- Agent not registered after snapshot restore: re-registered with agent-auth
- Defender blocked the Atomic Red Team installer: [how you got past it]

## What I learned
- How VirtualBox Bridged and Host-only networks differ, and why a wrong static IP broke my dashboard access
- A running agent service doesn't mean it's connected; it also has to be registered with the server
- Attack logs show up on the target machine, so filtering by the wrong agent can hide them

## Next
- More ATT&CK techniques
- Custom detection rules
