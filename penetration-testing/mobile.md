# 📱 Mobile Application Penetration Testing Guide

**86 test cases in 10 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Mobile-Application-Penetration-Testing-Guide.pdf) | [Download Word](downloads/Mobile-Application-Penetration-Testing-Guide.docx?raw=true) | Previous: [API](api.md) | [All guides](README.md) | Next: [Network and infrastructure](network.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method and tools](#3-method-and-tools)
- [4. Test cases](#4-test-cases)
  - [Part A. Preparation and static analysis](#part-a-preparation-and-static-analysis)
    - [REC. Application intake and mapping](#rec-application-intake-and-mapping)
    - [STA. Code, build and secrets](#sta-code-build-and-secrets)
  - [Part B. Data on the device](#part-b-data-on-the-device)
    - [STO. Local storage](#sto-local-storage)
    - [CRY. Cryptography](#cry-cryptography)
    - [PRV. Privacy](#prv-privacy)
  - [Part C. Communication and identity](#part-c-communication-and-identity)
    - [NET. Network communication](#net-network-communication)
    - [AUT. Authentication and session](#aut-authentication-and-session)
  - [Part D. Platform interaction and resilience](#part-d-platform-interaction-and-resilience)
    - [PLT. Platform interaction](#plt-platform-interaction)
    - [RSL. Tamper resistance](#rsl-tamper-resistance)
    - [BKD. Back end and business logic](#bkd-back-end-and-business-logic)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. References](#7-references)

</details>

## 1. About this guide

A mobile application runs on a device that the owner, and sometimes an attacker, controls completely. Anything decided on the device can be changed. The guide therefore checks two things in every chapter: what the application leaves exposed on the device, and whether the server still holds firm when the application is not to be trusted.

It holds **86 test cases in 10 chapters**. Each case has a stable ID, a typical severity, a procedure and a clear failure condition. Each chapter ends with the fix and with what a security operations team should see.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Reference for reports and trackers, for example `MOB-REC-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

### Chapters

| Code | Chapter | Tests |
|---|---|---|
| REC | Application intake and mapping | 6 |
| STA | Code, build and secrets | 10 |
| STO | Local storage | 12 |
| CRY | Cryptography | 7 |
| PRV | Privacy | 7 |
| NET | Network communication | 7 |
| AUT | Authentication and session | 11 |
| PLT | Platform interaction | 12 |
| RSL | Tamper resistance | 7 |
| BKD | Back end and business logic | 7 |

## 2. Before you start

Get written permission that names the targets, dates, source addresses and testers. Agree emergency contacts, a way to stop at once, and how the SOC will tell the test from a real attack.

### What you need

- Release builds for both platforms, and a test build without tamper protection if one exists
- Two test devices for each platform, one standard and one rooted or jailbroken
- Two accounts per role, with test cards, payees or wallets where relevant
- The list of third-party SDKs and the store privacy declarations

### Scoping questions worth asking

| Area | Question |
|---|---|
| Platforms | Which operating system versions and device types are supported? |
| Builds | Are Android and iOS built from one code base or by separate teams? |
| Protection | Which tamper controls are used, and can a test build have them removed? |
| Back end | Which APIs are in scope, and are any shared with the web application? |
| Data | Which data is stored on the device, and why? |

### Rules that keep the test safe

- Use dedicated test devices, never a personal phone.
- Do not publish or share modified builds. Destroy them when the test ends.
- Record the build hash with every finding, since releases move quickly.
- Prove a flaw with the least impact possible, then stop.
- Report critical findings the same day by phone and secure message.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method and tools

1. **Map** the environment and confirm scope.
2. **Review** configuration and design, which finds most flaws without risk.
3. **Test** the cases below, starting with the priority chapters.
4. **Compare** your timeline with what the SOC saw.
5. **Report**, support the fix and retest.

**When time is short.** AUT, BKD, NET and STO come first. Tamper resistance (RSL) matters most for banking, gaming and content applications.

| Purpose | Tools |
|---|---|
| Static analysis | MobSF, jadx, apktool, Ghidra |
| Dynamic analysis | Frida, Objection, Android Studio, Xcode |
| Traffic | Burp Suite, mitmproxy, Wireshark |
| Platform tools | adb, drozer, libimobiledevice |
| Dependencies | OWASP Dependency-Check, OSV-Scanner |

Tools find candidates. A person confirms findings.

## 4. Test cases

### Part A. Preparation and static analysis

#### REC. Application intake and mapping

*MASVS-CODE | CWE-200*

Test the build that users will receive, on both platforms, along with a debug build if the client can supply one. Differences between Android and iOS versions often reveal a control that only one team implemented.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-REC-01 | Low | Build identity | Record package name, version, signing certificate and hash for each build. | The tested build differs from the store build. | ☐ |
| MOB-REC-02 | Medium | Permissions | List requested permissions and entitlements and match each to a feature. | A permission has no clear purpose. | ☐ |
| MOB-REC-03 | Medium | Entry points | List activities, services, receivers, providers, URL schemes, universal links, extensions and widgets. | An entry point is unknown to the development team. | ☐ |
| MOB-REC-04 | Medium | Third-party SDKs | List SDKs with version, owner and data collected. | An unmaintained or undisclosed SDK is present. | ☐ |
| MOB-REC-05 | Medium | Back-end hosts | Extract every host and endpoint from code and traffic. | Staging or unknown hosts are used in production. | ☐ |
| MOB-REC-06 | Medium | Platform differences | Compare features and controls between Android and iOS. | One platform lacks a control that the other has. | ☐ |

**How to fix it**

- Keep a release record with SDK list, permission justification and endpoint list for each version.

**What the SOC should see**

API traffic from application versions that were never released or are out of support.

#### STA. Code, build and secrets

*MASVS-CODE, MASVS-CRYPTO | CWE-798, CWE-489, CWE-1104*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-STA-01 | High | Hard-coded secrets | Decompile and search code, resources, native libraries and configuration for keys, passwords and certificates. | A value with server-side privilege is present. | ☐ |
| MOB-STA-02 | Medium | Cloud configuration files | Review embedded cloud project settings, then test the referenced storage and databases for anonymous access. | A referenced store is open. | ☐ |
| MOB-STA-03 | High | Debug settings | Check for debuggable builds, verbose logging and test menus. | Debug features ship in the release build. | ☐ |
| MOB-STA-04 | Medium | Signing | Check signature scheme, key strength and certificate owner. | Old schemes only, or a debug certificate, are in use. | ☐ |
| MOB-STA-05 | Medium | Vulnerable libraries | Identify library and SDK versions and check them for known, reachable flaws. | A reachable flaw exists. | ☐ |
| MOB-STA-06 | Medium | Binary protections | Check native libraries for position independence, stack protection and symbol stripping. | Protections are missing on code that handles untrusted input. | ☐ |
| MOB-STA-07 | Low | Leftover material | Look for internal URLs, developer comments, test accounts and source maps. | Internal detail is exposed. | ☐ |
| MOB-STA-08 | Medium | Minimum platform version | Check the lowest supported operating system. | Unsupported versions without security patches are allowed. | ☐ |
| MOB-STA-09 | High | Forced update | Install an old version and use it. | A vulnerable version still works with no way to block it. | ☐ |
| MOB-STA-10 | High | Dynamic code loading | Look for code, scripts or bundles downloaded at runtime. | Code runs without an integrity check. | ☐ |

**How to fix it**

- Keep secrets on the server, scan each build for keys, and support a minimum version check enforced by the API.

**What the SOC should see**

Embedded keys used from clients that are not the mobile application.

### Part B. Data on the device

#### STO. Local storage

*MASVS-STORAGE | CWE-312, CWE-922, CWE-532*

Use the application fully first: log in, make a transaction, open documents, lock the screen, log out. Then examine what was left behind.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-STO-01 | High | Preferences and property lists | Inspect shared preferences, plists and user defaults. | Tokens, passwords or personal data are in clear. | ☐ |
| MOB-STO-02 | High | Databases | Open SQLite, Realm and Core Data stores and their journal files. | Sensitive data is unencrypted, or the key sits beside it. | ☐ |
| MOB-STO-03 | High | Keystore and Keychain use | Check which items are protected, their access class and whether they need user authentication. | Secrets are outside the hardware-backed store or readable while locked. | ☐ |
| MOB-STO-04 | High | External and shared storage | Check files written to shared locations. | Other applications can read them. | ☐ |
| MOB-STO-05 | Medium | Caches | Inspect web, image, HTTP and keyboard caches. | Sensitive content is cached. | ☐ |
| MOB-STO-06 | Medium | Logs | Read device logs during login and payment. | Tokens or personal data are logged. | ☐ |
| MOB-STO-07 | Medium | Backups | Create a device backup and search it. | Sensitive files are included. | ☐ |
| MOB-STO-08 | Medium | Screenshots and task switcher | Send the application to the background on a sensitive screen. | The preview shows sensitive data. | ☐ |
| MOB-STO-09 | Medium | Clipboard | Copy account numbers and codes, then read the clipboard from another application. | Values stay available without expiry. | ☐ |
| MOB-STO-10 | Medium | Notifications | Trigger notifications with the screen locked. | Codes or balances show on the lock screen. | ☐ |
| MOB-STO-11 | High | Data after logout | Log out and search storage again. | Tokens or personal data remain. | ☐ |
| MOB-STO-12 | Medium | Data after uninstall | Uninstall and reinstall. | Old Keychain items or shared files restore a session. | ☐ |

**How to fix it**

- Store as little as possible, protect secrets with hardware-backed keys bound to user authentication, and clear them at logout.

**What the SOC should see**

Device storage is not visible to the SOC. Rely on build checks, and on alerts for a token used from a new device.

#### CRY. Cryptography

*MASVS-CRYPTO | CWE-327, CWE-321, CWE-330*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-CRY-01 | High | Algorithms and modes | Review code for MD5, SHA-1, DES, RC4, ECB mode and home-made schemes. | A weak primitive protects sensitive data. | ☐ |
| MOB-CRY-02 | High | Key origin | Trace where each key comes from. | A key is hard-coded or derived from a guessable value. | ☐ |
| MOB-CRY-03 | High | Initialisation vectors | Check for fixed or reused IVs and nonces. | Values repeat under the same key. | ☐ |
| MOB-CRY-04 | Medium | Random numbers | Check the source used for tokens and keys. | A general-purpose generator is used. | ☐ |
| MOB-CRY-05 | Medium | Key derivation | Check salt, algorithm and work factor for PIN- or password-based keys. | Offline guessing is practical. | ☐ |
| MOB-CRY-06 | Medium | Integrity | Alter stored encrypted data and open it. | Changes are not detected. | ☐ |
| MOB-CRY-07 | High | Key reuse | Compare keys across devices and users. | All installations share a key. | ☐ |

**How to fix it**

- Use platform libraries with authenticated encryption and keys generated in hardware-backed storage.

**What the SOC should see**

A key shared by all installations means one compromised device affects everyone. Treat evidence of extraction as an incident.

#### PRV. Privacy

*MASVS-PRIVACY | CWE-359*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-PRV-01 | Medium | Data minimisation | Compare data collected with the feature's need. | Location, contacts or identifiers are collected without a purpose. | ☐ |
| MOB-PRV-02 | High | Third-party sharing | Capture traffic to analytics, advertising and crash services. | Personal data is sent without disclosure or consent. | ☐ |
| MOB-PRV-03 | Medium | Consent | Refuse consent and capture traffic again. | Collection continues after refusal. | ☐ |
| MOB-PRV-04 | Medium | Persistent identifiers | Check for hardware identifiers and fingerprinting. | Users can be tracked after a reset. | ☐ |
| MOB-PRV-05 | Medium | Crash reports | Force a crash on a sensitive screen in a test build. | The report contains personal data or tokens. | ☐ |
| MOB-PRV-06 | Medium | Store declarations | Compare the store privacy declaration with observed behaviour. | The declaration is inaccurate. | ☐ |
| MOB-PRV-07 | Medium | User control | Request deletion and export of data. | The option is missing or incomplete. | ☐ |

**How to fix it**

- Review every SDK for data flow before release and repeat after each update.

**What the SOC should see**

New outbound destinations in proxied build tests, tracked release by release.

### Part C. Communication and identity

#### NET. Network communication

*MASVS-NETWORK | CWE-295, CWE-319*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-NET-01 | High | Cleartext traffic | Capture all traffic, including SDKs and media. | Any request uses plain HTTP. | ☐ |
| MOB-NET-02 | Critical | Certificate validation | Intercept with an untrusted certificate, a wrong host name and an expired certificate. | The application connects. | ☐ |
| MOB-NET-03 | Medium | Pinning | On a test device that trusts your proxy, check whether pinning applies to all first-party hosts. | High-risk endpoints are not pinned where the threat model calls for it. | ☐ |
| MOB-NET-04 | Medium | Pin management | Review backup pins and the process for certificate change. | A certificate change would lock out users. | ☐ |
| MOB-NET-05 | Medium | Platform configuration | Review Android network security configuration and iOS transport security exceptions. | Broad exceptions weaken all connections. | ☐ |
| MOB-NET-06 | Medium | Non-HTTP channels | Check sockets, push, Bluetooth and custom protocols. | Sensitive data travels without protection. | ☐ |
| MOB-NET-07 | High | Traffic from background tasks | Leave the application idle and capture traffic. | Sensitive data is sent in the background unprotected. | ☐ |

**How to fix it**

- Use the platform's validation, permit no cleartext, and pin with backup pins where the risk justifies the cost.

**What the SOC should see**

Requests from clients whose TLS fingerprint does not match the real application.

#### AUT. Authentication and session

*MASVS-AUTH | CWE-287, CWE-613, CWE-308*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-AUT-01 | Critical | Server-side enforcement | Bypass each login screen locally and call the API. | The server relies on the application's decision. | ☐ |
| MOB-AUT-02 | High | Biometric binding | On a test device, check whether success unlocks a keystore key or only returns true. | The check can be bypassed by changing a return value. | ☐ |
| MOB-AUT-03 | High | Biometric enrolment change | Add a new fingerprint or face and open the application. | The new biometric is accepted without re-authentication. | ☐ |
| MOB-AUT-04 | High | PIN handling | Test attempt limits, storage and offline behaviour. | Unlimited attempts, or a PIN that can be checked offline. | ☐ |
| MOB-AUT-05 | High | Token lifetime and storage | Review access and refresh token lifetime and location. | Long-lived tokens are stored without hardware protection. | ☐ |
| MOB-AUT-06 | High | Token use on another device | Copy a test token to a second device. | The token works with no device binding or alert. | ☐ |
| MOB-AUT-07 | High | Session end | Log out, change the password and remove the device, then replay tokens. | Tokens still work. | ☐ |
| MOB-AUT-08 | High | Step-up | Attempt payment, payee change and PIN change in an existing session. | No additional authentication is required. | ☐ |
| MOB-AUT-09 | High | One-time codes | Test reuse, guessing limits, and binding to the transaction. | A code works twice or for a different action. | ☐ |
| MOB-AUT-10 | High | Device registration | Register a second device to the test account. | No notice, cooling period or approval applies. | ☐ |
| MOB-AUT-11 | Medium | Root or jailbreak plus biometrics | Repeat the biometric tests on a rooted test device. | Protection fails silently. | ☐ |

**How to fix it**

- Make every decision on the server, and bind tokens and biometrics to a key held in the device's secure hardware.

**What the SOC should see**

A token used by two devices, new device registration followed by a high-value action, and repeated PIN failures.

### Part D. Platform interaction and resilience

#### PLT. Platform interaction

*MASVS-PLATFORM | CWE-926, CWE-939, CWE-749*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-PLT-01 | High | Exported components | Call each exported component from a test application without permission. | It performs an action or returns data. | ☐ |
| MOB-PLT-02 | High | Content providers | Query providers for other data and test path and injection handling. | Private data is returned. | ☐ |
| MOB-PLT-03 | High | Intents and extras | Send unexpected and malicious extras to entry points. | Input reaches a sensitive action or crashes the application. | ☐ |
| MOB-PLT-04 | High | Pending intents | Check whether other applications can alter a pending intent. | An action runs with the application's identity. | ☐ |
| MOB-PLT-05 | High | Deep links | Open links with altered parameters, including logged-in actions. | A link triggers a sensitive action without confirmation. | ☐ |
| MOB-PLT-06 | Medium | Link verification | Check that app links and universal links are verified for the domain. | Another application can claim the link. | ☐ |
| MOB-PLT-07 | High | WebView settings | Review JavaScript, file access, mixed content and debugging flags. | Settings are broader than the feature needs. | ☐ |
| MOB-PLT-08 | Critical | JavaScript bridge | From a page you control in a test build, call exposed native functions. | Untrusted content reaches native functions. | ☐ |
| MOB-PLT-09 | High | WebView navigation | Try to load an external address through links and parameters. | Any origin loads inside the application. | ☐ |
| MOB-PLT-10 | Medium | Task hijacking and overlays | Test launch mode settings and overlay protection on payment screens. | Another application can place itself on top. | ☐ |
| MOB-PLT-11 | Medium | Custom keyboards | Check input fields for passwords and card numbers. | Third-party keyboards are allowed on sensitive fields. | ☐ |
| MOB-PLT-12 | Medium | App extensions and widgets | Check data shared through app groups. | An extension exposes more than its purpose needs. | ☐ |

**How to fix it**

- Export nothing by default, validate every inbound parameter, and load only first-party content in WebViews that have a bridge.

**What the SOC should see**

Sensitive API calls that arrive without the screens that normally precede them.

#### RSL. Tamper resistance

*MASVS-RESILIENCE | CWE-693*

Resilience controls slow an attacker down. They do not replace server-side security, so rate a gap here by what it protects. A banking application needs more than a news reader.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-RSL-01 | Medium | Root and jailbreak detection | Run on a rooted test device with and without hiding tools. | Detection is absent, or has no effect on risk decisions. | ☐ |
| MOB-RSL-02 | Medium | Debugger and instrumentation detection | Attach a debugger and an instrumentation tool to the test build. | The application runs unchanged and nothing is reported. | ☐ |
| MOB-RSL-03 | High | Repackaging | Re-sign a modified test build and use it with the real API. | The server cannot tell the difference. | ☐ |
| MOB-RSL-04 | High | Attestation on the server | Remove or replay the platform attestation result. | The server accepts missing, stale or replayed results. | ☐ |
| MOB-RSL-05 | Medium | Emulator detection | Run high-risk flows on an emulator. | Automation at scale is possible with no signal. | ☐ |
| MOB-RSL-06 | Low | Obfuscation | Judge how easily sensitive logic can be read. | Fraud or licence logic is readable at once. | ☐ |
| MOB-RSL-07 | Medium | Runtime integrity response | Trigger each detection and watch the back end. | The event never reaches the server. | ☐ |

**How to fix it**

- Verify attestation on the server with a fresh nonce and feed device signals into fraud decisions.

**What the SOC should see**

Attestation failures by version and region, and accounts used from rooted or emulated devices.

#### BKD. Back end and business logic

*OWASP API Security Top 10 | CWE-602, CWE-639*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MOB-BKD-01 | High | API authorisation | Run the object, property and function tests from the API guide with mobile tokens. | Any test fails. | ☐ |
| MOB-BKD-02 | High | Mobile-only endpoints | Compare mobile and web versions of each function. | The mobile version has weaker checks. | ☐ |
| MOB-BKD-03 | High | Client-side limits | Change limits, prices and feature flags in transit. | The server accepts them. | ☐ |
| MOB-BKD-04 | High | Offline mode | Change data while offline and synchronise. | Altered records are accepted. | ☐ |
| MOB-BKD-05 | High | In-app purchase validation | Submit a forged, reused or test receipt. | The purchase is granted. | ☐ |
| MOB-BKD-06 | Medium | Push messages | Check who can send pushes and whether tokens can be linked to another user. | Messages can be sent to other users. | ☐ |
| MOB-BKD-07 | Medium | Location and device trust | Send false location and device values. | Decisions rely on values the client can choose. | ☐ |

**How to fix it**

- Treat the application as untrusted, and repeat every rule on the server.

**What the SOC should see**

Transactions that skip normal screens, and impossible device or location changes.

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
| Title | Biometric login can be bypassed because success is only a true or false value |
| Reference | MOB-AUT-02, MASVS-AUTH, CWE-287 |
| Severity | High. Needs an unlocked or rooted device, gives full account access |
| Description | The application reads a saved token after the biometric prompt returns success. The token is not protected by a key that needs the biometric. |
| Recommendation | Protect the token with a hardware-backed key that requires user authentication for each use, and require step-up for payments. |
| Detection | None. Suggested signal: token use from a device whose attestation result changed. |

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

- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [Android security guidance](https://developer.android.com/privacy-and-security/security-tips)
- [Apple platform security](https://support.apple.com/guide/security/welcome/web)

Framework and CWE references in each chapter are the closest common match. Choose the most specific one for each finding.

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

Previous: [API](api.md) | [All guides](README.md) | Next: [Network and infrastructure](network.md)
