# Windows logs

[Overview](../README.md) | Previous: [Traffic mirroring](3-traffic-mirroring.md) | Next: [Attack and detect](5-attack-and-detect.md)

**What:** an agent on each GOAD server sends its Windows logs to Security Onion.
**Why:** network copies show that someone connected. Logs from inside the server show what happened there: logins, programs started, PowerShell used.

The agent is the **Elastic Agent**, which Security Onion provides as a ready-made installer.

## 1. Let the servers reach Security Onion

The victim network cannot reach the monitoring network, by design. A narrow exception is needed. Two firewalls are involved.

**pfSense.** Under **Firewall -> Aliases -> Ports**, create an alias:

| Field | Value |
|-------|-------|
| Name | `SO_AGENT_PORTS` |
| Type | Port(s) |
| Ports | `5055`, `8220`, `8443` |

Under **Firewall -> Rules -> VICTIMS**, add a rule **above** "Block private networks":

| Field | Value |
|-------|-------|
| Action | Pass |
| Protocol | TCP |
| Source | VICTIMS subnets |
| Destination | `192.168.30.10` (Security Onion) |
| Destination port | `SO_AGENT_PORTS`, typed in the **From** box, with **To** left empty |

Click **Apply Changes**. The ports come from the Security Onion firewall documentation: 8220 is agent management, 8443 binary updates and 5055 log data.

> **Watch out:** rules are read from the top, and the first match wins. Below "Block private networks" the rule would never apply.

**Security Onion.** It blocks everything by default. In the web page, go to **Administration -> Configuration -> firewall -> hostgroups -> elastic_agent_endpoint**, enter the victim network, `192.168.10.0/24`, and click the green tick. The change is applied by itself within a few minutes.

## 2. Get the installer

In Security Onion, open **Downloads** and choose **Windows x86_64 Installer (MSI)**. The file is about 205 MB and is made for this installation, so it already knows where to enrol. It is not signed, and the browser may warn about it.

## 3. Copy it to a server

The servers cannot reach Security Onion's web page, so they cannot download it. The management machine can reach the servers, so the file is pushed from there, over Windows file sharing (SMB). This needs an administrator login for the server's domain.

GOAD keeps its accounts in a settings file in the build container. These accounts are deliberately weak and public, and this guide does not repeat them. To list which users are domain administrators in each domain (names only):

**Proxmox shell:**

```bash
pct exec 103 -- python3 -c "import json; d=json.load(open('/root/GOAD/ad/GOAD/data/config.json'))['lab']['domains']; print([(k,u) for k,v in d.items() for u,i in v['users'].items() if 'Domain Admins' in i['groups']])"
```

To read one user's password from the same file:

```bash
pct exec 103 -- grep -A6 '"<user>"' /root/GOAD/ad/GOAD/data/config.json
```

| Part | Meaning |
|------|---------|
| `pct exec 103 --` | Run the command inside the build container |
| `grep -A6 '"<user>"'` | Find that user and show 6 lines after it |
| `"password"` line | The one to read |

Each server needs an administrator **of its own domain**. An administrator of one domain is not one on another.

**Management machine**, in PowerShell, for each server:

```powershell
net use \\<server address>\C$ /user:<domain>\<admin user> *
Copy-Item "$env:USERPROFILE\Downloads\so-elastic-agent_windows_amd64.msi" "\\<server address>\C$\Windows\Temp\"
```

| Part | Meaning |
|------|---------|
| `net use \\...\C$` | Connect to the server's hidden administrative share |
| `/user:<domain>\<admin user>` | The login |
| `*` | Ask for the password instead of putting it in the command |
| `Copy-Item` | Copy the file into the server's temporary folder |

When all servers are done, close every connection:

```powershell
net use * /delete /y
```

## 4. Install it

The installer is run by the VM's guest agent, which works as `NT AUTHORITY\SYSTEM` and needs no password.

**Proxmox shell**, for each server's VM number:

```bash
qm guest exec <vm id> --timeout 600 -- msiexec /i C:\\Windows\\Temp\\so-elastic-agent_windows_amd64.msi /qn /l*v C:\\Windows\\Temp\\agent-install.log
```

| Part | Meaning |
|------|---------|
| `qm guest exec <vm id>` | Run a command inside the VM |
| `--timeout 600` | Wait up to 10 minutes |
| `msiexec /i` | Install an installer package |
| `/qn` | Quietly, with no windows |
| `/l*v file` | Write a detailed log, useful if it fails |

`"exitcode" : 0` means success. The doubled backslashes are needed in this shell.

| VM | Server | Domain |
|----|--------|--------|
| 106 | `winterfell` | `north.sevenkingdoms.local` |
| 107 | `castelblack` | `north.sevenkingdoms.local` |
| 108 | `kingslanding` | `sevenkingdoms.local` |
| 109 | `braavos` | `essos.local` |
| 110 | `meereen` | `essos.local` |

## 5. Check it works

On a server:

```bash
qm guest exec 107 -- sc query "Elastic Agent"
```

`sc query` asks Windows about a service. The output should contain `STATE : 4 RUNNING`.

In Security Onion, open **Elastic Fleet** (under **Tools**, and log in with the same account) and then **Agents**. Each server should show **Healthy**. Here that made seven agents: five servers and the two belonging to Security Onion itself.

In **Hunt**, search:

```text
host.name:castelblack | groupby event.dataset
```

`groupby` counts the records by type. On the first server this showed:

| Type | What it is |
|------|------------|
| `system.security` | The Windows Security log: logins and account activity |
| `system.system`, `system.application` | Other standard Windows logs |
| `endpoint.events.process` | Programs started |
| `endpoint.events.network`, `.file`, `.registry` | Connections, file and registry changes |
| `windows.powershell` | PowerShell activity |

## Snapshot

Shut the five servers down, then take a new snapshot of all five (**Proxmox shell**):

```bash
for id in 107 109 108 106 110; do qm shutdown $id --timeout 300; done
for id in 106 107 108 109 110; do qm snapshot $id agent-installed --description "GOAD with Security Onion agent enrolled"; done
```

The older `clean-install` snapshots have no agent, so rolling back to them removes it.

## Limits

- Sysmon, a separate tool that records more detail about programs and connections, is not installed.
- Fleet offers an agent upgrade. It was not applied.
- One agent message said it could not find the name `securityonion` in DNS. Logs flowed anyway, and the cause was not investigated.
- The domain administrator logins are used only to copy the file. In a real network this would be a reason to use software distribution instead.
