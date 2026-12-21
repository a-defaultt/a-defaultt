# ![Ahmed Slaimia — Security Operations Specialist](assets/oscilloscope.svg)

Tunis, Tunisia · [LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [DefendGrid](https://defendgrid.org/) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS)

I build and run a self-hosted security operations center. I write detection rules, investigate alerts and check whether a response reached the right machine.

**[13 security engineering case studies](https://github.com/a-defaultt/Security-Engineering-Portfolio)** · [Full architecture](https://github.com/a-defaultt/Security-Engineering-Portfolio/blob/main/ARCHITECTURE.md) · [Offline lab](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/lab)

[![Endpoint and network observations feed Wazuh. OpenCTI shares indicators and receives sightings. Shuffle routes selected alerts to DFIR-IRIS for analyst review.](assets/security-operations.svg)](https://github.com/a-defaultt/Security-Engineering-Portfolio/blob/main/ARCHITECTURE.md)

This is a simplified view of my work across projects. [Follow one alert](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/11-component-integration) or [see what each component covers](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/12-scope-and-coverage).

## Three questions I investigated

- **[The API returned 200. Did the command reach anyone?](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/04-soar-automation)** My [regression test](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_response_soar.py#L107-L110) checks that Sentinel records a failure when Wazuh reports zero recipients.
- **[Should a model close a case?](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/06-local-ai-triage)** I tested five configurations on 155 cases. The pilot suggests a verdict and leaves closure to the analyst.
- **[Is a domain auction a fake shop?](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/09-storefront-detection)** A brand name and a low price looked convincing until I checked what was for sale.

## Selected work

| Project | What I built |
| --- | --- |
| [Security Engineering Portfolio](https://github.com/a-defaultt/Security-Engineering-Portfolio) | Architecture diagrams, design decisions and tests across 13 case studies. |
| [Sentinel](https://github.com/a-defaultt/Sentinel) | Groups repeated alerts and checks whether Wazuh sent a response command to any agents. |
| [GridPulse](https://github.com/a-defaultt/GridPulse) | Combines threat feeds and vendor advisories into a deduplicated indicator feed and email briefings. |
| [gridscan](https://github.com/a-defaultt/gridscan) | Tracks new, resolved and recurring findings across authorized assessments. |
| [GridBackup](https://github.com/a-defaultt/GridBackup) | Automates Restic backups and documents a [bare-metal recovery drill](https://github.com/a-defaultt/GridBackup/blob/main/HOWTO.md). |
| [gridwatch](https://github.com/a-defaultt/gridwatch) | Shows server health, service status and container restarts in Grafana. |

<details>
<summary><strong>How GridPulse and Sentinel work together</strong></summary>

A low-severity alert can contain an IP address that just appeared on a threat feed. I built [GridPulse](https://github.com/a-defaultt/GridPulse) to publish those indicators and [Sentinel](https://github.com/a-defaultt/Sentinel) to [flag matches at any severity](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_google_sheets_iocs.py).

![GridPulse indicators and Wazuh alerts feed Sentinel. An analyst reviews the matches.](assets/alert-review.svg)

</details>

![Tools I use include Python, PowerShell, Linux, Docker, Wazuh and Velociraptor.](assets/tools.svg)

## More projects

<details>
<summary><strong>Other public projects and contributions</strong></summary>

I run [DefendGrid](https://defendgrid.org/), where I built a React and TypeScript site with a downtime cost calculator and prototyped an infrastructure dashboard using simulated metrics.

| Repository | My contribution |
| --- | --- |
| [fail2ban-ui-hardened](https://github.com/a-defaultt/fail2ban-ui-hardened) | Added local authentication, login lockouts, cookie isolation and HTTP security headers to my fork of Swissmakers’ Fail2Ban UI. |
| [GridReport-lite](https://github.com/a-defaultt/GridReport-lite) | Created a CLI that turns a website’s colors and logo into a reusable PDF theme for Markdown reports. |
| [win11-ssd-installer](https://github.com/a-defaultt/win11-ssd-installer) | Used [QEMU/KVM on Linux](https://github.com/a-defaultt/win11-ssd-installer/blob/master/HOWTO.md) to automate offline Windows 11 installation on an external SSD that boots on physical hardware. |
| [GridPulse tests](https://github.com/a-defaultt/GridPulse/tree/master/tests) | Checked feed synchronization and backup delivery when email fails. |

</details>

<details>
<summary><strong>Security operations and incident response</strong></summary>

| Project | What I worked on |
| --- | --- |
| **SOC integration and case management** | Connected Wazuh alerts, Shuffle workflows and DFIR-IRIS investigations. Added checks for gaps in alert delivery and case processing. |
| **Detection regression testing** | Tuned Wazuh and Rustinel rules against routine activity. One release passed **386 log tests**, including checks that suspicious PowerShell activity still triggered alerts. |
| **Endpoint investigation and containment** | Built Velociraptor workflows for evidence collection and recovery, including follow-up checks for offline machines. Automated isolation still needs end-to-end verification. |
| **OpenCTI integration** | Sent indicators to Wazuh and Suricata, then returned sightings to OpenCTI so analysts could trace where each indicator appeared. |

</details>

<details>
<summary><strong>Threat intelligence and security reviews</strong></summary>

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
<summary><strong>AI and developer tools</strong></summary>

| Project | What I worked on |
| --- | --- |
| **Local AI triage benchmark** | Compared local models with and without access to similar past cases. Across **155 historical and synthetic cases**, I measured missed escalations, classification accuracy and response time. |
| **SOC investigation assistant** | Connected an investigation assistant to read-only tools. It gathers alert context and compares related cases. Analysts decide whether to act. |
| **Codex Skills** | Built a read-only session monitor that displays the current model, context usage and rate limits in the tmux status bar. |
| **Claude Code Skills** | Packaged code review and task delegation workflows with an installer that merges settings and preserves existing hooks. |
| **tmux-front-door** | Built a Go terminal interface to switch, save and restore tmux sessions. Added automated tests and a fallback when the latest saved session is missing. |
| **GridReport** | I’m building a report compiler and runtime with validation, caching and regression tests for consistent PDF output. |

</details>

<details>
<summary><strong>Infrastructure and recovery</strong></summary>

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
<summary><strong>Personal experiments and business automation</strong></summary>

| Project | What I worked on |
| --- | --- |
| **GEO-AIO** | Built a Streamlit prototype that measures brand mentions in the top ten DuckDuckGo results and shows the sources behind each score. |
| **Startup Agent** | Built a Discord bot that summarizes and rates startup ideas from Reddit, skips posts it has seen and drafts a plan on request. |
| **Trader Bot** | Prototyped a Python trading bot with separate modules for market data, technical indicators, AI analysis, order execution and Discord alerts. |
| **Attendance reporting** | Built an offline app and a scheduled Python service for ZKTeco terminals. Verified both by comparing their reports for the same day. |

</details>

---

[LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [DefendGrid](https://defendgrid.org/) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS) · [All links](https://linktr.ee/ahmed.s)
