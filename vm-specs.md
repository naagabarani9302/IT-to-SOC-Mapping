# Lab VM Specifications and Build Notes

## Host
- Windows [10/11] Pro, Hyper-V Manager
- Host RAM: [X] GB

## Virtual machines

| | Kali Linux | Ubuntu Server |
|---|---|---|
| Role | Analyst / attacker workstation | Target and log source |
| Image | Official Kali Hyper-V pre-built (Gen 2) | Ubuntu Server LTS ISO (Gen 2) |
| vCPU | 2 | 2 |
| RAM | [X] MB, Dynamic Memory off | [X] MB, Dynamic Memory off |
| Disk | [X] GB | 25 GB |
| IP address | 10.10.10.10/24 | 10.10.10.20/24 |
| Services | nmap, ssh client | OpenSSH server, UFW |

## Network
- Hyper-V **Private** virtual switch: `SOC-Lab-Private`
- Subnet: 10.10.10.0/24, static addressing (no DHCP on a private switch)
- No internet and no host connectivity. The default switch was used only temporarily for installs and updates.

## Verification results

| Test | Command | Expected | Result |
|---|---|---|---|
| VM-to-VM connectivity | `ping -c 4 10.10.10.20` | Success | Passed |
| Service discovery | `nmap -sV 10.10.10.20` | 22/tcp open ssh | Passed |
| Isolation | `ping -c 4 8.8.8.8` | Fails | Passed |
| Failed login logged | `ssh wronguser@10.10.10.20`, then check auth log on Ubuntu | Failed attempt from 10.10.10.10 | Passed |
| Firewall | `sudo ufw status` | Active, SSH allowed | Passed |

## Checkpoints
`Clean-Baseline-Week1` taken on both VMs after configuration.

## Screenshots
See `screenshots/` for evidence of each step.
