# Lab VM Specifications and Build Notes

## Host
- Windows 11 Pro, Hyper-V Manager
- Host RAM: 15GB

## Virtual machines

| | Kali Linux | Ubuntu Server |
|---|---|---|
| Role | Analyst / attacker workstation | Target and log source |
| Image | Official Kali Hyper-V pre-built (Gen 2) | Ubuntu Server LTS ISO (Gen 2) |
| vCPU | 2 | 2 |
| RAM | 1024 MB, Dynamic Memory off| Dynamic Memory Off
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
`Baseline-Clean` checkpoint taken on both VMs after configuration.

## Evidence

### Before: default switch (temporary, for installs and updates)
![Ubuntu on default switch](screenshots/before-01-ubuntu-default-switch-ip.png)
![Kali on default switch](screenshots/before-02-kali-default-switch-ip.png)

### Private switch and VM network settings
![Virtual switch manager: SOC-Lab-Private is a Private network](screenshots/01-virtual-switch.png)
<!-- Add after taking the screenshots:
![Kali network adapter](screenshots/02-kali-network-adapter.png)
![Ubuntu network adapter](screenshots/03-ubuntu-network-adapter.png)
-->

### Static IP addresses on the isolated network
![Ubuntu static IP 10.10.10.20](screenshots/04-ubuntu-static-ip.png)
![Kali static IP 10.10.10.10](screenshots/05-kali-static-ip.png)

### VM-to-VM connectivity
![Ping from Kali to Ubuntu succeeds](screenshots/06-ping-success.png)

<!-- Add after running nmap:
![nmap shows SSH open](screenshots/07-nmap-ssh-open.png)
-->

### Isolation: no internet
![Ping to 8.8.8.8 fails](screenshots/08-ping-internet-fails.png)

### Failed SSH login: attacker side and log evidence
![Failed SSH attempt from Kali](screenshots/09-failed-ssh-attempt-kali.png)
![Failed login recorded in Ubuntu auth log](screenshots/10-failed-ssh-log-ubuntu.png)

### Firewall
![UFW active, SSH allowed](screenshots/11-ufw-status.png)

### Checkpoints
![Ubuntu checkpoint](screenshots/12-checkpoint-ubuntu.png)
![Kali checkpoint](screenshots/13-checkpoint-kali.png)

