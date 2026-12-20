# Ahmed Slaimia

**Security Operations Specialist** · Tunis, Tunisia · [LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS)

I build and run a self-hosted security operations center. I write detection rules, investigate endpoint and network alerts, and test whether automated responses reach the right machines.

I also run [DefendGrid](https://defendgrid.org/), where I built a React and TypeScript site with a downtime cost calculator and prototyped an infrastructure dashboard using simulated metrics.

## How I connect threat intelligence to Wazuh

When an IP address in a low-severity alert appears on a threat feed, I want to know. I built two projects that work together to flag those events.

**[GridPulse](https://github.com/a-defaultt/GridPulse)** combines threat feeds with data from NVD and CISA’s Known Exploited Vulnerabilities catalog. It groups duplicates, ranks reports and publishes indicators. Its [tests](https://github.com/a-defaultt/GridPulse/tree/master/tests) cover feed synchronization and backup delivery when email fails.

**[Sentinel](https://github.com/a-defaultt/Sentinel)** checks Wazuh events against that feed and [flags matches](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_google_sheets_iocs.py) regardless of severity. It groups repeated alerts, checks IP addresses and file hashes, and prepares investigation reports. I wrote Sentinel in Python for Wazuh. It’s independent of Microsoft Sentinel.

Analysts can preview actions in audit mode. I also wrote a [regression test](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_response_soar.py) for a misleading success signal. If Wazuh returns HTTP 200 but dispatches a command to zero agents, Sentinel treats the action as failed.

## More public projects

| Repository | My contribution |
| --- | --- |
| [GridBackup](https://github.com/a-defaultt/GridBackup) | Automated local and remote Restic backups and turned a bare-metal recovery drill into a [step-by-step restore guide](https://github.com/a-defaultt/GridBackup/blob/main/HOWTO.md). |
| [gridwatch](https://github.com/a-defaultt/gridwatch) | Built a Python and InfluxDB monitor for local and remote servers. Its Grafana dashboard shows resource use, service status and container restarts. |
| [fail2ban-ui-hardened](https://github.com/a-defaultt/fail2ban-ui-hardened) | Added local authentication, login lockouts, cookie isolation and HTTP security headers to my fork of Swissmakers’ Fail2Ban UI. |
| [gridscan](https://github.com/a-defaultt/gridscan) | Built a self-hosted tool for comparing findings across repeated security assessments of authorized assets. |
| [GridReport-lite](https://github.com/a-defaultt/GridReport-lite) | Created a CLI that turns a website’s colors and logo into a reusable PDF theme for Markdown reports. |
| [win11-ssd-installer](https://github.com/a-defaultt/win11-ssd-installer) | Used [QEMU/KVM on Linux](https://github.com/a-defaultt/win11-ssd-installer/blob/master/HOWTO.md) to automate offline Windows 11 installation on an external SSD that boots on physical hardware. |

## Private projects and research

These summaries cover my contributions to production systems, research and prototypes. The code, configurations and operational data stay private.

<details open>
<summary><strong>Security operations and incident response</strong></summary>

| Project | What I worked on |
| --- | --- |
| **SOC integration and case management** | Connected Wazuh alerts, Shuffle workflows and DFIR-IRIS investigations. Added checks for gaps in alert delivery and case processing. |
| **Detection regression testing** | Tuned Wazuh and Rustinel rules against routine activity. One release passed **386 log tests**, including checks that suspicious PowerShell activity still triggered alerts. |
| **Endpoint investigation and containment** | Built Velociraptor workflows for evidence collection, isolation and recovery, with follow-up checks for machines that were offline during the investigation. |
| **OpenCTI integration** | Sent indicators to Wazuh and Suricata, then returned sightings to OpenCTI so analysts could trace where each indicator appeared. |

</details>

<details>
<summary><strong>Threat intelligence and security reviews</strong> · GridRadar, OSINT-V4 and GridAudit</summary>

| Project | What I worked on |
| --- | --- |
| **GridRadar** | Matched advisories to deployed software versions, sent prioritized alerts to Wazuh and generated incident reports. Added replay tests using historical advisories to catch missed matches. |
| **Brandwatch** | Combined certificate transparency records, lookalike domains and browser evidence to identify fake storefronts. Checked for legitimate resellers that share product images. |
| **ShopyPulse** | Built a digest that groups duplicate vulnerability advisories and security news, then uses a local model to categorize each item. |
| **CyberIntel Pipeline** | Built background workers to collect and score security news and CVE feeds. One model extracts incident facts and a second turns them into Markdown briefings. |
| **OSINT-V4** | Developed a passive security assessment and reporting tool for DefendGrid that organizes public information into findings for review. |
| **GridAudit** | Prototyped a workflow that assigns parts of a security review to multiple agents and sends their findings through an independent verification step. |
| **Bug Bounty Framework** | Built a Python tool that tracks program scope, records triage decisions and requires human review of findings. |

</details>

<details>
<summary><strong>AI and developer tools</strong> · Local models, Codex, Claude Code, tmux and GridReport</summary>

| Project | What I worked on |
| --- | --- |
| **Local AI triage benchmark** | Compared local models with and without access to similar past cases. Across **155 historical and synthetic cases**, I measured missed escalations, classification accuracy and response time. |
| **SOC investigation assistant** | Connected a Slack assistant to read-only investigation tools so analysts could gather alert context and compare related cases in one place. |
| **Codex Skills** | Built a read-only session monitor that displays the current model, context usage and rate limits in the tmux status bar. |
| **Claude Code Skills** | Packaged code review and task delegation workflows with an installer that merges settings and preserves existing hooks. |
| **tmux-front-door** | Built a Go terminal interface to switch, save and restore tmux sessions. Added automated tests and a fallback when the latest saved session is missing. |
| **GridReport** | I’m building a report compiler and runtime with validation, caching and regression tests for consistent PDF output. |

</details>

<details>
<summary><strong>Infrastructure and recovery</strong> · Endpoint deployment, patching, network monitoring and failover</summary>

| Project | What I worked on |
| --- | --- |
| **Windows fleet enrollment** | Automated Windows 11 imaging, security agent installation and post-installation checks so deployment issues surface during enrollment. |
| **Vulnerability-driven patching** | Connected critical vulnerability alerts to Tactical RMM patch workflows so urgent fixes could be handled alongside scheduled updates. |
| **Remote access and failover** | Set up Tailscale and self-hosted Headscale for remote access and worked on failover between exit nodes. |
| **Service monitoring and recovery** | Monitored availability with Zabbix and Apache HertzBeat. Worked on ShopyBackup, Restic restore procedures and Proxmox backups. |
| **Speedtest** | Wrote a Python monitor that records upload speed, download speed and latency at 15-minute intervals, then summarizes a day of CSV measurements. |
| **Web migration and hardening** | Helped move a production site from WordPress to Next.js, reviewed access permissions and hardened the reverse proxy. |

</details>

<details>
<summary><strong>Personal experiments and business automation</strong> · Search, research, trading and attendance</summary>

| Project | What I worked on |
| --- | --- |
| **GEO-AIO** | Built a Streamlit prototype that measures brand mentions in the top ten DuckDuckGo results and shows the sources behind each score. |
| **Startup Agent** | Built a Discord bot that summarizes and rates startup ideas from Reddit, skips posts it has seen and drafts a plan on request. |
| **Trader Bot** | Prototyped a Python trading bot with separate modules for market data, technical indicators, AI analysis, order execution and Discord alerts. |
| **Attendance reporting** | Built an offline app and a scheduled Python service for ZKTeco terminals. Verified both by comparing their reports for the same day. |

</details>

---

[LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [DefendGrid](https://defendgrid.org/) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS) · [All links](https://linktr.ee/ahmed.s)
