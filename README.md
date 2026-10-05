### Hi, I'm Ahmed Slaimia

Security engineer focused on **blue-team tooling and SOC automation**. I build
self-hosted tools that cover the full defensive loop: **detect → enrich →
respond → recover**. I run **[DefendGrid](https://defendgrid.org)**, a SOC-Lite
security engineering practice.

**Stack:** Wazuh · Python · Go · Bash · Docker · Grafana/InfluxDB · Nuclei/ProjectDiscovery · Restic · MITRE ATT&CK

---

#### Projects

| Project | What it does |
|---|---|
| **[Sentinel](https://github.com/a-defaultt/Sentinel)** | Automated SOC pipeline: Wazuh alerts → IOC enrichment (AbuseIPDB, VirusTotal) → guarded active response → AI-written daily/monthly reports |
| **[GridPulse](https://github.com/a-defaultt/GridPulse)** | Threat-intel engine: RSS, NVD, CISA KEV and IOC feeds → semantic dedup → scoring → PGP-signed reports. Feeds Sentinel |
| **[gridscan](https://github.com/a-defaultt/gridscan)** | Self-hosted attack-surface scanner: subfinder/dnsx/naabu → httpx → nuclei, with a deduped findings lifecycle |
| **[fail2ban-ui-hardened](https://github.com/a-defaultt/fail2ban-ui-hardened)** | Hardened fork of fail2ban-ui: local auth, brute-force lockout, timing-attack mitigation, security headers |
| **[GridBackup](https://github.com/a-defaultt/GridBackup)** | Host-native backup appliance on Restic, with a rehearsed bare-metal disaster-recovery runbook |
| **[gridwatch](https://github.com/a-defaultt/gridwatch)** | Dockerized server monitoring: collector → InfluxDB → Grafana, local and remote over SSH |

#### In development (private)

- **Bug Bounty Framework**: scope ingestion, CVE correlation and a policy-gated recon pipeline with a mandatory human review step
- **GridAudit**: orchestrates multi-agent audits of code and live targets, with every finding verified adversarially, built on gridscan
- **GridReport**: structured security-report platform (compiler → runtime → SDK)
- **CyberIntel Pipeline**: automated cybersecurity news and intel digest with LLM-based extraction

---

#### Find me

[defendgrid.org](https://defendgrid.org) · [CyberDefenders](https://cyberdefenders.org/p/ahmedS) · [All links](https://linktr.ee/ahmed.s)
