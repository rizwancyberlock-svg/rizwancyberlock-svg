# 🌐 Network and Infrastructure Penetration Testing Guide

**91 test cases in 11 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Network-Infrastructure-Penetration-Testing-Guide.pdf) | [Download Word](downloads/Network-Infrastructure-Penetration-Testing-Guide.docx?raw=true) | Previous: [Mobile](mobile.md) | [All guides](README.md) | Next: [Active Directory and Entra ID](active-directory.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. External perimeter](#part-a-external-perimeter)
    - [EXT. Perimeter discovery](#ext-perimeter-discovery)
    - [EDG. Edge services and remote access](#edg-edge-services-and-remote-access)
  - [Part B. Internal network](#part-b-internal-network)
    - [INT. Internal discovery](#int-internal-discovery)
    - [VUL. Vulnerability validation](#vul-vulnerability-validation)
    - [L2. Layer 2 and name resolution](#l2-layer-2-and-name-resolution)
  - [Part C. Segmentation and control](#part-c-segmentation-and-control)
    - [SEG. Segmentation](#seg-segmentation)
    - [EGS. Egress and data movement](#egs-egress-and-data-movement)
    - [WLS. Wireless](#wls-wireless)
  - [Part D. Infrastructure and operations](#part-d-infrastructure-and-operations)
    - [DEV. Network device hardening](#dev-network-device-hardening)
    - [VIR. Virtualisation, storage and backup](#vir-virtualisation-storage-and-backup)
    - [DET. Detection and response check](#det-detection-and-response-check)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

A network test should answer three questions. What can a stranger reach? What can one compromised laptop reach? And would anyone notice? The guide is arranged around those questions and gives segmentation, egress and backup isolation as much room as vulnerability scanning, because they decide how far an incident spreads.

It holds **91 test cases in 11 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `NET-EXT-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| EXT | Perimeter discovery | 8 |
| EDG | Edge services and remote access | 11 |
| INT | Internal discovery | 8 |
| VUL | Vulnerability validation | 9 |
| L2 | Layer 2 and name resolution | 9 |
| SEG | Segmentation | 8 |
| EGS | Egress and data movement | 7 |
| WLS | Wireless | 8 |
| DEV | Network device hardening | 9 |
| VIR | Virtualisation, storage and backup | 8 |
| DET | Detection and response check | 6 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- Signed address ranges with proof of ownership, for IPv4 and IPv6
- A network port or virtual machine in each source zone, and a standard user account
- Read-only access to firewall rules, switch configuration and wireless settings
- A contact from network operations who is on call during active tests

### Scoping questions worth asking

| Area | Question |
|---|---|
| Zones | Which zones exist, and what is each one meant to be able to reach? |
| Fragile systems | Which devices cannot be scanned safely, such as industrial, medical or old equipment? |
| Rates | What scan rate and hours are acceptable? |
| Remote access | Which routes exist for staff, vendors and emergencies? |
| Recovery | Where are backups kept, and who can delete them? |

### Rules that keep the test safe

- Exclude fragile devices by address, and confirm the exclusion before the first scan.
- Do not run layer 2 or wireless tests without network operations present.
- Review configuration instead of testing live where a failure would stop the business.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** EDG, SEG, VIR and VUL come first. They cover the usual route from edge device to full encryption of the estate.

| Purpose | Tools |
|---|---|
| Discovery | Nmap, Masscan, Shodan, Censys |
| Vulnerability validation | Nessus, Qualys, OpenVAS |
| Traffic and protocols | Wireshark, Responder in analyse mode, NetExec |
| Configuration review | Nipper, Batfish, CIS-CAT |
| Wireless | Kismet, Aircrack-ng suite |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. External perimeter

#### EXT. Perimeter discovery

*PTES intelligence gathering, NIST SP 800-115 | CWE-200, CWE-1059*

Confirm ownership of every address before scanning. Shared cloud ranges and recycled addresses can belong to somebody else by the time you test them.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-EXT-01 | Medium | Address inventory | Compare the client's list with registry, BGP, DNS and certificate data. | Owned assets are missing from the list. | ☐ |
| NET-EXT-02 | High | Full TCP scan | Scan all TCP ports at an agreed rate from outside, then repeat from a second source. | Unexpected services answer. | ☐ |
| NET-EXT-03 | Medium | UDP services | Scan common UDP ports, including DNS, NTP, SNMP, IKE and TFTP. | An unneeded service answers. | ☐ |
| NET-EXT-04 | Medium | Service identification | Identify product and version, and confirm by hand where a banner is unclear. | Unsupported or vulnerable software is exposed. | ☐ |
| NET-EXT-05 | High | IPv6 exposure | Repeat discovery over IPv6. | Services filtered on IPv4 are open on IPv6. | ☐ |
| NET-EXT-06 | Medium | Cloud and hosted assets | Resolve all names and check assets outside the main ranges. | An unmanaged system carries the client's name. | ☐ |
| NET-EXT-07 | High | Origin exposure | Look for origin servers behind the CDN or DDoS service. | The origin can be reached directly. | ☐ |
| NET-EXT-08 | Medium | Third-party connections | List partner links, supplier VPNs and remote support tools. | A connection exists that nobody owns. | ☐ |

**How to fix it**

- Reconcile external assets continuously, remove what has no owner, and apply the same filter rules to IPv4 and IPv6.

**What the SOC should see**

Confirm that the scan itself was seen. Record the time from first packet to first alert.

#### EDG. Edge services and remote access

*ATT&CK T1190, T1133 | CWE-306, CWE-1392, CWE-1104*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-EDG-01 | Critical | Edge device patch level | Compare firmware on VPN gateways, firewalls and load balancers with current advisories. | A device has a known exploited flaw. | ☐ |
| NET-EDG-02 | High | Management interfaces | Check for web, SSH, SNMP and API management reachable from outside. | Any management plane is public. | ☐ |
| NET-EDG-03 | High | Remote desktop and shell | Check RDP, SSH, VNC and WinRM exposure. | Direct access is possible without a gateway. | ☐ |
| NET-EDG-04 | High | VPN authentication | Check MFA on every profile, including legacy, contractor and emergency profiles. | One profile works with a password alone. | ☐ |
| NET-EDG-05 | Medium | VPN configuration | Review IKE modes, ciphers, split tunnelling and portal version disclosure. | Weak modes or settings are accepted. | ☐ |
| NET-EDG-06 | High | VPN reach | Connect as an ordinary user and map what is reachable. | The user can reach servers and management networks directly. | ☐ |
| NET-EDG-07 | Medium | Password spray resistance | Test one agreed password across supplied accounts, below the lockout threshold. | No detection or throttle applies. | ☐ |
| NET-EDG-08 | Medium | Mail exposure | Check open relay, STARTTLS and legacy authentication on mail gateways. | Relay or legacy login is possible. | ☐ |
| NET-EDG-09 | Medium | Email spoofing | Check SPF, DKIM and DMARC for every domain, including parked ones. | Mail that fails checks is still delivered. | ☐ |
| NET-EDG-10 | Medium | DNS servers | Test zone transfer, open recursion and version disclosure. | Zone data is returned or recursion is open. | ☐ |
| NET-EDG-11 | High | File transfer services | Review FTP, SFTP and managed file transfer for version, anonymous login and exposed data. | Vulnerable or anonymous transfer is available. | ☐ |

**How to fix it**

- Put management on a private network, require phishing-resistant MFA for all remote access, and patch edge devices on an emergency schedule.

**What the SOC should see**

Logins to edge devices from new networks, configuration exports, new local accounts and outbound connections started by the device itself.

### Part B. Internal network

#### INT. Internal discovery

*ATT&CK T1046, T1018 | CWE-200*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-INT-01 | Medium | Host discovery | From a standard user segment, find live hosts with ARP, ICMP and TCP probes. | More of the network is visible than the role needs. | ☐ |
| NET-INT-02 | Medium | Service map | Scan agreed ranges and group hosts by function and owner. | Critical systems sit in user segments. | ☐ |
| NET-INT-03 | High | Unsupported systems | List hosts running operating systems out of support. | They exist without isolation or a dated plan. | ☐ |
| NET-INT-04 | Medium | Open shares | List SMB and NFS shares readable by the test account. | Sensitive files are readable by everyone. | ☐ |
| NET-INT-05 | High | Secrets in shares | Search readable shares for passwords, keys, scripts and configuration within agreed limits. | Working credentials are found. | ☐ |
| NET-INT-06 | Medium | Printers and embedded devices | Review printers, cameras, phones and building systems. | Default credentials or stored directory accounts are present. | ☐ |
| NET-INT-07 | Medium | Internal web consoles | Find administrative web interfaces and check default credentials within the attempt limit. | A console is open or uses defaults. | ☐ |
| NET-INT-08 | Medium | Discovery detection | Keep a record of scan times and ask the SOC what was seen. | Internal scanning raised no alert. | ☐ |

**How to fix it**

- Limit east-west visibility, isolate old systems, and scan shares for secrets on a schedule.

**What the SOC should see**

One host contacting many others on the same port, and share enumeration from a workstation.

#### VUL. Vulnerability validation

*NIST SP 800-115, CISA KEV | CWE-1104, CWE-693*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-VUL-01 | High | Authenticated scan | Scan a sample of each server and workstation build with credentials. | Missing patches include known exploited flaws. | ☐ |
| NET-VUL-02 | High | Manual confirmation | Confirm priority findings by version, configuration or a safe check. Use an exploit only with approval and a rollback plan. | The flaw is real and reachable. | ☐ |
| NET-VUL-03 | Medium | Coverage | Compare scanned hosts with the asset inventory. | A group of hosts is never scanned. | ☐ |
| NET-VUL-04 | Medium | Scanner account | Review the rights and storage of the scan credential. | The scanner holds domain-wide administrator rights. | ☐ |
| NET-VUL-05 | High | Service configuration | Check database, remoting, message queue and backup services for anonymous access. | A service allows access without credentials. | ☐ |
| NET-VUL-06 | Medium | Local privilege | On a sample host, review service permissions, scheduled tasks and stored credentials. | A standard user can gain administrator rights. | ☐ |
| NET-VUL-07 | High | Local administrator reuse | Check whether local administrator passwords are unique. | One password works across many hosts. | ☐ |
| NET-VUL-08 | Medium | Endpoint protection | Confirm agent coverage, policy mode and tamper protection. | Hosts are unprotected or in report-only mode. | ☐ |
| NET-VUL-09 | Medium | Exceptions | Review accepted risks and their expiry dates. | Exceptions are permanent or have no owner. | ☐ |

**How to fix it**

- Rank by exposure and known exploitation before raw score, and use unique managed local administrator passwords.

**What the SOC should see**

Exploit signatures matched with the vulnerable asset list, and local administrator logins across several hosts.

#### L2. Layer 2 and name resolution

*ATT&CK T1557, T1040 | CWE-300, CWE-290*

These tests can interrupt users. Run them in an agreed segment and window, with a second person watching service health.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-L2-01 | High | Name resolution fallback | Listen passively for LLMNR, NBT-NS and mDNS queries. | Clients ask the local network for names. | ☐ |
| NET-L2-02 | High | SMB signing | Check whether signing is required on servers and workstations. | Signing is optional. | ☐ |
| NET-L2-03 | High | LDAP signing and channel binding | Check domain controller settings. | Unsigned binds are accepted. | ☐ |
| NET-L2-04 | Medium | ARP protection | Check dynamic ARP inspection by configuration review, or by a brief test between two of your own hosts. | Traffic between hosts can be redirected. | ☐ |
| NET-L2-05 | Medium | DHCP protection | Check DHCP snooping by configuration review. | A rogue server would be believed. | ☐ |
| NET-L2-06 | Medium | IPv6 router advertisements | Check whether router advertisement guard is on. | A host can announce itself as a router. | ☐ |
| NET-L2-07 | Medium | Switch port security | Review trunk negotiation, unused ports and native VLAN. | A user port can become a trunk. | ☐ |
| NET-L2-08 | Medium | Spanning tree | Review BPDU guard and root guard. | A user device can influence topology. | ☐ |
| NET-L2-09 | High | Network access control | Connect an unknown device and one that copies a printer's MAC address. | The device gets normal access. | ☐ |

**How to fix it**

- Disable legacy name resolution, require SMB and LDAP signing, and enable port-level protections on access switches.

**What the SOC should see**

Answers to name queries from hosts that are not servers, new DHCP servers and MAC address changes on a port.

### Part C. Segmentation and control

#### SEG. Segmentation

*PCI DSS Requirement 11.4.5, ATT&CK T1021 | CWE-923, CWE-284*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-SEG-01 | Critical | Reach to protected zones | From each source zone, test all ports to each protected zone. | A path exists that policy does not allow. | ☐ |
| NET-SEG-02 | High | Management networks | Test access to hypervisor, storage, backup and out-of-band management from user segments. | Any of them can be reached. | ☐ |
| NET-SEG-03 | High | Indirect paths | Look for dual-homed hosts, jump servers and shared services that link zones. | A shared host bridges two zones. | ☐ |
| NET-SEG-04 | Medium | Rule review | Review firewall rules for any-any, unused, expired and shadowed entries. | Broad or ownerless rules exist. | ☐ |
| NET-SEG-05 | Medium | Rule intent | Pick sample rules and trace each to a request and an owner. | Nobody can explain a rule. | ☐ |
| NET-SEG-06 | High | Development to production | Test connections from development and test to production. | Direct access is allowed. | ☐ |
| NET-SEG-07 | High | Backup isolation | Check whether backup servers and copies can be reached or deleted from the domain. | An attacker with domain rights could destroy backups. | ☐ |
| NET-SEG-08 | Medium | Micro-segmentation policy | Where used, check enforcement mode and coverage by workload. | Workloads are in monitor mode or have no label. | ☐ |

**How to fix it**

- Deny by default between zones, give every rule an owner and expiry date, and retest after each significant change.

**What the SOC should see**

Denied flows towards sensitive zones from user segments, and any new allowed flow between zones.

#### EGS. Egress and data movement

*ATT&CK T1041, T1048, T1071 | CWE-923*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-EGS-01 | High | Outbound ports | From user and server segments, connect to your own host on common and uncommon ports. | Servers can reach the internet freely. | ☐ |
| NET-EGS-02 | High | DNS | Send harmless long and frequent queries to a domain you control. | They resolve and nobody notices. | ☐ |
| NET-EGS-03 | Medium | Encrypted DNS | Try DNS over HTTPS and TLS to public resolvers. | Clients bypass the corporate resolver. | ☐ |
| NET-EGS-04 | Medium | Proxy bypass | Try direct connections, alternate proxies and raw IP addresses. | Traffic leaves without inspection. | ☐ |
| NET-EGS-05 | Medium | Data transfer | Send an agreed volume of marked dummy data to your host. | No alert or block follows. | ☐ |
| NET-EGS-06 | Medium | Tunnelling and remote tools | Check whether approved test tools for remote access can connect out. | Unapproved remote access works. | ☐ |
| NET-EGS-07 | Medium | Outbound SMB | Attempt SMB to your own external host. | The connection leaves the network. | ☐ |

**How to fix it**

- Allow servers to reach only named destinations, force DNS through controlled resolvers, and block SMB outbound.

**What the SOC should see**

New destinations from servers, DNS volume and entropy by host, and large uploads outside working hours.

#### WLS. Wireless

*NIST SP 800-153 | CWE-326, CWE-1390*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-WLS-01 | Medium | Network inventory | Survey all networks in the building and compare with the approved list. | A rogue or forgotten access point is connected. | ☐ |
| NET-WLS-02 | High | Security mode | Record the authentication and encryption of each network. | Open, WEP, WPA or shared-key networks reach internal systems. | ☐ |
| NET-WLS-03 | High | Enterprise authentication | Check that clients validate the server certificate. | Clients would send credentials to an impostor. | ☐ |
| NET-WLS-04 | Medium | Pre-shared key strength | Review key length, age and who knows it. | The key is weak, old or widely shared. | ☐ |
| NET-WLS-05 | High | Guest isolation | From guest, test reach to internal networks and to other guests. | Internal systems or other clients are reachable. | ☐ |
| NET-WLS-06 | Medium | Management frame protection | Check whether it is enabled. | Clients can be disconnected by forged frames. | ☐ |
| NET-WLS-07 | Medium | Signal reach | Measure coverage outside the premises. | Internal networks are usable from public space. | ☐ |
| NET-WLS-08 | Medium | Bluetooth and other radio | List devices used for access control or operations. | Pairing or access lacks authentication. | ☐ |

**How to fix it**

- Use WPA3 or WPA2 Enterprise with certificate-based authentication, and keep guests fully isolated.

**What the SOC should see**

New access points on the wired network, repeated deauthentication and logins from unexpected locations.

### Part D. Infrastructure and operations

#### DEV. Network device hardening

*CIS Benchmarks | CWE-1188, CWE-522, CWE-319*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-DEV-01 | High | Firmware | Compare versions with vendor support and advisories. | Devices are unsupported or carry a known exploited flaw. | ☐ |
| NET-DEV-02 | High | Administrator access | Check central authentication, MFA, roles and local fallback accounts. | Shared or local accounts are used daily. | ☐ |
| NET-DEV-03 | High | Management protocols | Check for Telnet, HTTP, SNMP v1 and v2c, and TFTP. | Cleartext management is enabled. | ☐ |
| NET-DEV-04 | High | SNMP communities | Check for default and write-capable communities. | Configuration can be read or changed. | ☐ |
| NET-DEV-05 | Medium | Configuration backup | Review where configurations are stored and who can read them. | Files with secrets are widely readable. | ☐ |
| NET-DEV-06 | Medium | Password storage in configuration | Check hash types in configuration files. | Reversible or weak hashes are present. | ☐ |
| NET-DEV-07 | Medium | Routing protocols | Check authentication on OSPF, BGP and first-hop redundancy. | Peers are accepted without authentication. | ☐ |
| NET-DEV-08 | Medium | Time and logging | Check NTP source and log forwarding. | Clocks drift or logs stay on the device. | ☐ |
| NET-DEV-09 | Medium | Baseline comparison | Compare a sample with the approved baseline. | Drift is present and unexplained. | ☐ |

**How to fix it**

- Manage devices out of band through a jump host with MFA, use SNMPv3, and check drift automatically.

**What the SOC should see**

Configuration changes outside a window, logins with local accounts and logging that goes quiet.

#### VIR. Virtualisation, storage and backup

*ATT&CK T1486, T1490 | CWE-284, CWE-306*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-VIR-01 | Critical | Hypervisor patch level | Check versions against current advisories. | A known exploited flaw is present. | ☐ |
| NET-VIR-02 | Critical | Management reach | Test access to the management server and hosts from user and server segments. | Any non-administrative segment can connect. | ☐ |
| NET-VIR-03 | High | Directory dependence | Check whether hypervisor and backup consoles depend on ordinary domain groups. | Domain compromise gives control of every virtual machine. | ☐ |
| NET-VIR-04 | High | Remote management controllers | Check iLO, iDRAC and IPMI exposure, firmware and passwords. | Controllers are reachable or use defaults. | ☐ |
| NET-VIR-05 | High | Storage access | Review NFS exports, iSCSI authentication and storage consoles. | Virtual disks can be read without authentication. | ☐ |
| NET-VIR-06 | High | Backup access | Review who can restore, export and delete backups. | One account can read or destroy all copies. | ☐ |
| NET-VIR-07 | High | Immutability | Confirm that an offline or immutable copy exists. | Every copy can be deleted from the network. | ☐ |
| NET-VIR-08 | Medium | Restore test | Ask for evidence of the last full restore. | No recent test exists. | ☐ |

**How to fix it**

- Isolate management, use separate identities with MFA for hypervisor and backup, and keep an immutable copy with a tested restore.

**What the SOC should see**

Mass snapshot or virtual machine deletion, backup job deletion, shell enabled on hosts and logins from outside the management network.

#### DET. Detection and response check

*ATT&CK Enterprise | CWE-778*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| NET-DET-01 | Medium | Timeline comparison | Give the SOC your timeline after testing and match it with alerts. | High-severity activity was missed. | ☐ |
| NET-DET-02 | Medium | Log coverage | Check firewall, DNS, proxy, VPN, DHCP and switch logs in the SIEM. | A source is missing or delayed. | ☐ |
| NET-DET-03 | Medium | Alert quality | Review the alerts raised for clarity, severity and next step. | An analyst could not act on them. | ☐ |
| NET-DET-04 | Medium | Response time | Record time to detect, triage and contain for one agreed scenario. | Times exceed the agreed target. | ☐ |
| NET-DET-05 | Medium | Decoys | Ask whether decoy accounts, shares or hosts exist, and touch one. | No alert follows. | ☐ |
| NET-DET-06 | Medium | Isolation ability | Ask the SOC to isolate an agreed test host. | Isolation is slow or impossible. | ☐ |

**How to fix it**

- Turn each missed step into a detection with an owner and a retest date.

**What the SOC should see**

This chapter is the SOC's scorecard. Agree the scenarios with them and share results as a joint exercise.

## 5. Rating and reporting

Score with CVSS where it fits, then adjust for context and say why.

| Rating | Meaning | Suggested target to fix |
|---|---|---|
| Critical | Direct loss of money, mass data exposure or full takeover with little effort | Immediate mitigation, fix within 7 days |
| High | Serious impact on some users, systems or data | 30 days |
| Medium | Limited impact, or useful mainly as part of a chain | 90 days |
| Low | Minor exposure or a missing defensive layer | Next planned release |

Use the client's own targets where they exist.

### Worked example

| Field | Content |
|---|---|
| Title | User network can reach the hypervisor management console |
| Reference | NET-VIR-02, NET-SEG-02, ATT&CK T1021 |
| Severity | Critical. Control of the console means control of every server |
| Description | A rule added during a migration allows all user subnets to reach the management address on port 443. |
| Recommendation | Remove the rule, move management to an isolated network behind a jump host with MFA, and add an expiry date to temporary rules. |
| Detection | The connection was logged but raised no alert. Suggested rule: any connection from user subnets to management addresses. |

The example is fictional and shows the level of detail to aim for.

## 6. Closure checklist

- [ ] Every test case is marked Pass, Fail or Not applicable, with a reason for the last
- [ ] Critical and high findings were confirmed by a second tester
- [ ] Test accounts, data, credentials and resources have been removed
- [ ] The SOC received the test timeline and source addresses
- [ ] Missed detections have an owner and a target date
- [ ] Fixes were retested, including obvious variations
- [ ] Residual risk was accepted in writing by someone with the authority to do so
- [ ] Evidence was deleted or archived as agreed

## 7. References

- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final)
- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [Mobile](mobile.md) | [All guides](README.md) | Next: [Active Directory and Entra ID](active-directory.md)
