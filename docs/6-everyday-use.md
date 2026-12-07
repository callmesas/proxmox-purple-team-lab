# Everyday use

[Overview](../README.md) | Previous: [Attack and detect](5-attack-and-detect.md)

All commands on this page run in the **Proxmox shell**. pfSense starts with the server and stays on.

## Start

Security Onion first, as it takes longest:

```bash
qm start 112; qm start 102
```

Then the targets, domain controllers before member servers, and the attacker:

```bash
for id in 108 106 110; do qm start $id; sleep 60; done; qm start 107; qm start 109
qm start 111
```

`sleep 60` gives each domain controller a minute's head start.

## Stop

```bash
for id in 107 109 108 106 110 111 112 102; do qm shutdown $id --timeout 600; done
```

`shutdown` closes each system properly; `--timeout 600` allows up to 10 minutes.

## Snapshots

| VM | Snapshot |
|----|----------|
| GOAD, `106` to `110` | `clean-install` (before the agents), `agent-installed` (with the agents) |
| Kali, `111` | `clean-install` |
| Security Onion, `112` | `after-setup`, `working-detection` |
| pfSense, `200` | `working-rules` |

```bash
qm listsnapshot 112
qm rollback 112 working-detection
```

> **Watch out**
> - Roll back all five GOAD servers together.
> - Anything done after a snapshot is lost on rollback.
> - A snapshot remembers what was in the virtual CD drive. If that file has since been deleted, the VM will not start: empty the drive with `qm set <id> --ide2 none,media=cdrom`.

## Backups

Snapshots live on the same disk as the VMs. Backups of pfSense, GOAD, Kali and the Proxmox settings were made; see also the [GOAD guide](https://github.com/callmesas/proxmox-goad-lab/blob/main/docs/7-everyday-use.md).

The mirroring files are part of the host settings, so include them:

```bash
mkdir -p /root/backups && tar czf /root/backups/pve01-config-$(date +%F).tar.gz /etc/pve /etc/network/interfaces /etc/hosts /etc/hostname /etc/fstab /etc/apt/sources.list.d /etc/ssh/sshd_config /var/lib/pve-cluster/config.db /usr/local/sbin/lab-mirror.sh /etc/systemd/system/lab-mirror.service /etc/systemd/system/lab-mirror.timer
```

`tar czf` bundles and compresses the files; `$(date +%F)` adds today's date.

> **Watch out**
> - These files contain secrets. Never publish them.
> - Security Onion was **not** backed up in full: it was too large for the backup storage used here.
> - Restoring these backups was not tested.

## Space

```bash
df -h /var/lib/vz
lvs pve
```

The first shows backup and ISO space, the second how full the VM disk pool is.
