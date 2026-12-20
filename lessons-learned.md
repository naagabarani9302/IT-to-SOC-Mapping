# Lessons Learned

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| Hyper-V Manager showed no VM options | Not connected to the local server | Connect to Server, Local computer |
| Ubuntu VM failed to start (error 0x800705AA) | Not enough free host RAM | Closed other apps, lowered startup memory |
| Ubuntu kernel panic ("deadlocked on memory") | Low RAM with Dynamic Memory enabled | Disabled Dynamic Memory and set fixed RAM |
| Looked for failed-login logs on the wrong VM | Logs live on the SSH *server* (Ubuntu), not the client (Kali) | Checked auth log on Ubuntu |

## What I learned
- A Private switch gives true isolation but has no DHCP, so static IPs are required.
- Authentication evidence is recorded on the system being accessed, so a SOC analyst must know which host holds which log.
- Resource limits on the host are a real constraint when building a lab.

## Interview story (STAR)
- **Situation:** I wanted to practise SOC investigation safely without touching production or home-network systems.
- **Task:** Build an isolated lab and connect my IT/IAM experience to SOC controls.
- **Action:** Built Kali and Ubuntu VMs on a Private Hyper-V switch, set static IPs, hardened SSH with UFW, verified isolation, and mapped five IAM tasks (resets, unlocks, phishing reports, group changes, role changes) to NIST controls and log evidence.
- **Result:** A repeatable lab and a mapping showing how everyday access-management work becomes Tier-1 detection and triage, which I reuse in later SIEM projects.

## Evidence
![Ubuntu kernel panic from low memory](lab/screenshots/troubleshooting-kernel-panic-oom.png)
