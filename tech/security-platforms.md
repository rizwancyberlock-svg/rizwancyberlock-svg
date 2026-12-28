# 🧰 Security Platforms

Short, practical notes on the security platforms I work with: what each one is, how it works, where it fits and what it does for a defender.

**Jump to:** [Google SecOps](#google-secops) · [Microsoft Sentinel](#microsoft-sentinel) · [IBM QRadar](#ibm-qradar) · [IBM Guardium](#ibm-guardium) · [Thales Luna HSM](#thales-luna-hsm) · [ARCON PAM](#arcon-pam) · [CrowdStrike Falcon](#crowdstrike-falcon) · [Illumio](#illumio)

| Platform | Category | The question it answers |
|---|---|---|
| Google SecOps | Cloud SIEM and SOAR | What is happening across all my logs, and what should I do about it? |
| Microsoft Sentinel | Cloud SIEM and SOAR | How do I detect and respond across Microsoft and everything else? |
| IBM QRadar | SIEM | Which events and network flows add up to a real offence? |
| IBM Guardium | Database activity monitoring | Who touched my sensitive data, and should they have? |
| Thales Luna HSM | Hardware security module | Are my most important keys safe, even from administrators? |
| ARCON PAM | Privileged access management | Who used privileged access, when, and what did they do? |
| CrowdStrike Falcon | Endpoint, identity and XDR | Is this machine or account compromised, and can I stop it now? |
| Illumio | Microsegmentation | If one server falls, how far can the attacker go? |

[Back to profile](https://github.com/rizwancyberlock-svg) | [Languages and frameworks](languages-and-frameworks.md)

---

## Google SecOps

**What it is.** Google Security Operations, formerly Chronicle, is a cloud-native platform that combines SIEM, SOAR and threat intelligence. It is built to keep large volumes of security data searchable for a long time.

**Key features**
- Fast search across long, hot retention (12 months as standard)
- Unified Data Model (UDM), one schema for every log source
- YARA-L 2.0 rules for single-event and multi-event detection, plus Google's curated detections
- Built-in case management and playbooks
- Threat intelligence from Google, Mandiant and VirusTotal, with Gemini assistance

**How it works.** Logs arrive through forwarders, the Bindplane agent, cloud feeds or APIs. Parsers turn them into UDM events and entities are enriched with context. The detection engine runs YARA-L rules, alerts are grouped into cases, and playbooks enrich or respond.

| Main component | Role |
|---|---|
| Ingestion and parsers | Collect logs and normalise them to UDM |
| Detection engine | Runs YARA-L and curated rules |
| Search and dashboards | Investigation, hunting and reporting |
| SOAR | Cases, playbooks and integrations |
| Threat intelligence | Enriches events and ranks alerts |

**Use cases.** Enterprise SOC, managed detection for many customers, threat hunting over a year of data, detection-as-code, and SIEM migration.

**Why customers choose it.** Search stays fast as data grows, there is no storage infrastructure to run, and detection, response and intelligence sit in one place.

**How it protects.** It *detects* attack behaviour across sources, helps analysts *investigate* quickly, and *contains* threats through playbooks that act on firewalls, identity and endpoints.

**Know before you start.** Detection quality depends on parser quality. Check UDM field mapping for each source before you trust a rule.

---

## Microsoft Sentinel

**What it is.** Microsoft's cloud-native SIEM and SOAR. It is strongest in Microsoft estates and also takes data from other clouds, network devices and SaaS.

**Key features**
- Large connector catalogue and ready-made solutions in the Content Hub
- KQL for detection, hunting and dashboards
- Analytics rules mapped to MITRE ATT&CK, with user and entity behaviour analytics
- Automation rules and Logic Apps playbooks
- A data lake tier for cheaper long-term retention

**How it works.** Data connectors send logs to a Log Analytics workspace. Analytics rules run KQL queries on a schedule or in near real time. Results become alerts and incidents, and automation rules decide what happens next.

| Main component | Role |
|---|---|
| Data connectors | Bring in Microsoft and third-party logs |
| Workspace and data lake | Store data in tiers by value and cost |
| Analytics rules | Turn queries into alerts and incidents |
| Workbooks and hunting | Visual reports and proactive search |
| Playbooks | Automated enrichment and response |

**Use cases.** Monitoring Microsoft 365, Entra ID and Azure, hybrid SOC operations, identity attack detection, and compliance reporting.

**Why customers choose it.** Quick to switch on for Microsoft customers, native links with Defender XDR, usage-based cost, and skills many teams already have.

**How it protects.** It *detects* identity, email and cloud attacks early, joins them with Defender signals into one incident, and *responds* by disabling accounts, revoking sessions or isolating devices.

**Know before you start.** Sentinel is moving to the Microsoft Defender portal. Microsoft has set 31 March 2027 as the end of support in the Azure portal, so plan the change now. Watch ingestion cost, and send low-value logs to a cheaper tier.

---

## IBM QRadar

**What it is.** A mature SIEM that correlates events and network flows and groups related activity into prioritised *offences*. It is widely used where data must stay on premises.

**Key features**
- Correlation of logs and network flows in one engine
- Offence management, which cuts many alerts down to a few cases
- Support for many log sources through Device Support Modules (DSMs)
- AQL for search, reporting and hunting
- Apps for behaviour analytics and use case management

**How it works.** Event and flow collectors gather and parse data. Processors store it and test it against the Custom Rules Engine. When conditions are met, QRadar raises an offence and keeps adding related activity to it.

| Main component | Role |
|---|---|
| Console | User interface, offences, reports and administration |
| Event Collector and Processor | Parse, store and correlate logs |
| Flow Collector and Processor | Analyse network sessions |
| Data Node | Adds storage and search capacity |
| App Host | Runs extensions away from the console |

**Use cases.** On-premises and regulated SOCs, network and log correlation, insider threat, and audit reporting.

**Why customers choose it.** Control over where data lives, strong flow visibility, predictable licensing by event and flow rate, and a proven correlation model.

**How it protects.** It *detects* multi-stage attacks by linking log and network evidence, *prioritises* them by severity, credibility and relevance, and gives analysts one record to *respond* from.

**Know before you start.** IBM sold its QRadar SaaS assets to Palo Alto Networks in 2024. The on-premises SIEM remains with IBM. Ask for the current roadmap before a long commitment, and size the event rate for peak and not for average.

---

## IBM Guardium

**What it is.** A data security platform best known for database activity monitoring. It records who accessed which data, from where and with which statement, and can alert on or block what should not happen.

**Key features**
- Real-time monitoring of database activity, including privileged users and local access
- Policies that alert, log, mask or block
- Discovery and classification of sensitive data
- Vulnerability assessment for databases
- Audit workflows and compliance reports

**How it works.** An S-TAP agent on the database server copies activity to a collector. For cloud and container databases, an External S-TAP or the Universal Connector does this without a local agent. The collector parses each statement, applies policy and stores the audit record away from the database administrators.

| Main component | Role |
|---|---|
| S-TAP and External S-TAP | Capture database traffic |
| Universal Connector | Takes native audit logs from other sources |
| Collector | Applies policy and stores activity |
| Aggregator | Combines data for long-term reporting |
| Central Manager | Manages policies and appliances |

**Use cases.** Privileged user monitoring, PCI DSS and SOX audit, detecting bulk reads and SQL injection, and tracking sensitive tables.

**Why customers choose it.** An independent record that administrators cannot quietly edit, wide database coverage, and ready evidence for auditors.

**How it protects.** It *prevents* policy violations by blocking sessions, *detects* unusual access such as an application account used from a desktop tool, and gives *proof* after an incident.

**Know before you start.** Coverage is everything. Test local, encrypted and network connections separately, and alert when an agent goes quiet. My [database, HSM and key management testing guide](../penetration-testing/data-platform.md) shows how.

---

## Thales Luna HSM

**What it is.** A tamper-resistant hardware module that creates, stores and uses cryptographic keys. Applications ask it to sign or decrypt, and the key never has to leave the hardware in the clear.

**Key features**
- Keys stay in hardware throughout their life
- FIPS 140-3 Level 3 validation for the Luna 7 family
- Separate partitions, so one appliance can serve many applications safely
- Role separation and M of N quorum for sensitive actions
- Standard interfaces: PKCS#11, Java, Microsoft CNG and OpenSSL
- High-availability groups and backup HSMs

**How it works.** A client on the application server connects to its own partition over a mutually authenticated link. The application sends data to be signed, encrypted or decrypted. The HSM does the work inside its boundary and returns only the result.

| Main component | Role |
|---|---|
| Luna Network or PCIe HSM | Secure key storage and crypto processing |
| Partition | Isolated key space with its own roles |
| Luna client | Connects applications to partitions |
| PED and PED keys | Multi-factor and quorum authentication |
| Backup HSM | Protected copies of keys |

**Use cases.** PKI and certificate authorities, payment and banking systems, code signing, database encryption master keys, TLS keys, and digital signatures.

**Why customers choose it.** Regulations often demand hardware protection, one appliance can serve many teams, and it gives a root of trust that software cannot match.

**How it protects.** It *prevents* key theft even when a server or administrator account is compromised, *enforces* dual control over critical keys, and *records* key use for audit.

**Know before you start.** Most HSM failures are process failures. Document the key ceremony, know who holds each quorum key, and practise recovery before you need it.

---

## ARCON PAM

**What it is.** ARCON Privileged Access Management controls, monitors and records access by administrators, vendors and service accounts to critical systems.

**Key features**
- Encrypted password vault with automatic rotation
- Single sign-on to target systems, so users never see the password
- Live session monitoring, video and command recording
- Just-in-time and rule-based access with approval workflow
- Multi-factor authentication before a privileged session
- Command filtering, SSH key and secrets management

**How it works.** A user signs in to ARCON with MFA and sees only the systems the role allows. If approval is needed, a request goes to the approver. ARCON then opens the session with a vaulted credential, records it, and rotates the password afterwards according to policy.

| Main component | Role |
|---|---|
| Password vault | Stores and rotates privileged credentials |
| Access gateway | Brokers sessions so targets are not reached directly |
| Policy and workflow engine | Decides who gets access, when and for how long |
| Session monitoring and recording | Live view, playback and command logs |
| Reporting and analytics | Audit evidence and unusual behaviour |

**Use cases.** Data centre and managed service administration, third-party vendor access, database administrator control, removal of shared accounts, and audits for banking and regulated sectors.

**Why customers choose it.** Broad PAM coverage in one suite, granular control, and session evidence that satisfies auditors.

**How it protects.** It *prevents* credential theft and misuse by hiding passwords, *limits* damage with least privilege and short access windows, *detects* risky commands in a live session, and leaves a clear trail of who did what.

**Know before you start.** PAM only works if there is no way round it. Block direct RDP, SSH and database access, and send PAM logs to the SIEM.

---

## CrowdStrike Falcon

**What it is.** A cloud-delivered platform for endpoint, identity and cloud workload protection, built on one lightweight sensor.

**Key features**
- Next-generation antivirus that uses machine learning and behaviour, not only signatures
- Endpoint detection and response with full process history
- Identity threat protection for Active Directory and Entra ID
- Threat intelligence, digital risk monitoring and managed hunting
- Remote response: isolate a host, run commands, remove files
- Next-Gen SIEM for wider log data

**How it works.** The sensor blocks known and suspicious behaviour locally and streams activity to the cloud. There it is linked with activity and intelligence from across the platform. Analysts see the attack as a process tree and can act from the same console.

| Main component | Role |
|---|---|
| Falcon sensor | Prevention and telemetry on the host |
| Threat Graph | Cloud analytics that connects events |
| Falcon Prevent and Insight | Antivirus, detection and response |
| Identity Protection | Finds and blocks identity attacks |
| Counter Adversary services | Intelligence, Recon and hunting |

**Use cases.** Ransomware defence, replacing old antivirus, incident response, lateral movement detection, and monitoring for leaked credentials and brand abuse.

**Why customers choose it.** One agent for many functions, fast rollout, strong visibility, and expert hunting for teams without 24x7 depth.

**How it protects.** It *prevents* malware and exploit behaviour, *detects* hands-on attackers, and *contains* them in minutes by isolating the host or challenging the identity.

**Know before you start.** Check policy mode and sensor coverage, since a host in detect-only mode is not protected. Use staged update rings for critical systems, and connect detections to the SIEM.

---

## Illumio

**What it is.** A microsegmentation platform. It shows how workloads talk to each other and allows only the connections the business needs, so a breach in one place does not spread to the rest.

**Key features**
- Live map of traffic between applications, servers, cloud workloads and endpoints
- Policy written with labels such as role, application, environment and location, and not with IP addresses
- Staged enforcement: idle, visibility only, selective and full
- Enforcement through the firewall already built into the operating system
- Fast quarantine and enforcement boundaries for risky ports

**How it works.** A lightweight agent called the VEN reports traffic to the Policy Compute Engine (PCE). The PCE draws the map, turns label-based policy into firewall rules for each workload and sends them back to the VEN. When a workload moves or changes address, its policy moves with the label.

| Main component | Role |
|---|---|
| Policy Compute Engine (PCE) | Central brain for map, policy and rule calculation |
| Virtual Enforcement Node (VEN) | Agent that reports traffic and programs the host firewall |
| Labels | Describe each workload in business terms |
| Traffic map | Shows application dependencies and potentially blocked flows |
| Rulesets and boundaries | Define what is allowed and what is always denied |

**Use cases.** Ransomware containment, ring-fencing critical applications such as SAP, separating production from development, reducing PCI DSS scope, controlling RDP and SMB, and moving to Zero Trust.

**Why customers choose it.** No network redesign or new hardware in the traffic path, one policy across data centre and cloud, and the ability to test a rule against real traffic before enforcing it.

**How it protects.** It *prevents* lateral movement by closing unneeded paths, *limits* the blast radius when something is compromised, *reveals* connections nobody knew about, and helps *contain* an incident by isolating a workload quickly.

**Know before you start.** Labels decide success, so clean up the asset data first. Stay in visibility mode long enough to capture month-end and backup traffic, then enforce one application at a time.

---

## How they fit together

A typical privileged account attack shows why no single tool is enough.

| Stage | What the attacker does | Who sees or stops it |
|---|---|---|
| Entry | Runs malware on a laptop | CrowdStrike Falcon |
| Movement | Scans and connects to other servers | Illumio |
| Privilege | Tries to use an administrator account | ARCON PAM |
| Data access | Reads a customer table in bulk | IBM Guardium |
| Key access | Tries to obtain the encryption key | Thales Luna HSM |
| Whole picture | Moves from one stage to the next | Google SecOps, Sentinel or QRadar |

---

**References:** [Google SecOps](https://docs.cloud.google.com/chronicle/docs/secops/secops-architecture) · [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/sentinel-overview) · [IBM QRadar](https://www.ibm.com/docs/SS42VS_7.4/com.ibm.qradar.doc/c_qradar_deployment_guide_arch.html) · [IBM Guardium](https://www.ibm.com/docs/en/SSMPHH_12.x/com.ibm.guardium.doc.stap/proxy/proxy_overview.html) · [Thales Luna HSM](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/Product_Overview/the_luna_hsm.htm) · [ARCON PAM](https://arconnet.com/products/privileged-access-management) · [CrowdStrike Falcon](https://www.crowdstrike.com/en-us/falcon-platform/) · [Illumio](https://product-docs-repo.illumio.com/Tech-Docs/Core/24.2/Getting%20Started/out/en/introducing-illumio-core/illumio-core-overview.html)

Product names belong to their owners. These are my own notes, not vendor material. Check the vendor's site for current features and licensing.

Author: **Rizwan Ahmed** | [Back to profile](https://github.com/rizwancyberlock-svg)
