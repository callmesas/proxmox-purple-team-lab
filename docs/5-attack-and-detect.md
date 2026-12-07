# Attack and detect

[Overview](../README.md) | Previous: [Windows logs](4-windows-logs.md) | Next: [Everyday use](6-everyday-use.md)

**What:** act as the attacker, then as the defender.
**Why:** this proves the whole chain works, and shows what an attack looks like from the other side.

Start pfSense, Security Onion, `mgmt-win`, GOAD and Kali first. Security Onion needs about 10 minutes.

## Test 1: a ping

**Kali terminal:**

```bash
ping -c 4 192.168.10.10
```

`-c 4` sends four requests to `kingslanding`, a domain controller.

**Management machine**, in Security Onion's **Hunt** page:

```text
source.ip:192.168.20.101
```

Use Kali's own address. Four alerts named `GPL ICMP PING *NIX` (severity low) appeared, one per ping.

## Test 2: a scan

Scanning is usually an attacker's first step: finding which services a machine offers.

**Kali terminal:**

```bash
sudo nmap -Pn -A 192.168.10.22
```

| Part | Meaning |
|------|---------|
| `sudo` | Administrator rights, needed for some checks |
| `-Pn` | Assume the target is up |
| `-A` | Service versions, operating system guess, extra scripts, route |
| `192.168.10.22` | `castelblack`, a member server with SQL Server |

## What the defender saw

The **Alerts** page groups alarms and counts them. After both tests it showed **161 alerts in 17 groups**, 126 of them critical or high. The main ones:

| Count | Alert | Severity | What it tells a defender |
|-------|-------|----------|--------------------------|
| 61 | ET SCAN Nmap Scripting Engine User-Agent Detected | high | nmap's scripts name themselves in web requests |
| 61 | ET SCAN Possible Nmap User-Agent Observed | high | A second rule catching the same thing |
| 10 | ET SCAN Suspicious inbound to MSSQL port 1433 | medium | Someone probed the database |
| 4 | ET SCAN MS Terminal Server Traffic on Non-standard Port | medium | Remote-desktop style probes on other ports |
| 1 | ET SCAN NMAP OS Detection Probe | medium | Someone tried to identify the operating system |

**Hunt** shows every record, including ones that raised no alarm. Zeek's `zeek.conn` entries show each connection Kali made, with ports such as `445` (file sharing), `1433` (SQL) and `5986` (remote management).

## Reading alerts carefully

An alert name is not a verdict. During the scan one alert said *Likely Malware*, and others spoke of *outbound* requests. Nothing was infected: nmap sends test messages for many services, and some rules matched their shape.

For each alert, ask: who sent it, to whom, when, and what else happened around that time?

## Ideas for later

- Compare a quiet, slow scan with this loud one.
- Search the [Windows logs](4-windows-logs.md) for the same scan, to see what the servers recorded **inside**.
- Add Sysmon for more detail about programs and connections.
