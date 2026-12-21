# ![Ahmed Slaimia — Security Operations Specialist](assets/oscilloscope.svg)

Tunis, Tunisia · [LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [DefendGrid](https://defendgrid.org/) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS)

I build and run a self-hosted security operations center. I write detection rules, investigate alerts and check whether a response reached the right machine.

**[13 security engineering case studies](https://github.com/a-defaultt/Security-Engineering-Portfolio)** · [Architecture overview](https://github.com/a-defaultt/Security-Engineering-Portfolio/blob/main/ARCHITECTURE.md) · [Offline lab](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/lab)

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
| [GridPulse](https://github.com/a-defaultt/GridPulse) | Turns advisories into briefings and a deduplicated feed. [See a sample export and four tests](https://github.com/a-defaultt/GridPulse/blob/master/tests/README.md). |
| [gridscan](https://github.com/a-defaultt/gridscan) | Tracks new, resolved and recurring findings across authorized assessments. |
| [GridBackup](https://github.com/a-defaultt/GridBackup) | Automates Restic backups and documents a [bare-metal recovery drill](https://github.com/a-defaultt/GridBackup/blob/main/HOWTO.md). |
| [gridwatch](https://github.com/a-defaultt/gridwatch) | Shows server health, service status and container restarts in Grafana. |

<details>
<summary><strong>How GridPulse and Sentinel work together</strong></summary>

A low-severity alert can contain an IP address that just appeared on a threat feed. I built [GridPulse](https://github.com/a-defaultt/GridPulse) to publish those indicators and [Sentinel](https://github.com/a-defaultt/Sentinel) to [flag matches at any severity](https://github.com/a-defaultt/Sentinel/blob/main/tests/test_google_sheets_iocs.py).

![GridPulse indicators and Wazuh alerts feed Sentinel. An analyst reviews the matches.](assets/alert-review.svg)

</details>

![Tools I use include Python, PowerShell, Linux, Docker, Wazuh and Velociraptor.](assets/tools.svg)

<details>
<summary><strong>More case studies and public projects</strong></summary>

- **[Early vulnerability warnings](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/13-pre-disclosure-warning)** explores how to handle an advisory before affected versions are known.
- **[Service health](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/01-soc-architecture)** asks how to tell a quiet queue from a stalled one.
- **[Indicator lifecycle](https://github.com/a-defaultt/Security-Engineering-Portfolio/tree/main/05-threat-intelligence)** follows an indicator from publication to retirement.

| Other public work | Purpose |
| --- | --- |
| [GridReport-lite](https://github.com/a-defaultt/GridReport-lite) | Make a reusable PDF theme for Markdown reports. |
| [fail2ban-ui-hardened](https://github.com/a-defaultt/fail2ban-ui-hardened) | A fork of Swissmakers’ Fail2Ban UI with improved access controls. |
| [win11-ssd-installer](https://github.com/a-defaultt/win11-ssd-installer) | Prepare an external Windows SSD using Linux and QEMU. |

</details>

[Contact me on LinkedIn](https://www.linkedin.com/in/ahmed-slaimia) · [All links](https://linktr.ee/ahmed.s)
