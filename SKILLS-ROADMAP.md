# Skills roadmap — where I'll be when this project is done

**Target identity:** an *offensive-aware detection engineer* — a purple-leaning blue teamer who can attack a system, build the detection for that attack, prove it works, and automate the whole thing in Python.

This is the profile most teams want and few people have: most blue teamers can't attack; most red teamers can't write detections; almost nobody codes both sides well. The plan is to sit in that gap.

## Market verdict (short, honest)
- **Detection engineering** — high demand, real shortage, growing. Strongest card.
- **SOC operations** — Tier-1 is crowded/being automated; *SOC + detection engineering* is where the value went. Aim up, not at the alert queue.
- **Purple teaming** — a true differentiator, but usually a mid/senior title. Grow into it through detection/SOC.
- **Incident response** — durable demand. Trade-off: skipping forensics narrows "pure IR/DFIR" roles; IR+detection+automation is still strong.
- **CTI (light)** — small field; keep it a flavor, not a main course. Correct call.
- **Offensive-aware + Python** — the multiplier that lifts everything above entry-level.
- **The real gate:** a portfolio you can defend line-by-line in an interview. This lab, built by hand and written up, is that portfolio.

## How to read the ladder
Each domain has 4 levels. The project reliably takes you to **L3 (Advanced)**. Reaching **L4 (Grandmaster)** needs the "beyond the project" column — repetition, GOAD/HTB, reading others' work, and ideally one cert as external proof.

| Level | Means |
|-------|-------|
| L1 Foundation | You understand the concept and can follow a guide |
| L2 Working | You can do it yourself on a known case |
| L3 Advanced | You can do it on a novel case, explain *why*, and handle it breaking |
| L4 Grandmaster | You can teach it, build tooling for it, and improvise under pressure |

---

## The domains

### 1. Python  →  target: **Grandmaster (L4)**
GM means: scripting is reflex ("like writing English") — you reach for Python to solve any ops/detection/automation problem without thinking about syntax.
- **In project:** a real script in every part (log parsers, API clients, a mini-FIM, an IOC ingester, a coverage aggregator). You write all of them.
- **Beyond:** keep using it until you stop looking things up. Read other people's security Python (public detection repos, API SDKs). Rewrite one tool you admire.

### 2. Detection Engineering  →  target: **Grandmaster (L4)** *(your lead skill)*
GM means: given any attack technique, you can write a detection, test it against true/false positives, tune it, and express it as code/rules.
- **In project:** Suricata rules (done), **Zeek NSM** for metadata-based detection beyond signatures (part 1/3), **threat hunting** — proactive hunts with no alert firing, formalized in part 3 (beaconing in Zeek conn logs, odd process chains in Sysmon) — then log-based detections in Wazuh (parts 3-5), the "attack → detect → prove/why-not" loop in every attack, and the ATT&CK coverage work (6c/7).
- **Beyond:** write detections for techniques the project doesn't cover; study Sigma rules and the detection-as-code workflow; follow detection engineering blogs.

### 3. SOC Operations (SIEM / EDR / XDR)  →  target: **Advanced→GM (L3-L4)**
GM means: you understand the full telemetry pipeline (endpoint + network + identity), can run and tune a SIEM, and know what each tool can and can't see.
- **In project:** Wazuh SIEM (3) fed by Suricata + **Zeek NSM** + host agents, FIM (4), Sysmon + EDR/XDR concepts (5), plus a defined **threat-hunting** practice in part 3. You stand them up and feed them.
- **Beyond:** touch a second SIEM (Splunk or Elastic) even lightly — employers name-check them; understand XDR correlation with a real product trial.

### 4. Incident Response  →  target: **Advanced (L3)**
GM means: you can take an alert, scope the incident, contain, eradicate, recover, and write the report — on Windows and Linux.
- **In project:** IR is now a formal cross-cutting *thread* — for 2-3 attacks per phase, run the full lifecycle (scope → contain → eradicate → recover → report) using the logs/SIEM, backed by the Python incident-timeline builder. This is what produces real interview stories.
- **Beyond:** practice the IR *process* (SANS PICERL / NIST IR lifecycle) as a repeatable checklist; note the forensics boundary you chose not to cross.

