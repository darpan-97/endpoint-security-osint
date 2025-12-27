# Endpoint Security OSINT Repository

A comprehensive curated collection of tools, frameworks, and resources for endpoint security intelligence gathering, analysis, and monitoring. This repository focuses on endpoint detection and response (EDR), endpoint types, attack surfaces, network events, registry monitoring, and threat intelligence integration.

---

## Table of Contents

1. [MITRE ATT&CK Framework](#mitre-attck-framework)
2. [Vulnerability Databases & Threat Intelligence](#vulnerability-databases--threat-intelligence)
3. [Endpoint Detection & Response (EDR) Solutions](#endpoint-detection--response-edr-solutions)
4. [Endpoint Types & Management](#endpoint-types--management)
5. [Attack Surface & Asset Discovery](#attack-surface--asset-discovery)
6. [Process Tree & Memory Analysis](#process-tree--memory-analysis)
7. [Network Event Monitoring & Analysis](#network-event-monitoring--analysis)
8. [Registry Event Monitoring](#registry-event-monitoring)
9. [Log Aggregation & SIEM](#log-aggregation--siem)
10. [Malware Analysis & Sandboxing](#malware-analysis--sandboxing)
11. [OSINT Frameworks & Tools](#osint-frameworks--tools)
12. [OS Version & Device Details](#os-version--device-details)
13. [Incident Response & Threat Hunting](#incident-response--threat-hunting)

---

## MITRE ATT&CK Framework

The MITRE ATT&CK framework is a critical foundation for endpoint security, providing standardized taxonomy of adversary tactics and techniques based on real-world observations.

### Official Resources
- **MITRE ATT&CK Enterprise Matrix**: https://attack.mitre.org/
- **MITRE ATT&CK for ICS**: https://attack.mitre.org/matrices/ics/
- **MITRE D3FEND**: https://d3fend.mitre.org/ (Defense-focused techniques)
- **MITRE CAR Knowledge Base**: https://car.mitre.org/ (Cyber Analytics Repository - detection methods)

### EDR Integration with ATT&CK
- **CrowdStrike Falcon Mapping**: Uses ATT&CK techniques for threat hunting and correlation
- **Carbon Black Detection Rules**: ~867 annotated rules across ATT&CK techniques
- **Splunk Security Content**: ~911 rules annotated with ATT&CK techniques
- **Elastic Detection Rules**: ~473 EDR-specific detection rules
- **Sigma Rules Community**: ~2,195 open-source rules (crowdsourced)

### Key Insights
- Defense Evasion, Discovery, and Persistence tactics receive highest EDR coverage
- Most commercial EDR products cover 48-55% of ATT&CK enterprise techniques
- High-fidelity detection rules focus on behavioral indicators vs. simple signature matching
- Client-specific techniques (e.g., T1528 - Steal Application Access Token) have lower coverage

### Research & Mapping Guides
- **How Endpoint Detection Uses MITRE ATT&CK**: https://gangw.cs.illinois.edu/mitre24.pdf
- **EDR to ATT&CK Mapping Strategies**: https://fidelissecurity.com/threatgeek/endpoint-security/mapping-edr-to-mitre-attack/
- **USENIX Security 24 Presentation**: https://www.usenix.org/conference/usenixsecurity24/presentation/virkud

---

## Vulnerability Databases & Threat Intelligence

### Primary Vulnerability Sources

#### CVE (Common Vulnerabilities and Exposures)
- **Official CVE Portal**: https://www.cve.org/
- **CVE Details**: https://www.cvedetails.com/
- Managed by MITRE, synchronized with NVD
- First public record of vulnerabilities

#### NVD (National Vulnerability Database)
- **NVD Official**: https://nvd.nist.gov/
- Maintained by NIST
- Adds CVSS scoring, CWE classification, CPE product mapping
- Includes remediation guidance
- Free API access available

#### Commercial & Specialized Databases
- **Tenable Nessus Vulnerability Database**: https://www.tenable.com/cve/newest
- **Rapid7 Vulnerability Database**: https://www.rapid7.com/db/
- **ManageEngine Vulnerability Database**: https://www.manageengine.com/vulnerability-management/vulnerability-database/
- **Security Vulnerability Database**: https://securityvulnerability.io
- **Exploit-DB**: https://www.exploit-db.com/

### Threat Intelligence Platforms
- **Shodan (IP/Port Scanner with CVE Tagging)**: https://www.shodan.io/
  - Payload-based (verified) vs. banner-based (unverified) CVE detection
  - 8,237 tracked CVE tags (38 verified, 8,199 unverified)
  - Note: High false positive rates on unverified detections (~95%)
  
- **ONYPHE**: Cyber research platform with CTI integration
- **Nuclei (Projectdiscovery)**: Community vulnerability scanner with payload templates
  - Better endpoint coverage than Shodan for real vulnerability validation

### Intelligence Standards
- **CVSS (Common Vulnerability Scoring System)**: https://www.first.org/cvss/ - Severity calculation
- **CWE (Common Weakness Enumeration)**: https://cwe.mitre.org/ - Root cause classification
- **CPE (Common Platform Enumeration)**: https://nvd.nist.gov/products/cpe - Product identification

---

## Endpoint Detection & Response (EDR) Solutions

### Commercial Solutions

#### Tier 1 - Enterprise Grade
- **CrowdStrike Falcon**
  - Pricing: $8.99-$18.99/endpoint/month (Pro/Enterprise/Premium)
  - Features: NGAV, EDR, threat hunting, device control, XDR
  - Strength: Advanced in-memory detection, proactive threat hunting
  - Website: https://www.crowdstrike.com/
  - Detection: 70% better on fileless malware vs. competitors

- **Microsoft Defender for Endpoint (MDE)**
  - Pricing: $3-$5.20/user/month (Plan 1/2) or bundled with M365 E3/E5
  - Features: AI-based threat detection, ASR rules, automated response, integration with Azure/M365
  - Strength: Seamless Microsoft ecosystem integration, cost-effective for enterprises
  - Website: https://www.microsoft.com/en-us/security/business/endpoint-security/microsoft-defender-endpoint
  - Supports: Windows, macOS, Linux, iOS, Android

- **Kaspersky Endpoint Security**
  - Enterprise EDR with advanced threat analytics
  - Features: Behavioral analysis, device control, patch management
  - Website: https://www.kaspersky.com/enterprise-security/

- **Palo Alto Networks Cortex XDR**
  - Extended detection and response (XDR)
  - Features: Endpoint, network, cloud, identity integration
  - Website: https://www.paloaltonetworks.com/cortex/xdr

#### Tier 2 - Mid-Market/Growing
- **SentinelOne Singularity Endpoint**
  - Autonomous EPP+EDR solution
  - Features: Real-time threat remediation, rollback capabilities, Storyline correlation
  - Website: https://www.sentinelone.com/

- **Trend Micro Vision One**
  - Platform security with EDR component
  - Website: https://www.trendmicro.com/en_us/business/products/vision-one.html

- **Tenable Vulnerability Management for Endpoints**
  - Focus on vulnerability and exposure management
  - Website: https://www.tenable.com/

### Open-Source EDR Solutions

#### Wazuh
- **Official Site**: https://wazuh.com/
- **Repository**: https://github.com/wazuh/wazuh
- Features: File integrity monitoring, registry monitoring, Windows event log analysis, rootkit detection
- Architecture: Server-agent model with ELK integration
- MITRE ATT&CK mapped detection rules
- Fork of OSSEC with improved scalability

#### OpenEDR
- **Official Site**: https://www.openedr.com/
- **Community**: https://community.openedr.com/
- Open-source endpoint detection platform
- Lightweight agent architecture
- Active development and community support

#### OSSEC (Open Source Security Event Correlator)
- **Official Site**: https://www.ossec.net/
- **Repository**: https://github.com/ossec/ossec-hids
- Established HIDS (Host-based IDS) with EDR capabilities
- File integrity checking, log analysis, rootkit detection
- Multi-platform support (Windows, Linux, macOS)
- ~5,000 monthly downloads
- Server-agent architecture for scalability

#### Additional Open-Source Options
- **Samhain**: File integrity and process monitoring, central management
- **Tripwire**: Data integrity verification (commercial + open-source)
- **Zeek** (formerly Bro): Network-based detection and analysis

---

## Endpoint Types & Management

### Endpoint Categories

#### Desktop & Laptop Endpoints
- **Windows Endpoints**
  - Versions: Windows 11, Windows 10, Windows Server 2022/2019
  - Management: Group Policy, Intune, SCCM
  - Detection: WinRM, Event Log forwarding, Windows Telemetry

- **macOS Endpoints**
  - Versions: macOS 12+, monitoring via System Preferences
  - Management: MDM (Mobile Device Management), Jamf
  - Detection: System logs, process monitoring

- **Linux Endpoints**
  - Distributions: Ubuntu, CentOS, Fedora, RHEL
  - Management: Configuration management (Ansible, Puppet)
  - Detection: syslog, auditd, file integrity monitoring

#### Mobile Endpoints
- **iOS Devices**
  - Management: Mobile Device Management (MDM) via Apple Business Manager
  - Detection: Mobile threat defense (MTD)

- **Android Devices**
  - Management: Android Enterprise, EMM solutions
  - Detection: Mobile threat defense, app-based detection

#### IoT & Specialized Endpoints
- **IoT Devices**: Rasperry Pi, embedded systems
- **Cloud VMs**: AWS EC2, Azure VMs, GCP Instances
- **Containers**: Kubernetes pods, Docker containers
- **Purpose-built devices**: Printers, network devices, industrial control systems

### Unified Endpoint Management (UEM) Tools

#### Cloud-Based UEM Solutions
- **Microsoft Intune**
  - Website: https://www.microsoft.com/en-us/microsoft-365/business/microsoft-intune
  - Integration: M365, Azure AD
  - Supports: Windows, macOS, iOS, Android, Linux

- **JAMF Pro**
  - Apple ecosystem focused
  - Website: https://www.jamf.com/

- **Ivanti Neurons for Discovery**
  - Real-time automated asset discovery
  - Cloud + hybrid environment support
  - Website: https://www.ivanti.com/

- **Mobile Iron/Ivanti Unified Endpoint Management**
  - Cross-platform management
  - Cloud Extender for hybrid connectivity

#### On-Premise & Hybrid Solutions
- **ManageEngine AssetExplorer**
  - Agent-based and agentless discovery
  - Website: https://www.manageengine.com/

---

## Attack Surface & Asset Discovery

### Asset Discovery & Inventory Tools

#### Commercial Asset Discovery
- **InvGate Asset Management**
  - Agent + agentless discovery methods
  - Real-time inventory in 24 hours
  - ITSM integration
  - Website: https://www.invgate.com/

- **Device42**
  - Comprehensive auto-discovery for physical, virtual, cloud assets
  - Application dependency mapping
  - Website: https://www.device42.com/

- **Lansweeper**
  - Agentless network scanning
  - Detailed inventory reports
  - Website: https://www.lansweeper.com/

- **SolarWinds Service Desk**
  - Agentless hardware/software inventory
  - Integration with network monitoring
  - Website: https://www.solarwinds.com/

- **Asset Panda**
  - Mobile-friendly asset tracking
  - Customizable workflows
  - Website: https://www.assetpanda.com/

#### Open-Source Asset Discovery
- **OpenSCAP**: Security compliance scanning
  - Website: https://www.open-scap.org/
- **Nessus (Freemium)**: Vulnerability scanning with asset detection
- **OpenVAS**: Open-source vulnerability scanner
  - Website: https://www.openvas.org/

### Attack Surface Analysis Frameworks

#### OWASP Attack Surface Analysis
- **OWASP Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html
- Entry point mapping (UI forms, APIs, files, databases)
- Damage potential vs. effort analysis
- Relative Attack Surface Quotient (RSQ)

#### Attack Surface Management Tools
- **SentinelOne Singularity Ranger**
  - Real-time network attack surface control
  - Agentless device fingerprinting
  - Website: https://www.sentinelone.com/

- **Rapid7 InsightVM**
  - Automated asset discovery
  - Risk scoring and remediation guidance
  - Website: https://www.rapid7.com/products/insightvm/

- **Palo Alto Networks Cortex Xpanse**
  - External threat intelligence
  - Automated attack surface analysis
  - Website: https://www.paloaltonetworks.com/cortex/xpanse

- **ImmuniWeb Attack Surface Management**
  - AI + human intelligence risk assessment
  - Dark web monitoring
  - Website: https://www.immuniweb.com/

### Network Reconnaissance Tools
- **Nmap**: Network mapping and port scanning
  - Website: https://nmap.org/
  - OS fingerprinting via TCP/IP analysis
  - Stealth scanning, decoy scans, fragmentation

- **Zenmap**: GUI for Nmap
  - Visual network representation

- **Shodan**: Search engine for internet-connected devices
  - Website: https://www.shodan.io/
  - Port, protocol, service detection
  - CVE tagging and vulnerability correlation

- **Netcat**: Network diagnostics and data transfer

---

## Process Tree & Memory Analysis

### Memory Forensics Tools

#### Volatility Framework
- **Official Site**: https://www.volatilityfoundation.org/
- **Repository**: https://github.com/volatilityfoundation/volatility
- **Latest Version**: Volatility 3.x (2021+)

**Key Plugins for Endpoint Analysis:**
- **pslist**: List all running processes
- **pstree**: Display parent-child process relationships
- **netscan**: Identify network connections and associated processes
- **procdump**: Extract process memory for further analysis
- **dlldump**: Dump DLL files for analysis
- **handles**: List open file handles and registry keys per process

**Usage Example:**
```bash
python3 vol.py -f <memory_dump> windows.pslist
python3 vol.py -f <memory_dump> windows.pstree
vol.exe -f <memory_dump> --profile=<OS_version> pstree
```

**Analysis Context:**
- Volatile memory contains credentials, network connections, malware intrusions
- Critical for detecting injected code and malicious processes
- Integrates with YARA for signature-based process analysis

#### Volatility Extensions
- **Yara Integration**: Pattern matching for malware detection
- **API Call Tracing**: Identify suspicious function calls
- **Registry Analysis**: Live registry extraction from memory

### Alternative Memory Analysis Tools
- **WinDbg**: Windows kernel debugger with memory analysis
- **GDB**: GNU debugger for Linux memory analysis
- **LiME (Linux Memory Extractor)**: Volatile memory acquisition
  - Website: https://github.com/504ensicsLabs/LiME

### Process Behavior Analysis
- **Process Monitor (Procmon)**: Real-time process activity monitoring
  - Website: https://docs.microsoft.com/en-us/sysinternals/downloads/procmon
  - Registry, file, network activity tracking

- **Process Explorer**: Visual process hierarchy and dependency mapping
  - Website: https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer

---

## Network Event Monitoring & Analysis

### Open-Source Network Detection Tools

#### Zeek (Formerly Bro)
- **Official Site**: https://zeek.org/
- **Repository**: https://github.com/zeek/zeek
- **Type**: Network Security Monitoring (NSM) framework
- **Purpose**: Metadata extraction and behavioral analysis
- **Key Features**:
  - Deep traffic analysis (HTTP, DNS, SSL, FTP)
  - Custom scripting language for detection logic
  - Anomaly detection via baseline deviation
  - Forensic-grade logging for incident reconstruction
  - Seamless SIEM integration (ELK, Splunk, Graylog)
- **Use Cases**: Network archaeology, incident reconstruction, hidden threat detection
- **Advantages**: Flexible scripting, comprehensive metadata
- **Limitations**: Requires scripting for custom detections

#### Suricata
- **Official Site**: https://suricata.io/
- **Repository**: https://github.com/OISF/suricata
- **Type**: IDS/IPS with NSM capabilities
- **Purpose**: Real-time threat detection and blocking
- **Key Features**:
  - Multi-threaded processing (utilizes all CPU cores)
  - Deep Packet Inspection (DPI)
  - Protocol anomaly detection
  - Suricata rules (Snort-compatible rulesets)
  - Flexible deployment (IDS, IPS, NSM modes)
  - TLS/encrypted traffic inspection
- **Strengths**: High-performance, scalable, modern architecture
- **Use Cases**: High-bandwidth networks, active threat prevention
- **Rule Format**: Snort-compatible, standardized Sigma rules

#### Snort
- **Official Site**: https://www.snort.org/
- **Type**: Signature-based IDS/IPS
- **Purpose**: Real-time traffic analysis and threat detection
- **Architecture**: Rule engine with predefined attack signatures
- **Strengths**: Mature, widely deployed, extensive rule library
- **Limitations**: Single-threaded (vs. Suricata), signature-dependent
- **Best For**: Smaller networks, legacy systems, signature-based detection

### Comparison: Zeek vs. Suricata vs. Snort

| Aspect | Zeek | Suricata | Snort |
|--------|------|----------|-------|
| **Detection Type** | Behavioral metadata | Signature + Anomaly | Signature |
| **Performance** | Medium-scale | High-scale (multi-threaded) | Medium-scale |
| **Real-time Blocking** | No (logging focus) | Yes (IPS mode) | Yes (IPS mode) |
| **Scripting** | Custom Zeek language | Rules + custom scripts | Rules only |
| **Use Case** | Forensics, reconstruction | Prevention, high-speed | Detection, lower cost |
| **Encrypted Traffic** | Limited | Deep inspection | Limited |
| **Ease of Use** | Steep learning curve | Moderate | Easy (mature docs) |

### Network Monitoring Integration
- **Elasticsearch + Zeek/Suricata**: Full-stack NSM pipeline
- **Splunk + Suricata**: Enterprise SIEM integration
- **Graylog2**: Pre-built ELK stack with Zeek/Suricata support

---

## Registry Event Monitoring

### Windows Registry Basics
- Hierarchical database storing system and application configuration
- Critical for malware persistence, privilege escalation, configuration tampering
- Contains user account info, installed software, system settings, RunKeys, scheduled tasks

### Registry Monitoring Solutions

#### Commercial Solutions
- **Datadog Windows Registry Integration**
  - Monitor unexpected registry key changes
  - Compliance verification (auto-logon detection)
  - Cloud SIEM rule enrichment
  - Website: https://www.datadoghq.com/

- **SentinelOne Registry Monitoring**
  - Behavioral analysis of registry modifications
  - Integrated with EDR alerting

#### Open-Source Registry Monitoring
- **Wazuh Registry Monitoring**
  - Detects registry key modifications
  - Integrated with MITRE ATT&CK rules
  - YARA-based detection

- **OSSEC Registry Integrity Checking**
  - File integrity monitoring of registry hives
  - Alert on unauthorized changes

#### Windows Native Tools
- **Event Viewer (eventvwr.msc)**
  - Registry modification events
  - User session tracking

- **Windows Event Forwarding (WEF)**
  - Centralized event collection
  - Registry event forwarding to SIEM

### Critical Registry Monitoring Points
- **Run Keys**: `HKLM\Software\Microsoft\Windows\Run\`
- **Startup Folder**: `C:\Users\*\AppData\Roaming\Microsoft\Windows\Start Menu\Startup\`
- **Services**: `HKLM\System\CurrentControlSet\Services\`
- **Scheduled Tasks**: `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\`
- **Shell Execution Hooks**: `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\`
- **LSA Protection**: `HKLM\System\CurrentControlSet\Control\Lsa\`

---

## Log Aggregation & SIEM

### Enterprise SIEM Platforms

#### Splunk
- **Official Site**: https://www.splunk.com/
- **Type**: Commercial SIEM, log aggregation, analytics
- **Strengths**:
  - Powerful search and analysis capabilities
  - Extensive integration ecosystem
  - Advanced threat detection rules
  - Real-time alerting
- **Cost**: Enterprise licensing (expensive)
- **Architecture**: Distributed indexers, search heads
- **Integration**: Forwarders for reliable log delivery

#### ELK Stack (Elasticsearch, Logstash, Kibana)
- **Official Site**: https://www.elastic.co/
- **Repository**: https://github.com/elastic/elastic-stack
- **Type**: Open-source log aggregation and visualization
- **Components**:
  - **Elasticsearch**: Distributed search and analytics engine
  - **Logstash**: Log processing and pipeline engine
  - **Kibana**: Visualization and exploration platform
- **Strengths**: Cost-effective, flexible, open-source
- **Limitations**: Operational complexity, self-managed infrastructure
- **Use Cases**: DevOps logging, security monitoring, IT operations

#### Graylog2
- **Official Site**: https://graylog.org/
- **Type**: Pre-built ELK stack alternative
- **Advantages**: Simpler deployment than DIY ELK
- **Features**: Out-of-the-box dashboards, content packs
- **Pricing**: Free open-source, paid cloud hosting

#### Splunk Alternatives
- **Sumo Logic**: Cloud-native SIEM
- **Datadog**: Cloud-based monitoring and security
- **New Relic**: Observability platform with security focus

### Log Collection & Forwarding Tools

#### Agent-Based Collection (Reliable)
- **Beats (Filebeat, Metricbeat)**
  - Lightweight Elastic collectors
  - https://www.elastic.co/beats/
- **Splunk Forwarders**
  - Reliable log forwarding to Splunk
- **Fluentd**
  - Open-source unified logging layer
  - https://www.fluentd.org/
- **Logstash**
  - Complex log processing and transformation

#### Agentless Collection (Lower Overhead)
- **Syslog Forwarding**: Standard Unix/Linux log format
- **Windows Event Forwarding (WEF)**: Native Windows log aggregation
- **Cloud-Native Log Streaming**: AWS CloudWatch, Azure Log Analytics

#### Hybrid Collection Strategies
- Critical logs: Agent-based (reliable delivery, parsing)
- Infrastructure logs: Syslog (simplicity, lower overhead)
- High-volume: Stream processing (Kafka, Kinesis)

### Log Processing Pipelines
- **Real-time Processing**: Immediate alerting and response
- **Stream Processing**: Apache Kafka, Amazon Kinesis
- **Batch Processing**: Scheduled analysis, compliance reporting
- **Log Correlation**: Multi-source event correlation and timeline analysis

### Endpoint Log Sources for SIEM
- **Windows Event Logs**: Security, System, Application events
- **Syslog**: Linux/Unix system and application logs
- **API Logs**: Application and cloud service logs
- **Endpoint Detection Logs**: EDR tool native logging
- **Network Telemetry**: Network flow data (NetFlow, sFlow)

---

## Malware Analysis & Sandboxing

### Interactive Cloud Sandboxes

#### ANY.RUN
- **Official Site**: https://any.run/
- **Type**: Cloud-based interactive sandbox
- **Supported Platforms**: Windows, Linux, Android
- **Features**:
  - Real-time behavioral analysis
  - Interactive sandbox interaction
  - Network traffic capture (including encrypted)
  - Process tree visualization
  - File execution tracking
- **Strengths**: User-friendly, fast analysis, interactive capabilities
- **Trusted By**: 500,000+ security professionals
- **Use Cases**: Malware investigation, DFIR, SOC analysis

#### Cuckoo Sandbox
- **Official Site**: https://cuckoosandbox.org/
- **Repository**: https://github.com/cuckoosandbox/cuckoo
- **Type**: Open-source automated malware analysis
- **Supported Platforms**: Windows, macOS, Linux, Android
- **Features**:
  - Modular and customizable architecture
  - API call tracing
  - Memory analysis via Volatility integration
  - YARA signature detection
  - Network traffic analysis
  - Multi-OS support
- **Advantages**: Open-source, free, highly customizable
- **Deployment**: Self-hosted (on-premises)
- **File Types**: Executables, Office documents, PDFs, emails, websites

#### Joe Security (Joe Sandbox)
- **Official Site**: https://www.joesecurity.org/
- **Type**: Commercial cloud sandbox with deep analysis
- **Features**: Behavioral analysis, memory analysis, file extraction
- **Integration**: SOAR platforms, threat intelligence feeds

#### Hybrid Analysis (Falcon Sandbox)
- **Technology**: Falcon Sandbox + Hybrid Analysis platform
- **Features**: Static + dynamic analysis, evasion detection
- **Note**: CrowdStrike acquisition (now part of Falcon ecosystem)

#### Cape Sandbox
- **Type**: Extended Cuckoo framework
- **Features**: Unpacking capabilities, advanced malware analysis
- **Use**: Research-grade malware analysis

### Malware Analysis Integration
- **VirusTotal**: Multi-engine scan submissions
  - Website: https://www.virustotal.com/
- **Hybrid Analysis**: Integrated with Falcon Sandbox
- **URLhaus**: Malicious URL repository
- **YARA Rules**: Signature-based detection
  - Repository: https://github.com/Yara-Rules/rules

### Memory Forensics in Sandbox Analysis
- Cuckoo integrates Volatility for process memory extraction
- Identifies injected code, hidden processes, credential theft
- YARA-based memory scanning

---

## OSINT Frameworks & Tools

### Comprehensive OSINT Frameworks

#### OSINT Framework
- **Creator**: Justin Nordine
- **Website**: https://osintframework.com/
- **Type**: Resource aggregation framework
- **Coverage**: Social media, messaging, metadata, DNS, email, documents
- **Strengths**: Hierarchical organization, extensive resources
- **Best For**: Newcomers to OSINT, structured reconnaissance

#### Recon-ng
- **Repository**: https://github.com/lanmaster53/recon-ng
- **Type**: Web reconnaissance framework
- **Language**: Python
- **Features**:
  - Module-based architecture
  - Database interaction capabilities
  - WHOIS lookup, DNS enumeration
  - SQL injection detection
  - Interactive CLI with command completion
  - Built-in convenience functions
- **Strengths**: Web-focused, extensive modules, reliable database

#### reNgine
- **Repository**: https://github.com/yogeshojha/rengine
- **Type**: Automated reconnaissance framework
- **Features**:
  - Configurable scan engines
  - Multi-target scanning
  - Endpoint filtering (extension, HTTP status, page title)
  - Continuous monitoring
- **Best For**: Web application penetration testing, asset discovery

#### SpiderFoot
- **Creator**: SpiderFoot (@SpiderFoot)
- **Type**: Automated OSINT framework (available since 2005)
- **Versions**: Open-source + HX (commercial)
- **Key Advantage**: Automation at scale, runs independently
- **Features**: Multi-module architecture, data correlation
- **Website**: https://www.spiderfoot.net/

### Reconnaissance Techniques (OWASP 5-Step Process)

1. **Source Identification**: Where is the information located?
2. **Harvesting**: Collection from identified sources
3. **Data Processing**: Extraction and filtering
4. **Analysis**: Correlation and pattern identification
5. **Reporting**: Actionable intelligence generation

### Reconnaissance Methodologies

#### Passive Reconnaissance
- **Detection**: None (archived data only)
- **Tools**: Search engines, WHOIS databases
- **Data Sources**: Historical records, public archives
- **Advantage**: Undetectable
- **Example**: Google Search, Shodan, VirusTotal passive searches

#### Semi-Passive Reconnaissance
- **Detection**: Low
- **Tools**: Web scanning tools
- **Approach**: Information gathering without direct target engagement
- **Example**: DNS enumeration, DNS history lookups

#### Active Reconnaissance
- **Detection**: High (interacts with target systems)
- **Tools**: Port scanners, vulnerability scanners
- **Data**: Real-time, more accurate information
- **Caution**: Can trigger intrusion detection systems
- **Example**: Nmap scans, Metasploit reconnaissance

### OSINT Tool Categories

#### Discovery Tools
- **Nmap**: Network mapping and OS fingerprinting
- **Shodan**: Internet-connected device search
- **Google Advanced Search**: Dorking for exposed information
- **GHunt**: Gmail-based reconnaissance
  - Extract: Name, Google ID, YouTube, phone model, firmware, location

#### Scraping & Extraction Tools
- **ScraperBox**: Web scraping
- **Selenium**: Browser automation for scraping
- **Beautiful Soup**: HTML/XML parsing

#### Aggregation & Correlation Tools
- **Recon-ng**: Information aggregation
- **SpiderFoot**: Automated OSINT aggregation
- **TheHarvester**: Email and subdomain harvesting
  - Website: https://github.com/laramies/theHarvester

### Geolocation & Image Analysis
- **Google Earth**: Satellite imagery analysis
- **Reverse Image Search**: Identify image origins
- **Visual Indicators**: Terrain, architecture, shadows, street signs
- **ExifTool**: Metadata extraction from images
- **Geolocation Verification**: Cross-reference multiple sources

---

## OS Version & Device Details

### Windows Endpoint Enumeration

#### Version Detection Tools
- **Windows Version**: `winver` or `systeminfo` command
- **Windows Details**: Version, build number, architecture (x86/x64)
- **Editions**: Home, Pro, Enterprise, Server variants

#### Critical Windows Details for Endpoint Security
- **System Architecture**: x86 (32-bit) vs. x64 (64-bit)
- **Build Number**: Patch level and security updates
- **Installed Patches**: `wmic qfe list brief` (Windows Management Instrumentation)
- **Services Running**: `sc query state= all`
- **Network Configuration**: `ipconfig /all`, `netstat -ano`
- **Installed Software**: Registry enumeration, WMI queries
- **User Accounts**: `net user`, Active Directory integration
- **Group Policy Application**: `gpresult /h report.html`
- **Windows Defender Status**: Security Center monitoring
- **Firewall Status**: Windows Firewall rules

#### Windows Event Log Monitoring
- **Security Event Log**: Authentication, privilege escalation
- **System Log**: Service failures, driver issues
- **Application Log**: Software errors, events
- **PowerShell Operational Log**: PowerShell command tracking
- **Critical Event IDs**:
  - 4688: Process creation
  - 4689: Process termination
  - 4720: User account created
  - 4732: User added to security group
  - 7045: Service installed

### Linux Endpoint Enumeration

#### Version Detection Tools
- **Kernel Version**: `uname -a`
- **Distribution**: `cat /etc/os-release`, `lsb_release -a`
- **System Info**: `hostnamectl`

#### Critical Linux Details
- **Installed Packages**: `dpkg -l` (Debian), `rpm -qa` (RedHat)
- **Running Services**: `systemctl list-units --type=service`
- **Network Connections**: `netstat -tln`, `ss -tln`
- **Open Files**: `lsof` (list open files)
- **Running Processes**: `ps aux`, `top`
- **User Accounts**: `/etc/passwd`, `/etc/shadow` (with permissions)
- **Cron Jobs**: `crontab -l`, `/etc/cron.*` directories
- **Kernel Modules**: `lsmod` (detect rootkits)
- **Audit Logs**: `auditd` system audit daemon
- **System Logs**: `/var/log/syslog`, `/var/log/auth.log`

#### Linux Audit Framework (auditd)
- Real-time system audit logging
- File integrity monitoring
- Syscall tracking
- Configuration: `/etc/audit/audit.rules`
- Query: `ausearch` and `aureport`

### macOS Endpoint Details

#### Version & Build Information
- **OS Version**: System Preferences > About This Mac
- **Build Number**: `sw_vers`
- **XNU Kernel**: Core macOS kernel

#### macOS Specific Details
- **Installed Software**: `/Applications`, `system_profiler`
- **Processes**: `ps aux`, Activity Monitor
- **Network**: `netstat`, System Preferences
- **Launch Daemons/Agents**: `/Library/LaunchDaemons`, `/Library/LaunchAgents`
- **System Logs**: `/var/log/system.log`, Console app
- **Security Framework**: Gatekeeper, System Integrity Protection (SIP)

### Mobile Endpoint Details (iOS/Android)

#### iOS Details
- **OS Version**: Settings > General > About
- **Device Model**: iPhone, iPad variant
- **Security**: Biometric authentication, encryption
- **MDM Enrollment**: Mobile Device Management profile
- **App Installation Source**: Official App Store, enterprise distribution

#### Android Details
- **OS Version**: Settings > About Phone > Android Version
- **Device Model**: Manufacturer, model number
- **Security Patch**: Monthly security updates
- **Device Administrator Apps**: Settings > Apps > Special App Access
- **Unknown Sources**: Installation from non-Play Store sources
- **Root Status**: Superuser/su binary detection
- **SELinux Enforcement**: Security policy status

### Device Details Enumeration Tools

#### Network Device Enumeration
- **ARP Scanning**: `arp-scan`, `nmap -sn`
- **DHCP Fingerprinting**: Device identification via DHCP options
- **Device Type Identification**: Printer detection, IoT device classification
- **MAC Address Lookup**: Vendor identification (OUI database)

#### Hardware Details
- **CPU Information**: Cores, frequency, architecture
- **Memory**: Total, available, usage patterns
- **Disk Space**: Usage, partitioning, encryption status
- **Network Interfaces**: IP address, MAC address, speed
- **USB Devices**: Connected peripherals, vendor information
- **BIOS/UEFI Version**: Firmware identification

---

## Incident Response & Threat Hunting

### Threat Hunting Frameworks

#### MITRE ATT&CK Threat Hunting
- Use mapped techniques to hunt for compromise indicators
- Telemetry-based hunting using endpoint detection data
- Hypothesis-driven approach: Assume breach, validate suspicion

#### Threat Hunting Techniques
1. **Anomaly Detection**: Baseline deviation analysis
2. **Signature-Based**: Known malware/attack patterns
3. **Behavioral Analysis**: Abnormal process activity, network flows
4. **Hunt Hypothesis**: Theory-driven investigation
5. **Structured Hypotheses**: Clear assumptions, validation methods

### Incident Response Playbooks

#### EDR-Based Threat Hunting
- **CrowdStrike Falcon Threat Hunting**: Automated + manual hunting
- **SentinelOne Storyline™**: Event correlation and context reconstruction
- **Microsoft Defender Threat Hunting**: KQL (Kusto Query Language) queries

#### Key Hunting Artifacts
- **Process Execution Trees**: Identify suspicious process chains
- **Network Indicators**: C2 communication, data exfiltration
- **File Modification**: Malware dropping secondary payloads
- **Registry Changes**: Persistence mechanisms, configuration tampering
- **Service Installation**: Hidden service creation for remote access
- **Scheduled Tasks**: Persistent execution mechanisms

### Incident Response Tools

#### Open-Source IR Tools
- **Volatility**: Memory forensics and analysis
- **Zeek**: Network forensics and reconstruction
- **osquery**: Operating system instrumentation
  - Website: https://osquery.io/
  - SQL-like queries for system state
  - Cross-platform (Windows, Linux, macOS)

#### Commercial IR Solutions
- **CrowdStrike Falcon for Response**: Automated incident response
- **Microsoft Defender Automated Investigation**: AI-driven response
- **SentinelOne Remote Session**: Interactive endpoint access

#### Forensic Analysis Tools
- **FTK Imager**: Evidence acquisition and analysis
- **EnCase**: Commercial forensics platform
- **Autopsy**: Digital forensics framework
  - Website: https://www.sleuthkit.org/autopsy/
  - Open-source, extensible

### Threat Intelligence Integration

#### Threat Intelligence Platforms (TIP)
- **MISP (Malware Information Sharing Platform)**
  - Website: https://www.misp-project.org/
  - Open-source threat intelligence sharing
  - IOC distribution and correlation

- **ThreatQ**: Commercial TIP
- **Anomali ThreatStream**: Threat intelligence aggregation

#### IOC (Indicator of Compromise) Sources
- **File Hashes**: MD5, SHA1, SHA256
- **IPs**: C2 servers, malicious infrastructure
- **Domains**: Malware command-and-control domains
- **URLs**: Phishing, exploit delivery
- **Email Headers**: Phishing campaign tracking

---

## Additional Endpoint Security Resources

### Endpoint Security Best Practices
- **CIS Benchmarks**: Security baselines for all endpoints
  - Website: https://www.cisecurity.org/cis-benchmarks/
- **NIST Cybersecurity Framework**: Endpoint security controls
  - Website: https://www.nist.gov/cyberframework
- **Microsoft Security Baselines**: Windows configuration standards
  - Website: https://github.com/microsoft/SecurityBaseline

### Patch Management & Vulnerability Assessment
- **Windows Update**: Built-in patch management
- **WSUS (Windows Server Update Services)**: Centralized patch deployment
- **Nessus**: Vulnerability assessment and patch compliance
- **OpenVAS**: Open-source vulnerability scanning
- **Qualys**: Cloud-based vulnerability management

### Zero Trust Architecture for Endpoints
- **Continuous Verification**: Every access request authenticated/authorized
- **Device Posture Checking**: Compliance verification before access
- **Microsegmentation**: Limit lateral movement
- **Microsoft Zero Trust Architecture**: https://www.microsoft.com/en-us/security/business/zero-trust

### Compliance & Standards
- **PCI-DSS**: Payment Card Industry standards
- **HIPAA**: Healthcare data protection
- **GDPR**: European data protection
- **SOC 2**: Security and availability controls

---

## Repository Maintenance & Updates

**Last Updated**: December 2025

This repository is designed to be continuously updated as new tools, frameworks, and threat intelligence sources emerge. Key areas for ongoing monitoring:

- MITRE ATT&CK quarterly releases
- New CVE publications and vulnerability databases
- EDR product releases and feature updates
- Open-source tool development and community contributions
- Industry research on endpoint threat detection gaps

---

## Contribution Guidelines

When adding resources to this repository:
- Include official website/repository links
- Specify if tool is open-source, freemium, or commercial
- Add brief description of key features and strengths
- Note platform support (Windows, Linux, macOS, etc.)
- Cross-reference with MITRE ATT&CK techniques where applicable
- Include relevant use cases and integration points

---

## Disclaimer

This repository is for educational and authorized security testing purposes only. Ensure all reconnaissance, scanning, and monitoring activities comply with applicable laws and organizational policies. Unauthorized access to computer systems is illegal.

---

**Total Resources Catalogued**: 150+ tools, frameworks, and intelligence sources

**Coverage Areas**: MITRE ATT&CK, EDR solutions (open-source & commercial), asset discovery, memory forensics, network monitoring, log aggregation, malware analysis, OSINT frameworks, incident response, threat intelligence