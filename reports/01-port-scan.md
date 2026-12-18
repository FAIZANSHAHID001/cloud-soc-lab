# Investigation 01: Nmap reconnaissance scan against victim-01

Date: 18 December 2026, 22:33 GMT (23:33 CET server time)
Analyst: Faizan Shahid
MITRE ATT&CK: Discovery, Network Service Discovery (T1046)

## Summary
I ran an aggressive Nmap scan from my attacker container (172.30.0.20) against my victim container (172.30.0.10) on the isolated soc-lab network and checked whether my detection stack saw it. Suricata detected the scan and the alert reached Wazuh.

## Attack
Command: `nmap -sV -A -T4 172.30.0.10` (nmap 7.94, attacker-01 container)
Duration: 18.24 seconds, 1 host up, 1 hop.

Findings from the scan:
- 22/tcp open, SSH (ED25519 host key fingerprint ending ca:78:cc:ff:9e:9b:7a:96:94:d0:c2:2d:a6:e3:cd:b4)
- 80/tcp open, Apache httpd 2.4.58 (Ubuntu), default page "Apache2 Ubuntu Default Page: It works"
- OS: Linux, no exact OS match

## Detection
Suricata 7.0.3 on the host, capturing the soc-lab bridge (br-6b515004bdbd) and eth0, ET Open rules via suricata-update.

Alert in /var/log/suricata/eve.json at 2026-12-18T23:33:58+0100:
- Signature: ET SCAN Possible Nmap User-Agent Observed
- Signature ID: 2024364, category Web Application Attack, severity 1
- Source 172.30.0.20 to destination 172.30.0.10:80, TCP
- Evidence: HTTP OPTIONS request with User-Agent "Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)"
- Multiple matching alerts during the scan window.

Suricata eve.json is forwarded to Wazuh by the soc-host agent (localfile, json format).

Verified in Wazuh Threat Hunting (last 24 hours):
- 36 Suricata alerts total on agent soc-host, Wazuh rule 86601, level 3
- 24 of them: "Suricata: Alert - ET SCAN Possible Nmap User-Agent Observed", 18 Dec 2026 22:33:59 GMT
- 10 ICMPv4 invalid checksum alerts during the OS detection probes, plus 1 applayer protocol mismatch
- Search that finds them: rule.groups: suricata, or data.src_ip: 172.30.0.20 (30 hits)

## Analysis
The detection fired on the Nmap Scripting Engine user agent, not on the port scan pattern itself. A quieter scan (SYN only, no version or script probes) would likely evade this signature. That is a detection gap I will test next, and it motivates a threshold rule on connection rate to a single host plus Zeek conn.log analysis.

## Response / lessons
- Reconnaissance is noisy when the attacker uses service and script detection; defenders should not rely on a single signature.
- Next tests: stealth SYN scan, SSH brute force with Hydra against labuser, web attack strings against Apache, each with its own report.
