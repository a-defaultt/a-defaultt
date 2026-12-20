# Ahmed Slaimia

**Security Operations Specialist** based in Tunis, Tunisia. I also run [DefendGrid](https://defendgrid.org/).

I build and operate a self-hosted security operations center. My work starts with the logs an endpoint or network sensor produces and follows them through detection, investigation and recovery.

Two questions guide my work. Can an analyst tell why an alert fired? If I change the rule to cut noise, will it still catch the behavior that matters?

## Two projects that work together

### [Sentinel](https://github.com/a-defaultt/Sentinel) — Wazuh alert enrichment and response

Sentinel is my independent Python project for Wazuh. It has no connection to Microsoft Sentinel. It groups repeated alerts, checks IP addresses and file hashes against threat intelligence, and produces investigation reports.

In audit mode, analysts can review what the system would do before enabling automatic response. The [response tests](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_response_soar.py) cover safeguards such as protected addresses and hourly action limits.

### [GridPulse](https://github.com/a-defaultt/GridPulse) — Threat intelligence for investigations

GridPulse collects advisories and indicators from sources including NVD and CISA’s Known Exploited Vulnerabilities catalog. It groups duplicates, scores items and publishes a feed. Sentinel checks incoming alerts against that feed so a matching indicator can bring a low-severity event to an analyst’s attention.

The [GridPulse tests](https://github.com/a-defaultt/GridPulse/tree/master/tests) cover delivery, synchronization and failover. The [Sentinel matching tests](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_google_sheets_iocs.py) cover the receiving side.

## Other public projects

| Project | What I worked on |
| --- | --- |
| [fail2ban-ui-hardened](https://github.com/a-defaultt/fail2ban-ui-hardened) | A fork of swissmakers/fail2ban-ui with local authentication, login lockouts and additional HTTP security controls. |
| [GridBackup](https://github.com/a-defaultt/GridBackup) | Automated Restic backups and a recovery runbook for restoring a server from scratch. |
| [gridwatch](https://github.com/a-defaultt/gridwatch) | Local and remote server monitoring with Python, InfluxDB and Grafana. |
| [GridReport-lite](https://github.com/a-defaultt/GridReport-lite) | A command-line tool that turns Markdown reports into branded PDFs. |
| [gridscan](https://github.com/a-defaultt/gridscan) | A self-hosted tool for tracking findings across repeat assessments of authorized assets. |
| [win11-ssd-installer](https://github.com/a-defaultt/win11-ssd-installer) | Automated Windows 11 installation on an external SSD from Linux using QEMU/KVM. |

## Selected work in production and research

These are projects I built or contributed to in private environments. I describe the engineering work here and keep the code, operational data and configurations private.

### Detection and incident response

| Project | What I worked on |
| --- | --- |
| **SOC integration and case management** | Connected endpoint and network events to Wazuh, routed alerts with Shuffle and tracked investigations in DFIR-IRIS. Added checks to detect interruptions in alert delivery and case processing. |
| **Detection regression testing** | Tuned Wazuh and Rustinel rules against routine endpoint activity. One release passed 386 log tests, including checks that suspicious PowerShell activity still triggered alerts. |
| **OpenCTI integration** | Distributed indicators to Wazuh and Suricata and sent sightings back to OpenCTI so analysts could see where an indicator appeared. |
| **Endpoint investigation and containment** | Built Velociraptor workflows for evidence collection, isolation and recovery. Added recurring checks for endpoints that were offline during an initial investigation. |

### Threat intelligence and local AI

| Project | What I worked on |
| --- | --- |
| **GridRadar** | Matched software and supply-chain advisories against an inventory of deployed products and versions so the team could prioritize relevant updates. |
| **Brandwatch** | Built a fake-storefront detection tool using certificate transparency, lookalike domains and browser evidence. Added checks for legitimate resellers that use the same product images. |
| **ShopyPulse** | Combined vulnerability advisories and security news in a digest, grouping duplicates and categorizing items with a local model. |
| **Local AI triage benchmark** | Compared local models with and without retrieval of previous cases. The 155-case evaluation included historical and synthetic examples. I measured missed escalations, classification accuracy and response time. |
| **SOC investigation assistant** | Connected a Slack assistant to a restricted set of read-only investigation tools so analysts could collect alert context and compare similar cases. |

<details>
<summary><strong>Endpoint, infrastructure and business automation</strong></summary>

| Project | What I worked on |
| --- | --- |
| **Windows fleet enrollment** | Automated Windows 11 imaging, security agent installation and post-installation checks. This work covers fleet deployment beyond the public external SSD installer. |
| **Vulnerability-driven patching** | Linked critical vulnerability alerts to Tactical RMM patch workflows alongside routine software updates. |
| **Remote access and failover** | Set up Tailscale and self-hosted Headscale access paths and worked on failover between exit nodes. |
| **Service monitoring and recovery** | Used Zabbix and Apache HertzBeat to track availability. Worked on ShopyBackup, Restic recovery procedures and Proxmox backups. |
| **Web migration and hardening** | Helped migrate a production site from WordPress to Next.js, reviewed access controls and hardened the reverse proxy. |
| **Attendance reporting** | Built an offline reporting app and a scheduled Python service for ZKTeco terminals. Cross-checked both tools against the same day’s records to validate the results. |

</details>

<details>
<summary><strong>Private projects in development</strong></summary>

- **GridReport** — A structured reporting platform with a compiler, runtime and SDK. [GridReport-lite](https://github.com/a-defaultt/GridReport-lite) is the public Markdown-to-PDF tool.
- **CyberIntel Pipeline** — A security news digest that uses language models to extract key facts from articles.
- **GridAudit** — A project for coordinating security reviews and independently checking reported findings.
- **Bug Bounty Framework** — A tool for organizing authorized research, tracking program scope and requiring human review of findings.

</details>

## Connect

[LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [DefendGrid](https://defendgrid.org/) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS) · [All links](https://linktr.ee/ahmed.s)
