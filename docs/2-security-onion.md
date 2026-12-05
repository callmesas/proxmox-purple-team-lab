# Security Onion: the watcher

[Overview](../README.md) | Previous: [Kali](1-kali.md) | Next: [Traffic mirroring](3-traffic-mirroring.md)

**What:** [Security Onion](https://securityonion.net/docs) 3.4.0, installed as one *standalone* machine.
**Why:** it bundles the tools that inspect traffic (Suricata and Zeek), store the results and show them in a web page.

## Create the VM

Download the ISO as described in the official documentation and verify it.

| Setting | Value | Why |
|---------|-------|-----|
| VM ID / name | `112` / `securityonion` | |
| OS type | Linux | |
| SCSI controller | VirtIO SCSI single | |
| Disk | `local-lvm`, 300 GB, Discard and IO thread | Logs fill disks quickly |
| CPU | 12 cores, type `host` | |
| Memory | 32768 MB, **ballooning off** | Services are sized from the memory |
| Network 1 | `vmbr3`, VLAN 30, VirtIO, firewall off | Management |
| Network 2 | `vmbr3`, VLAN 30, VirtIO, firewall off | Sniffing |
| Qemu Agent | Off | Not installed by this setup |

The creation window adds only one network card. Add the second under **Hardware -> Add -> Network Device**.

> **Watch out:** note the end of each card's MAC address. The setup asks which is which.

## Install

Start the VM and accept the install option. Confirm erasing the (new, empty) disk, create a console user, wait, then reboot and log in. The setup wizard starts by itself.

## Setup wizard

| Question | Answer |
|----------|--------|
| Type | STANDALONE |
| Standard or airgap | Standard |
| Hostname | `securityonion` (choose *Use Anyway*) |
| Management card | The first one (`ens18` here) |
| Address | Static, `192.168.30.10/24` |
| Gateway and DNS | `192.168.30.1` |
| Search domain | `lab.local` |
| Proxy | None |
| Monitor card | The second one (`ens19`) |
| Web login | A made-up address such as `admin@lab.local` |
| Allow web access from | `192.168.1.0/24`, the management network |
| Telemetry | No |

The setup took roughly an hour.

## Fix: "Install had a problem"

The setup ended with an error. Services were running, but the sniffing card had not been attached.

**Security Onion console**, to find the cause:

```bash
sudo cat /root/errors.log
sudo journalctl -u NetworkManager -b | grep -iE "ens19|mtu"
```

The log showed `mtu greater than device maximum`. Security Onion asked for a packet size (MTU) of 9000, and the virtual card allows 1500.

```bash
sudo nmcli connection modify bond0 802-3-ethernet.mtu 1500
sudo nmcli connection modify bond0-slave-ens19 802-3-ethernet.mtu 1500
sudo nmcli connection up bond0
sudo nmcli connection up bond0-slave-ens19
```

| Part | Meaning |
|------|---------|
| `nmcli connection modify ... mtu 1500` | Change the saved packet size |
| `nmcli connection up` | Switch the connection on |
| `bond0` | The interface Security Onion listens on |
| `bond0-slave-ens19` | The sniffing card's membership of it |

## Check it works

Reboot, wait about 10 minutes, then:

```bash
ip -br link show master bond0
sudo so-status
```

`ens19` should be listed without any manual step, and every service should be **running**.

> **Watch out:** whether a later Security Onion update restores the size of 9000 is not known. Check these two commands after updating.

## Open the web page

**Management machine.** Internet Explorer is too old, so install a current browser:

```powershell
curl.exe -L -o chrome.msi https://dl.google.com/chrome/install/googlechromestandaloneenterprise64.msi
.\chrome.msi
```

`-L` follows redirects and `-o` names the saved file.

Open `https://192.168.30.10`. A certificate warning is expected, because Security Onion creates its own certificate. Log in with the web login. **Grid** should show the machine with status **OK**.

## The attacker cannot reach it

An attacker who can reach the watcher could tamper with the evidence. The firewall rules for the attack network block it.

**Kali terminal:**

```bash
nmap -Pn -p 22,443 192.168.30.10
```

`-Pn` checks the ports without pinging first, and `-p` limits the test to remote login (22) and the web page (443). Both showed **filtered**, meaning no answer. (`Host is up` is only `-Pn` assuming so.)

Security Onion still *sees* Kali's traffic: the copies arrive on the sniffing card, which has no address and only listens.

## Snapshot

Shut down, empty the CD drive, then (**Proxmox shell**):

```bash
qm set 112 --ide2 none,media=cdrom
qm snapshot 112 after-setup --description "Security Onion set up"
```
