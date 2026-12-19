# Report 02: Custom Detection Rule and Automated Response

Date: 19 December 2026
Context: [Real-world finding: internet SSH brute force](real-world-finding-ssh-bruteforce.md) showed 4,020 failed SSH password attempts against my cloud server in about a day, with no impact because password authentication is disabled. Detection existed, response did not. This report covers closing that gap.

## Custom Wazuh rule 100100

Wazuh's built-in rule 5712 correlates brute force attempts against non-existent users. It does not correlate repeated password failures against a valid user, which is the pattern that actually threatens an account. I wrote a custom correlation rule for that gap:

```xml
<rule id="100100" level="12" frequency="6" timeframe="120" ignore="300">
  <if_matched_sid>5760</if_matched_sid>
  <same_source_ip />
  <description>Custom: SSH password brute force against a valid user, 6 or more failures in 120 seconds from one source.</description>
  <mitre>
    <id>T1110.001</id>
    <id>T1021.004</id>
  </mitre>
  <group>authentication_failures,custom_detection,</group>
</rule>
```

What I learned building it:

- My first version listened to parent rule 5716. Testing with `wazuh-logtest` showed the decoder actually fires rule **5760** for this log format. The rule only worked after I checked the real parent ID from test output instead of assuming it from the rules file. Test, do not guess.
- Verification: seven sample sshd failure lines from one source through `wazuh-logtest` produced level 5 rule 5760 events, then **rule 100100 at level 12** once the threshold was reached, mapped to MITRE T1110.001 Password Guessing and T1021.004 SSH.
- Config was validated with `wazuh-analysisd -t` before every manager restart, and the original local_rules.xml was backed up first.

## Credential rotation

Before publishing any new screenshots, I rotated the Wazuh demo credentials (admin and kibanaserver). The vendor password tool failed in the Docker deployment because it hardcodes paths from the package install. I rotated manually instead: generated bcrypt hashes with the indexer hash tool, updated internal_users.yml, applied it with securityadmin using the admin certificate, updated the compose file, and verified login with the new password. Backups of both files were taken first, which mattered: my first hash attempt failed silently and applied a bad hash, and the backup restore brought the lab back in one step. Lesson: validate generated values before applying them, and never update dependent configs until the primary change is proven.

## Zeek network monitoring

Zeek now runs as a container on the host network, watching the soc-lab bridge interface, writing JSON logs. Verified with normal lab traffic: conn.log recorded attacker-01 to victim-01 HTTP with ports, duration, bytes both ways and connection state. conn.log and http.log are forwarded into Wazuh through the host agent, confirmed in the agent log as analysed files. Suricata gives me signatures, Zeek gives me connection behaviour, Wazuh gives me the host. The sensor trio from the original design is complete.

## fail2ban response

Installed fail2ban with an sshd jail: 5 failures in 600 seconds bans the source for 3600 seconds. My home IP is on the ignore list so I cannot lock myself out.

Immediate result on first start: the jail read the journal backlog, counted 102 failures, and banned **77.239.124.241**, part of the same 77.239.124.0/24 cluster responsible for about 80 percent of the brute force in the triage report. Detection to response, closed loop, against real attacker infrastructure rather than a simulation.

## Before and after

- Before: 4,020 failures in about a day, detected by Wazuh, no automated response, zero impact due to key-only authentication.
- After: custom level 12 correlation alert for valid-user brute force, fail2ban actively banning repeat sources, Zeek behaviour logs flowing into the SIEM, demo credentials rotated.

Next: measure the failure rate over the following days to quantify fail2ban's effect, and add the remaining simulated attack reports.
