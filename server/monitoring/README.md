# Server monitoring: VPS side

The admin laptop's monitoring (`sentinel-server-poll`, see `os/`) fetches one JSON status report a minute from the SimpleGo VPS. It connects as the user `sxmon` to an onion service of its own Tor instance, `tor@monitor`, with client authorization. `sxmon` can only print the report.

No address, onion address, fingerprint or key is stored here. They are created at setup and kept with the other keys.

## Files

| File | Path on the VPS | Purpose |
|:-----|:----------------|:--------|
| `torrc-monitor` | `/etc/tor/instances/monitor/torrc` | Onion service, port 22 to the local sshd, proof-of-work and intro DoS defences. Client keys in `/var/lib/tor-instances/monitor/ssh/authorized_clients/*.auth` |
| `60-sxmon.conf` | `/etc/ssh/sshd_config.d/60-sxmon.conf` | `Match User sxmon`: forced command, public key only, no forwarding, no tty, no user rc files |
| `sxmon-report-cat` | `/usr/local/lib/sxmon/sxmon-report-cat` | Login shell and forced command of `sxmon`: prints the report, ignores every argument |
| `sxmon-report-gen` | `/usr/local/sbin/sxmon-report-gen` | Root script, writes `/var/lib/sxmon-report/report.json` (root:sxmon 0640) atomically |
| `sxmon-report.service`, `sxmon-report.timer` | `/etc/systemd/system/` | Runs the generator once a minute |

The key line in `/var/lib/sxmon/.ssh/authorized_keys` (root:sxmon 0640) is:

```
restrict,from="127.0.0.1,::1",command="/usr/local/lib/sxmon/sxmon-report-cat" ssh-ed25519 <laptop monitor key>
```

Tor delivers onion connections from localhost, so the key works through the onion only and never on the public SSH port.

## Report (report_version 2)

One JSON line. Counts and states only: no client addresses, no user names, nothing from other projects on the server.

| Field | Meaning |
|:------|:--------|
| `report_version`, `host_kind`, `ts` | `2`, `"vps"`, time of the report (Unix seconds) |
| `level` | `ok`, `warn` or `fail`: the worst issue |
| `uptime_s`, `load1`, `cpus` | Uptime, 1-minute load, number of cores |
| `mem_total_mb`, `mem_avail_mb`, `disk_used_pct` | Memory and root file system |
| `time_synced` | Clock synchronised (systemd) |
| `tor.version`, `tor.instances` | Tor version, state of `tor@default`, `tor@simplex`, `tor@monitor` |
| `relays[]` | `smp-server` and `xftp-server`: `state`, `health`, `version` (image tag), `restarts`, `started_at`, `ports` (host port, container port, `all` or `local`) |
| `ssh.failed_1h`, `ssh.invalid_user_1h` | Failed SSH authentications and unknown user names in the last hour (public SSH port) |
| `updates.pending`, `updates.security_pending`, `updates.reboot_required` | From apt's simulation, cached 30 minutes |
| `services` | nginx, docker, postgresql, fail2ban, ssh, unattended-upgrades and the three Tor instances |
| `issues[]` | `level` and plain text, for example a stopped relay or a pending reboot |
| `not_reported` | Fields of the earlier onion server's report this server cannot deliver: its firewall layout, website, Tor bootstrap and introduction circuits (no control port), guard and vanguards warnings, accepted logins, failed logins over 24 h |

Fields with the same meaning keep the names of the earlier report, so the laptop's history continues to use them.

## Install (as root)

```bash
tor-instance-create monitor
install -m 644 torrc-monitor /etc/tor/instances/monitor/torrc
install -d -m 755 /usr/local/lib/sxmon && install -m 755 sxmon-report-cat /usr/local/lib/sxmon/
useradd --system --user-group --home-dir /var/lib/sxmon --no-create-home --shell /usr/local/lib/sxmon/sxmon-report-cat sxmon
passwd -l sxmon
install -d -m 755 /var/lib/sxmon && install -d -o root -g sxmon -m 750 /var/lib/sxmon/.ssh /var/lib/sxmon-report
install -m 750 sxmon-report-gen /usr/local/sbin/
install -m 644 sxmon-report.service sxmon-report.timer /etc/systemd/system/
install -m 644 60-sxmon.conf /etc/ssh/sshd_config.d/
sshd -t && systemctl reload ssh        # keep a root session open until a new root login works
systemctl daemon-reload && systemctl enable --now sxmon-report.timer tor@monitor
```

Back up the onion identity (`/var/lib/tor-instances/monitor/ssh/hs_ed25519_secret_key`) before the instance goes online.
