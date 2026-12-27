# 🏰 Active Directory and Entra ID Penetration Testing

[Penetration testing index](README.md)

> For authorised testing only. Get written permission before you test anything you do not own.

| | |
|---|---|
| **Scope** | On-premises domains, hybrid identity and cloud directories |
| **Reference standards** | MITRE ATT&CK Enterprise |
| **Common tools** | BloodHound, PingCastle, Purple Knight, ScubaGear |
| **Status** | Starter checklist, 10 core tests |

## Core tests

| ID | Test | How to test | Fails if | Done |
|---|---|---|---|---|
| PT-ADE-01 | **Privileged group review** | Map direct and nested membership of Tier 0 groups | Service, dormant or everyday accounts hold domain-level rights | ☐ |
| PT-ADE-02 | **Attack path mapping** | Collect directory data with approval and review paths to Tier 0 | An ordinary user has a path | ☐ |
| PT-ADE-03 | **Service account exposure** | List accounts with SPNs and review password age, encryption type and privilege | Privileged service accounts have old or weak passwords | ☐ |
| PT-ADE-04 | **Pre-authentication** | List accounts that do not require Kerberos pre-authentication | Any are found | ☐ |
| PT-ADE-05 | **Delegation** | Review unconstrained, constrained and resource-based delegation | Delegation on a host leads to privileged identities | ☐ |
| PT-ADE-06 | **Certificate services** | Audit templates and enrolment rights | Low-privilege users can enrol for certificates in another identity | ☐ |
| PT-ADE-07 | **Password policy** | Test one agreed password across agreed accounts below the lockout threshold | Weak passwords exist | ☐ |
| PT-ADE-08 | **Conditional Access** | Review exclusions, legacy authentication and unmanaged devices | A route exists without MFA | ☐ |
| PT-ADE-09 | **Application permissions** | Review applications with high privilege, their owners and their secrets | Unowned applications hold directory-wide rights | ☐ |
| PT-ADE-10 | **Hybrid sync** | Review the sync server's tier, administrators and account rights | The server is managed like an ordinary host | ☐ |

## Fix and detect

| ID | How to fix it | What the SOC should see |
|---|---|---|
| PT-ADE-01 | Apply tiering and just-in-time access | Changes to privileged groups |
| PT-ADE-02 | Cut the shared links first, then repeat | Bulk directory queries from a workstation |
| PT-ADE-03 | Use group managed service accounts and AES | Many service tickets requested by one user |
| PT-ADE-04 | Require it for every account | Ticket requests without pre-authentication |
| PT-ADE-05 | Remove unconstrained delegation and protect sensitive accounts | Changes to delegation attributes |
| PT-ADE-06 | Restrict enrolment and require approval | Certificates whose subject differs from the requester |
| PT-ADE-07 | Block breached passwords and use longer minimums | One source failing across many accounts |
| PT-ADE-08 | Require phishing-resistant MFA for administrators | Policy changes and legacy sign-ins |
| PT-ADE-09 | Remove unused consent and prefer managed identity | New credentials on an application |
| PT-ADE-10 | Treat it as Tier 0 | Logins to the sync server from new accounts |

## Related

- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): investigate the alerts these tests should raise
- [Before you start](web-application.md#2-before-you-start): authorisation, scoping and safety rules for any test
- [Rating and reporting](web-application.md#5-rating-and-reporting): severity, finding template and report structure

---

Author: **Rizwan Ahmed**
