# Kali: the attacker

[Overview](../README.md) | Next: [Security Onion](2-security-onion.md)

**What:** a Kali Linux VM on the attack network.
**Why:** attacks should come from their own network, so the firewall controls what the attacker can reach.

## Download

Version 2026.3 installer image from `https://cdimage.kali.org/`. Compare its SHA256 checksum with the one published next to it before using it.

## Create the VM

| Setting | Value |
|---------|-------|
| VM ID / name | `111` / `kali` |
| OS type | Linux |
| SCSI controller | VirtIO SCSI single |
| Disk | `local-lvm`, 80 GB, Discard and IO thread |
| CPU | type `host`, 8 cores to install, 4 afterwards |
| Memory | 8192 MB |
| Network | `vmbr3`, **VLAN tag 20**, VirtIO, Proxmox firewall off |
| Qemu Agent | On |

## Install

Graphical install, hostname `kali`, no domain, guided partitioning of the whole disk, default software, GRUB on `/dev/sda`.

## Update

**Kali terminal:**

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent && sudo systemctl start qemu-guest-agent
sudo poweroff
```

| Command | What it does |
|---------|--------------|
| `apt update` | Refreshes the list of available software |
| `apt full-upgrade -y` | Installs all updates; `-y` answers yes |
| `apt install -y qemu-guest-agent` | Adds the helper that lets Proxmox talk to the VM |
| `poweroff` | Shuts down |

Then remove the installer disc, lower the cores to 4 and take a snapshot (**Proxmox shell**):

```bash
qm set 111 --ide2 none,media=cdrom
qm set 111 --cores 4
qm snapshot 111 clean-install --description "Kali updated and tested"
```

`--ide2 none,media=cdrom` empties the virtual CD drive. `--cores 4` sets the processor count.

## Check it works

| Test | Expected |
|------|----------|
| Address | In `192.168.20.x` |
| Internet | Works |
| Home router | Blocked |
| Management network | No reply |
| pfSense web page on `192.168.20.1` | Times out |
| Ports on the GOAD servers | Reachable |

**Kali terminal:**

```bash
nmap -Pn -p 88,445,1433,3389 192.168.10.10 192.168.10.11 192.168.10.12
```

`-Pn` skips the ping check; `-p` lists the ports to test. On the domain controllers, `88` (logins), `445` (file sharing) and `3389` (remote desktop) were open, and `1433` (SQL) closed.
