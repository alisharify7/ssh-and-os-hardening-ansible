# common

Baseline role for Ubuntu servers. It runs before `os_hardening` and `ssh_hardening` in `playbooks/hardening.yml`, and finishes with a Lynis audit so you can see the effect of the hardening.

Tested on Ubuntu 24.04 (amd64 and arm64).

## Steps

Each step is its own task file, gated by a flag in `defaults/main.yml` and tagged so it can be run alone.

| Order | Tag | Flag | Task file | What it does |
|-------|-----|------|-----------|--------------|
| 1 | `dns` | `dns_enabled` | `dns.yml` | Writes `/etc/systemd/resolved.conf.d/60-ansible-dns.conf` pointing at `dns_server_ip:dns_server_port`, restarts `systemd-resolved` right away |
| 2 | `apt_mirror` | `apt_mirror_enabled` | `mirror.yml` | Writes deb822 `ubuntu.sources` and `ubuntu-security.sources` from `apt_mirror` / `apt_mirror_security`, refreshes the APT cache when they change |
| 3 | `upgrade_system` | `upgrade_system_enabled` | `upgrade.yml` | `apt update` + `apt upgrade`; if `/var/run/reboot-required` exists, asks before rebooting |
| 4 | `security_extras` | `security_extras_enabled` | `security_extras.yml` | Extra hardening Lynis checks for (see below) |
| 5 | `lynis` | `lynis_enabled` | `lynis.yml` | Installs Lynis, writes `/etc/lynis/custom.prf`, runs `lynis audit system` |

DNS runs first because a private mirror host may only resolve through your own DNS server.

## Security extras

| Item | Lynis test | Variable |
|------|-----------|----------|
| Install `acct`, `sysstat`, `aide`, `aide-common`, `rkhunter`, `unattended-upgrades`, `auditd` (no recommended packages) | ACCT-9622, ACCT-9626, FINT-4350, HRDN-7230, PKGS-7420 | `security_extra_packages` |
| Enable `acct`, `sysstat`, `systemd-timesyncd` | ACCT-9622, ACCT-9626, TIME-3104 | — |
| AIDE with `Checksums = sha512`, database built once | FINT-4350, FINT-4402 | — |
| Audit rules for identity files, sudoers and `sshd_config` | ACCT-9630 | `templates/etc/audit/rules.d/hardening.rules.j2` |
| Legal banner in `/etc/issue.net` | BANN-7130 | `security_issue_net_text` |
| Block the `usb-storage` driver | USB-1000 | — |
| Purge config left by removed packages | PKGS-7346 | — |
| Compilers executable by root only (re-applied every run) | HRDN-7222 | `security_compilers` |
| Replace a Vagrant box's public `vagrant` password with `*` (only if that user exists) | AUTH-9229, AUTH-9282 | `security_remove_vagrant_password` |
| `127.0.1.1 <host>.<domain> <host>` in `/etc/hosts` | NAME-4028 | `security_dns_domain` |
| Forward syslog to a log server; that server stores `/var/log/remote/<host>.log` | LOGG-2154 | `security_remote_syslog_enabled`, `security_syslog_server_host`, `security_syslog_port` |
| `ufw`: deny incoming except `security_firewall_allowed_networks` and `security_ssh_port`; routed traffic allowed | FIRE-4512 | `security_firewall_enabled`, `security_firewall_allowed_networks`, `security_ssh_port` |

The firewall adds its allow rules before it enables `ufw`, so the current SSH session is not cut. Keep `security_ssh_port` equal to `ssh_server_ports` from `ssh_hardening`.

## Lynis reports

Written to the home directory of `lynis_report_user` (default: `ansible_user`), mode `0600`:

| File | Variable | Written |
|------|----------|---------|
| `init-lynis-first-boot.txt` | `lynis_report_file` | Once, on the first run — the baseline |
| `runtime-lynis.txt` | `lynis_runtime_file` | Every run — the latest audit |

`lynis_skip_tests` lists checks that cannot apply, each with a reason in `defaults/main.yml`, for example IP forwarding and kernel module loading on Kubernetes nodes, and `apt-listbugs`, which does not exist on Ubuntu.

## Defaults to change

The defaults are safe for any Ubuntu host: official Ubuntu mirrors (ubuntu-ports on non-x86 CPUs), and DNS, remote syslog and the firewall switched off. Set these for your environment:

```yaml
apt_mirror: http://mirror.example.com/ubuntu/
apt_mirror_security: http://mirror.example.com/ubuntu/
dns_enabled: true
dns_server_ip: 10.0.0.53
security_firewall_enabled: true
security_firewall_allowed_networks: [10.0.0.0/24]
security_remote_syslog_enabled: true
security_syslog_server_host: logserver   # an inventory hostname
```

## Requirements

Collections `community.general` (for `ufw`) — see `requirements.yml` in the repository root.
