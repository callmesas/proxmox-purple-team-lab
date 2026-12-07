# A purple-team lab on one Proxmox server

A practice network where one machine **attacks**, several machines are **attacked**, and one machine **watches** and raises alarms. All of it runs on a single Proxmox VE server, separated from the home network.

*Purple team* means practising both sides: attacking (red) and detecting (blue).

> **Warning:** parts of this lab are insecure on purpose. Keep it isolated. Run attacks only against machines you own.

## The lab

![Lab architecture: pfSense separates the home network from management, victim, attack and monitoring networks, and Proxmox copies attack and victim traffic to Security Onion](docs/images/architecture.svg)

| Part | What it does | Network |
|------|--------------|---------|
| pfSense | Firewall and router between all networks | all |
| GOAD, five Windows servers | The targets: a deliberately vulnerable Active Directory | Victims, `192.168.10.0/24` |
| Kali Linux | The attacker | Attack, `192.168.20.0/24` |
| Security Onion | The watcher: sees copies of the traffic and receives logs from the Windows servers | Monitoring, `192.168.30.0/24` |
| `mgmt-win` | Windows machine for opening the pfSense and Security Onion web pages | Management, `192.168.1.0/24` |
| `goad-prov` | Container that built GOAD | Management |

## Build order

| Step | Guide | What happens |
|------|-------|--------------|
| 1 | [Proxmox VE setup](https://github.com/callmesas/proxmox-setup-guide) | The server |
| 2 | [Windows Server template](https://github.com/callmesas/proxmox-windows-template) | A reusable Windows image, used for `mgmt-win` |
| 3 | [Isolated lab network](https://github.com/callmesas/proxmox-lab-network) | pfSense and the networks |
| 4 | [GOAD](https://github.com/callmesas/proxmox-goad-lab) | The targets |
| 5 | [Kali](docs/1-kali.md) | The attacker |
| 6 | [Security Onion](docs/2-security-onion.md) | The watcher |
| 7 | [Traffic mirroring](docs/3-traffic-mirroring.md) | Letting the watcher see the traffic |
| 8 | [Windows logs](docs/4-windows-logs.md) | Logs from inside the Windows servers |
| 9 | [Attack and detect](docs/5-attack-and-detect.md) | Proof that it works |
| | [Everyday use](docs/6-everyday-use.md) | Start, stop, reset, back up |

## Hardware used

| Item | Detail |
|------|--------|
| Server | Dell Precision T5820: 14 cores / 28 threads, 128 GB memory, 2 TB NVMe |
| Proxmox VE | 9.2 |
| Memory in use with everything running | About 73 GB assigned |

Security Onion alone is given 32 GB, so a smaller server would need a smaller lab.

## Words used here

| Word | Meaning |
|------|---------|
| VM | A virtual computer running on the server |
| Bridge | A virtual network switch inside Proxmox |
| VLAN | A numbered, separate network sharing one bridge |
| Snapshot | A saved state of a VM, on the same disk |
| Mirroring | Sending a copy of traffic somewhere else |
| Alert | A warning that traffic matched a known pattern |

## Where commands are run

| Label | Where |
|-------|-------|
| **Proxmox shell** | Proxmox web page: `pve01` -> Shell |
| **Kali terminal** | A terminal inside the Kali VM |
| **Security Onion console** | The console of the Security Onion VM |
| **Management machine** | PowerShell or a browser inside `mgmt-win` |

The node name `pve01`, VM numbers and lab addresses are the ones from this build.

## Time limit

The GOAD servers run Windows **evaluation** versions, which last 180 days from installation. In this build that is until about early June 2027. After that the servers need reinstalling.

## Credits

This lab is built from other people's work:

| Project | By |
|---------|----|
| [GOAD](https://github.com/Orange-Cyberdefense/GOAD) | Orange Cyberdefense |
| [Security Onion](https://securityonion.net/) | Security Onion Solutions |
| [Suricata](https://suricata.io/) | Open Information Security Foundation |
| [Zeek](https://zeek.org/) | The Zeek Project |
| [Kali Linux](https://www.kali.org/) | OffSec |
| [Nmap](https://nmap.org/) | The Nmap Project |
| [pfSense](https://www.pfsense.org/) | Netgate |
| [Proxmox VE](https://www.proxmox.com/) | Proxmox Server Solutions |

Built in December 2026.
