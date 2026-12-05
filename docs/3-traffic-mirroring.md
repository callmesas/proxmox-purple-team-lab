# Traffic mirroring

[Overview](../README.md) | Previous: [Security Onion](2-security-onion.md) | Next: [Attack and detect](4-attack-and-detect.md)

**What:** Proxmox copies the traffic of Kali and the GOAD servers to Security Onion's sniffing card.
**Why:** a bridge delivers traffic only to the machine it is meant for. Without a copy, Security Onion sees none of the attacks.

## How it works

Every running VM has a port on the host, named after it: `tap111i0` is VM 111, card 0. The sniffing card is `tap112i1`.

Whatever each source machine **sends** is copied to `tap112i1`. When both ends of a conversation are sources, both halves are seen, once each.

## Try it by hand

**Proxmox shell**, with Kali, one server and Security Onion running:

```bash
tc qdisc add dev tap111i0 handle ffff: ingress
tc filter add dev tap111i0 parent ffff: matchall action mirred egress mirror dev tap112i1
```

| Part | Meaning |
|------|---------|
| `tc` | Linux traffic control |
| `qdisc add ... handle ffff: ingress` | A hook for traffic the VM sends |
| `filter add ... parent ffff:` | A rule on that hook |
| `matchall` | Every packet |
| `action mirred egress mirror dev tap112i1` | Send a copy to the sniffing port |

Repeat for the server's port. Then listen and ping from Kali:

```bash
tcpdump -n -i tap112i1 -c 10 icmp
```

`-n` skips name lookups, `-i` picks the port, `-c 10` stops after 10 packets. Requests **and** replies should appear.

## Make it automatic

Rules added by hand are lost when a VM restarts. A small script re-creates any that are missing.

Create the script:

```bash
cat > /usr/local/sbin/lab-mirror.sh <<'EOF'
#!/bin/bash
# Copy what Kali and the GOAD servers send to Security Onion's sniffing port
DEST=tap112i1
SOURCES="106 107 108 109 110 111"

ip link show "$DEST" >/dev/null 2>&1 || exit 0

for id in $SOURCES; do
  src="tap${id}i0"
  ip link show "$src" >/dev/null 2>&1 || continue
  tc filter show dev "$src" parent ffff: 2>/dev/null | grep -q "$DEST" && continue
  tc qdisc del dev "$src" ingress 2>/dev/null
  tc qdisc add dev "$src" handle ffff: ingress
  tc filter add dev "$src" parent ffff: matchall action mirred egress mirror dev "$DEST" && echo "mirroring $src -> $DEST"
done
EOF
chmod +x /usr/local/sbin/lab-mirror.sh
```

It does nothing when Security Onion is off, skips machines that are off or already copied, and sets up the rest.

Run it every minute:

```bash
cat > /etc/systemd/system/lab-mirror.service <<'EOF'
[Unit]
Description=Copy lab traffic to Security Onion

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/lab-mirror.sh
EOF

cat > /etc/systemd/system/lab-mirror.timer <<'EOF'
[Unit]
Description=Check lab traffic mirroring every minute

[Timer]
OnBootSec=1min
OnUnitActiveSec=1min
AccuracySec=5s

[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload && systemctl enable --now lab-mirror.timer
```

The *service* says what to run, and the *timer* says when. `enable --now` switches it on immediately and at every boot.

## Check it works

```bash
systemctl list-timers lab-mirror.timer
journalctl -u lab-mirror.service | grep mirroring
```

The first shows the last and next run. The second lists each port that was set up.

| Tested | Result |
|--------|--------|
| A rule removed on purpose | Restored |
| Servers started afterwards | Set up automatically |
| Security Onion restarted | All six set up again |
| Whole server rebooted | **Not tested** |

## Limits

- A newly started VM can go up to about a minute without being watched.
- A new source VM must be added to `SOURCES`.
- Traffic from the management network, and replies arriving from the internet, are not copied.

To switch it off: `systemctl disable --now lab-mirror.timer`. Existing rules remain until the VM restarts.