### 5. Purple Teaming / Adversary Emulation  →  target: **Advanced (L3)**, growing to L4
GM means: you can emulate an adversary end-to-end, measure whether the blue side caught it, and close the gaps — then prove improvement.
- **In project:** part 6c (Atomic Red Team, PurpleSharp, Caldera, Infection Monkey, VECTR) + the coverage table in 7. This is the capstone that ties red and blue together.
- **Beyond:** repeat emulations after tuning to show detection improved; this is where you become *demonstrably* purple.

### 6. Offensive Security (attacker tradecraft)  →  target: **Advanced (L3)**
GM means: you can compromise a realistic environment (web + AD) and, crucially, *articulate the telemetry each step leaves behind.*
- **In project:** the attack phase (web vulns on DVWA, AD attacks in part 2), understood as "what does this leave for the defender?"
- **Beyond:** **HTB** for depth, **GOAD Lite** for AD attack chains. Offensive depth lives there, not here. A cert like CRTP (AD) or OSCP later is the external proof.

### 7. Windows + Active Directory (+ PowerShell)  →  target: **Advanced (L3)**
GM means: you're comfortable administering, attacking, and defending Windows/AD, and can read & write basic PowerShell natively.
- **In project:** AD lab (2), Sysmon/EDR (5), GOAD in parallel. PowerShell basics land here (`Get-ADUser`, `Get-WinEvent`, a few attack/detection one-liners).
- **Beyond:** GOAD attack chains; read PowerShell tradecraft fluently even while building tools in Python.

### 8. Linux  →  target: **Advanced (L3)**
GM means: server admin, log sources, and hardening are second nature.
- **In project:** already strong — pfSense, the proxy/web/DB servers, Suricata, Wazuh all run on it. Keep deepening through operations.

### 9. Networking & Infrastructure Security  →  target: **Advanced (L3)** *(already near it)*
GM means: you design segmented networks, understand where sensors see and don't see, and reason about detection blind spots.
- **In project:** Part 1 built this (VLANs, DMZ, firewall, proxy, IDS placement) and you already found real blind spots (TLS termination, sensor placement). Strong foundation.

### 10. CTI  →  target: **Working (L2)** *(deliberately light)*
GM-not-targeted. L2 means: you can ingest IOCs, map them to ATT&CK, and push them into detection.
- **In project:** part 6b (MISP/OpenCTI → Suricata/Wazuh). Enough to enrich alerts and speak the language.

---

## External proof (certs that pair with this project — optional, pick 1-2)
Not required, but they translate the lab into something HR and French universities recognize:
- **Blue / detection:** HTB **CDSA** (Certified Defensive Security Analyst) or Security Blue Team **BTL1** — both hands-on, match this lab well.
- **Offensive-aware:** **CRTP** (AD-focused, cheap, high ROI, pairs directly with GOAD) now; **OSCP** or **PNPT** later for weight.
- **Baseline for HR filters:** Security+ (only if a job list keeps demanding it).
Let the project come first; a cert confirms what you already built.

## End state — what I can honestly claim when this is done
When the lab + GOAD + the Python tools are finished and written up, you can credibly say:
- "I designed and built a segmented enterprise network with a DMZ, IDS, and a SIEM-based SOC."
- "I attacked it (web + AD), engineered the detections, and proved coverage with an ATT&CK heat-map."
- "I ran purple-team emulations and measurably improved detection."
- "I automated the detection/IR workflow in Python."
- "I can map my work to CIS v8 and NIST CSF 2.0."

That's a mid-level detection/purple profile demonstrated by artifacts — not a certificate list. For a student competing on a crowded market, *showing* beats *claiming*, and that's the whole bet.

## Rough timeline (~6-7 months to PFE)
- **Months 1-2:** finish attack phase (web + AD basics) + AD lab + GOAD attacks. Python: parsers.
- **Months 3-4:** Wazuh SIEM + FIM + EDR/Sysmon. Detection engineering goes deep. Python: API clients, mini-FIM.
- **Months 5-6:** DLP + CTI + purple-team emulation (6c). This is where the profile comes together.
- **Month 6-7:** frameworks review (7), write-ups, portfolio polish, one cert if time allows.
