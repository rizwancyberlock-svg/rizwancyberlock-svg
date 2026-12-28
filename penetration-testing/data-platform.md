# 🗄️ Database, HSM and Key Management Security Testing Guide

**117 test cases in 12 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Database-HSM-Key-Management-Testing-Guide.pdf) | [Download Word](downloads/Database-HSM-Key-Management-Testing-Guide.docx?raw=true) | Previous: [AI and LLM](ai-llm.md) | [All guides](README.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. Database security](#part-a-database-security)
    - [DSC. Database discovery and exposure](#dsc-database-discovery-and-exposure)
    - [DAU. Database authentication](#dau-database-authentication)
    - [DPR. Database privilege and configuration](#dpr-database-privilege-and-configuration)
    - [DBK. Backup, export and recovery](#dbk-backup-export-and-recovery)
  - [Part B. Database activity monitoring](#part-b-database-activity-monitoring)
    - [DCV. Monitoring coverage](#dcv-monitoring-coverage)
    - [DAG. Agents, collectors and platform health](#dag-agents-collectors-and-platform-health)
    - [DPO. Policy and detection quality](#dpo-policy-and-detection-quality)
  - [Part C. Encryption and key management](#part-c-encryption-and-key-management)
    - [ENC. Encryption design](#enc-encryption-design)
    - [HSM. Hardware security modules](#hsm-hardware-security-modules)
    - [KMS. Key management platforms](#kms-key-management-platforms)
    - [CER. Key ceremony and governance](#cer-key-ceremony-and-governance)
    - [DRP. Combined detection and response](#drp-combined-detection-and-response)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

Attackers want data, and defenders often test everything around it except the place where it lives. This guide covers the database, the tool that watches it, and the keys that protect it, as one system. Its central idea is simple: do not trust a green dashboard. Run a marked query or a marked key operation and prove that somebody could see it.

It holds **117 test cases in 12 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `DAT-DSC-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| DSC | Database discovery and exposure | 8 |
| DAU | Database authentication | 9 |
| DPR | Database privilege and configuration | 11 |
| DBK | Backup, export and recovery | 7 |
| DCV | Monitoring coverage | 11 |
| DAG | Agents, collectors and platform health | 11 |
| DPO | Policy and detection quality | 11 |
| ENC | Encryption design | 9 |
| HSM | Hardware security modules | 14 |
| KMS | Key management platforms | 13 |
| CER | Key ceremony and governance | 7 |
| DRP | Combined detection and response | 6 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- A read-only database account, and a test database with the monitoring agent installed
- Read-only access to the monitoring, HSM and key management consoles
- A test partition on the HSM and a test domain on the key manager
- The key ceremony records and custodian list, reviewed on site where policy requires
- Database, key management and SOC contacts available together for the coverage tests

### Scoping questions worth asking

| Area | Question |
|---|---|
| Data | Which databases hold regulated data, and who owns each one? |
| Monitoring | Which routes to the database are monitored, and which are known gaps? |
| Encryption | Which attacker is each encryption control meant to stop? |
| Custody | Who can meet the HSM quorum, and when was recovery last practised? |
| Impact | Which applications stop if a key or key server is unavailable? |

### Rules that keep the test safe

- Never guess credentials on an HSM. Failed logins can lock or erase it.
- Never delete, deactivate or rotate a production key as a test.
- Do not export real records. Use counts, masked samples and dummy data.
- Test agent failure and blocking only on a test database or in an agreed window.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** DCV, HSM, KMS and DPR come first. A gap in monitoring coverage or key custody weakens every other control.

| Purpose | Tools |
|---|---|
| Database review | CIS-CAT, DBSAT for Oracle, SQL Vulnerability Assessment, vendor clients |
| Discovery | Nmap, cloud data discovery services |
| Monitoring consoles | The deployed product, such as IBM Guardium, Trellix, DataSunrise or Oracle Data Safe |
| HSM and keys | Vendor client tools such as LunaCM, and the key manager console and API |
| Transport | testssl.sh, OpenSSL |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. Database security

#### DSC. Database discovery and exposure

*CIS Benchmarks, ATT&CK T1046 | CWE-200, CWE-668*

Treat production databases with particular care. Use read-only accounts, agree every query that touches real tables, and never export real records as evidence. A row count and masked column names are enough.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DSC-01 | High | Database inventory | Scan agreed ranges for common and moved database ports, then compare with the asset list. | Unknown databases are running. | ☐ |
| DAT-DSC-02 | Critical | Internet exposure | Check public addresses and cloud endpoints. | A database accepts connections from the internet. | ☐ |
| DAT-DSC-03 | High | Network reach | Test connections from user, server and administrator segments. | User networks can connect directly. | ☐ |
| DAT-DSC-04 | Medium | Version and support | Record version and patch level. | The version is unsupported or has known exploited flaws. | ☐ |
| DAT-DSC-05 | High | Non-production copies | List development, test and reporting copies. | They hold real data with weaker controls. | ☐ |
| DAT-DSC-06 | Medium | Embedded and shadow databases | Look for desktop, departmental and application-bundled databases. | Sensitive data sits outside central control. | ☐ |
| DAT-DSC-07 | High | Sensitive data map | Run or review discovery and classification. | Sensitive columns are not known to the team that monitors them. | ☐ |
| DAT-DSC-08 | Medium | Listener and browser services | Check what discovery services reveal without login. | Instance names and versions are disclosed. | ☐ |

**How to fix it**

- Allow connections only from application and administration hosts, and mask or synthesise data in every copy.

**What the SOC should see**

Connections to a database from a host that has never connected before, and new listeners on database ports.

#### DAU. Database authentication

*CIS Benchmarks, ATT&CK T1078 | CWE-287, CWE-521, CWE-1392*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DAU-01 | Critical | Default and blank passwords | Check vendor and sample accounts within the attempt limit. | Any default works. | ☐ |
| DAT-DAU-02 | High | Shared accounts | Review who uses each privileged and application account. | Actions cannot be tied to a person. | ☐ |
| DAT-DAU-03 | High | Password policy | Review policy on local database accounts. | Local accounts have no length, lockout or expiry rule. | ☐ |
| DAT-DAU-04 | High | Central identity | Check whether administrators use directory login with MFA through a controlled route. | Direct local login is normal. | ☐ |
| DAT-DAU-05 | High | Application credentials | Trace where connection strings are stored and how they rotate. | Passwords are in clear in code or configuration. | ☐ |
| DAT-DAU-06 | Medium | Dormant accounts | List accounts with no login for 90 days. | They are still enabled. | ☐ |
| DAT-DAU-07 | Medium | Host-based trust | Review trust rules, remote login settings and client address rules. | A host is trusted without a password. | ☐ |
| DAT-DAU-08 | High | Encrypted connections | Connect without TLS and with an invalid certificate. | The server accepts cleartext, or clients ignore bad certificates. | ☐ |
| DAT-DAU-09 | Medium | Failed login handling | Send failures to a test account up to the cap. | No lockout or alert follows. | ☐ |

**How to fix it**

- Use named accounts through a privileged access route, vault and rotate application passwords, and enforce TLS.

**What the SOC should see**

Failed logins across accounts, interactive login with an application account and logins that bypass the access gateway.

#### DPR. Database privilege and configuration

*CIS Benchmarks, ATT&CK T1505.001 | CWE-250, CWE-269, CWE-1188*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DPR-01 | High | DBA role membership | List direct and inherited administrators. | Applications, developers or leavers are included. | ☐ |
| DAT-DPR-02 | High | Application account rights | Compare granted rights with what the application uses. | It owns the schema or can change structure. | ☐ |
| DAT-DPR-03 | High | Public grants | Review rights given to everyone. | Any user can read sensitive tables or run powerful packages. | ☐ |
| DAT-DPR-04 | Critical | Operating system access | Check features that run system commands, read files or load libraries. | They are enabled without need. | ☐ |
| DAT-DPR-05 | High | Database links and linked servers | Map links and the accounts they use. | A low-trust database leads to a high-trust one. | ☐ |
| DAT-DPR-06 | High | Definer-rights code | Review procedures that run with their owner's rights for dynamic SQL. | A low-privilege user can gain more rights. | ☐ |
| DAT-DPR-07 | Medium | Service account | Check the operating system account that runs the database. | It is an administrator. | ☐ |
| DAT-DPR-08 | Medium | Row and column controls | Read restricted rows and columns with a test user, by table, view and export. | One route bypasses the rule. | ☐ |
| DAT-DPR-09 | Medium | Data masking | Try to infer masked values through filters and joins. | Original values can be worked out. | ☐ |
| DAT-DPR-10 | Medium | Sample schemas and unused features | List them. | They remain installed. | ☐ |
| DAT-DPR-11 | Medium | Baseline comparison | Compare settings with the approved benchmark. | High-impact settings have drifted. | ☐ |

**How to fix it**

- Give applications only the rights they use, remove command execution features, and review links as carefully as firewall rules.

**What the SOC should see**

Grants and role changes, new links, configuration changes and any use of command execution features.

#### DBK. Backup, export and recovery

*ATT&CK T1530, T1490 | CWE-311, CWE-530*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DBK-01 | High | Backup encryption | Check whether backups are encrypted and where the key is kept. | Backups are readable without the database. | ☐ |
| DAT-DBK-02 | High | Backup access | List who can read, copy and restore backups. | Many people can restore a copy elsewhere. | ☐ |
| DAT-DBK-03 | High | Export files | Search agreed shares and hosts for dumps and extracts. | Old exports hold sensitive data. | ☐ |
| DAT-DBK-04 | Medium | Transfer jobs | Review scheduled extracts and their destinations. | Data goes to a place nobody approved. | ☐ |
| DAT-DBK-05 | High | Immutable copy | Confirm that one copy cannot be changed or deleted. | Every copy could be destroyed by one account. | ☐ |
| DAT-DBK-06 | High | Key availability | Restore an encrypted backup in a test environment with the escrowed key. | The key is missing or the process fails. | ☐ |
| DAT-DBK-07 | Medium | Replicas | Review access controls and monitoring on replicas. | They are weaker than on the primary. | ☐ |

**How to fix it**

- Encrypt backups with keys held elsewhere, expire exports automatically and prove recovery including the keys.

**What the SOC should see**

Backup copies to new locations, exports by unusual accounts and backup deletion.

### Part B. Database activity monitoring

#### DCV. Monitoring coverage

*PCI DSS Requirement 10, ATT&CK T1562 | CWE-778*

A monitoring tool that shows green can still be blind. Prove coverage with marked queries. Use a unique comment or literal in each one and look for it in the tool. The tests apply to any product, including IBM Guardium, Trellix, DataSunrise and Oracle Data Safe.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DCV-01 | Critical | Database coverage | Compare the inventory with monitored databases. | A database with sensitive data is not monitored. | ☐ |
| DAT-DCV-02 | Critical | Network traffic | Run a marked query from an application host. | It is not recorded. | ☐ |
| DAT-DCV-03 | Critical | Local connections | Run a marked query on the database server through local sockets, shared memory and named pipes as supported. | Local access is invisible. | ☐ |
| DAT-DCV-04 | Critical | Encrypted connections | Run a marked query over TLS or native encryption. | The tool records nothing or only the connection. | ☐ |
| DAT-DCV-05 | High | Alternate ports and instances | Use a second instance, moved port or container. | It is outside monitoring. | ☐ |
| DAT-DCV-06 | High | Alternate access routes | Query through a link, a job, a procedure, a cloud console and an API. | The route or the real user is missing. | ☐ |
| DAT-DCV-07 | High | Real user identity | Run queries through the application as two users. | Only the shared account is recorded. | ☐ |
| DAT-DCV-08 | Medium | Object resolution | Query a sensitive table by synonym, view and dynamic SQL. | The sensitive object is not recognised. | ☐ |
| DAT-DCV-09 | Medium | Bind values and long statements | Run a query with bind variables and one above the normal length. | Values or text are cut in a way that hides the action. | ☐ |
| DAT-DCV-10 | High | Trusted session filters | List rules that ignore sessions, users or hosts. | A privileged user or busy host is excluded. | ☐ |
| DAT-DCV-11 | Medium | Response capture | Check whether row counts and returned data are recorded where required. | Bulk reads look the same as single reads. | ☐ |

**How to fix it**

- Repeat this test set after every database upgrade, patch, certificate change and agent update.

**What the SOC should see**

Monitor databases with no traffic for an unusual time. A quiet source is often a broken source.

#### DAG. Agents, collectors and platform health

*ATT&CK T1562.001 | CWE-693, CWE-1188*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DAG-01 | Critical | Agent stop | With approval, stop or disconnect an agent on a test database. | No alert is raised within the agreed time. | ☐ |
| DAT-DAG-02 | High | Administrator tampering | Check whether a database or system administrator can stop, change or remove the agent. | They can do so alone. | ☐ |
| DAT-DAG-03 | High | Failover | Take a test collector offline and run marked queries. | Events are lost with no record. | ☐ |
| DAT-DAG-04 | High | Overload | Review drop counters, queues and performance filters during peak time. | Events are dropped silently. | ☐ |
| DAT-DAG-05 | Medium | Version compatibility | Compare agent versions with database and kernel versions. | A combination is unsupported. | ☐ |
| DAT-DAG-06 | High | Inline blocking | Where a proxy or blocking agent is used, test fail-open and fail-closed behaviour in a test environment. | The behaviour differs from the documented decision. | ☐ |
| DAT-DAG-07 | High | Direct route around the proxy | Connect to the database without passing the proxy. | The connection succeeds. | ☐ |
| DAT-DAG-08 | Medium | Storage and retention | Check disk use, purge and archive jobs. | Data is purged before archive, or retention is too short. | ☐ |
| DAT-DAG-09 | Medium | Time synchronisation | Compare clocks on database, collector and SIEM. | Drift breaks correlation. | ☐ |
| DAT-DAG-10 | Medium | Console access | Review administrators, MFA and roles in the monitoring tool. | Database administrators can edit their own monitoring. | ☐ |
| DAT-DAG-11 | Medium | Platform patching | Compare appliance or software versions with advisories. | The security tool itself is vulnerable. | ☐ |

**How to fix it**

- Alert on agent silence, dropped events and policy changes, and keep monitoring administration separate from database administration.

**What the SOC should see**

Agent disconnects, inspection stopped, policy installs and console logins outside change windows.

#### DPO. Policy and detection quality

*ATT&CK T1213, T1078 | CWE-778, CWE-223*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DPO-01 | High | Bulk read | Read a large number of marked dummy rows with a test account. | No alert follows. | ☐ |
| DAT-DPO-02 | High | Decoy table | Create or use an agreed decoy table with an attractive name and read it once. | No alert follows. | ☐ |
| DAT-DPO-03 | High | Privileged user activity | Run marked grants, user creation and structure changes with an administrator account. | They are not recorded or alerted on. | ☐ |
| DAT-DPO-04 | High | Application account misuse | Log in with an application account from a desktop tool. | It looks normal to the tool. | ☐ |
| DAT-DPO-05 | Medium | Out-of-hours access | Run a sensitive query at an unusual time. | Policy takes no account of time. | ☐ |
| DAT-DPO-06 | Medium | SQL error bursts | Send a series of harmless invalid statements. | Injection-like behaviour raises nothing. | ☐ |
| DAT-DPO-07 | High | Masking and blocking rules | Test each active rule with several query forms. | A rewritten query passes. | ☐ |
| DAT-DPO-08 | Medium | Sensitive object groups | Compare the groups used in policy with current classification. | New sensitive tables are not included. | ☐ |
| DAT-DPO-09 | Medium | Alert volume | Review a month of alerts. | Volume is so high that nobody reads them, or so low that rules are doubtful. | ☐ |
| DAT-DPO-10 | Medium | SIEM delivery | Trace one alert from database to SIEM case. | Fields are missing, late or parsed wrongly. | ☐ |
| DAT-DPO-11 | Medium | Report review | Ask for evidence that reports are reviewed and signed. | Reports are produced and never read. | ☐ |

**How to fix it**

- Tune to sensitive objects, volume and identity, and give every policy an owner, purpose and test query.

**What the SOC should see**

First access to a sensitive object by a user, application accounts from new tools and access to decoys.

### Part C. Encryption and key management

#### ENC. Encryption design

*NIST SP 800-57, NIST SP 800-111 | CWE-311, CWE-327*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-ENC-01 | High | Threat covered | For each encrypted system, ask which attacker the encryption stops. | It stops only stolen disks but is reported as protection from administrators. | ☐ |
| DAT-ENC-02 | High | What an administrator can read | Log in as a system administrator and a database administrator and try to read protected data. | They can read it without a control or a record. | ☐ |
| DAT-ENC-03 | Medium | Coverage | Compare the encryption scope with the data map, including logs, temp files, replicas and backups. | Sensitive data is left out. | ☐ |
| DAT-ENC-04 | Medium | Algorithms and modes | Review algorithms, key sizes and modes. | Weak or unauthenticated choices protect sensitive data. | ☐ |
| DAT-ENC-05 | High | Key hierarchy | Map data, wrapping and master keys. | The master key sits with the data. | ☐ |
| DAT-ENC-06 | Medium | Transparent encryption policy | Review which users and processes can read clear data on protected paths. | Broad rules, or root access in clear, are allowed. | ☐ |
| DAT-ENC-07 | Medium | Learn or audit mode | Check whether policies are enforced. | Policies only log. | ☐ |
| DAT-ENC-08 | Medium | Tokenisation and masking | Check who can reverse tokens and how requests are limited. | Any application account can reverse in bulk. | ☐ |
| DAT-ENC-09 | Medium | Crypto inventory | Ask for a list of algorithms, certificates and keys, and the plan for post-quantum change. | No inventory exists. | ☐ |

**How to fix it**

- State the threat each control covers, add application or column encryption where administrators are in scope, and keep an inventory of cryptography.

**What the SOC should see**

Clear-text access to protected paths by administrators, and policies moved from enforce to audit.

#### HSM. Hardware security modules

*FIPS 140-3, NIST SP 800-57 | CWE-284, CWE-522*

HSM testing is mainly review and observation. A few wrong logins can lock or erase a module, so never guess credentials on one, and use a test partition for anything that writes. Role names below follow Thales Luna usage, and other vendors have equivalents.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-HSM-01 | Critical | Role separation | Check who holds the HSM security officer, partition security officer, crypto officer, crypto user and auditor roles. | One person holds roles that should be separate. | ☐ |
| DAT-HSM-02 | Critical | Quorum | Review M of N settings, holders and storage of tokens. | One person can meet the quorum, or tokens are stored together. | ☐ |
| DAT-HSM-03 | High | Firmware and mode | Compare firmware, certification status and FIPS mode with the requirement. | The module runs an uncertified or unapproved state. | ☐ |
| DAT-HSM-04 | High | Key export policy | Review partition policies for cloning, wrapping and private key export. | Sensitive keys can leave the module in a way policy forbids. | ☐ |
| DAT-HSM-05 | High | Key attributes | Sample keys for sensitive, extractable, modifiable and usage flags. | High-value keys are extractable or allow any use. | ☐ |
| DAT-HSM-06 | High | Client registration | Compare registered clients with live servers. | Retired or unknown clients can connect. | ☐ |
| DAT-HSM-07 | High | Client credentials on hosts | Check how applications store the partition password and client certificate. | They are readable by ordinary accounts. | ☐ |
| DAT-HSM-08 | High | Login state | Check activation and automatic activation settings. | A partition stays open after a restart without a documented reason. | ☐ |
| DAT-HSM-09 | High | Backup and cloning domain | Review backup module storage, domain secrets and holders. | Backups or domain secrets are uncontrolled or lost. | ☐ |
| DAT-HSM-10 | Medium | High availability | Check group members, synchronisation and recovery. | Members hold different keys, or failure of one stops service. | ☐ |
| DAT-HSM-11 | High | Appliance access | Review management network, administrator accounts and SSH settings. | Management is reachable from ordinary networks. | ☐ |
| DAT-HSM-12 | High | Audit logging | Check that key use and administration are logged, sent out and verified. | Logs are off, local only or never reviewed. | ☐ |
| DAT-HSM-13 | Medium | Tamper and physical control | Review tamper events, rack access and transport records. | A tamper event was cleared with no investigation. | ☐ |
| DAT-HSM-14 | Medium | Decommissioning | Ask for records of key destruction and module reset. | Retired modules have no record. | ☐ |

**How to fix it**

- Separate roles across people and teams, store quorum tokens in different places, and practise recovery with the real holders.

**What the SOC should see**

Role logins, policy changes, partition creation, key deletion, failed logins and tamper events. Each should match a ceremony or change record.

#### KMS. Key management platforms

*NIST SP 800-57, NIST SP 800-130 | CWE-522, CWE-269*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-KMS-01 | Critical | Administrator control | Review administrators, MFA, local accounts and domain separation. | One administrator can read, export and delete keys in every domain. | ☐ |
| DAT-KMS-02 | High | Root of trust | Check whether the platform's master key is protected by an HSM. | It is held in software where policy requires hardware. | ☐ |
| DAT-KMS-03 | High | Key export | Try to export a test key with each role. | A role can export keys it should only use. | ☐ |
| DAT-KMS-04 | High | Client authentication | Review KMIP, REST and agent client certificates and tokens. | Clients share one certificate or token. | ☐ |
| DAT-KMS-05 | High | Client scope | With one test client, request a key that belongs to another. | The key is returned. | ☐ |
| DAT-KMS-06 | Medium | Key rotation | Compare rotation dates and policy, and confirm that applications use the new version. | Keys are overdue, or rotation exists only on paper. | ☐ |
| DAT-KMS-07 | High | Key states and deletion | Review deactivation, archive and destruction with approval. | A key can be destroyed at once by one person. | ☐ |
| DAT-KMS-08 | High | Backup of the platform | Review backup encryption, storage and restore evidence. | A backup can be restored elsewhere by one person, or has never been tested. | ☐ |
| DAT-KMS-09 | Medium | Cluster health | Review replication, certificates and node trust. | Nodes disagree or certificates are near expiry. | ☐ |
| DAT-KMS-10 | High | Network exposure | Check management and key service ports. | They are open to ordinary networks. | ☐ |
| DAT-KMS-11 | High | Agents | Review registration tokens, host locks and agent versions. | A copied agent identity works on another host. | ☐ |
| DAT-KMS-12 | Medium | Cloud key control | Review external and customer-managed keys, and who can disable them. | Ownership or the emergency process is unclear. | ☐ |
| DAT-KMS-13 | Medium | Certificate lifecycle | List platform and client certificates by expiry. | Expiry would stop decryption with no warning. | ☐ |

**How to fix it**

- Protect the master key in an HSM, give each client its own identity and scope, and require two people for export and destruction.

**What the SOC should see**

Export, deletion and permission changes, one client identity from several hosts, denied key requests and sudden growth in decrypt calls.

#### CER. Key ceremony and governance

*NIST SP 800-57 Part 2, PCI PIN | CWE-324*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-CER-01 | High | Ceremony records | Review scripts, attendance, serial numbers and signatures for recent ceremonies. | Records are missing or incomplete. | ☐ |
| DAT-CER-02 | High | Custodian list | Compare custodians with current staff. | A leaver still holds a share, or a share is missing. | ☐ |
| DAT-CER-03 | Medium | Component storage | Inspect safes, envelopes and logs. | Shares are stored together or access is not logged. | ☐ |
| DAT-CER-04 | High | Loss scenario | Ask what happens if two custodians are unavailable. | Keys could not be recovered. | ☐ |
| DAT-CER-05 | Medium | Key ownership | Sample keys for a named business owner and purpose. | Ownership is unknown. | ☐ |
| DAT-CER-06 | Medium | Compromise plan | Walk through a suspected key compromise. | There is no order of actions or list of affected systems. | ☐ |
| DAT-CER-07 | Medium | Third-party custody | Review keys held by service providers and contract terms. | Return or destruction at exit is not defined. | ☐ |

**How to fix it**

- Rehearse recovery each year with the real holders, and update custodians as part of the leaver process.

**What the SOC should see**

Match every privileged HSM and key manager action with a ceremony or change record. An action with no match is an incident.

#### DRP. Combined detection and response

*ATT&CK Enterprise | CWE-778*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DAT-DRP-01 | High | End-to-end scenario | With approval, run one story on test data: new login, privilege change, bulk read and export. | The SOC cannot rebuild the story from its tools. | ☐ |
| DAT-DRP-02 | Medium | Correlation | Join database, key manager, HSM and identity logs for one test user. | There is no common identity or time. | ☐ |
| DAT-DRP-03 | High | Emergency key action | Ask the team to disable a test key and measure the effect. | Nobody knows who may do it or what stops working. | ☐ |
| DAT-DRP-04 | Medium | Session termination | Ask the team to end a test database session and block the account. | It takes too long or needs the person under suspicion. | ☐ |
| DAT-DRP-05 | Medium | Evidence protection | Check that monitoring data cannot be changed by its administrators. | Records can be altered or deleted. | ☐ |
| DAT-DRP-06 | Medium | Playbooks | Ask for playbooks on database abuse, key misuse and agent silence. | They do not exist or were never exercised. | ☐ |

**How to fix it**

- Exercise one database scenario and one key compromise scenario every year with the database, key management and SOC teams together.

**What the SOC should see**

Combine signals. A privilege grant, a bulk read and a jump in decrypt calls by the same identity within an hour deserves an immediate call.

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
| Title | Queries run on the database server itself are not monitored |
| Reference | DAT-DCV-03, DAT-DCV-01, CWE-778 |
| Severity | High. Administrators can read all customer data without a record |
| Description | Marked queries over the network were recorded. The same queries over a local connection were not, on 7 of 20 servers. |
| Recommendation | Enable local traffic capture on all agents, add the marked query test to the change checklist, and alert on agents that report no local sessions. |
| Detection | This finding is itself a detection gap. Compare database audit logs with monitoring logs each day. |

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

- [NIST SP 800-57 Part 1](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [FIPS 140-3](https://csrc.nist.gov/pubs/fips/140-3/final)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [Thales Luna HSM documentation](https://thalesdocs.com/gphsm/luna/7/docs/network/Content/Product_Overview/user_access_control.htm)
- [PCI Security Standards document library](https://www.pcisecuritystandards.org/document_library/)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [AI and LLM](ai-llm.md) | [All guides](README.md)
