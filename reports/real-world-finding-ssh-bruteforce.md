# Real-World Finding: Internet SSH Brute Force Against My Cloud Server

Date of triage: 19 December 2026
Server: Contabo VPS, Ubuntu 24.04, SSH key-only login, password authentication disabled, UFW default deny except 22/tcp
Evidence: `evidence/auth-triage-2026-12-19.txt` captured on the server from `/var/log/auth.log`

## What I found

Within about a day of the server going live, it was already being brute-forced by internet bots. This was not a simulation.

- **4,020 failed SSH password attempts** recorded by sshd in the current auth.log
- **24 unique source IPs**
- **3,273 attempts for invalid users** that do not exist on the server
- One coordinated cluster dominates: addresses in **77.239.124.0/24** account for roughly 3,246 attempts, about 80 percent of the total, rotating across at least 8 addresses in that range
- Other notable sources: 77.56.138.201 and 69.5.23.88, 136 attempts each
- Most tried usernames: root (439), admin (116), user (59), ubuntu (54), test (41), ftpuser (41), oracle (32), usuario (30)
- Activity comes in bursts, for example 571 attempts in the 15:00 hour and 505 in the 21:00 hour on 19 December, with quiet periods in between. That pattern fits scheduled botnet scanning rather than a human attacker.
- Wazuh had already surfaced this before I went looking: 2,150 authentication failures in the first 24 hours, mapped to Password Guessing / SSH / Brute Force.

## Impact

None. Password authentication is disabled and root login is off, so every one of these attempts was rejected before a password could ever be accepted. Successful logins in the same period were my own SSH key from my home IP, plus three password logins from the server's own public IP during the initial setup window on 18 December, before hardening was complete.

## What I did about it

1. Triaged and documented the traffic before changing anything, so the before picture is preserved as evidence.
2. Kept key-only authentication and default-deny firewall as the primary control. The brute force is noise against a door that does not accept passwords.
3. Planned response, later in the same session: a custom Wazuh correlation rule for repeated SSH failures from one source, and fail2ban on the host, then compare the failure rate before and after.

## Lessons

- A public IP gets scanned within hours. Hardening has to happen before anything else is installed, not after.
- The username dictionary is generic and untargeted. This is background radiation of the internet, not an attack aimed at me.
- A SIEM earns its keep immediately: Wazuh showed me this in a dashboard before I ever grepped a log.
- Counting carefully matters. My first count included my own sudo grep commands matching themselves in the log. Filtering to real sshd lines gave the honest number: 4,020.
