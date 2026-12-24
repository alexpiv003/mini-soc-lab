# mini-SOC Lab

**A small SOC you can rebuild from scratch: Ansible-provisioned VMs, Wazuh SIEM, real attack simulations mapped to MITRE ATT&CK, and detection rules validated in CI.**

> Status: **under construction.** Components are added and validated incrementally.

## What this project demonstrates

- **Infrastructure as code** — four Ubuntu 24.04 VMs on VMware are configured from a single Ansible entry point.
- **Telemetry** — auditd, Wazuh file integrity monitoring (FIM), authentication, syslog and web application logs.
- **Detection engineering** — custom Wazuh rules and vendor-neutral Sigma rules, each mapped to MITRE ATT&CK.
- **Verification** — every detection is proven by a reproducible attack script and documented with the alert it produces, including false-positive tuning.
- **CI** — Sigma rule linting, YAML linting, secret scanning and tests on every push.
- **Monitoring (extra module)** — Zabbix 8.0 LTS (server, PostgreSQL, nginx, agents) provisioned by Ansible, with triggers that complement SIEM alerts: host down, CPU spike, unexpected listening port.

## Architecture

```mermaid
flowchart LR
    subgraph net["VMware host-only network — 192.168.56.0/24"]
        control["soc-control<br/>Ansible controller<br/>192.168.56.5"]
        attacker["soc-attacker<br/>attack toolkit<br/>192.168.56.30"]
        victim["soc-victim<br/>auditd · FIM<br/>vulnerable app<br/>Wazuh agent<br/>192.168.56.20"]
        wazuh["soc-wazuh<br/>Docker: Wazuh<br/>indexer · manager · dashboard<br/>192.168.56.10"]
        zabbix["soc-zabbix (extra module)<br/>Zabbix server · PostgreSQL · nginx<br/>192.168.56.40"]
    end
    analyst(("Analyst<br/>https://192.168.56.10"))
    control -- "SSH + Ansible" --> wazuh & victim & attacker & zabbix
    attacker -- "simulated attacks" --> victim
    victim -- "events :1514 · enrollment :1515" --> wazuh
    wazuh -- "alerts and dashboards :443" --> analyst
    wazuh & victim & attacker & control -- "Zabbix agent :10050" --> zabbix
```

| VM | IP | Specs | Role |
|----|----|-------|------|
| `soc-control` | 192.168.56.5 | 2 vCPU / 2 GB / 20 GB | Ansible control node, Git, attack launcher |
| `soc-wazuh` | 192.168.56.10 | 4 vCPU / 8 GB / 40 GB | Wazuh single-node (indexer, manager, dashboard) in Docker |
| `soc-victim` | 192.168.56.20 | 2 vCPU / 2 GB / 20 GB | Monitored host: auditd, FIM, intentionally vulnerable app, Wazuh agent |
| `soc-attacker` | 192.168.56.30 | 2 vCPU / 2 GB / 20 GB | Attack toolkit: hydra, nmap, curl, netcat |
| `soc-zabbix` | 192.168.56.40 | 2 vCPU / 3 GB / 20 GB | Zabbix 8.0 LTS server, PostgreSQL, nginx; extra module, built after the core |

## Attack → Detection → Evidence

| # | Attack | ATT&CK | Primary telemetry | Status |
|---|--------|--------|-------------------|--------|
| 01 | SSH brute force | T1110.001 | sshd authentication log | planned |
| 02 | Local account persistence (`useradd`) | T1136.001 | auditd `EXECVE`, FIM on `/etc/passwd`, `/etc/shadow` | planned |
| 03 | Cron persistence | T1053.003 | FIM on `/etc/cron.d`, auditd | planned |
| 04 | Web command injection → reverse shell | T1190, T1059.004 | web access log, auditd `EXECVE` | planned |
| 05 | Download and execute payload | T1105, T1059.004 | auditd `EXECVE`, FIM | planned |
| 06 | Log tampering | T1070.002 | auditd watches on log files, FIM | planned |
| 07 | SSH authorized_keys persistence | T1098.004 | FIM, auditd | planned |

## Monitoring module (extra): Zabbix

Wazuh answers *what happened from a security perspective*; Zabbix answers *what was happening to the hosts and services*: availability, CPU, memory, disk, network, running processes and listening ports. The module is built **after the core lab works** and is provisioned from Ansible as well:

- Zabbix 8.0 LTS server + PostgreSQL + nginx web frontend on `soc-zabbix`;
- Zabbix Agent 2 on every VM (`soc-control`, `soc-wazuh`, `soc-victim`, `soc-attacker`, `soc-zabbix`);
- triggers that complement detections: host unavailable, CPU spike (possible miner), service down, unexpected listening port on the victim;
- evidence captured side by side with Wazuh alerts in the attack writeups.

## Tech stack

| Layer | Tools |
|-------|-------|
| Virtualization | VMware Workstation Pro, Ubuntu Server 24.04 LTS |
| Automation | Ansible |
| SIEM | Wazuh 4.14 (indexer, manager, dashboard, agent) on Docker Compose |
| Host telemetry | auditd, Wazuh syscheck (FIM), journald/syslog, application logs |
| Detection | Wazuh rules and decoders, Sigma, MITRE ATT&CK |
| Monitoring (extra module) | Zabbix 8.0 LTS (server, PostgreSQL, nginx, Agent 2) |
| Victim app | Python (Flask), intentionally vulnerable |
| Attacks | bash, hydra, nmap, curl, netcat |
| CI | GitHub Actions, sigma-cli, yamllint, gitleaks, pytest, shellcheck |

## Repository layout

```
.
├── ansible/              # inventory, roles, site.yml
├── attacks/              # reproducible attack simulations
├── detections/
│   ├── sigma/            # vendor-neutral detection logic
│   └── wazuh/            # deployed rules and decoders
├── victim-app/           # intentionally vulnerable Flask app + tests
├── zabbix/               # Zabbix templates, dashboards, provisioning (extra module)
├── docs/
│   └── writeups/         # attack → telemetry → detection → evidence (EN)
├── .github/workflows/    # CI
└── README.md
```

## Build roadmap

- [x] Repository skeleton and architecture
- [ ] Detection rules: Sigma drafts + CI linting
- [ ] Vulnerable victim app + tests
- [ ] Ansible roles: common, wazuh-server, victim, attacker
- [ ] Lab build in VMware and end-to-end attack validation
- [ ] Writeups with alert evidence and tuning notes
- [ ] Extra module: Zabbix server + agents via Ansible, triggers, attack-time evidence
- [ ] Demo recording and final README

## License

[MIT](LICENSE)
