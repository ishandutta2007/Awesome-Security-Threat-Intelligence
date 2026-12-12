<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Security Threat Intelligence Banner" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Security Threat Intelligence

## 🌐 Top Security Threat Intelligence Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**

*Focused on Threat Intelligence Platforms (TIPs), IOC Enrichment & Malware Analysis, Attack Surface & Internet Scanning, SOAR/Case Management & STIX/TAXII Feeds*

**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Security Threat Intelligence**. These systems aggregate, correlate, enrich, and operationalize Indicators of Compromise (IOCs), adversary TTPs (MITRE ATT&CK), malware artifacts, dark-web/vulnerability telemetry, and external internet attack-surface intelligence across SOC and DFIR workflows.

**Examples** include Cloudflare Radar & Security Center, Recorded Future, Mandiant Threat Intelligence, CrowdStrike Falcon Intelligence, Flashpoint, VirusTotal, Shodan, GreyNoise, Censys, and Anomali (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Threat Intelligence Platforms (TIPs), observable enrichment orchestrators, collaborative DFIR case management, malware sandbox & YARA/Sigma rule engines, and internet-wide reconnaissance scanners — ideal for SOC analysts, threat hunters, DFIR responders, and security engineers.

🤝 Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Security Threat Intelligence** market is estimated at **$15B–$18B+ in 2026** (projected to exceed $30B by 2030), driven by AI-assisted adversary campaigns, cloud/attack-surface expansion, and automated SOC/SOAR adoption. The sector is **moderately fragmented**: hyperscalers and mega-vendors (CrowdStrike, Google Cloud/Mandiant, Mastercard/Recorded Future, Cloudflare) command the largest enterprise budgets, while specialized vendors (Flashpoint, GreyNoise, Censys, Shodan) and a thriving open-source ecosystem (MISP, OpenCTI, Nuclei, Wazuh) compete fiercely on niche telemetry, enrichment speed, and community-driven detection.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Tier Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[CrowdStrike Falcon Intelligence](https://crowdstrike.com)** | Automated threat intelligence and malware analysis platform integrated with Falcon telemetry to attribute adversary campaigns and generate actionable IOCs. | **$184.99/device/year** (Falcon Enterprise, includes Threat Intel & EDR) | **15-day free trial** (up to 10 endpoints; no credit card required) | **~$238B** market cap (~$5.74B TTM revenue) |
| **[Cloudflare Radar & Security Center](https://cloudflare.com)** | Global internet threat intelligence, DDoS trend analytics, domain/URL risk classification, and external attack-surface monitoring powered by Cloudflare's Anycast network. | **$20/month** (Pro plan; Radar is free; Enterprise custom) | **Free forever:** 5,000 public scans/month, last 50 scans history, 1 req/10s | **~$125B–$138B** market cap (~$2.7B–$2.9B TTM revenue) |
| **[Mandiant Threat Intelligence (Google Cloud)](https://google.com)** | Frontline cyber threat intelligence delivering nation-state APT attribution, breach insights, actor dossiers, and prioritized vulnerability intelligence. | **~$50,000+/year** (Google Cloud / Mandiant enterprise quote) | **No self-serve free trial;** sales-led PoC only (typically 14–30 days scoped) | **$5.4B** acquisition by Google (~$483M pre-acq annual revenue) |
| **[VirusTotal (Google Cloud)](https://virustotal.com)** | Multi-engine malware, URL, domain, and IP analysis platform uniting 70+ antivirus scanners, dynamic sandboxes, YARA rules, and threat graph relationships. | **~$1,500–$4,000/month** (~$10,000–$30,000/year for commercial API) | **Free forever (non-commercial):** 500 requests/day, 4 req/min, 650 MB max file size | **Google Cloud subsidiary** (Alphabet ~$2T+ market cap) |
| **[Recorded Future](https://recordedfuture.com)** | Enterprise Intelligence Cloud automating real-time threat intelligence collection and correlation across open web, dark web, technical feeds, and geopolitical sources. | **~$40,000–$60,000/year** (single-module entry tier) | **No self-serve free trial;** sales-led PoC / SIEM integration trial only | **$2.65B** acquisition by Mastercard (~$300M ARR) |
| **[Anomali ThreatStream](https://anomali.com)** | Enterprise Threat Intelligence Platform (TIP) aggregating millions of STIX/TAXII threat indicators with automated SIEM/SOAR operationalization. | **~$150,000/year** (ThreatStream Enterprise base; avg ~$93K–$150K/year) | **No self-serve free trial;** vendor-led scoped PoC only | **~$240M–$315M** est. valuation (~$60M–$65M est. revenue) |
| **[Censys](https://censys.com)** | External attack surface management (EASM) and internet intelligence platform mapping global hosts, certificates, cloud assets, and exposed infrastructure. | **$62–$79/month** (Solo / Starter plans) | **Free forever:** 100–250 queries/month, 10 result pages max, 0.4 req/s API | **~$250M** valuation ($143M total funding) |
| **[Flashpoint](https://flashpoint.io)** | Threat intelligence and risk platform specializing in illicit cybercrime communities, compromised credentials, dark-web monitoring, and physical threat intelligence. | **~$14,700–$20,000/year** per module/user license (Ignite / VulnDB) | **No self-serve free trial;** sales-led demo & scoped PoC only | **~$49M–$100M+** est. annual revenue (private) |
| **[GreyNoise](https://greynoise.io)** | Internet background-noise intelligence platform distinguishing opportunistic mass-scanners and benign crawlers from targeted attacks to cut SOC alert fatigue. | **$500/month** (~$9,999/year for GreyNoise Block) | **Free forever:** 50 IP lookups/week & 2-day lookback (personal); 10-day lookback & API key (business email) | **~$1M–$10M** est. annual revenue ($21M total funding) |
| **[Shodan](https://shodan.io)** | Internet-connected device search engine continuously indexing exposed ports, banners, ICS/SCADA systems, TLS certificates, and vulnerable services worldwide. | **$49 one-time** (Membership) or **$69/month** (Freelancer: 1M results/month) | **Free forever:** 100 query/scan API credits, limited search result pages | **~$1.9M** est. annual revenue (bootstrapped) |



## 🔓 Open-Source GitHub Projects

- **[Nuclei (projectdiscovery/nuclei)](https://github.com/projectdiscovery/nuclei)** [![GitHub stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers)  
  Fast, template-driven open-source vulnerability and attack-surface scanner powered by thousands of community YAML templates for newly disclosed CVEs and exposures.

- **[Masscan (obertdavidgraham/masscan)](https://github.com/robertdavidgraham/masscan)** [![GitHub stars](https://img.shields.io/github/stars/robertdavidgraham/masscan?style=social&color=white)](https://github.com/robertdavidgraham/masscan/stargazers)  
  Asynchronous TCP port scanner engineered for internet-scale port discovery and service banner enumeration at millions of packets per second.

- **[SpiderFoot (smicallef/spiderfoot)](https://github.com/smicallef/spiderfoot)** [![GitHub stars](https://img.shields.io/github/stars/smicallef/spiderfoot?style=social&color=white)](https://github.com/smicallef/spiderfoot/stargazers)  
  Comprehensive open-source OSINT and attack-surface reconnaissance automation tool integrating 200+ modules for domains, IPs, leaks, and threat feeds.

- **[Wazuh (wazuh/wazuh)](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform ingesting MISP, AlienVault OTX, and VirusTotal threat intel to detect endpoint compromises.

- **[CrowdSec (crowdsecurity/crowdsec)](https://github.com/crowdsecurity/crowdsec)** [![GitHub stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative, open-source behavior-based intrusion prevention system and crowdsourced IP reputation network sharing real-time attacker signals globally.

- **[Subfinder (projectdiscovery/subfinder)](https://github.com/projectdiscovery/subfinder)** [![GitHub stars](https://img.shields.io/github/stars/projectdiscovery/subfinder?style=social&color=white)](https://github.com/projectdiscovery/subfinder/stargazers)  
  High-speed open-source subdomain discovery tool used to build self-hosted external attack surface inventories.

- **[Sigma (SigmaHQ/sigma)](https://github.com/SigmaHQ/sigma)** [![GitHub stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, vendor-agnostic open-source signature format and rule repository enabling threat hunters to convert threat intelligence into SIEM queries (Splunk, Elastic, Sentinel).

- **[OpenCTI (OpenCTI-Platform/opencti)](https://github.com/OpenCTI-Platform/opencti)** [![GitHub stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Modern, graph-backed open-source Threat Intelligence Platform built on STIX 2.1 standards with 200+ connectors for MITRE ATT&CK, VirusTotal, Shodan, MISP, and SIEMs.

- **[YARA (VirusTotal/yara)](https://github.com/VirusTotal/yara)** [![GitHub stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  The pattern-matching swiss-army knife for malware researchers for high-speed binary classification and threat hunting across files and memory.

- **[Maltrail (stamparm/maltrail)](https://github.com/stamparm/maltrail)** [![GitHub stars](https://img.shields.io/github/stars/stamparm/maltrail?style=social&color=white)](https://github.com/stamparm/maltrail/stargazers)  
  Lightweight open-source malicious traffic detection system leveraging public blacklists, static trails, and heuristic C2 detection.

- **[Zeek (zeek/zeek)](https://github.com/zeek/zeek)** [![GitHub stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Deep network security monitoring extracting rich protocol metadata (DNS, TLS/JA4, HTTP) to hunt for C2 beaconing.

- **[MITRE Caldera (mitre/caldera)](https://github.com/mitre/caldera)** [![GitHub stars](https://img.shields.io/github/stars/mitre/caldera?style=social&color=white)](https://github.com/mitre/caldera/stargazers)  
  Open-source automated adversary emulation and purple-team platform built on MITRE ATT&CK to validate whether defenses detect real-world threat intel TTPs.

- **[Suricata (OISF/suricata)](https://github.com/OISF/suricata)** [![GitHub stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance open-source network IDS/IPS consuming Emerging Threats and MISP IOC rulesets in real time.

- **[MISP (MISP/MISP)](https://github.com/MISP/MISP)** [![GitHub stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Industry-standard open-source Threat Intelligence Platform (TIP) for storing, correlating, sharing, and exporting IOCs, STIX/TAXII feeds, and MITRE ATT&CK mappings.

- **[ZMap (zmap/zmap)](https://github.com/zmap/zmap)** [![GitHub stars](https://img.shields.io/github/stars/zmap/zmap?style=social&color=white)](https://github.com/zmap/zmap/stargazers)  
  Ultra-fast open-source single-packet network scanner capable of surveying the entire IPv4 address space in minutes for internet-wide threat research.

- **[IntelOwl (intelowlproject/IntelOwl)](https://github.com/intelowlproject/IntelOwl)** [![GitHub stars](https://img.shields.io/github/stars/intelowlproject/IntelOwl?style=social&color=white)](https://github.com/intelowlproject/IntelOwl/stargazers)  
  Open-source OSINT and threat intelligence orchestrator aggregating 150+ analyzers for files, IPs, domains, and hashes at scale.

- **[Velociraptor (Velocidex/velociraptor)](https://github.com/Velocidex/velociraptor)** [![GitHub stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, DFIR collection, and threat-hunting platform using VQL (Velociraptor Query Language).

- **[FireHOL IP Lists (irehol/blocklist-ipsets)](https://github.com/firehol/blocklist-ipsets)** [![GitHub stars](https://img.shields.io/github/stars/firehol/blocklist-ipsets?style=social&color=white)](https://github.com/firehol/blocklist-ipsets/stargazers)  
  Curated open-source repository aggregating and deduplicating hundreds of high-confidence malicious IP, botnet, and C2 threat intelligence blocklists.

- **[TheHive (TheHive-Project/TheHive)](https://github.com/TheHive-Project/TheHive)** [![GitHub stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable, open-source Security Incident Response Platform (SIRP) tightly integrated with MISP and Cortex for collaborative DFIR case management.

- **[CAPEv2 (kevoreilly/CAPEv2)](https://github.com/kevoreilly/CAPEv2)** [![GitHub stars](https://img.shields.io/github/stars/kevoreilly/CAPEv2?style=social&color=white)](https://github.com/kevoreilly/CAPEv2/stargazers)  
  Leading open-source automated malware detonation and dynamic analysis sandbox (Cuckoo successor) extracting behavioral IOCs, network PCAPs, and unpacked payloads.

- **[Shuffle (Shuffle/Shuffle)](https://github.com/Shuffle/Shuffle)** [![GitHub stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform automating threat intel enrichment and incident workflows.

- **[Yeti (yeti-platform/yeti)](https://github.com/yeti-platform/yeti)** [![GitHub stars](https://img.shields.io/github/stars/yeti-platform/yeti?style=social&color=white)](https://github.com/yeti-platform/yeti/stargazers)  
  Fast, developer-friendly open-source threat intelligence repository organizing observables, TTPs, malware families, and automated enrichment workflows.

- **[DFIR-IRIS (dfir-iris/iris-web)](https://github.com/dfir-iris/iris-web)** [![GitHub stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative open-source incident response platform helping DFIR teams track IOCs, timelines, and case artifacts.

- **[AIL Project (il-project/ail-framework)](https://github.com/ail-project/ail-framework)** [![GitHub stars](https://img.shields.io/github/stars/ail-project/ail-framework?style=social&color=white)](https://github.com/ail-project/ail-framework/stargazers)  
  Open-source modular framework analyzing unstructured information leaks, pastes, and Tor/dark-web onion streams.

- **[MITRE ATT&CK STIX Data (mitre-attack/attack-stix-data)](https://github.com/mitre-attack/attack-stix-data)** [![GitHub stars](https://img.shields.io/github/stars/mitre-attack/attack-stix-data?style=social&color=white)](https://github.com/mitre-attack/attack-stix-data/stargazers)  
  Official machine-readable STIX 2.1 repository of adversary tactics, techniques, threat groups, and software for structuring threat intelligence platforms.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Security-Threat-Intelligence&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Security-Threat-Intelligence&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Security Threat Intelligence**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own threat-intel toolkit
- 📢 **Share** it with your SOC, DFIR, and security engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
