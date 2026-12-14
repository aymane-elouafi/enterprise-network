# Lab roadmap (each step is its own lab, built on the previous one)

## Specialization focus (why this lab exists)
Target roles: **purple teaming, SOC operations, detection engineering, incident response**, plus a little **CTI**. Strong **Windows + Linux** fundamentals throughout.
Out of scope here (own projects / not pursued): digital forensics, malware analysis, SOAR, and deep penetration testing (deep pentest lives in HTB).
Windows/AD offensive practice runs in parallel on **GOAD Lite** (already set up on the laptop) alongside part 2.
Three threads run through *every* part: **(1) detection engineering** — don't just run the attack, build the detection and prove it; includes *threat hunting* (proactively searching telemetry with no alert, formalized in part 3). **(2) incident response** — for 2-3 attacks per phase, run the full IR lifecycle (scope → contain → eradicate → recover → report) using the logs/SIEM, and write the incident report. **(3) scripting** — each part has something to automate; I describe what the script does, you write it.
Language depth (deliberate — master few, not many): **Python = grandmaster** (the primary tool everywhere). **PowerShell = light basics, Windows-side only** (parts 2 / 5 / 6c — enough to use it in AD attacks, detection, and searching). **Bash = deprioritized** (Python replaces most of it).

| # | Lab | What it adds | Status |
|---|-----|--------------|--------|
| 1 | pfSense + VLANs + DMZ + Suricata IDS | Network base, firewall, reverse/forward proxy, IDS. **+ Zeek NSM** on the sensor: connection/DNS/HTTP/TLS metadata logs for detection beyond signatures (detection engineers live on this; also feeds hunting in part 3) | built (+Zeek planned) |
| 1b | Attack phase against lab 1 | Detection gaps in firewall, IDS, Nginx, Squid | in progress (2.1-2.3 done) |
| 2 | Active Directory (DC01 + CLIENT01/02 domain-joined) | Identity: Kerberos, GPO, LDAP. Then AD attacks: Kerberoasting, AS-REP roasting, pass-the-hash, BloodHound. Parallel: GOAD Lite on the laptop for deeper AD attack practice | planned |
| 2b | Zero Trust access layer / IAM (academic Projet 1) | New IDP01 VM: Keycloak (RBAC, ABAC, MFA, risk-based), OPA for dynamic ABAC, Nginx (PROXY01) as the policy enforcement point in front of the web app. ABAC inputs: device posture, geo, time, risk score. Keycloak federates to AD (lab 2) as the identity source. Login-anomaly detection + auto response via Wazuh (lab 3) / CrowdSec. REUSES lab 1 segmentation and lab 3 SIEM — only the IAM/ZT layer is new | planned |
| 3 | Wazuh SIEM (manager + indexer + dashboard) | Central logs from all VMs, agents on Linux and Windows, Suricata + Zeek + pfSense logs ingested. **+ Threat hunting:** defined hunts across the telemetry with no alert firing (e.g. hunt beaconing in Zeek conn logs, odd parent/child in Sysmon) — the proactive side of detection | planned |
| 4 | FIM (inside Wazuh) | File Integrity Monitoring on WEB01 (web root, /etc), DC01 (SYSVOL), tested with the web shell from attack 6.x | planned |
| 5 | EDR/XDR discussion + lab | Wazuh active response and Sysmon on Windows; compare with real EDR/XDR products (concepts: endpoint telemetry vs network vs identity correlation) | planned |
| 6 | DLP | Detect/block sensitive data leaving (payroll.txt on SRV01 as the bait): egress inspection, Wazuh rules, a small open-source DLP or proxy-based content rules | planned |
| 6b | CTI (Cyber Threat Intelligence) | Stand up MISP (or OpenCTI): ingest open threat feeds and IOCs (IPs, domains, hashes), map them to MITRE ATT&CK, and push them into detection — Suricata IOC rules and Wazuh CDB lists / threat-intel lookups. Enrich alerts with "who/what is this". Produces a short threat profile for the lab's assets | planned |
| 6c | Adversary emulation / purple team | Atomic Red Team: individual ATT&CK technique tests on CLIENT/WEB/DC, check if Wazuh/Suricata detect each. PurpleSharp: AD-specific attack simulation (Kerberoasting, DCSync, lateral) against lab 2. Infection Monkey: drops an agent and tries to spread — directly tests the pfSense/VLAN/DMZ segmentation. Caldera: automated full attack chains (recon→foothold→lateral→exfil) end to end. VECTR: record each run (technique, detected y/n, tuning) → builds the coverage table. Results feed the ATT&CK coverage in part 7 | planned |
| 7 | Frameworks review (last part): CIS Controls v8, NIST CSF 2.0, MITRE ATT&CK | CIS and NIST CSF: table of control, what we built, evidence, gap. MITRE ATT&CK: coverage heat-map built from the Atomic/Caldera results (6c) and the technique IDs tagged in every attack note; every technique tested, which tool detected each one (pfSense, Suricata, Nginx, Wazuh, EDR), and the blind spots | planned (last) |

## Scripting thread (apply in every part — I describe the goal, you write the code)
Each item is a script whose *purpose* is defined; the implementation is yours to research and build. Python unless marked PowerShell.
- **1 / 1b** — a log parser: read Suricata `eve.json`, the Zeek logs, and the Nginx/Apache logs, pull out attacker IP, URI, rule/SID, and print a per-attack timeline or a top-N offenders table.
- **2** — an AD/LDAP enumerator: query the DC for users, groups, SPNs (the kind of data BloodHound collects), output as a table/CSV you can diff. **+ PowerShell basics here:** do the same enumeration with `Get-ADUser`/`Get-ADGroup` and read a few attacker/detection one-liners — this is the main PowerShell touchpoint.
- **2b** — a Keycloak/IdP helper: hit the admin API to list clients/roles or bulk-check login events for anomalies.
- **3 (Wazuh)** — a SIEM API client: pull alerts from the Wazuh API, filter by rule level, output a daily digest or feed them somewhere. **+ a hunting helper:** query Zeek conn logs for beaconing candidates (regular intervals to one destination) and rank them.
- **IR thread** — an incident-timeline builder: given a time window and an indicator (IP/host/user), stitch the matching events from Suricata + Zeek + Wazuh into one ordered timeline for the incident report.
- **4 (FIM)** — a baseline/diff tool: hash a directory tree, store it, re-run and report what changed (your own tiny FIM, to understand what Wazuh's does).
- **5 (EDR/XDR)** — a Sysmon log analyzer: parse Sysmon events for suspicious process chains (parent/child, encoded commands). **+ light PowerShell:** pull/filter Windows events with `Get-WinEvent` to see what an analyst does natively before the Python version.
- **6 (DLP)** — a content scanner: walk files / inspect traffic samples for sensitive patterns (regex for payroll data, secrets) and flag leaks.
- **6b (CTI)** — a feed ingester: pull IOCs from a threat feed / MISP API, dedupe, and emit Suricata rules or a Wazuh CDB list.
- **6c (purple team)** — a results aggregator: parse Atomic/Caldera output + whether each technique was detected, build the ATT&CK coverage table automatically.
- **7 (frameworks)** — a reporting script: turn the coverage data into the CIS/NIST/ATT&CK gap tables and a heat-map.

## Constraints
- Host has 15 GB RAM and little disk: run only the VMs a lab needs, snapshot before each lab.
- Wazuh all-in-one needs about 4 GB RAM and 20+ GB disk; a Windows Server DC about 2 GB.
- Each lab ends with a short write-up in Obsidian (Project/).
