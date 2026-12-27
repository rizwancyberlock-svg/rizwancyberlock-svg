# 🗄️ Database, HSM and Key Management Security Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | Databases, activity monitoring, encryption and key custody |
| **Reference standards** | CIS Benchmarks, NIST SP 800-57 |
| **Common tools** | Vendor assessment tools, Nmap, database clients |
| **Status** | Starter checklist, 9 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-DAT-01 | **Network exposure** | Check which segments can reach database listeners and key managers | User networks can connect directly | ☐ |
| PT-DAT-02 | **Privilege review** | Compare granted rights with those used by applications and administrators | Application accounts own objects or hold DBA rights | ☐ |
| PT-DAT-03 | **Shared and default accounts** | List built-in, shared and dormant accounts | They are active or have weak passwords | ☐ |
| PT-DAT-04 | **Monitoring coverage** | Run an agreed set of queries by local, network and encrypted routes, then look for each in the monitoring tool | Some routes are not recorded | ☐ |
| PT-DAT-05 | **Policy effectiveness** | Read a decoy table and run a bulk select with a test account | No alert is raised | ☐ |
| PT-DAT-06 | **Encryption at rest** | Confirm what is encrypted and what an administrator can still read | Encryption protects only against lost disks | ☐ |
| PT-DAT-07 | **Key custody** | Review key ceremonies, quorum, backup and role separation | One person can export or destroy a key | ☐ |
| PT-DAT-08 | **Key client authentication** | Review how applications authenticate to the key manager | Credentials are shared or sit in plain files | ☐ |
| PT-DAT-09 | **Backups** | Trace where backups are stored, how they are encrypted and who can restore | An unencrypted copy is widely readable | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-DAT-01 | Restrict to application and administration paths | Connections from new hosts |
| PT-DAT-02 | Apply least privilege and separate duties | Grants and role changes |
| PT-DAT-03 | Disable or vault them | Use of built-in accounts |
| PT-DAT-04 | Extend agents or policy to every route | Gaps between database logs and monitoring logs |
| PT-DAT-05 | Tune policies to sensitive objects and volume | Bulk reads and access to decoy data |
| PT-DAT-06 | Add column or application encryption where needed | Encryption settings changed |
| PT-DAT-07 | Enforce quorum and dual control | Key export, deletion and quorum changes |
| PT-DAT-08 | Give each client its own certificate and rotate it | One client identity used from several hosts |
| PT-DAT-09 | Encrypt with separate keys and test restores | Backup copies to new locations |

## Related

- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): investigate the alerts these tests should raise
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
