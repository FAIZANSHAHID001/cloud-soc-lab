# Cloud SOC Lab

I built this SOC lab to develop hands-on detection and investigation skills with production tooling: Wazuh SIEM, Suricata IDS, and Zeek network monitoring. I run simulated attacks against lab systems I own, triage the alerts they generate, and write a full investigation report for each incident.

My PC has 8GB RAM, so instead of local VMs I run the lab on a small cloud server (6 vCPU, 12GB RAM, Ubuntu 24.04). That forced real cloud hardening work first: SSH keys, firewall, Docker port exposure, and keeping the SIEM private behind an SSH tunnel.

## Architecture

```
                        Internet
                           |
                    SSH only (key auth, UFW default deny)
                           |
  +------------------------+-------------------------+
  | Cloud server (Ubuntu 24.04, Docker)              |
  |                                                  |
  |  Wazuh manager + indexer + dashboard             |
  |  (all ports bound to 127.0.0.1, dashboard via    |
  |   SSH tunnel only)                               |
  |                                                  |
  |  Suricata IDS on eth0 + lab bridge, eve.json     |
  |  forwarded into Wazuh                            |
  |                                                  |
  |  soc-lab network 172.30.0.0/24 (isolated)        |
  |    victim-01   172.30.0.10  SSH + Apache + agent|
  |    attacker-01 172.30.0.20  nmap + hydra         |
  |    Wazuh manager also attached for enrolment     |
  |                                                  |
  |  Host Wazuh agent (soc-host) monitors the server |
  +--------------------------------------------------+
```

I layered detection tools because each sees something the others miss: Wazuh monitors hosts, Suricata matches known-bad traffic signatures, and Zeek records connection behaviour for threat hunting.

## Status

- [x] Cloud server provisioned and hardened: ed25519 key login, root SSH disabled, password auth disabled, UFW default deny, only 22/tcp open
- [x] Docker + Wazuh single-node v4.14.11, all ports localhost-only
- [x] Agents enrolled and Active: soc-host, victim-01
- [x] Suricata 7.0.3, ET Open rules, eve.json into Wazuh
- [x] Attack 1: Nmap reconnaissance scan, detected, report written
- [x] Zeek network monitoring on the lab bridge, JSON conn/http logs into Wazuh
- [ ] Attack 2: SSH brute force (lab credentials only)
- [ ] Attack 3: Web attack against lab Apache
- [ ] Attack 4: Malware simulation (EICAR, suspicious commands)
- [ ] Attack 5: Data exfiltration simulation
- [ ] Attack 6: Persistence (new user, cron)
- [x] Detection tuning: custom Wazuh rule 100100 (valid-user SSH brute force correlation, level 12, logtest-verified), fail2ban sshd jail actively banning real attacker IPs
- [x] Rotate Wazuh demo credentials (admin and kibanaserver, verified login)

## Reports

- [01: Nmap reconnaissance scan against victim-01](reports/01-port-scan.md)
- [Real-world finding: internet SSH brute force triage](reports/real-world-finding-ssh-bruteforce.md)
- [02: Custom detection rule and fail2ban response](reports/02-custom-rule-and-fail2ban-response.md)

Build journal: [docs/step-log.md](docs/step-log.md)

## Repo layout

- `victim/` victim container Dockerfile (SSH, Apache, Wazuh agent, deliberately weak lab user, no published ports)
- `attacker/` attacker container Dockerfile (nmap, hydra)
- `configs/` hardening and log-forwarding snippets I used
- `reports/` one investigation report per attack
- `docs/` build journal

## My rules for this lab

- Lab only. I attack only systems I own, inside the isolated lab network. Nothing targets the internet.
- Every attack gets a written investigation report before I move to the next one.
- Real logs and evidence only. No invented results. Detection gaps get written down, not hidden.

## Screenshots

![Agents active](docs/screenshots/agents-active.png)
![Threat Hunting dashboard](docs/screenshots/threat-hunting-dashboard.png)
![MITRE ATT&CK view](docs/screenshots/mitre-attack.png)
![Vulnerability Detection](docs/screenshots/vulnerability-detection.png)
