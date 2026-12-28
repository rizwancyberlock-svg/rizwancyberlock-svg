# 🏰 Active Directory and Entra ID Penetration Testing Guide

**114 test cases in 13 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Active-Directory-Entra-ID-Penetration-Testing-Guide.pdf) | [Download Word](downloads/Active-Directory-Entra-ID-Penetration-Testing-Guide.docx?raw=true) | Previous: [Network and infrastructure](network.md) | [All guides](README.md) | Next: [Cloud](cloud.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. Foundations and exposure](#part-a-foundations-and-exposure)
    - [MAP. Domain and forest mapping](#map-domain-and-forest-mapping)
    - [DCS. Domain controller hardening](#dcs-domain-controller-hardening)
  - [Part B. Credentials and authentication](#part-b-credentials-and-authentication)
    - [PWD. Passwords and account policy](#pwd-passwords-and-account-policy)
    - [KRB. Kerberos](#krb-kerberos)
  - [Part C. Privilege and control paths](#part-c-privilege-and-control-paths)
    - [PRV. Privileged access and tiering](#prv-privileged-access-and-tiering)
    - [ACL. Permissions and attack paths](#acl-permissions-and-attack-paths)
    - [GPO. Group Policy and logon scripts](#gpo-group-policy-and-logon-scripts)
    - [ADCS. Certificate services](#adcs-certificate-services)
  - [Part D. Hybrid and cloud identity](#part-d-hybrid-and-cloud-identity)
    - [ENT. Entra ID configuration](#ent-entra-id-configuration)
    - [APP. Applications and workload identity](#app-applications-and-workload-identity)
    - [HYB. Hybrid synchronisation and federation](#hyb-hybrid-synchronisation-and-federation)
  - [Part E. Persistence and recovery](#part-e-persistence-and-recovery)
    - [PER. Persistence review](#per-persistence-review)
    - [RCV. Audit, detection and recovery](#rcv-audit-detection-and-recovery)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

Identity is where most intrusions become disasters. Domain compromise seldom needs a new exploit. It needs an old service password, a loose permission or a certificate template that somebody copied years ago. This guide finds those conditions, mostly by reading the directory, and shows how to close them and watch for their use.

It holds **114 test cases in 13 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `ADE-MAP-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| MAP | Domain and forest mapping | 8 |
| DCS | Domain controller hardening | 10 |
| PWD | Passwords and account policy | 10 |
| KRB | Kerberos | 10 |
| PRV | Privileged access and tiering | 9 |
| ACL | Permissions and attack paths | 10 |
| GPO | Group Policy and logon scripts | 7 |
| ADCS | Certificate services | 10 |
| ENT | Entra ID configuration | 12 |
| APP | Applications and workload identity | 7 |
| HYB | Hybrid synchronisation and federation | 8 |
| PER | Persistence review | 6 |
| RCV | Audit, detection and recovery | 7 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- A standard domain user, and a second one in a different business unit
- Read-only access to the Entra ID tenant, such as the Global Reader role
- An agreed list of Tier 0 assets, or help to create one
- Written approval for any password audit, with rules for handling and destruction of the material

### Scoping questions worth asking

| Area | Question |
|---|---|
| Structure | How many forests, domains and tenants exist, and which trusts link them? |
| Tier 0 | Which systems can control identity, including backup and hypervisor? |
| Certificates | Is certificate services deployed, and who runs it? |
| Hybrid | Which sync and sign-in method is used? |
| History | Has the domain ever been compromised, and what was rebuilt afterwards? |

### Rules that keep the test safe

- Prefer directory reads and configuration review to active attacks.
- Never extract the full credential database from a production domain.
- Do not create persistence, change Tier 0 objects or test coercion without a specific approval for that step.
- Stay below the lockout threshold, and count attempts made by other tests too.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** PRV, ACL, ADCS and KRB come first on premises. ENT, APP and HYB come first in the cloud.

| Purpose | Tools |
|---|---|
| Path analysis | BloodHound, Adalanche |
| Posture review | PingCastle, Purple Knight |
| Certificate services | Locksmith, Certify, Certipy in find mode |
| Entra ID | ScubaGear, Maester, ROADrecon |
| Directory queries | Active Directory module for PowerShell, ldapsearch |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. Foundations and exposure

#### MAP. Domain and forest mapping

*ATT&CK T1482, T1087, T1069 | CWE-200, CWE-1059*

Agree in advance which tests are read-only and which change anything. Most of this guide can be completed with an ordinary user account, directory queries and configuration review. Nothing here requires taking the full credential database from a production domain.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-MAP-01 | Medium | Forest and trust map | List forests, domains, trusts, direction, transitivity and SID filtering. | A trust is unknown, unneeded or lacks SID filtering. | ☐ |
| ADE-MAP-02 | Medium | Functional level and controllers | List domain controllers, operating system, patch level and roles. | A controller is unsupported or behind on patches. | ☐ |
| ADE-MAP-03 | Medium | Readable directory data | As a standard user, review what attributes can be read. | Passwords or secrets appear in description or custom fields. | ☐ |
| ADE-MAP-04 | Medium | Anonymous access | Test null sessions and anonymous LDAP binds. | Users or policies can be listed without credentials. | ☐ |
| ADE-MAP-05 | Medium | Stale objects | List users and computers with no login for 90 days. | Stale accounts are enabled. | ☐ |
| ADE-MAP-06 | Medium | Machine account quota | Read the domain setting for users joining computers. | Any user can add computers to the domain. | ☐ |
| ADE-MAP-07 | Medium | Site and subnet data | Compare sites and subnets with the real network. | Unknown subnets authenticate to controllers. | ☐ |
| ADE-MAP-08 | Low | Naming and documentation | Compare the design document with what you find. | Documentation no longer matches reality. | ☐ |

**How to fix it**

- Remove unneeded trusts, set the machine account quota to zero, and clean stale objects on a schedule.

**What the SOC should see**

Bulk directory queries from a workstation, and new computer accounts created by ordinary users.

#### DCS. Domain controller hardening

*CIS Benchmarks, ATT&CK T1187, T1557 | CWE-1188, CWE-1104*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-DCS-01 | Critical | Controller patching | Check each controller against current critical advisories. | A known exploited flaw is present. | ☐ |
| ADE-DCS-02 | High | SMB signing | Check that signing is required on controllers and member servers. | Signing is optional. | ☐ |
| ADE-DCS-03 | High | LDAP signing and channel binding | Check both settings on every controller. | Unsigned or unbound sessions are accepted. | ☐ |
| ADE-DCS-04 | High | Print spooler | Check whether the spooler runs on controllers. | The service is running. | ☐ |
| ADE-DCS-05 | High | Authentication coercion | Review whether remote services that trigger outbound authentication are exposed, and whether patches and filters are in place. | A controller can be made to authenticate to another host. | ☐ |
| ADE-DCS-06 | High | NTLM use | Review NTLM policy and audit logs. | NTLMv1 is accepted or NTLM is unrestricted with no plan. | ☐ |
| ADE-DCS-07 | High | Interactive logon rights | List who can log on locally or by remote desktop to controllers. | Non-Tier 0 users can log on. | ☐ |
| ADE-DCS-08 | Medium | Software on controllers | List agents, tools and roles installed. | Extra software gives other teams control of the controller. | ☐ |
| ADE-DCS-09 | High | Physical and virtual control | List who administers the host, storage, backup and snapshots of controllers. | Lower-tier administrators can copy a controller's disk. | ☐ |
| ADE-DCS-10 | Medium | Internet access | Test whether controllers can browse or connect out. | Unrestricted outbound access exists. | ☐ |

**How to fix it**

- Treat everything that can control a controller as Tier 0, including hypervisor, backup, monitoring and patch tools.

**What the SOC should see**

Logins to controllers by unexpected accounts, new services on controllers and outbound authentication from a controller.

### Part B. Credentials and authentication

#### PWD. Passwords and account policy

*ATT&CK T1110, T1078 | CWE-521, CWE-262, CWE-522*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-PWD-01 | High | Default policy | Review length, lockout, age and fine-grained policies. | Short passwords or no lockout are allowed. | ☐ |
| ADE-PWD-02 | High | Banned passwords | Set a test account to a breached password and to one based on the company name. | Both are accepted. | ☐ |
| ADE-PWD-03 | High | Controlled spray | Test one agreed password across agreed accounts below the lockout threshold. | Any account matches, or no alert is raised. | ☐ |
| ADE-PWD-04 | High | Passwords in Group Policy | Search SYSVOL for passwords in preference files and scripts. | Any credential is found. | ☐ |
| ADE-PWD-05 | High | Local administrator passwords | Check that Windows LAPS or an equivalent covers all endpoints and servers. | Passwords are shared, or coverage has gaps. | ☐ |
| ADE-PWD-06 | High | LAPS read rights | List who can read managed passwords. | Broad groups can read them. | ☐ |
| ADE-PWD-07 | Medium | Password not required and never expires | List accounts carrying these flags. | Privileged or active accounts have them. | ☐ |
| ADE-PWD-08 | Medium | Reversible encryption | List accounts with the setting. | Any exist. | ☐ |
| ADE-PWD-09 | Medium | Password reuse across tiers | Ask the client to compare hashes of paired administrator and user accounts with an approved audit tool. | The same password is used in both. | ☐ |
| ADE-PWD-10 | Medium | Initial and reset process | Review how help desk sets and shares passwords. | A predictable or shared initial password is used. | ☐ |

**How to fix it**

- Require long passphrases with a banned password list, and use LAPS everywhere with read rights limited by tier.

**What the SOC should see**

One source failing across many accounts, LAPS password reads outside normal use and lockout clusters.

#### KRB. Kerberos

*ATT&CK T1558.003, T1558.004, T1558.001 | CWE-522, CWE-326*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-KRB-01 | High | Service accounts with SPNs | List user accounts with SPNs, their privilege, password age and encryption types. | A privileged account has an old or weak password. | ☐ |
| ADE-KRB-02 | High | Service ticket encryption | Check for accounts limited to RC4. | Service accounts still use weak encryption. | ☐ |
| ADE-KRB-03 | High | Service password strength | With written approval, test the strength of an agreed sample offline in an isolated environment, then destroy the material. | A service password is recovered. | ☐ |
| ADE-KRB-04 | High | Pre-authentication disabled | List accounts that do not require it. | Any are found. | ☐ |
| ADE-KRB-05 | Critical | KRBTGT age | Check when the KRBTGT password last changed. | It is years old, or has not changed since an incident or administrator departure. | ☐ |
| ADE-KRB-06 | High | Unconstrained delegation | List hosts and accounts that have it, other than controllers. | Any exist. | ☐ |
| ADE-KRB-07 | High | Constrained delegation | Review targets and protocol transition. | A low-tier host can impersonate users to a sensitive service. | ☐ |
| ADE-KRB-08 | High | Resource-based delegation | Review who can write the attribute on computer objects. | Non-administrators can configure delegation. | ☐ |
| ADE-KRB-09 | Medium | Protected Users and sensitive flag | Check that administrators are protected against delegation. | Tier 0 accounts can be delegated. | ☐ |
| ADE-KRB-10 | Medium | Ticket lifetime | Compare policy with the default. | Lifetimes are extended without reason. | ☐ |

**How to fix it**

- Move services to group managed service accounts with AES, remove unconstrained delegation, and rotate KRBTGT twice with a planned gap.

**What the SOC should see**

Many service tickets requested by one account in a short time, RC4 tickets where AES is normal, and tickets requested for a decoy SPN.

### Part C. Privilege and control paths

#### PRV. Privileged access and tiering

*ATT&CK T1078.002, T1098 | CWE-269, CWE-250*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-PRV-01 | Critical | Tier 0 membership | Resolve direct and nested members of Domain Admins, Enterprise Admins, Administrators, Schema Admins, Account Operators, Backup Operators and similar groups. | Service, dormant, shared or everyday accounts are present. | ☐ |
| ADE-PRV-02 | High | Administrator separation | Check that administrators have separate accounts for each tier. | One account is used for email and domain administration. | ☐ |
| ADE-PRV-03 | High | Where administrators log on | Review sessions and logon rights of Tier 0 accounts. | They log on to workstations or ordinary servers. | ☐ |
| ADE-PRV-04 | High | Administrative workstations | Check whether privileged work happens on hardened devices. | Administration is done from daily-use laptops. | ☐ |
| ADE-PRV-05 | High | Service accounts with high privilege | List services running as domain administrators. | Any exist without a strong reason. | ☐ |
| ADE-PRV-06 | Medium | Emergency accounts | Review storage, monitoring and testing of break-glass accounts. | They are unmonitored or untested. | ☐ |
| ADE-PRV-07 | High | Built-in administrator | Check use, password age and restrictions. | It is used in daily work. | ☐ |
| ADE-PRV-08 | Medium | Just-in-time access | Check whether standing privilege is limited. | All privilege is permanent. | ☐ |
| ADE-PRV-09 | Medium | Leavers and movers | Sample recent leavers and role changes. | Privilege remains after the change. | ☐ |

**How to fix it**

- Apply a tier model enforced by logon restrictions, and keep standing Tier 0 membership in single digits.

**What the SOC should see**

Any change to Tier 0 groups, Tier 0 logins outside administrative workstations and all use of emergency accounts.

#### ACL. Permissions and attack paths

*ATT&CK T1222, T1484 | CWE-732, CWE-284*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-ACL-01 | Critical | Paths to Tier 0 | With approval, collect directory data and list the shortest paths from ordinary users. | An ordinary user has a path. | ☐ |
| ADE-ACL-02 | Critical | Replication rights | List principals that can replicate directory secrets. | Anyone besides controllers and approved sync accounts has them. | ☐ |
| ADE-ACL-03 | High | Domain root permissions | Review rights on the domain object. | Unneeded principals hold write or full control. | ☐ |
| ADE-ACL-04 | High | AdminSDHolder | Compare its permissions with the default. | Extra entries are present. | ☐ |
| ADE-ACL-05 | High | Rights over privileged objects | Review who can reset passwords, change membership or write owner on Tier 0 objects. | Lower-tier groups can. | ☐ |
| ADE-ACL-06 | High | Organisational unit delegation | Review help desk and operations delegation. | Delegated rights reach sensitive accounts. | ☐ |
| ADE-ACL-07 | Medium | Shadow credentials | Review who can write key credential attributes, and list unexpected values. | Unapproved keys or broad write rights exist. | ☐ |
| ADE-ACL-08 | Medium | SID history | List accounts with SID history. | Privileged SIDs are present. | ☐ |
| ADE-ACL-09 | Medium | Broad groups | Check rights held by Everyone, Authenticated Users and Domain Users. | They hold write rights on useful objects. | ☐ |
| ADE-ACL-10 | Medium | Choke points | Identify the few changes that would remove most paths. | No such analysis has been done. | ☐ |

**How to fix it**

- Fix the choke points first, repeat the analysis monthly, and alert on changes to the permissions of Tier 0 objects.

**What the SOC should see**

Changes to permissions on the domain root, AdminSDHolder and Tier 0 objects, and replication requests from a host that is not a controller.

#### GPO. Group Policy and logon scripts

*ATT&CK T1484.001, T1037 | CWE-732, CWE-276*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-GPO-01 | High | Edit rights | List who can edit policies linked to Tier 0 and servers. | A lower-tier group can change them. | ☐ |
| ADE-GPO-02 | High | Link rights | List who can link policies to sensitive units. | Non-Tier 0 users can. | ☐ |
| ADE-GPO-03 | High | Script locations | Check write access to logon scripts and software shares. | Ordinary users can modify a file that others run. | ☐ |
| ADE-GPO-04 | Medium | Baseline settings | Compare audit, credential protection, firewall and macro settings with the baseline. | Key settings are missing or conflict. | ☐ |
| ADE-GPO-05 | Medium | Unlinked and conflicting policies | List unused policies and conflicts. | The effective setting is not what the owner believes. | ☐ |
| ADE-GPO-06 | Medium | User rights assignment | Review debug, backup, restore and impersonation rights. | Broad groups hold powerful rights. | ☐ |
| ADE-GPO-07 | Medium | Credential protection | Check LSA protection and Credential Guard on supported systems. | They are off without reason. | ☐ |

**How to fix it**

- Restrict policy editing to Tier 0, put policies under change control and compare them with a stored copy.

**What the SOC should see**

Policy changes outside a change window, and new scheduled tasks deployed by policy.

#### ADCS. Certificate services

*ATT&CK T1649 | CWE-295, CWE-284*

Certificate services deserve their own review. A certificate that allows login stays valid after a password change.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-ADCS-01 | Critical | Template subject control | List templates that allow login and let the requester supply the subject. | Low-privilege users can enrol. | ☐ |
| ADE-ADCS-02 | Critical | Template purpose | List templates with any-purpose, no-purpose or enrolment agent use. | Broad groups can enrol. | ☐ |
| ADE-ADCS-03 | Critical | Template permissions | Review who can modify templates. | Non-Tier 0 users can. | ☐ |
| ADE-ADCS-04 | Critical | Authority settings | Check whether requests may carry extra subject names chosen by the requester. | The setting is on. | ☐ |
| ADE-ADCS-05 | High | Authority permissions | Review who manages the authority and issues certificates. | Lower-tier staff hold these rights. | ☐ |
| ADE-ADCS-06 | High | Web enrolment | Check HTTPS, channel binding and NTLM on enrolment endpoints. | Relay to the enrolment service is possible. | ☐ |
| ADE-ADCS-07 | High | Certificate mapping | Check that controllers enforce strong mapping. | Weak mapping is allowed. | ☐ |
| ADE-ADCS-08 | High | Authority key protection | Review how the private key is stored and backed up. | The key is in software and widely accessible. | ☐ |
| ADE-ADCS-09 | Medium | Issued certificates | Sample recently issued login certificates. | The subject differs from the requester without reason. | ☐ |
| ADE-ADCS-10 | Medium | Revocation | Revoke a test certificate and attempt to use it. | It still works. | ☐ |

**How to fix it**

- Require approval for templates that allow subject choice, remove enrolment rights from broad groups, and keep authority keys in an HSM.

**What the SOC should see**

Certificates issued where requester and subject differ, template changes, and certificate login by accounts that normally use passwords.

### Part D. Hybrid and cloud identity

#### ENT. Entra ID configuration

*ATT&CK T1078.004, T1556 | CWE-287, CWE-269*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-ENT-01 | High | Global administrators | Count and review permanent global administrators. | There are many, or some are synchronised from on premises. | ☐ |
| ADE-ENT-02 | High | MFA method strength | Review methods registered by administrators. | SMS or voice is accepted for privileged roles. | ☐ |
| ADE-ENT-03 | High | Registration control | Check conditions for registering MFA and devices. | An attacker with a password could register a method. | ☐ |
| ADE-ENT-04 | Critical | Conditional Access gaps | Review exclusions, unmanaged devices, guest users and locations. Confirm with sign-in simulation and a test user. | A route exists without MFA. | ☐ |
| ADE-ENT-05 | High | Legacy authentication | Check policy and sign-in logs. | Legacy protocols still succeed. | ☐ |
| ADE-ENT-06 | High | Device code and other flows | Check whether device code flow is limited. | It is open to all users. | ☐ |
| ADE-ENT-07 | Medium | Guest access | Review guest permissions, invitations and stale guests. | Guests can read the directory or invite others. | ☐ |
| ADE-ENT-08 | Medium | User consent | Check whether users can consent to applications. | Any application can gain access to mail or files. | ☐ |
| ADE-ENT-09 | Medium | Default user rights | Review tenant creation, application registration and group creation. | Ordinary users can register applications without control. | ☐ |
| ADE-ENT-10 | High | Privileged Identity Management | Review activation rules, approval and duration. | Roles activate without MFA or approval. | ☐ |
| ADE-ENT-11 | Medium | Emergency access | Test documented emergency accounts and their alerts. | They fail, or no alert is raised. | ☐ |
| ADE-ENT-12 | Medium | Security defaults and licences | Check that required features are enabled and licensed. | A control is assumed but not active. | ☐ |

**How to fix it**

- Require phishing-resistant MFA and managed devices for administrators, block legacy and device code flows, and require admin consent.

**What the SOC should see**

Conditional Access changes, new MFA methods on privileged accounts, consent grants and sign-ins that meet no policy.

#### APP. Applications and workload identity

*ATT&CK T1098.001, T1528 | CWE-798, CWE-269*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-APP-01 | Critical | High-privilege permissions | List applications with directory, role, mail or file permissions at tenant level. | An application is unneeded, ownerless or over-privileged. | ☐ |
| ADE-APP-02 | High | Application owners | Review owners of privileged applications. | An ordinary user can add credentials to one. | ☐ |
| ADE-APP-03 | High | Secrets and certificates | List credentials by age and expiry. | Old or multiple secrets exist. | ☐ |
| ADE-APP-04 | High | Unknown publishers | Review third-party applications with user or admin consent. | Unverified applications hold access. | ☐ |
| ADE-APP-05 | Medium | Managed identities | Review roles assigned to managed identities. | One identity holds subscription-wide rights. | ☐ |
| ADE-APP-06 | Medium | Unused applications | List applications with no sign-in for 90 days. | They are still enabled. | ☐ |
| ADE-APP-07 | Medium | Federated credentials | Review trust with external build systems. | The subject filter is broad enough for any branch or repository. | ☐ |

**How to fix it**

- Limit who can manage privileged applications, prefer managed or federated identity, and review consent every quarter.

**What the SOC should see**

New credentials on an existing application, new high-privilege consent and application sign-ins from new networks.

#### HYB. Hybrid synchronisation and federation

*ATT&CK T1606.002, T1556.007 | CWE-284, CWE-522*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-HYB-01 | Critical | Sync server tier | Review who administers the server and where it sits. | It is managed as an ordinary server. | ☐ |
| ADE-HYB-02 | High | Sync account rights | Review on-premises and cloud rights of the sync accounts. | They exceed the documented need. | ☐ |
| ADE-HYB-03 | High | Password hash and pass-through settings | Review the method and its agents. | Unknown agents are registered. | ☐ |
| ADE-HYB-04 | Critical | Federation signing key | Review storage, age and access for the signing certificate. | The key can be exported or has not been rotated. | ☐ |
| ADE-HYB-05 | High | Federated domains | List federated domains and trust settings. | An unknown or changed domain trust exists. | ☐ |
| ADE-HYB-06 | High | Cloud administrators from on premises | List synchronised accounts with cloud privilege. | On-premises compromise gives cloud control. | ☐ |
| ADE-HYB-07 | Medium | Seamless sign-on key | Check the age of the computer account key. | It has not been rotated. | ☐ |
| ADE-HYB-08 | Medium | Password writeback | Review scope and rights. | Privileged on-premises accounts can be reset from the cloud. | ☐ |

**How to fix it**

- Manage sync and federation servers as Tier 0, use cloud-only administrator accounts, and move from federation to managed authentication where possible.

**What the SOC should see**

Logins to sync servers, changes to federation settings and tokens without a matching sign-in at the identity provider.

### Part E. Persistence and recovery

#### PER. Persistence review

*ATT&CK T1098, T1134.005, T1207 | CWE-284, CWE-506*

Run this chapter as a review for signs of earlier compromise. Do not create persistence in a production directory.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-PER-01 | High | Recent privileged changes | Review a year of changes to Tier 0 groups, permissions and policies. | A change has no ticket or owner. | ☐ |
| ADE-PER-02 | High | Unusual controllers and replication | Compare registered controllers and replication sources with the approved list. | An unknown source appears. | ☐ |
| ADE-PER-03 | High | Hidden administrators | Look for accounts hidden by permissions or primary group settings. | A privileged account does not show in normal tools. | ☐ |
| ADE-PER-04 | High | Security packages and filters | Review password filters and authentication packages on controllers. | An unknown module is loaded. | ☐ |
| ADE-PER-05 | Medium | Directory restore mode password | Check age and settings on controllers. | It is unmanaged or allows network login. | ☐ |
| ADE-PER-06 | Medium | Decoy accounts | Check whether decoys exist and raise alerts. | None exist. | ☐ |

**How to fix it**

- Keep a signed baseline of Tier 0 objects, permissions and policies, and compare it each week.

**What the SOC should see**

Any difference from the baseline without a change record should open an incident.

#### RCV. Audit, detection and recovery

*ATT&CK Enterprise | CWE-778*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ADE-RCV-01 | High | Audit policy | Check directory service, Kerberos, account management and certificate auditing. | A needed category is off. | ☐ |
| ADE-RCV-02 | High | Log collection | Confirm that logs from every controller and the cloud directory reach the SIEM. | A controller is missing. | ☐ |
| ADE-RCV-03 | Medium | Object auditing | Check audit entries on Tier 0 objects. | Permission changes leave no event. | ☐ |
| ADE-RCV-04 | High | Detection test | Run agreed safe actions, such as reading a decoy SPN and changing a test group. | No alert is raised. | ☐ |
| ADE-RCV-05 | High | Forest recovery plan | Review the plan, offline copies and last exercise. | No tested plan exists. | ☐ |
| ADE-RCV-06 | High | Backup protection | Check who can read system state backups. | They are readable by lower-tier staff. | ☐ |
| ADE-RCV-07 | Medium | Response playbooks | Ask for playbooks on ticket forgery, replication abuse and certificate abuse. | They do not exist or were never exercised. | ☐ |

**How to fix it**

- Collect the full set of controller events, test detections every quarter, and rehearse forest recovery in isolation.

**What the SOC should see**

Silence from a controller is itself an alert. Monitor for missing logs as closely as for bad ones.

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
| Title | Help desk group can take over a domain administrator through nested permissions |
| Reference | ADE-ACL-01, ADE-ACL-05, ATT&CK T1098 |
| Severity | Critical. Any of 60 help desk users could gain domain control |
| Description | The help desk group can reset passwords in a unit that contains a service account. That account belongs to a group with full control of Domain Admins. |
| Recommendation | Move the service account to a protected unit, remove the group's control and review the delegation model. |
| Detection | No alert. Suggested rule: password reset of any account with a path to Tier 0. |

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

- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/)
- [Microsoft privileged access strategy](https://learn.microsoft.com/security/privileged-access-workstations/overview)
- [Microsoft Entra security operations guide](https://learn.microsoft.com/entra/architecture/security-operations-introduction)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [Network and infrastructure](network.md) | [All guides](README.md) | Next: [Cloud](cloud.md)
