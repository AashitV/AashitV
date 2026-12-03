<!--
=====================================================================
PRIVATE TODO LIST (invisible on the rendered profile, visible only in the editor)
Before publishing, replace every ADD-... text in the badge links below.
Publish when soc-incident-writeups has at least ONE finished incident.

[ ] Publish first CCDC incident write-up (SSH flood is the simplest)
[ ] Book Security+ exam, then uncomment the certification line
[ ] Build Splunk lab, then uncomment the Splunk row and tool names
[ ] Fill digital-forensics-labs with 2-3 real labs or remove its row
[ ] Add a professional headshot to the account
Rule: a row or tool comes out of its comment only when the evidence is in a repo.
=====================================================================
-->

<div align="center">

# Aashit Virani

**Entry-level Security Analyst** · Incident response · Linux and network defense

M.S. Cybersecurity, University of North Texas (GPA 4.00) · Graduating December 2026 · Texas, USA

<a href="ADD-LINKEDIN-URL"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:ADD-EMAIL"><img src="https://img.shields.io/badge/Email-111827?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<a href="ADD-RESUME-PDF-LINK"><img src="https://img.shields.io/badge/Resume-PDF-0F766E?style=for-the-badge" alt="Resume"></a>

</div>

---

## About

I defend Linux hosts under live attack as vice team captain of UNT's CCDC team, and I attack as vice team captain of its CPTC team. Seeing both sides shapes how I write up incidents: what happened, how I know, and what stops it from happening again.

Everything pinned here is work I can walk you through.

<!-- WHEN READY, add a line here:
Currently: preparing for CompTIA Security+ and building a Splunk lab. -->

---

## Featured work

| Project | What it demonstrates | Stack |
|:--|:--|:--|
| [**soc-incident-writeups**](https://github.com/AashitV/soc-incident-writeups) | CCDC 2026 defense incidents written like SOC tickets: timeline, evidence, detection logic, containment, lessons | Linux, systemd, UFW, SSH, log review |
| [**network-defense-gns3-lab**](https://github.com/AashitV/network-defense-gns3-lab) | Simulated enterprise network with segmentation and defensive controls | GNS3 |
| [**digital-forensics-labs**](https://github.com/AashitV/digital-forensics-labs) | Forensics lab write-ups: acquisition, artifact analysis, findings | Forensics tooling |

<!-- ROWS TO PASTE INTO THE TABLE ABOVE WHEN THE REPO HAS REAL CONTENT:
| [**splunk-detection-lab**](https://github.com/AashitV/splunk-detection-lab) | Log ingestion, SPL searches, detections mapped to MITRE ATT&CK | Splunk, Sysmon |
| [**phishing-triage-lab**](https://github.com/AashitV/phishing-triage-lab) | Email header analysis, IOC extraction, verdict write-ups | CyberChef, VirusTotal |
| [**pcap-hunts**](https://github.com/AashitV/pcap-hunts) | Annotated traffic analysis finding scans and C2 | Wireshark, Zeek |
-->

---

## How I work an alert

```mermaid
flowchart LR
    A[Alert] --> B[Triage<br/>true or false positive?]
    B --> C[Scope<br/>what else is touched?]
    C --> D[Contain<br/>stop the spread]
    D --> E[Document<br/>timeline and evidence]
    E --> F[Tune<br/>detect it earlier next time]
```

Every write-up in [soc-incident-writeups](https://github.com/AashitV/soc-incident-writeups) follows this flow.

---

## Competitions and leadership

- **UNT CCDC team (defense):** Vice team captain, 2026
- **UNT CPTC team (offense):** Vice team captain, 2025-26
- **UNT CyberClub:** Competition captain
- **University of North Texas:** Instructional Assistant since August 2025

<!-- WHEN BOOKED, add:
- **Certification:** CompTIA Security+ (exam date: ADD) -->

---

<details>
<summary><b>Toolbox</b></summary>

<br>

| Area | Hands-on with |
|:--|:--|
| Linux defense | Hardening, systemd persistence review, UFW, SSH security, log review |
| Network | GNS3 lab design, segmentation |
| Scripting | Python, Bash |
| Workflow | Git, GitHub, Markdown documentation |

<!-- UNCOMMENT EACH ONLY AFTER USING IT IN A LAB WITH A REPO TO SHOW FOR IT:
| SIEM | Splunk, Elastic |
| Network monitoring | Wireshark, Zeek, Suricata |
| Frameworks | MITRE ATT&CK, NIST SP 800-61 |
| Threat intel | VirusTotal, AbuseIPDB |
-->

</details>

---

<div align="center">

**Open to entry-level SOC Analyst, Security Analyst, and Incident Response roles.**

</div>
