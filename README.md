# Awesome-Security-Threat-Intelligence

# Top Security Threat Intelligence Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Threat Intelligence Platforms (TIPs), IOC Enrichment & Malware Analysis, Attack Surface & Internet Scanning, SOAR/Case Management & STIX/TAXII Feeds*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Security Threat Intelligence**. These systems aggregate, correlate, enrich, and operationalize Indicators of Compromise (IOCs), adversary TTPs (MITRE ATT&CK), malware artifacts, dark-web/vulnerability telemetry, and external internet attack-surface intelligence across SOC and DFIR workflows.

**Examples** include Cloudflare Radar & Security Center, Recorded Future, Mandiant Threat Intelligence, CrowdStrike Falcon Intelligence, Flashpoint, VirusTotal, Shodan, GreyNoise, Censys, and Anomali (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Threat Intelligence Platforms (TIPs), observable enrichment orchestrators, collaborative DFIR case management, malware sandbox & YARA/Sigma rule engines, and internet-wide reconnaissance scanners — ideal for SOC analysts, threat hunters, DFIR responders, and security engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Radar & Security Center](https://cloudflare.com)**  
  Global internet threat intelligence, DDoS trend analytics, domain/URL risk classification, and external attack-surface monitoring powered by Cloudflare's Anycast network.

- **[Recorded Future](https://recordedfuture.com)**  
  Enterprise Intelligence Cloud automating real-time threat intelligence collection and correlation across open web, dark web, technical feeds, and geopolitical sources.

- **[Mandiant Threat Intelligence (Google Cloud)](https://google.com)**  
  Frontline cyber threat intelligence delivering nation-state APT attribution, breach insights, actor dossiers, and prioritized vulnerability intelligence.

- **[CrowdStrike Falcon Intelligence](https://crowdstrike.com)**  
  Automated threat intelligence and malware analysis platform integrated with Falcon telemetry to attribute adversary campaigns and generate actionable IOCs.

- **[Flashpoint](https://flashpoint.io)**  
  Threat intelligence and risk platform specializing in illicit cybercrime communities, compromised credentials, dark-web monitoring, and physical threat intelligence.

- **[VirusTotal (Google Cloud)](https://virustotal.com)**  
  Multi-engine malware, URL, domain, and IP analysis platform uniting 70+ antivirus scanners, dynamic sandboxes, YARA rules, and threat graph relationships.

- **[Shodan](https://shodan.io)**  
  Internet-connected device search engine continuously indexing exposed ports, banners, ICS/SCADA systems, TLS certificates, and vulnerable services worldwide.

- **[GreyNoise](https://greynoise.io)**  
  Internet background-noise intelligence platform distinguishing opportunistic mass-scanners and benign crawlers from targeted attacks to cut SOC alert fatigue.

- **[Censys](https://censys.com)**  
  External attack surface management (EASM) and internet intelligence platform mapping global hosts, certificates, cloud assets, and exposed infrastructure.

- **[Anomali ThreatStream](https://anomali.com)**  
  Enterprise Threat Intelligence Platform (TIP) aggregating millions of STIX/TAXII threat indicators with automated SIEM/SOAR operationalization.

## Open-Source GitHub Projects

- **[MISP (Malware Information Sharing Platform)](https://github.com)**  
  Industry-standard open-source Threat Intelligence Platform (TIP) for storing, correlating, sharing, and exporting IOCs, STIX/TAXII feeds, and MITRE ATT&CK mappings.

- **[OpenCTI (Open Cyber Threat Intelligence)](https://github.com)**  
  Modern, graph-backed open-source Threat Intelligence Platform built on STIX 2.1 standards with 200+ connectors for MITRE ATT&CK, VirusTotal, Shodan, MISP, and SIEMs.

- **[Yeti (Your Everyday Threat Intelligence)](https://github.com)**  
  Fast, developer-friendly open-source threat intelligence repository organizing observables, TTPs, malware families, and automated enrichment workflows.

- **[IntelOwl](https://github.com)**  
  Scalable open-source OSINT and threat intelligence orchestration API aggregating 150+ analyzers (VirusTotal, GreyNoise, Shodan, YARA, AbuseIPDB) in a single query.

- **[Cortex (TheHive Project)](https://github.com)**  
  Open-source observable analysis and active response engine enabling SOC teams to enrich IPs, domains, hashes, and emails across dozens of threat intel analyzers at scale.

- **[TheHive](https://github.com)**  
  Scalable, open-source Security Incident Response Platform (SIRP) integrating tightly with MISP and Cortex for collaborative SOC triage and threat hunting.

- **[DFIR-IRIS](https://github.com)**  
  Collaborative open-source digital forensics and incident response platform featuring IOC tracking, MITRE ATT&CK timeline correlation, and MISP/IntelOwl modules.

- **[Shuffle](https://github.com)**  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting threat intel feeds, TIPs, SIEM alerts, and firewall blocklists visually.

- **[CAPEv2 (Malware Analysis Sandbox)](https://github.com)**  
  Leading open-source automated malware detonation and dynamic analysis sandbox (Cuckoo successor) extracting behavioral IOCs, network PCAPs, and unpacked payloads.

- **[YARA / YARA-X (VirusTotal)](https://github.com)**  
  The pattern-matching swiss-army knife for malware researchers—written in Rust (YARA-X) for high-speed binary classification and threat hunting across files and memory.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com)**  
  Generic, vendor-agnostic open-source signature format and rule repository enabling threat hunters to convert threat intelligence into SIEM queries (Splunk, Elastic, Sentinel).

- **[MITRE ATT&CK STIX Data (`mitre-attack/attack-stix-data`)](https://github.com)**  
  Official machine-readable STIX 2.1 repository of adversary tactics, techniques, threat groups, and software for structuring threat intelligence platforms.

- **[MITRE Caldera](https://github.com)**  
  Open-source automated adversary emulation and purple-team platform built on MITRE ATT&CK to validate whether defenses detect real-world threat intel TTPs.

- **[SpiderFoot](https://github.com)**  
  Comprehensive open-source OSINT and attack-surface reconnaissance automation tool integrating 200+ modules for domains, IPs, leaks, and threat feeds.

- **[Nuclei (ProjectDiscovery)](https://github.com)**  
  Fast, template-driven open-source vulnerability and attack-surface scanner powered by thousands of community YAML templates for newly disclosed CVEs and exposures.

- **[Subfinder & Naabu (ProjectDiscovery)](https://github.com)**  
  High-speed open-source subdomain discovery and port-scanning suite used to build self-hosted Censys/Shodan-style external attack surface inventories.

- **[ZMap](https://github.com)**  
  Ultra-fast open-source single-packet network scanner capable of surveying the entire IPv4 address space in minutes for internet-wide threat research.

- **[Masscan](https://github.com)**  
  Asynchronous TCP port scanner engineered for internet-scale port discovery and service banner enumeration at millions of packets per second.

- **[CrowdSec](https://github.com)**  
  Collaborative, open-source behavior-based intrusion prevention system and crowdsourced IP reputation network sharing real-time attacker signals globally.

- **[Fail2ban / AbuseIPDB & FireHOL IP Lists (`firehol/blocklist-ipsets`)](https://github.com)**  
  Curated open-source repository aggregating and deduplicating hundreds of high-confidence malicious IP, botnet, and C2 threat intelligence blocklists.

### Additional Strong Open-Source Options

- **[Wazuh](https://github.com)** for a unified open-source XDR and SIEM platform ingesting MISP, AlienVault OTX, and VirusTotal threat intel to detect endpoint compromises.
- **[Suricata](https://github.com)** for high-performance open-source network IDS/IPS consuming Emerging Threats and MISP IOC rulesets in real time.
- **[Zeek](https://github.com)** for deep network security monitoring extracting rich protocol metadata (DNS, TLS/JA4, HTTP) to hunt for C2 beaconing.
- **[AIL Project (`ail-project/ail-framework`)](https://github.com)** for an open-source modular framework analyzing unstructured information leaks, pastes, and Tor/dark-web onion streams.
- **[Maltrail](https://github.com)** for a lightweight open-source malicious traffic detection system leveraging public blacklists, static trails, and heuristic C2 detection.
