# Build Journal: Home SOC Lab

My step-by-step record of building this lab: what I did, why I did it, and what I learned.

## Step 1: Project scaffold and architecture (18 Dec 2026)
What I did: created the project structure (docs, reports, attacks, detections), wrote the README roadmap, and made an investigation report template.
Why: a SOC lab only counts as portfolio evidence if it is documented like real SOC work. I set the structure up first so every attack, alert and report has a home, and the repo tells a clear story.

## Architecture decision
Three roles on an isolated network:
- Attacker (Kali): generates attacks. A separate machine makes attack traffic realistic and attributable to one source IP.
- Victim (Ubuntu/Windows + Wazuh agent): the monitored endpoint. The agent ships logs and file integrity events to the manager.
- SOC server (Wazuh manager/indexer/dashboard + Suricata + Zeek): detection and investigation. Wazuh correlates endpoint logs, Suricata inspects network traffic against signatures, Zeek records network metadata for hunting.
Why three tools: they see different things. Wazuh sees the host, Suricata sees known-bad traffic patterns, Zeek sees connection behaviour. Real SOCs layer them the same way, so I am learning the same workflow.

## Cloud decision (18 Dec 2026)
I chose to run this lab on a cloud VPS instead of only on my home PC. Why: it adds real cloud experience to the project, not just SOC tooling. I will practise cloud server provisioning, SSH key management, firewall rules, network exposure control, Docker deployment, and securing a public-facing server before any detection tooling goes on it. That maps directly to cloud detection engineering roles.

Safety rule for cloud: the server is on the real internet, so I harden it first, keep the Wazuh dashboard private, and run attacks only between containers inside the server. Nothing outside the lab is ever targeted.

## Step 2: First login and hardening (18 Dec 2026)

I lost the root password set during ordering, so instead of resetting a password I generated an ed25519 SSH key pair on my PC and added the public key to the server through the Contabo panel. First SSH login as root succeeded. Lesson recorded: key-based login is the default from now on, passwords are the fallback I do not want.

Server was already fully patched (0 updates). I created my own sudo user (faizan), copied my SSH key to it, and verified key login plus sudo before locking anything down. Note to self: SSH-ing from the server to itself is not a login test, the test has to come from my PC where the private key lives.

Hardening complete: root SSH login disabled, password authentication disabled, key-only login for faizan verified from my PC, UFW firewall active with default deny incoming and only OpenSSH (22/tcp) allowed. The Wazuh dashboard will never be exposed publicly; I will reach it through an SSH tunnel.

## Step 3-4: Docker and Wazuh (18 Dec 2026)

Installed Docker 29.1.3 and Compose 2.40.3. Deployed the official Wazuh single-node stack v4.14.11 (manager, indexer, dashboard). Before first start I rebound every published port to 127.0.0.1, dashboard on 8443, because Docker published ports bypass UFW. Internal TLS certificates generated with the Wazuh certs tool. All three containers up. Default demo credentials still to be rotated; the stack is only reachable through my SSH tunnel in the meantime.

Dashboard verified working through the SSH tunnel at https://localhost:8443 (admin login). Nothing Wazuh-related is reachable from the internet.

## Step 5: First agent (18 Dec 2026)

Installed wazuh-agent 4.14.11 on the host itself (soc-host), enrolled against the manager on 127.0.0.1. Agent 001 shows Active in agent_control. The host now reports SSH, sudo and system events to my own SIEM. Next: victim container, Suricata and Zeek, then simulated attacks with a written report each.

## Step 6-8: Victim, Suricata, first attack (18 Dec 2026)

Created isolated Docker network soc-lab (172.30.0.0/24), connected the Wazuh manager to it, built victim-01 (172.30.0.10, SSH + Apache + weak lab user + Wazuh agent, no published ports) and attacker-01 (172.30.0.20, nmap + hydra). Both agents Active; dashboard showed 186 baseline alerts. Installed Suricata 7.0.3 on the host capturing eth0 and the soc-lab bridge, ET Open rules, eve.json forwarded into Wazuh via the soc-host agent. Attack 1: nmap -sV -A -T4 against victim-01 found 22/tcp and 80/tcp Apache 2.4.58 in 18.24s. Suricata alerted ET SCAN Possible Nmap User-Agent Observed (2024364). Full write-up in reports/01-port-scan.md.

Screenshots captured 18 Dec: agents active, Threat Hunting dashboard, alerts by agent, MITRE ATT&CK, vulnerability detection. First real finding from the dashboard: 2,150 authentication failures in 24 hours, mapped to Password Guessing / SSH / Brute Force. That is internet background scanning against the server's SSH port, exactly why password authentication is disabled. Source IPs still to be triaged, and fail2ban or a custom correlation rule is on the tuning list. Vulnerability Detection shows 7 critical / 274 high, mostly attributed to the kernel image package, which needs validation before I claim those numbers anywhere.

## Step 9: Credential rotation, triage, Zeek, custom rule, fail2ban (19 Dec 2026)

Rotated the Wazuh demo credentials before any new screenshots. The vendor password tool failed in Docker because it hardcodes package-install paths (/etc/wazuh-indexer) that do not exist in the container. Rotated manually: bcrypt hashes from the indexer hash tool, internal_users.yml updated, applied with securityadmin, compose updated, new admin login verified. First hash attempt failed silently (java not in PATH) and applied a bad hash; backups of internal_users.yml and docker-compose.yml restored the lab in one step. Lesson: validate generated values before applying, and only update dependent configs after the primary change is proven.

Triaged the real SSH brute force from auth.log before changing anything: 4,020 sshd password failures, 24 source IPs, about 80 percent from one 77.239.124.0/24 cluster, top usernames root and admin, zero impact because password authentication is disabled. Full report in reports/real-world-finding-ssh-bruteforce.md. Counting lesson: my first grep counted my own sudo commands matching themselves; filtering to real sshd lines gave the honest number.

Zeek deployed as a container on the host network watching the soc-lab bridge (br-6b515004bdbd), JSON logs, conn.log and http.log forwarded into Wazuh via the host agent. Verified with normal lab HTTP traffic showing connection state, duration and bytes.

Custom detection rule 100100: 6 or more valid-user SSH password failures in 120 seconds from one source raises a level 12 alert, MITRE T1110.001 and T1021.004. First version used parent rule 5716 and never fired in logtest; the decoder actually fires 5760 for this format. Fixed from test output, then verified: level 5 events, then rule 100100 level 12 at threshold.

fail2ban installed with an sshd jail (5 failures in 600s, 1 hour ban, my home IP ignored). On first start it banned 77.239.124.241 from the same botnet cluster found in triage. Detection to response loop closed against real traffic.
