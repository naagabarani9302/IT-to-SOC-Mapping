# PRJ-01: Enterprise IT-to-SOC Control Mapping & Dual-OS Lab

Two years of enterprise IT and identity-and-access work, translated into SOC Tier-1 triage skills and mapped to NIST controls, plus an isolated Kali/Ubuntu lab used to reproduce the same events and see what they look like in logs.

## Why this project exists

Helpdesk and IAM tasks such as password resets, account unlocks and group changes are the same events a SOC analyst investigates from the other side. This project shows that I understand both sides: what the change *is*, and how to tell when it is *malicious*.

## What is in this repo

| Path | Contents |
|---|---|
| `mapping/it-to-soc-control-matrix.md` | The IT-to-SOC mapping, with NIST SP 800-53 Rev. 5 and NIST CSF 2.0 references |
| `mapping/it-to-soc-control-matrix.csv` | Same matrix in CSV form |
| `lab/vm-specs.md` | VM build, network configuration and verification steps |
| `lab/network-diagram.png` | Lab topology |
| `lab/screenshots/` | Evidence of each verification step |
| `lessons-learned.md` | Problems hit, fixes, and an interview-ready STAR story |

## Lab summary

- **Hypervisor:** Microsoft Hyper-V (Windows host)
- **VMs:** Kali Linux (analyst workstation) and Ubuntu Server (target / log source)
- **Network:** Hyper-V *Private* virtual switch `SOC-Lab-Private`, 10.10.10.0/24, no internet and no host access
- **Hardening:** UFW firewall allowing only SSH; OpenSSH server enabled; clean-baseline checkpoints taken on both VMs
- **Verified:** VM-to-VM ping, `nmap -sV` showing SSH, **failed** ping to 8.8.8.8 (proves isolation), and a failed SSH login visible in the Ubuntu authentication log

## Control mapping at a glance

| IT / IAM task | SOC Tier-1 equivalent | NIST 800-53 Rev. 5 | NIST CSF 2.0 |
|---|---|---|---|
| Password resets | Spot suspicious resets and account takeover | IA-5, IA-5(1) | PR.AA-01, PR.AA-03 |
| Account unlocks | Triage lockouts, brute force and password spray | AC-7, AC-2(12) | PR.AA-03, DE.CM-03 |
| Reported suspicious emails | Phishing triage and escalation | IR-4, IR-6, SI-8, AT-2 | DE.AE-02, RS.AN-03, PR.AT-01 |
| Adding users to groups | Detect unauthorized group membership changes | AC-2, AC-3, AC-6 | PR.AA-05, DE.CM-03 |
| Changing user roles | Detect privilege creep and risky role changes | AC-2, AC-5, AC-6, PS-5 | PR.AA-05 |

Full detail, log events, triage questions and a lab reproduction for each task are in [`mapping/it-to-soc-control-matrix.md`](mapping/it-to-soc-control-matrix.md).

## Tools

Hyper-V, Kali Linux, Ubuntu Server, OpenSSH, UFW, nmap, Linux auth logs / journald, draw.io

> This lab is isolated and used only against systems I own. No real credentials or organisation data are included in this repository.
