# 🕸️ Web Application Penetration Testing Guide

**396 test cases in 36 chapters. Read the whole guide on this page, or take a copy.**

[Download PDF](downloads/Web-Application-Penetration-Testing-Guide.pdf) | [Download Word](downloads/Web-Application-Penetration-Testing-Guide.docx?raw=true) | [All guides](README.md) | Next: [API](api.md)

**Author:** Rizwan Ahmed | **Version:** 1.0 | **Date:** 27 December 2026

> For authorised testing only. Get written permission before you test anything you do not own.

<details open>
<summary><b>Contents</b></summary>

- [1. About this guide](#1-about-this-guide)
- [2. Before you start](#2-before-you-start)
- [3. Method](#3-method)
- [4. Test cases](#4-test-cases)
  - [Part A. Reconnaissance and configuration](#part-a-reconnaissance-and-configuration)
    - [REC. Reconnaissance and attack surface mapping](#rec-reconnaissance-and-attack-surface-mapping)
    - [CFG. Security headers, TLS and platform configuration](#cfg-security-headers-tls-and-platform-configuration)
  - [Part B. Identity, authentication and session](#part-b-identity-authentication-and-session)
    - [REG. Registration](#reg-registration)
    - [AUT. Authentication](#aut-authentication)
    - [MFA. Multi-factor authentication](#mfa-multi-factor-authentication)
    - [SES. Session management](#ses-session-management)
    - [PWD. Forgotten password and account recovery](#pwd-forgotten-password-and-account-recovery)
    - [OAU. OAuth 2.0 and OpenID Connect](#oau-oauth-20-and-openid-connect)
    - [SSO. SAML and enterprise single sign-on](#sso-saml-and-enterprise-single-sign-on)
    - [JWT. JSON Web Tokens](#jwt-json-web-tokens)
    - [CAP. CAPTCHA and anti-automation](#cap-captcha-and-anti-automation)
  - [Part C. Authorisation and account features](#part-c-authorisation-and-account-features)
    - [ACC. Access control and IDOR](#acc-access-control-and-idor)
    - [ACT. My account and profile](#act-my-account-and-profile)
  - [Part D. Input handling and server-side flaws](#part-d-input-handling-and-server-side-flaws)
    - [SQL. SQL and NoSQL injection](#sql-sql-and-nosql-injection)
    - [XSS. Cross-site scripting](#xss-cross-site-scripting)
    - [CSR. Cross-site request forgery](#csr-cross-site-request-forgery)
    - [RED. Open redirection](#red-open-redirection)
    - [HST. Host header and HTTP request handling](#hst-host-header-and-http-request-handling)
    - [SSR. Server-side request forgery](#ssr-server-side-request-forgery)
    - [XXE. XML and XXE](#xxe-xml-and-xxe)
    - [CMD. Command, template and code injection](#cmd-command-template-and-code-injection)
    - [FIL. File upload](#fil-file-upload)
  - [Part E. APIs and modern components](#part-e-apis-and-modern-components)
    - [API. REST APIs and web services](#api-rest-apis-and-web-services)
    - [GQL. GraphQL](#gql-graphql)
    - [WSK. WebSockets](#wsk-websockets)
    - [COR. CORS and cross-origin messaging](#cor-cors-and-cross-origin-messaging)
    - [CMS. WordPress and CMS platforms](#cms-wordpress-and-cms-platforms)
    - [SCA. Software supply chain and third-party code](#sca-software-supply-chain-and-third-party-code)
    - [LLM. AI and LLM features](#llm-ai-and-llm-features)
  - [Part F. Business logic by sector](#part-f-business-logic-by-sector)
    - [LOG. General business logic and race conditions](#log-general-business-logic-and-race-conditions)
    - [ECO. E-commerce: purchase, cart, order and wish list](#eco-e-commerce-purchase-cart-order-and-wish-list)
    - [BNK. Banking and financial services](#bnk-banking-and-financial-services)
    - [CON. Contact, feedback and support forms](#con-contact-feedback-and-support-forms)
  - [Part G. Resilience, cryptography and operations](#part-g-resilience-cryptography-and-operations)
    - [DOS. Denial of service](#dos-denial-of-service)
    - [CRY. Cryptography and data protection](#cry-cryptography-and-data-protection)
    - [ERR. Error handling, logging and detection](#err-error-handling-logging-and-detection)
- [5. Rating and reporting](#5-rating-and-reporting)
- [6. Closure checklist](#6-closure-checklist)
- [7. Coverage against the OWASP Top 10:2025](#7-coverage-against-the-owasp-top-102025)
- [8. References](#8-references)

</details>

## 1. About this guide

This guide is a working checklist for testing web applications, APIs and the business processes behind them. It holds **396 test cases in 36 chapters**. Each case states what to test, how to test it and what a failure looks like. Each chapter closes with the fixes to recommend and the signals a security operations team should expect to see.

That last part is deliberate. A penetration test answers two questions: can this be exploited, and would anyone have noticed? Most checklists cover only the first.

**Who it is for.** Penetration testers and application security engineers use it to plan and record coverage. Developers and architects use the remediation notes. SOC analysts and detection engineers use the detection notes to turn findings into monitoring. Delivery managers use the scoping, reporting and closure sections to run the engagement.

**What it is not.** It does not replace judgement. A tester who completes every row and never asks how the business could lose money has not finished.

### How to read a test case

| Column | Meaning |
|---|---|
| ID | Stable reference for reports and trackers, for example `ACC-01` |
| Severity | Typical upper rating if the test fails. Rate the real finding in context |
| Test | What is being examined |
| How to test | A safe procedure that gives a clear answer |
| Fails if | The condition that makes it a finding |
| Done | Tick when tested. Record Pass, Fail or Not applicable in your tracker |

## 2. Before you start

### Authorisation

Do not send a single packet without written permission from someone entitled to give it. Testing without it is a criminal offence in most countries, whatever the intention. Confirm the following before day one:

- A signed authorisation letter naming the targets, dates, source addresses and testers
- Consent from hosting, cloud, CDN, payment and other third-party providers where their terms require it
- Rules of engagement covering permitted techniques, excluded systems, testing hours and data handling
- Emergency contacts on both sides, with an agreed way to stop the test at once
- An agreed approach to the SOC: whether it is informed, and how test traffic will be told apart from a real attack

### Scoping questions worth asking

| Area | Question |
|---|---|
| Targets | Which domains, APIs, mobile back ends and environments are included? Which look related but belong to somebody else? |
| Roles | How many roles exist, and can we have two accounts for each, in two tenants where relevant? |
| Data | Is there live customer data in the test environment? What must never be copied out? |
| Functions | Which actions are irreversible, cost money or notify real customers? |
| Controls | Is there a WAF, bot control or rate limit in front? Will our source be allow-listed for part of the test? |
| Change | Will the application be frozen during the test? Who tells us about releases? |
| Compliance | Is the test evidence for a standard such as PCI DSS or ISO 27001, and what must the report contain? |

### Rules that keep the test safe

- Prove the flaw with the least impact possible, then stop. A version string is as convincing as a full table.
- Use your own test accounts as both attacker and victim.
- Mark test data with a unique tag, keep a list of everything created, and remove it at the end.
- Encrypt evidence, mask personal data in screenshots, and delete it on the agreed date.
- Report critical findings the same day by phone and secure message. Do not hold them for the final report.
- If you find signs of an earlier compromise, stop, preserve what you saw and call the client contact.

## 3. Method

| Phase | Purpose | Main chapters | Output |
|---|---|---|---|
| 1. Plan | Agree scope, rules and access | Section 2 | Signed authorisation, test plan |
| 2. Discover | Map assets, technology and functions | REC, CFG | Asset list, role and function matrix |
| 3. Examine identity | Test who gets in and how sessions behave | REG to CAP | Identity findings |
| 4. Examine authority | Test what each user may do | ACC, ACT | Completed access matrix |
| 5. Examine input | Test how data is processed | SQL to CMS | Technical findings |
| 6. Examine logic | Test how the business could be cheated | LOG to CON | Logic findings |
| 7. Examine resilience | Test limits, cryptography and visibility | DOS to ERR | Detection gap list |
| 8. Report and retest | Explain, support fixes and confirm closure | Sections 5 and 6 | Report, retest letter |

### A sensible order when time is short

Access control, authentication, business logic and injection are where the most damaging findings usually sit. If the window is cut, protect time for ACC, AUT, PWD, the sector chapter that applies, SQL and SSR before spending hours on headers.

### Useful tools

Tools find candidates. A person confirms findings.

| Purpose | Tools |
|---|---|
| Proxy and API clients | Burp Suite, OWASP ZAP, Caido, Postman, Bruno, InQL |
| Recon | Amass, Subfinder, httpx, Nmap, Shodan, Censys |
| Discovery and scanning | ffuf, Feroxbuster, Arjun, LinkFinder, Nuclei |
| Injection and identity | sqlmap, DOM Invader, Burp Collaborator, Interactsh, SAML Raider, jwt_tool, Autorize |
| TLS, components and CMS | testssl.sh, sslyze, Retire.js, OWASP Dependency-Check, WPScan |

## 4. Test cases

### Part A. Reconnaissance and configuration

#### REC. Reconnaissance and attack surface mapping

*OWASP Top 10:2025: A02, A03 | WSTG INFO-01 to INFO-10, CONF-04, CONF-10, CONF-11 | CWE-200, CWE-538*

Recon decides the quality of everything that follows. Most serious findings on mature targets come from assets the client forgot it owned: an old staging host, an acquired company's portal, or an API version nobody retired. Work from passive to active, and confirm ownership with the client before touching anything that was not named in the scope.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| REC-01 | Low | Technology fingerprinting | Identify web server, framework, CMS, language and database from headers, cookies, error pages, favicon hash and static file paths. Cross-check with Wappalyzer or WhatWeb. | Exact versions are disclosed, or a component is out of support or has a known CVE. | ☐ |
| REC-02 | Medium | Subsidiaries and acquisitions | Review company filings, press releases, certificate organisation fields and shared analytics IDs to list related domains. Send the list to the client for scope confirmation. | An in-scope business unit runs an unmanaged or unpatched application. | ☐ |
| REC-03 | Low | Reverse WHOIS and reverse DNS | Pivot on registrant details, name servers and PTR records to find sibling domains. | Unknown production or test assets surface that are missing from the client inventory. | ☐ |
| REC-04 | Low | ASN and IP space | Map the organisation to its ASNs and netblocks with BGP and RIR data. Separate owned ranges from shared cloud ranges. | Hosts respond in owned ranges that nobody claims. | ☐ |
| REC-05 | Medium | Port and service scan | Run a full TCP scan and a targeted UDP scan at an agreed rate. Follow with service detection on open ports. | Databases, admin consoles, message brokers or remote access services are reachable from the internet. | ☐ |
| REC-06 | Medium | Subdomain enumeration and brute force | Combine certificate transparency logs, passive DNS and resolver-based brute forcing. Resolve, deduplicate and check for wildcard DNS. | Development, UAT or legacy hosts are exposed without equivalent controls. | ☐ |
| REC-07 | High | Subdomain takeover | Look for CNAME, NS or MX records pointing at deprovisioned cloud or SaaS resources. Prove it from the provider's error fingerprint, and claim the resource only with written approval. | A dangling record can be claimed by a third party. | ☐ |
| REC-08 | Medium | Search engine discovery | Use operators such as `site:`, `filetype:`, `inurl:` and `intitle:` to find indexed documents, login pages and error output. | Confidential files, internal hostnames or session-bearing URLs are indexed. | ☐ |
| REC-09 | Medium | Internet scan data | Query Shodan, Censys and similar services for the client's certificates, favicon hashes and banners. | Origin servers behind the CDN or WAF are identifiable and directly reachable. | ☐ |
| REC-10 | High | Source code repositories | Search public repositories, gists and commit history for the client's domains, package names and key prefixes. Include employees' personal accounts where scope permits. | Live credentials, API keys, internal URLs or configuration files are public. | ☐ |
| REC-11 | High | JavaScript analysis | Collect all bundles and source maps. Extract endpoints, feature flags, hidden parameters and hard-coded secrets. | Secrets with server-side privilege are embedded, or undocumented admin endpoints are revealed. | ☐ |
| REC-12 | Medium | Directory and file enumeration | Use wordlists matched to the technology. Compare response length and content as well as status codes. | Backups, `.git`, `.env`, configuration or unauthenticated admin paths are served. | ☐ |
| REC-13 | Medium | Parameter discovery | Fuzz for unlinked query, body, header and cookie parameters, watching for changes in length, timing or content. | Hidden parameters such as `debug` or `role` alter application behaviour. | ☐ |
| REC-14 | Low | Archived content | Pull historical URLs from the Wayback Machine and other crawl archives, then replay them against the live host. | Retired endpoints still work, or archived pages contain tokens or personal data. | ☐ |
| REC-15 | Low | Broken link hijacking | Check outbound links, script sources and social profile links for expired domains or unclaimed accounts. | An expired domain is still loaded as a script or trusted link. | ☐ |
| REC-16 | Medium | Template-based scanning | Run Nuclei or an equivalent with templates reviewed in advance. Exclude intrusive templates and validate each hit by hand. | A scanner match is manually confirmed as exploitable. | ☐ |
| REC-17 | High | Cloud storage exposure | Derive bucket, blob and container names from recon data. Test anonymous list, read and write separately, using a harmless marker file for write. | Anonymous users can list, read or write objects. | ☐ |
| REC-18 | Low | Metafiles and well-known paths | Review `robots.txt`, `sitemap.xml`, `security.txt` and `/.well-known/`. | Sensitive paths are advertised, or no contact exists for vulnerability reports. | ☐ |

**How to fix it**

- Maintain a continuously reconciled external asset inventory with a named owner for every host, domain and bucket.
- Delete DNS records before deprovisioning the resource they point to.
- Scan repositories and build artefacts for secrets, and rotate anything that was ever public. Removing the commit is not enough.

**What the SOC should see**

Bursts of 404 responses from one source, sequential path requests, scanner user agents, and certificate transparency alerts for unexpected names under the client's domains.

#### CFG. Security headers, TLS and platform configuration

*OWASP Top 10:2025: A02, A04 | WSTG CONF-01 to CONF-07, CLNT-09, CRYP-01 | CWE-1188, CWE-319, CWE-1021*

Header findings are easy to raise and easy to overrate. Report them in proportion: a missing header matters most when it removes the last defence against a weakness you can actually show.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CFG-01 | Medium | Content Security Policy | Read the policy and test it. Look for `unsafe-inline`, `unsafe-eval`, wildcards, and allow-listed hosts that serve user content or JSONP. | The policy is absent, or an allowed source lets injected script run. | ☐ |
| CFG-02 | Medium | Clickjacking | Frame sensitive pages from another origin. Check `frame-ancestors` first and `X-Frame-Options` for older clients. | A state-changing page renders inside a foreign frame. | ☐ |
| CFG-03 | Medium | HSTS | Confirm `Strict-Transport-Security` over HTTPS with a long `max-age` and `includeSubDomains` where appropriate. | The header is missing or short lived, leaving users open to downgrade on first contact. | ☐ |
| CFG-04 | Low | Referrer Policy | Check what is sent to third parties from pages with identifiers or tokens in the URL. | Full URLs containing sensitive values leak to other origins. | ☐ |
| CFG-05 | Low | MIME sniffing | Confirm `X-Content-Type-Options: nosniff` and correct content types on user-supplied files. | The browser interprets uploaded content as script or HTML. | ☐ |
| CFG-06 | Medium | Cache control | Log out, press Back, and inspect proxy and browser caches for authenticated pages. | Sensitive responses are stored because `no-store` is missing. | ☐ |
| CFG-07 | Low | Obsolete headers | Check for `X-XSS-Protection` and `Public-Key-Pins`. Both are retired; the first should be `0` or absent and the second removed. | Legacy headers are relied on as a control in place of CSP or certificate monitoring. | ☐ |
| CFG-08 | Medium | TLS configuration | Run testssl.sh or sslyze. Check protocol versions, cipher suites, certificate chain, expiry and hostname match. | TLS 1.0 or 1.1, weak ciphers or an invalid chain is accepted. | ☐ |
| CFG-09 | Medium | HTTP methods | Send `OPTIONS`, `PUT`, `DELETE`, `TRACE` and arbitrary verbs. Try method override headers. | An unexpected method succeeds or skips authorisation. | ☐ |
| CFG-10 | High | Exposed admin and debug interfaces | Check for framework consoles, actuator endpoints, `phpinfo()` pages, profilers and default admin paths. | The interface is reachable without authentication or discloses secrets and configuration. | ☐ |
| CFG-11 | High | Default credentials | Try vendor defaults on every identified product, within the agreed attempt limit. | Any default account works. | ☐ |
| CFG-12 | Medium | Directory listing and stray files | Request directories without an index and common backup suffixes such as `.bak`, `.old`, `.zip` and `~`. | Listings, source code or backups are returned. | ☐ |
| CFG-13 | High | Origin bypass of CDN or WAF | Request the application directly on the origin address with the correct Host header. | The origin answers clients other than the CDN. | ☐ |

**How to fix it**

- Manage headers and TLS centrally at the edge, and test them in the deployment pipeline.
- Restrict the origin to CDN address ranges, or better, use authenticated origin pulls.

**What the SOC should see**

Requests reaching the origin from non-CDN addresses, access to admin paths from external networks, and unusual HTTP verbs.

### Part B. Identity, authentication and session

#### REG. Registration

*OWASP Top 10:2025: A07, A06 | WSTG IDNT-01 to IDNT-05, ATHN-07 | CWE-287, CWE-521, CWE-204*

Registration is the one authentication feature open to everyone. Flaws here lead to duplicate identities, pre-hijacked accounts and mass abuse.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| REG-01 | High | Duplicate registration | Register an existing email or username again, varying case, trailing spaces, dots, plus tags and Unicode lookalikes. | The existing account is overwritten, merged or duplicated. | ☐ |
| REG-02 | Medium | Username reuse | Delete an account, then register the same username. Check whether old data, roles or links attach to it. | The new user inherits the previous owner's data or privileges. | ☐ |
| REG-03 | Medium | Weak password policy | Try short, common and breached passwords, and the username itself. Test very long passphrases for silent truncation. | Weak or known-breached passwords are accepted, or input is truncated. | ☐ |
| REG-04 | High | Email verification | Skip the verification step, reuse a link, tamper with its identifier, and change the email after the link is issued. | Unverified accounts gain full function, or one link verifies a different address. | ☐ |
| REG-05 | Low | Disposable email addresses | Register with a throwaway domain and assess the business effect, for example on trial credits. | Free benefits can be harvested at scale. | ☐ |
| REG-06 | High | Registration over HTTP | Request the form and its submission endpoint over plain HTTP. | The form is served or accepted without TLS. | ☐ |
| REG-07 | Medium | Reserved path collision | If profiles live at `/username`, register names matching real routes such as `images`, `contact` or `portfolio`. | The profile replaces or shadows an application route. | ☐ |
| REG-08 | High | Mass assignment at sign-up | Add fields such as `role`, `isAdmin`, `tenantId` or `verified` to the request. | The server stores attributes the user should not control. | ☐ |
| REG-09 | Medium | Account enumeration at sign-up | Compare messages, status codes and timing for known and unknown emails. | The response reveals whether an account exists. | ☐ |
| REG-10 | Medium | Automated registration | Submit many registrations at the agreed rate without solving the challenge. | There is no throttle, challenge or anomaly control. | ☐ |
| REG-11 | Medium | Stored input in profile fields | Place inert markup in the name fields and view it in emails, admin screens and exports. | Markup executes or alters the output anywhere downstream. | ☐ |

**How to fix it**

- Canonicalise identifiers before the uniqueness check, and enforce uniqueness in the database.
- Bind verification tokens to one account and one address, expire them quickly, and allow a single use.
- Screen passwords against breached lists and favour length over composition rules.

**What the SOC should see**

Registration spikes by network or device, clusters of disposable domains, and new accounts that touch privileged endpoints within minutes.

#### AUT. Authentication

*OWASP Top 10:2025: A07 | WSTG ATHN-01 to ATHN-10, IDNT-04 | CWE-287, CWE-307, CWE-204, CWE-620*

Agree lockout thresholds and test accounts before starting. An unplanned lockout of real users is an incident that you caused.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| AUT-01 | Medium | Username enumeration | Compare login, reset and registration responses for valid and invalid users: text, length, status, redirects and timing. | Valid users can be told apart from invalid ones. | ☐ |
| AUT-02 | Critical | Injection in login fields | Test username and password for SQL, NoSQL and LDAP injection with harmless syntax probes first. | Authentication is bypassed, or the query structure changes. | ☐ |
| AUT-03 | High | Missing re-authentication | Change email, password and MFA settings from an active session without giving the current password or a step-up factor. | A borrowed session can take permanent control of the account. | ☐ |
| AUT-04 | Critical | Direct access to protected resources | Replay authenticated requests with cookies and tokens removed, page by page and API by API. | Protected content or actions are available without authentication. | ☐ |
| AUT-05 | High | Credentials in transit | Inspect login, reset and API authentication traffic for plain HTTP or credentials in URLs. | Credentials travel unencrypted or land in logs and history. | ☐ |
| AUT-06 | Medium | HTTP and HTTPS both served | Load the login page over HTTP and submit it. Check that the redirect happens before any form is shown. | The HTTP login page works. | ☐ |
| AUT-07 | High | Brute force and lockout | On a test account, send failures up to the agreed limit, then a correct login. Repeat slowly to test time-window logic. | No lockout, delay or challenge appears, or a slow attack is never detected. | ☐ |
| AUT-08 | Medium | Rate limit keying | Repeat with a changed user agent, mobile client, `X-Forwarded-For` value, letter case, trailing null byte or whitespace, and via the mobile API. | Changing a client-controlled value resets the counter. | ☐ |
| AUT-09 | High | Password spraying | Try one agreed weak password across the supplied test accounts. | Only per-account limits exist, so a spray goes unnoticed. | ☐ |
| AUT-10 | Medium | Contextual password guessing | Build a short list from public site content, for example with CeWL, and test it against designated accounts only. | Company or product terms are accepted as passwords. | ☐ |
| AUT-11 | Medium | Lockout as denial of service | Lock a test account, then assess whether an outsider could do the same to any user. | Known usernames can be locked indefinitely by an anonymous party. | ☐ |
| AUT-12 | High | Response manipulation | Change a failed response to a success in the proxy and continue. | The client proceeds and the server honours later requests. | ☐ |
| AUT-13 | Medium | Remember me | Inspect the persistent token for predictability, lifetime, and revocation at logout and password change. | The token is guessable, eternal, or survives a password change. | ☐ |
| AUT-14 | High | Alternate channels | Compare the mobile API, legacy portal, partner API and help desk process with the main login. | One channel lacks MFA, lockout or logging. | ☐ |
| AUT-15 | Medium | Passkeys and WebAuthn | Check that the challenge is single use, origin and RP ID are verified, and that fallback is not weaker than the primary factor. | An assertion can be replayed, or fallback reduces to an emailed link without controls. | ☐ |

**How to fix it**

- Return one generic message with uniform timing for every authentication failure.
- Combine per-account, per-source and global velocity limits, keyed on values the client cannot choose.
- Offer phishing-resistant MFA and require step-up for sensitive changes.

**What the SOC should see**

Many accounts failing from one source, one account failing from many sources, success straight after a run of failures, and changes to MFA followed by a payout or export.

#### MFA. Multi-factor authentication

*OWASP Top 10:2025: A07 | WSTG ATHN-04, ATHN-10 | CWE-287, CWE-308, CWE-307*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| MFA-01 | High | Response and status manipulation | Alter the body or status code of a failed code check and continue the flow. | The server grants a full session on the client's word. | ☐ |
| MFA-02 | Critical | Skipping the second step | After the password step, request an authenticated page directly. | The pre-MFA session already has full access. | ☐ |
| MFA-03 | High | Code leaked in a response | Inspect all responses, headers and scripts when a code is requested. | The code or its seed is returned to the client. | ☐ |
| MFA-04 | High | Code reuse | Submit a used code again, in the same session and in another. | A code works more than once. | ☐ |
| MFA-05 | High | Brute force of the code | Send incorrect codes up to the agreed cap. Check whether resending resets the counter. | Attempts are unlimited, or the limit resets on resend. | ☐ |
| MFA-06 | Critical | Code not bound to the user | Use a valid code issued to account A in account B's flow. | The code is accepted for a different user. | ☐ |
| MFA-07 | High | Null, blank and default codes | Submit an empty value, `null`, `000000`, an array, and no parameter at all. | Any of these pass validation. | ☐ |
| MFA-08 | High | Disabling MFA | Attempt to turn MFA off without step-up, by CSRF, and through the API. | MFA is removed without proof of the second factor. | ☐ |
| MFA-09 | Medium | Backup codes | Check length, single use, regeneration and display. | Codes are predictable, reusable, or shown again later. | ☐ |
| MFA-10 | Medium | Push fatigue | Send repeated push prompts to a test device. | There is no number matching, rate limit or alert. | ☐ |
| MFA-11 | Medium | Trusted device token | Copy the trusted device cookie to another browser and account. | Trust transfers between devices or users. | ☐ |
| MFA-12 | Medium | Sessions that predate MFA | Enable MFA while a second session is active. | Older sessions continue without challenge. | ☐ |

**How to fix it**

- Hold MFA state on the server, and issue the authenticated session only after both factors succeed.
- Bind each code to user, session and purpose, with a short life and a strict attempt cap.

**What the SOC should see**

Repeated code failures, bursts of push prompts, and MFA disabled or re-enrolled from a new device.

#### SES. Session management

*OWASP Top 10:2025: A07, A01 | WSTG SESS-01 to SESS-09 | CWE-384, CWE-613, CWE-614, CWE-1004*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| SES-01 | Low | Find the real session token | Remove cookies one at a time until the session breaks. Record which value carries authority. | Several overlapping tokens exist with inconsistent invalidation. | ☐ |
| SES-02 | Medium | Token decoding | Decode values with Base64, hex and URL decoding. Look for structure, user data and timestamps. | The token contains meaningful or modifiable data. | ☐ |
| SES-03 | High | Token tampering | Change one byte at a time and resubmit to learn which parts are validated. | Modified tokens are accepted, or parts are ignored. | ☐ |
| SES-04 | High | Token predictability | Collect a large sample and run Burp Sequencer. Where names can be chosen, compare tokens for near-identical accounts such as `A`, `AA`, `AAB`. | Tokens correlate with user data, time or sequence. | ☐ |
| SES-05 | High | User data in cookies | Replace identifiers or role values with those of a second test user. | The server trusts the cookie and switches identity or role. | ☐ |
| SES-06 | Medium | Cookie attributes | Check `Secure`, `HttpOnly`, `SameSite`, `Domain`, `Path` and the `__Host-` prefix. | A session cookie is readable by script, sent over HTTP or shared with all subdomains. | ☐ |
| SES-07 | Medium | Expiry and idle timeout | Record the cookie lifetime, then replay the token after the idle and absolute limits. | The timeout exists only in the browser. | ☐ |
| SES-08 | High | Session fixation | Compare the token before and after login. Try to plant a known token beforehand. | The token does not change at authentication. | ☐ |
| SES-09 | Medium | Replay from another context | Replay the token from a second IP address and device. Record the behaviour as a risk decision, since mobile users change address. | High-value functions accept a token from a new context with no step-up. | ☐ |
| SES-10 | Low | Concurrent sessions | Log in from two devices. Check policy, visibility and the ability to revoke. | Users cannot see or end other sessions where the business requires it. | ☐ |
| SES-11 | High | Invalidation on security events | Hold a second session, then change email, password and MFA status. | The second session survives. | ☐ |
| SES-12 | High | Logout | Log out and replay the old token against an API. | The token still works. | ☐ |
| SES-13 | Medium | Session puzzling | Start a multi-step flow such as reset, then visit authenticated pages. | State set by one flow grants access in another. | ☐ |
| SES-14 | Medium | Tokens in browser storage | Inspect local storage, session storage and IndexedDB. | Long-lived tokens are available to any injected script. | ☐ |

**How to fix it**

- Use the framework's session manager, rotate at login and at each privilege change, and revoke on the server.
- Set `Secure`, `HttpOnly` and `SameSite`, and avoid the `Domain` attribute unless it is needed.

**What the SOC should see**

One session identifier used from distant locations or different user agents, and activity after a logout event.

#### PWD. Forgotten password and account recovery

*OWASP Top 10:2025: A07 | WSTG ATHN-08, ATHN-09, SESS-06 | CWE-640, CWE-613*

Recovery is a second login that skips the password. Test it with the same rigour as the first.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| PWD-01 | High | Token uniqueness and entropy | Request many tokens for a test account, including parallel requests, and compare them. | Tokens repeat, increase in sequence, or derive from time or user data. | ☐ |
| PWD-02 | Medium | Token expiry | Use a link after its stated lifetime. | An old link still resets the password. | ☐ |
| PWD-03 | High | Token reuse | Use the link twice. | The second use succeeds. | ☐ |
| PWD-04 | Medium | Superseded tokens | Request two links and use the first. | The older link is still valid. | ☐ |
| PWD-05 | Critical | Changing another user's password | Alter the email, user ID or account parameter in each step while holding a token for your own account. | The password of a different account is changed. | ☐ |
| PWD-06 | High | Tampering with date or expiry values | If the link carries a date, time or expiry, change it. | Client-supplied time extends the token. | ☐ |
| PWD-07 | High | Host header poisoning | Send the reset request with a changed `Host` or `X-Forwarded-Host` value, for your own test account. | The emailed link points to the supplied host. | ☐ |
| PWD-08 | Medium | Token leakage | Check the `Referer` sent to third parties, analytics calls and logs when the reset page opens. | The token reaches another party. | ☐ |
| PWD-09 | High | Reset over HTTP | Inspect the link scheme and the submission endpoint. | The token travels without TLS. | ☐ |
| PWD-10 | Medium | Security questions | Count permitted guesses and judge how discoverable the answers are. | Unlimited guesses are allowed, or public facts are enough. | ☐ |
| PWD-11 | Medium | Password policy at reset | Apply the weak password tests here, plus a value made only of spaces. | The reset path is weaker than registration. | ☐ |
| PWD-12 | High | Old password displayed | Read the page, response and email after the reset. | Any password is shown or emailed, which implies reversible storage. | ☐ |
| PWD-13 | High | Sessions after reset | Keep a session open, reset the password, then use it. | The existing session continues. | ☐ |
| PWD-14 | Medium | Reset request flooding | Request resets repeatedly up to the agreed cap. | There is no throttle, so mailboxes can be flooded. | ☐ |
| PWD-15 | Medium | Enumeration at reset | Compare responses for known and unknown addresses. | The response confirms the account. | ☐ |

**How to fix it**

- Use a random single-use token of at least 128 bits, stored hashed, bound to the account and short lived.
- Build links from a configured base URL and never from the request.

**What the SOC should see**

Reset requests across many accounts from one source, and reset followed by an MFA change or new payee.

#### OAU. OAuth 2.0 and OpenID Connect

*OWASP Top 10:2025: A07, A01 | WSTG ATHN-04, ATHZ-02 (extended) | CWE-601, CWE-352, CWE-287*

Four roles are involved. The **resource owner** is the user, the **client** is the application asking for access, the **authorisation server** issues tokens, and the **resource server** holds the data. In the usual code flow the client sends `client_id`, `redirect_uri`, `scope`, `state` and a PKCE challenge; receives a `code`; then exchanges it, with `client_secret` where the client is confidential, for an `access_token` and possibly a `refresh_token`.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| OAU-01 | Critical | Unvalidated redirect URI | Replace `redirect_uri` with a domain you control. | The code or token is delivered to it. | ☐ |
| OAU-02 | High | Loose subdomain matching | Try other subdomains, and look for takeover or open redirect on any that are accepted. | Any subdomain is accepted. | ☐ |
| OAU-03 | High | Unvalidated path | Keep the host and change the path, aiming at a page with an open redirect. | The code can be forwarded off site. | ☐ |
| OAU-04 | High | Leak through Referer | Land the code on a page that loads third-party content. | The code appears in an outbound `Referer`. | ☐ |
| OAU-05 | High | Weak pattern matching | Test prefixes, suffixes, user-info syntax, encoded characters after the host, and lookalike names containing the allowed keyword. | The parser and the validator disagree on the host. | ☐ |
| OAU-06 | High | Code reuse | Exchange the same code twice. | The second exchange works, or tokens from the first are not revoked. | ☐ |
| OAU-07 | Medium | Code strength and rate limit | Review length and randomness, and test the token endpoint's throttle. | Codes are guessable or attempts are unlimited. | ☐ |
| OAU-08 | High | Code bound to client | Redeem a code issued to client X with client Y's credentials. | The exchange succeeds. | ☐ |
| OAU-09 | High | Client secret validation | Omit, blank or alter `client_secret` for a confidential client. | Tokens are still issued. | ☐ |
| OAU-10 | High | State missing, static or ignored | Remove `state`, reuse an old value, and swap it between sessions. | The callback completes, which allows login CSRF or account linking. | ☐ |
| OAU-11 | High | PKCE enforcement | Omit the challenge, downgrade to `plain`, and send a wrong verifier. | The flow completes without a matching verifier. | ☐ |
| OAU-12 | Medium | Implicit flow in use | Look for `response_type=token` and tokens in URL fragments. | Tokens are exposed to history and scripts. | ☐ |
| OAU-13 | High | Scope escalation | Request more scope at authorisation, exchange and refresh. | Extra scope is granted without consent. | ☐ |
| OAU-14 | Critical | ID token validation | Alter issuer, audience, nonce, expiry and signature in turn. | The client accepts a token not meant for it. | ☐ |
| OAU-15 | High | Pre-account takeover | Register a victim's email by password first, then sign in socially with that address. Repeat with providers that allow phone-only or unverified emails. | Both identities merge and the first password still works. | ☐ |
| OAU-16 | Medium | Refresh token handling | Reuse a rotated refresh token, and use one after logout. | Rotation and reuse detection are absent. | ☐ |

**How to fix it**

- Match redirect URIs exactly, require PKCE for all clients, and tie `state` and `nonce` to the browser session.
- Link accounts on the provider's issuer and subject, only when the email is verified, and after proof of the existing login.

**What the SOC should see**

Redirect URI mismatches, code reuse errors, new consent grants with broad scope, and refresh token reuse.

#### SSO. SAML and enterprise single sign-on

*OWASP Top 10:2025: A07, A08 | WSTG ATHN-04, INPV-07 | CWE-347, CWE-611, CWE-290*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| SSO-01 | Critical | Signature required | Remove the signature from the response and assertion, then alter the subject. | An unsigned or altered assertion is accepted. | ☐ |
| SSO-02 | Critical | XML signature wrapping | Use SAML Raider to move the signed element and add a second assertion. | The signature is verified on one element while another is consumed. | ☐ |
| SSO-03 | Critical | Signer identity | Re-sign with a self-made certificate. | The service trusts the certificate embedded in the message. | ☐ |
| SSO-04 | High | Assertion consumer URL | Change `AssertionConsumerServiceURL` in the request to a host you control, then fuzz variations of the valid one. | The response is posted to an unregistered address. | ☐ |
| SSO-05 | High | Audience and recipient | Present an assertion issued for a different service or tenant under the same identity provider. | The assertion is accepted. | ☐ |
| SSO-06 | High | Replay and validity window | Submit the same assertion twice and after expiry. | There is no assertion ID cache or time check. | ☐ |
| SSO-07 | Critical | Subject substitution | Change NameID, email or UUID to a second test user, including a comment inside the value. | The session opens as the other user. | ☐ |
| SSO-08 | High | XXE in SAML | Place an external entity that points to your collaborator host in the message. | The parser makes an outbound request. | ☐ |
| SSO-09 | High | Transform handling | Check whether arbitrary XSLT transforms are processed before signature validation. | An unapproved transform is evaluated. | ☐ |
| SSO-10 | High | Pages outside SSO | On hosts that redirect to SSO, enumerate paths, static files and APIs that do not redirect. | Content is available without a session. | ☐ |
| SSO-11 | High | Path normalisation | Compare handling of variants such as a public prefix, encoded slash, dot segments and trailing characters at the proxy and the application. | Proxy and application disagree, exposing an internal route. | ☐ |
| SSO-12 | Medium | Addresses in cookies or headers | Search proxy history for hosts, IP addresses and URLs in cookies. Change them to your collaborator host. | The server connects to the supplied address. | ☐ |
| SSO-13 | High | Deprovisioning | Disable a test user at the identity provider and keep using the application. | Local sessions, API keys or local passwords survive. | ☐ |

**How to fix it**

- Use a maintained SAML library with pinned identity provider certificates, and read data only from the element that was verified.
- Validate audience, recipient, time window, `InResponseTo` and assertion ID on every response.

**What the SOC should see**

Assertions with no matching identity provider login, unknown signing certificates, and local logins on SSO-only applications.

#### JWT. JSON Web Tokens

*OWASP Top 10:2025: A07, A04, A08 | WSTG SESS-01 (extended) | CWE-347, CWE-345, CWE-321*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| JWT-01 | Critical | Signature verified at all | Change a claim and leave the signature as it was. | The altered token works. | ☐ |
| JWT-02 | Critical | The none algorithm | Set `alg` to `none`, with case variants, and drop the signature. | The token is accepted. | ☐ |
| JWT-03 | Critical | Algorithm confusion | Where the service expects an asymmetric algorithm, sign with a symmetric one using the public key as the secret. | The token verifies. | ☐ |
| JWT-04 | High | Weak signing secret | Run an offline dictionary check against an HMAC-signed test token. | The secret is recovered. | ☐ |
| JWT-05 | Medium | Unexpected algorithm | Change `alg` to other supported and invalid values. | Errors disclose detail, or an unapproved algorithm is accepted. | ☐ |
| JWT-06 | High | Key header injection | Manipulate `kid`, `jku`, `jwk` and `x5u`. | The service loads a key chosen by the caller. | ☐ |
| JWT-07 | High | Claim validation | Test expired, not-yet-valid, wrong issuer and wrong audience tokens. | Any of them is accepted. | ☐ |
| JWT-08 | Medium | Revocation | Use the token after logout, password change and account disablement. | The token works until natural expiry and that lifetime is long. | ☐ |
| JWT-09 | Medium | Sensitive data in the payload | Decode the token. | Personal data, internal identifiers or secrets are readable. | ☐ |
| JWT-10 | High | Token type confusion | Present an ID or refresh token where an access token is expected. | The API accepts it. | ☐ |

**How to fix it**

- Fix the accepted algorithm and key on the server, and never take either from the token.
- Keep access tokens short lived, and support revocation for high-risk applications.

**What the SOC should see**

Tokens with an unexpected `alg`, `kid` or issuer, and signature failures clustered by source.

#### CAP. CAPTCHA and anti-automation

*OWASP Top 10:2025: A06, A07 | WSTG BUSL-07 | CWE-804, CWE-799*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CAP-01 | Medium | Server-side enforcement | Remove the challenge field or its value and submit the request. | The request succeeds. | ☐ |
| CAP-02 | Medium | Token reuse | Submit the same solved token several times. | One solution covers many requests. | ☐ |
| CAP-03 | Medium | Method and content type change | Switch POST to GET, and form encoding to JSON or multipart. | The check is skipped for the alternate form. | ☐ |
| CAP-04 | Medium | Predictable image paths | Check whether challenges sit at fixed locations such as `/captcha/images/24.png`. | The full set can be harvested. | ☐ |
| CAP-05 | Low | Machine readability | Run a small sample through standard OCR. | A basic tool solves it reliably. | ☐ |
| CAP-06 | Medium | Binding to action and session | Use a token solved on one form or session in another. | The token is portable. | ☐ |
| CAP-07 | Medium | Coverage | Check mobile, API and legacy endpoints for the same action. | One path has no challenge. | ☐ |

**How to fix it**

- Verify the token on the server, once, bound to action and hostname. Treat CAPTCHA as friction and keep rate limits behind it.

**What the SOC should see**

High solve volume from hosting networks, and transactions that lack a matching verification call.

### Part C. Authorisation and account features

#### ACC. Access control and IDOR

*OWASP Top 10:2025: A01 | WSTG ATHZ-01 to ATHZ-04 | CWE-639, CWE-862, CWE-863, CWE-22*

Broken access control sits first in the OWASP Top 10:2025, and scanners rarely find it because only a person knows who should see what. Build a role and object matrix first: every role down one side, every sensitive action across the top, with two accounts per role and per tenant. Then test every cell.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ACC-01 | Critical | Horizontal access | With user A's session, request user B's objects by ID in path, query, body, headers and GraphQL variables. | User B's data is returned or changed. | ☐ |
| ACC-02 | Critical | Vertical access | Replay administrator requests with a standard user's session. | The action succeeds. | ☐ |
| ACC-03 | Critical | Tenant isolation | Repeat with accounts in two tenants, including search, export, reports and file links. | Any data crosses the boundary. | ☐ |
| ACC-04 | High | Forced browsing | Request privileged URLs directly, including pages missing from the menu. | The page loads without a role check. | ☐ |
| ACC-05 | High | Role parameter tampering | Change `role`, `isAdmin`, `accountType` or group values in requests, cookies and tokens. | Privileges increase. | ☐ |
| ACC-06 | High | Property-level control | Add read-only fields to updates, and inspect responses for fields the interface hides. | Protected properties can be written or read. | ☐ |
| ACC-07 | High | Method and format variance | Try another verb, version, content type or path case on the same resource. | One variant lacks the check. | ☐ |
| ACC-08 | High | Unpredictable identifiers as control | Find where UUIDs leak, for example in lists, referrers or shared links. | A UUID alone grants access. | ☐ |
| ACC-09 | High | Path traversal | Test file parameters with relative and encoded sequences, reading a harmless file. | Files outside the intended directory are returned. | ☐ |
| ACC-10 | High | Multi-step functions | Call the final step directly with a low-privilege user. | Only the first step checks authorisation. | ☐ |
| ACC-11 | Medium | Signed file links | Reuse a download link after logout, from another account and after expiry. | The link outlives its purpose or is not bound to a user. | ☐ |
| ACC-12 | High | Stale privilege | Reduce a user's role while the session is active. | The old privileges continue. | ☐ |

**How to fix it**

- Deny by default and enforce ownership and role in one server-side layer, applied to each object.
- Derive user and tenant from the session, never from the request.
- Add negative authorisation tests to the build for each new endpoint.

**What the SOC should see**

One session reading sequential identifiers, a rise in 403 responses for one user, and administrative endpoints called by non-administrators.

#### ACT. My account and profile

*OWASP Top 10:2025: A01, A07 | WSTG ATHZ-04, SESS-05, IDNT-02 | CWE-639, CWE-352, CWE-200*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ACT-01 | High | Tampered account identifier | Change the user, account or email parameter in profile updates. | Another profile is changed. | ☐ |
| ACT-02 | High | CSRF on account features | List every change function (email, password, name, phone, address) and test each cross-site. | A foreign page can trigger the change. | ☐ |
| ACT-03 | High | Email change | Change to an address already in use. Check that the new address must be confirmed, the old one is notified, and unconfirmed requests expire. | The change applies without confirmation or collides with another account. | ☐ |
| ACT-04 | Medium | Profile image exposure | Open the image directly. Look for identifiers in the URL and missing access control. | The URL reveals an email or user ID, or private images are public. | ☐ |
| ACT-05 | Medium | Image metadata | Upload a photo containing GPS data and download it again. | Location metadata is retained. | ☐ |
| ACT-06 | Medium | Account deletion | Delete the account, then try login, password reset and API tokens. | The account can be revived, or tokens and data remain active. | ☐ |
| ACT-07 | Critical | Password change for another user | Alter the account identifier in the change password request. | A different user's password changes. | ☐ |
| ACT-08 | High | Current password guessing | Repeat wrong current passwords in the change form. | The form is an unthrottled password oracle. | ☐ |
| ACT-09 | High | Step-up for sensitive actions | Attempt payment, export and key creation from an aged session. | No re-authentication is required. | ☐ |
| ACT-10 | Medium | Data export | Request an export and inspect scope, link protection and expiry. | The export includes others' data, or the link is public. | ☐ |

**How to fix it**

- Notify both old and new contacts for every security-relevant change, and offer a way to reverse it.
- Re-encode images on upload, which removes metadata and many embedded payloads.

**What the SOC should see**

Email change followed closely by password change and a transaction, and bulk profile reads.

### Part D. Input handling and server-side flaws

#### SQL. SQL and NoSQL injection

*OWASP Top 10:2025: A05 | WSTG INPV-05 | CWE-89, CWE-943*

Confirm injection with the smallest proof that settles the question. A database version string or a five-second delay is enough. Never run automated extraction against live customer tables, and never use write or stacked queries in production.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| SQL-01 | Critical | Entry point detection | Send quotes, comment markers, arithmetic and mixed encodings to each parameter, header, cookie and JSON field. Compare against a stable baseline. | Errors or consistent differences follow the syntax. | ☐ |
| SQL-02 | Critical | Boolean logic | Send a true and a false condition and compare the responses. | The two differ in a repeatable way. | ☐ |
| SQL-03 | Critical | Time based | Use the engine's delay function (table below) for five seconds. Repeat with zero and ten to rule out latency. | Response time follows the value supplied. | ☐ |
| SQL-04 | Critical | Error and UNION based | Trigger a type error or match the column count, returning only the version string. | Database output appears in the response. | ☐ |
| SQL-05 | Critical | Out of band | Where no output or timing is visible, cause a DNS lookup to your collaborator host. | The lookup arrives. | ☐ |
| SQL-06 | High | Second order | Store a probe in one feature and use it in another, such as a report or admin search. | The stored value alters a later query. | ☐ |
| SQL-07 | High | Unusual positions | Test sort order, column names, `LIMIT`, `IN` lists, and JSON or XML attributes, where binding is often missed. | Identifiers are concatenated. | ☐ |
| SQL-08 | High | NoSQL operators | Replace strings with objects such as `{"$ne": null}` in JSON and bracketed parameters. | The filter logic changes. | ☐ |
| SQL-09 | High | ORM and stored procedures | Review raw query calls and dynamic SQL inside procedures. | Concatenation exists behind a safe-looking interface. | ☐ |
| SQL-10 | Medium | sqlmap on a saved request | Save the request from Burp to a file, then run `sqlmap -r request.txt --batch --level 2 --risk 1` through the proxy with throttling. Raise risk only with approval. | The tool confirms an injection that you can reproduce by hand. | ☐ |
| SQL-11 | Medium | Filter resilience | If a WAF is in scope, check whether case, encoding, inline comments, null bytes or tamper scripts change its verdict. Ask for an allow-listed source too, so the application itself is tested. | The WAF is the only thing standing between the flaw and an attacker. | ☐ |

**Delay and conditional delay by engine**

| Engine | Delay | Conditional form |
|---|---|---|
| Oracle | `dbms_pipe.receive_message(('a'),5)` | `SELECT CASE WHEN (1=1) THEN 'a'\|\|dbms_pipe.receive_message(('a'),5) ELSE NULL END FROM dual` |
| Microsoft SQL Server | `WAITFOR DELAY '0:0:5'` | `IF (1=1) WAITFOR DELAY '0:0:5'` |
| PostgreSQL | `SELECT pg_sleep(5)` | `SELECT CASE WHEN (1=1) THEN pg_sleep(5) ELSE pg_sleep(0) END` |
| MySQL | `SELECT sleep(5)` | `SELECT IF(1=1,sleep(5),'a')` |

**How to fix it**

- Use parameterised queries everywhere, and allow-lists for identifiers that cannot be bound.
- Give the application account least privilege, with no DDL, file or operating system rights.

**What the SOC should see**

Database activity monitoring is the strongest signal here. Alert on syntax error bursts, sleep functions, access to catalogue tables, and row counts far above the application's baseline.

#### XSS. Cross-site scripting

*OWASP Top 10:2025: A05 | WSTG INPV-01, INPV-02, CLNT-01 to CLNT-03 | CWE-79*

Context decides everything. Identify where the input lands (HTML body, attribute, script, URL or style) before choosing a probe. Use `alert(document.domain)` or a console message as proof, and never collect real cookies.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| XSS-01 | High | Reflected | Send a unique marker in each parameter, find each reflection and check which characters survive. | Script runs from a crafted link. | ☐ |
| XSS-02 | High | Stored | Place markers in names, comments, addresses, file names and support tickets. View them in every role. | Script runs for another user. | ☐ |
| XSS-03 | High | DOM based | Trace sources such as `location.hash` and `postMessage` to sinks such as `innerHTML`. DOM Invader helps. | Script runs without the server seeing the payload. | ☐ |
| XSS-04 | High | Blind | Submit a callback probe in contact forms, headers and logs that staff will view. | The callback fires from an internal console. | ☐ |
| XSS-05 | High | Attribute context | Try to close the attribute and add an event handler, for example `" onfocus="alert(1)" autofocus="`. | The handler executes. | ☐ |
| XSS-06 | High | JavaScript context | Break out of the string or template literal. Often `alert(1)` is enough with no tag. | The expression executes. | ☐ |
| XSS-07 | Medium | Alternative tags and events | If `script` is blocked, try other elements and handlers from the PortSwigger cheat sheet. | The filter is a deny-list that can be sidestepped. | ☐ |
| XSS-08 | Medium | Encoding and normalisation | Test case changes, line breaks, double encoding, HTML entities, whitespace substitutes and nested keywords that reassemble after one-pass removal. | The filter and the browser interpret the input differently. | ☐ |
| XSS-09 | Medium | Method change | Send the POST parameter as GET. | The payload is accepted by a simpler vector. | ☐ |
| XSS-10 | High | File name and content | Upload a file whose name contains markup, plus SVG and HTML files. | Script runs when the file is listed or opened on the application's origin. | ☐ |
| XSS-11 | Medium | Framework escape hatches | Search for `dangerouslySetInnerHTML`, `v-html`, `bypassSecurityTrust` and similar calls. | User data reaches one of them unsanitised. | ☐ |
| XSS-12 | Medium | HTML injection and dangling markup | Where script is blocked, test whether markup alone can leak data or fake a form. | Page content can be altered convincingly. | ☐ |
| XSS-13 | Medium | CSP effectiveness | Repeat a confirmed payload with the policy in force. | The policy does not stop it. | ☐ |

**How to fix it**

- Encode output for its exact context with the framework's defaults, and sanitise rich text with a maintained library.
- Deploy a nonce-based CSP and Trusted Types as a second layer.

**What the SOC should see**

CSP violation reports, markup in parameters and profile fields, and unexpected outbound calls from administrators' browsers.

#### CSR. Cross-site request forgery

*OWASP Top 10:2025: A01 | WSTG SESS-05 | CWE-352*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CSR-01 | Medium | Token absent | Remove the token parameter completely. | The request succeeds. | ☐ |
| CSR-02 | Medium | Token not validated | Send an empty, random or same-length value. | The request succeeds. | ☐ |
| CSR-03 | Medium | Method dependence | Convert POST to GET. | The token is checked only for POST. | ☐ |
| CSR-04 | High | Not tied to the session | Use user A's token in user B's session. | The token is accepted. | ☐ |
| CSR-05 | High | Tied to another cookie | Check whether the token pairs with a non-session cookie that an attacker could set. | A matched pair from another user works. | ☐ |
| CSR-06 | Medium | Referer checks | Remove the header, then try hosts that merely contain the valid name. | Absence or partial match is accepted. | ☐ |
| CSR-07 | Medium | SameSite reliance | Check for `None`, sibling subdomains, and state changes over GET. | SameSite is the only control and can be avoided. | ☐ |
| CSR-08 | Medium | JSON endpoints | Send the body as `text/plain` or a form. | The server parses it without checking the content type. | ☐ |
| CSR-09 | Medium | Login and logout CSRF | Force a login into an account you control. | The user's later activity is recorded in it. | ☐ |

**How to fix it**

- Use the framework's synchroniser tokens, set SameSite, verify `Origin`, and never change state on GET.

**What the SOC should see**

State-changing requests with a foreign or missing `Origin`.

#### RED. Open redirection

*OWASP Top 10:2025: A01 | WSTG CLNT-04 | CWE-601*

Candidate parameters include `next`, `url`, `target`, `rurl`, `dest`, `destination`, `redir`, `redirect`, `redirect_uri`, `redirect_url`, `return`, `returnTo`, `return_to`, `return_path`, `continue`, `checkout_url`, `image_url`, `go`, `view`, `origin` and `to`, along with path forms such as `/redirect/{value}`, `/out/{value}` and `/cgi-bin/redirect.cgi?{value}`.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| RED-01 | Medium | Direct external value | Replace the value with a domain you control. | The browser is sent there. | ☐ |
| RED-02 | Medium | Scheme-relative and slash variants | Try `//host`, `/\host`, `\/\/host`, `https:host` and a single slash. | The filter sees a local path and the browser sees a host. | ☐ |
| RED-03 | Medium | Allowed keyword | Put the trusted name in a subdomain, path, query or user-info part of another host. | A substring check is satisfied. | ☐ |
| RED-04 | Medium | Encoding | Test URL encoding, double encoding, null byte, control characters and Unicode characters that normalise to dots or slashes. | Validation runs before decoding. | ☐ |
| RED-05 | High | Script schemes | Try `javascript:` and `data:` in client-side redirects. | The redirect becomes script execution. | ☐ |
| RED-06 | High | Chaining | Use the redirect inside OAuth, SSO or a server-side fetcher. | Impact rises to token theft or SSRF. | ☐ |
| RED-07 | Low | Post-login redirect | Set the return value before login and complete the login. | The user lands on a foreign site after giving credentials. | ☐ |

**How to fix it**

- Redirect by server-side key or to relative paths only. If full URLs are needed, parse them and match the host exactly.

**What the SOC should see**

Redirect parameters holding external hosts, particularly those tied to phishing reports.

#### HST. Host header and HTTP request handling

*OWASP Top 10:2025: A02, A05 | WSTG INPV-15, INPV-17 | CWE-444, CWE-644, CWE-525*

Request smuggling can corrupt other users' traffic. Test it in a non-production environment, or in an agreed window with a rollback contact on call.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| HST-01 | Medium | Arbitrary Host | Send an unknown host name. | It is reflected in links, redirects or cached content. | ☐ |
| HST-02 | Medium | Flawed validation | Try a port suffix, a prefix or suffix on the valid name, and a subdomain. | A partial match is accepted. | ☐ |
| HST-03 | Medium | Ambiguous requests | Send duplicate Host headers, an absolute URL in the request line, and an indented header line. | The front end and back end use different values. | ☐ |
| HST-04 | Medium | Override headers | Add `X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server` and `Forwarded`. | The application trusts them from any client. | ☐ |
| HST-05 | High | Routing to internal hosts | Set Host to an internal name or your collaborator host. | The proxy connects to it. | ☐ |
| HST-06 | High | Virtual host discovery | Enumerate host names against the same address. | Internal applications respond. | ☐ |
| HST-07 | High | Web cache poisoning | Find inputs outside the cache key. Use a unique cache-buster so that no real user is served the result. | A changed response is cached. | ☐ |
| HST-08 | High | Web cache deception | As a test user, request a private page with a static-looking suffix. | The private response is cached and served to others. | ☐ |
| HST-09 | Critical | Request smuggling and desync | Use HTTP Request Smuggler's timing checks for CL.TE, TE.CL and HTTP/2 downgrade. Stop at detection unless told otherwise. | The front end and back end disagree on request boundaries. | ☐ |
| HST-10 | Medium | Response header injection | Insert encoded line breaks into values reflected in headers. | A new header or body appears. | ☐ |

**How to fix it**

- Configure an explicit host allow-list and a default virtual host that rejects everything else.
- Use HTTP/2 end to end, normalise at the edge and reject ambiguous requests.

**What the SOC should see**

Unknown Host values, requests with both length headers, and spikes in 400 responses at the proxy.

#### SSR. Server-side request forgery

*OWASP Top 10:2025: A01 | WSTG INPV-19 | CWE-918*

The OWASP Top 10:2025 places SSRF under Broken Access Control. Look at any feature that fetches something: URL previews, webhooks, PDF generation, image import, document conversion and SSO metadata. Parameter names worth checking include `url`, `uri`, `path`, `dest`, `redirect`, `continue`, `next`, `data`, `reference`, `site`, `html`, `validate`, `domain`, `callback`, `return`, `page`, `feed`, `host`, `port`, `to`, `out`, `view`, `dir`, `show`, `navigation`, `open`, `file`, `document`, `folder`, `img`, `filename`, `style`, `doc`, `window` and `load`. Names such as `access`, `admin`, `debug`, `cfg`, `exec`, `shell`, `root` and `toggle` deserve attention for privilege and command issues more than for SSRF.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| SSR-01 | High | Outbound interaction | Supply your collaborator URL. Note source address, headers and DNS behaviour. | The server makes the request. | ☐ |
| SSR-02 | High | Loopback and internal addresses | Request `127.0.0.1`, `localhost`, `[::1]` and the ranges agreed with the client. Compare errors and timing. | Internal services answer or can be told apart. | ☐ |
| SSR-03 | High | Address representation | Check decimal, octal and shortened IPv4, IPv4-mapped IPv6, `[::]`, and enclosed alphanumeric characters. | The filter compares text and not the resolved address. | ☐ |
| SSR-04 | High | Redirect following | Point to an allowed or external URL that redirects to an internal one. | The redirect target is not checked again. | ☐ |
| SSR-05 | High | DNS rebinding | Use a name whose answer changes between check and use. | Validation and connection resolve separately. | ☐ |
| SSR-06 | High | URL parser confusion | Use user-info, fragments, backslashes and malformed URLs. Try HTTPS where only HTTP is filtered. | The validator and the client disagree on the host. | ☐ |
| SSR-07 | High | Other schemes | Try `file:`, `gopher:`, `dict:` and `ftp:`. | A non-HTTP scheme is processed. | ☐ |
| SSR-08 | Critical | Cloud metadata | Request a harmless value such as the instance ID (table below). Do not retrieve or use credentials without explicit approval. | The metadata service is reachable. | ☐ |
| SSR-09 | Medium | Blind SSRF | Compare timing and out-of-band callbacks where no response is shown. | Internal ports or hosts can be inferred. | ☐ |

**Cloud metadata endpoints for a reachability check**

| Provider | Harmless request | What to know |
|---|---|---|
| AWS | `http://169.254.169.254/latest/meta-data/ami-id` | IMDSv1 answers a plain GET. IMDSv2 needs a session token obtained by PUT, which blocks most simple SSRF |
| Google Cloud | `http://metadata.google.internal/computeMetadata/v1/instance/id` | Needs the header `Metadata-Flavor: Google` |
| Azure | `http://169.254.169.254/metadata/instance?api-version=2021-02-01` | Needs the header `Metadata: true` |
| DigitalOcean | `http://169.254.169.254/metadata/v1/id` | No header needed |

If the service needs a header you cannot set, record that control as effective. If a credential path looks reachable, report it and stop there.

**How to fix it**

- Allow-list destinations, resolve once, check the resolved address, connect to that address and disable redirects.
- Send outbound fetches through an isolated egress proxy, and enforce IMDSv2 with a hop limit of 1 on AWS.

**What the SOC should see**

Application servers contacting metadata addresses or new internal hosts, and instance role credentials used from outside the cloud account.

#### XXE. XML and XXE

*OWASP Top 10:2025: A02, A05 | WSTG INPV-07 | CWE-611, CWE-776*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| XXE-01 | High | Content type switch | Change a JSON or form request to `text/xml` or `application/xml` with an equivalent body. | The server parses XML it never advertised. | ☐ |
| XXE-02 | High | External entity | Define an entity for a harmless file such as `/etc/hostname`. | The content is returned. | ☐ |
| XXE-03 | High | Blind XXE | Refer to an external entity on your collaborator host. | A DNS or HTTP request arrives. | ☐ |
| XXE-04 | High | Error based | Refer to a missing file and read the parser error. | File paths or content appear in the error. | ☐ |
| XXE-05 | High | XInclude | Where only part of the document is yours, try an `xi:include` element. | The included resource is processed. | ☐ |
| XXE-06 | High | XML inside other formats | Test DOCX, XLSX, SVG, SOAP, RSS and SAML inputs. | An embedded entity resolves. | ☐ |
| XXE-07 | Medium | Entity expansion | Send a small nested entity of a few levels, never a full expansion attack. | Entities expand without a limit. | ☐ |
| XXE-08 | Medium | XML structure injection | Insert elements into values that are placed into XML. | The structure or a privileged field changes. | ☐ |

**How to fix it**

- Disable DTDs and external entities in every parser, including those inside third-party libraries.

**What the SOC should see**

Document type declarations in request bodies, and outbound DNS from parsing services.

#### CMD. Command, template and code injection

*OWASP Top 10:2025: A05, A08 | WSTG INPV-11, INPV-12, INPV-18 | CWE-78, CWE-1336, CWE-502, CWE-1236*

Proof should be harmless: a delay, a DNS lookup or the output of `id`. Shells, persistence and lateral movement belong to a separate, explicitly approved phase.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CMD-01 | Critical | Command injection by delay | Add a short sleep with the separators for the platform, and vary the duration. | Response time follows the value. | ☐ |
| CMD-02 | Critical | Output redirection | With approval, write a marker to a web-readable temporary path, then remove it. | The marker is retrievable. | ☐ |
| CMD-03 | Critical | Out of band | Trigger a DNS lookup to your collaborator host. Carry at most the host name as proof. | The lookup arrives. | ☐ |
| CMD-04 | High | Argument injection | Where separators are blocked, pass values beginning with a hyphen. | The value is treated as an option. | ☐ |
| CMD-05 | Critical | Server-side template injection | Send arithmetic in common template syntaxes, such as `{{7*7}}` and `${7*7}`. | The evaluated result is returned. | ☐ |
| CMD-06 | Critical | Insecure deserialisation | Find serialised objects in cookies, view state and APIs. Test with a DNS-only gadget. | The object is processed and the lookup arrives. | ☐ |
| CMD-07 | High | File inclusion | Test file and page parameters for local and remote inclusion using harmless targets. | An unintended file is included or executed. | ☐ |
| CMD-08 | Medium | CSV and formula injection | Store values beginning with `=`, `+`, `-` or `@` and export them. | The spreadsheet evaluates them. | ☐ |
| CMD-09 | High | Import and conversion tools | Test file names, sheet names and conversion options passed to back-end utilities. | Input reaches a command line. | ☐ |
| CMD-10 | High | Prototype pollution | Send `__proto__` and `constructor.prototype` keys in JSON and queries. | A default property changes for other objects. | ☐ |
| CMD-11 | Medium | Parameter pollution | Repeat parameters with different values, including on social sharing links. | Layers pick different values, or link targets can be altered. | ☐ |

**How to fix it**

- Call libraries in place of shells. Where a process is unavoidable, pass arguments as an array.
- Do not deserialise untrusted data into native objects, and never build templates from user input.

**What the SOC should see**

Web server processes spawning shells or network tools, and DNS lookups with encoded labels from application servers.

#### FIL. File upload

*OWASP Top 10:2025: A06, A05 | WSTG BUSL-08, BUSL-09, CONF-03 | CWE-434, CWE-22, CWE-400*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| FIL-01 | High | Client-side validation | Upload an allowed file, then change its name and content in the proxy. | The server does not repeat the check. | ☐ |
| FIL-02 | High | Extension filtering | Test double extensions, case, trailing characters, null byte, alternate executable extensions and lookalike characters. | A server-executable file is stored under the web root. | ☐ |
| FIL-03 | High | Content type and magic bytes | Use an allowed `Content-Type` or valid header bytes with different content. | One indicator alone decides the outcome. | ☐ |
| FIL-04 | Critical | Execution of uploads | Upload a script that prints a fixed string. Remove it after testing. | The string is produced by execution. | ☐ |
| FIL-05 | High | Archive handling | Upload an archive holding a traversal file name and a symbolic link. | Files land outside the target directory. | ☐ |
| FIL-06 | High | Path control and overwrite | Alter the file name or path to match your own earlier upload. Never aim at real system files. | The location is under user control. | ☐ |
| FIL-07 | High | Media library flaws | Fingerprint ImageMagick, Ghostscript and FFmpeg versions and check them against known issues. | A vulnerable processor handles untrusted files. | ☐ |
| FIL-08 | Medium | Size and quantity limits | Upload slightly above the documented limit. | There is no limit, or the check happens after the file is stored. | ☐ |
| FIL-09 | Medium | Pixel and frame flood | Confirm limits on decoded dimensions and frame counts with a modest file. Use extreme samples only in a test environment. | Resources are allocated from declared dimensions without a cap. | ☐ |
| FIL-10 | Medium | Metadata leakage | Download files again and inspect metadata. | Location, author or device data is exposed. | ☐ |
| FIL-11 | High | Access to stored files | Request another user's file by URL. | Files are public or guessable. | ☐ |
| FIL-12 | Medium | Malware scanning | Upload the EICAR test file, after telling the SOC. | The file is accepted and served. | ☐ |

**How to fix it**

- Generate file names on the server, store outside the web root on a separate domain, and send `Content-Disposition: attachment`.
- Allow-list types by inspection, re-encode images and process files in a sandbox.

**What the SOC should see**

New executable files in upload paths, a web request to a file moments after its creation, and conversion service crashes.

### Part E. APIs and modern components

#### API. REST APIs and web services

*OWASP Top 10:2025: A01, A02, A06 | WSTG INFO-06, ATHZ-04, BUSL-05, ATHZ-01 | CWE-639, CWE-770, CWE-915*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| API-01 | Medium | Documentation exposure | Look for OpenAPI, Swagger, WSDL and Postman files. List services, types and limits. | Internal operations are documented publicly. | ☐ |
| API-02 | High | Old versions | Try earlier version numbers, beta hosts and the mobile API. | A retired version works with weaker checks. | ☐ |
| API-03 | Critical | Object-level authorisation | Apply the access control tests to each endpoint that takes an ID. | Another user's object is returned. | ☐ |
| API-04 | High | Function-level authorisation | Call administrative operations with an ordinary token. | The operation runs. | ☐ |
| API-05 | High | Excessive data exposure | Compare the raw response with what the interface shows. | Sensitive fields are filtered only by the client. | ☐ |
| API-06 | High | Mass assignment | Send every property from the read model back in an update. | Protected properties change. | ☐ |
| API-07 | Medium | Resource consumption | Test page size, batch size, expensive filters and rate limits at agreed volumes. | There is no ceiling. | ☐ |
| API-08 | High | Traversal in services | Test file and resource parameters for traversal. | Files outside the service path are read. | ☐ |
| API-09 | Medium | Input boundaries | Send wrong types, extremes, negative numbers and deep nesting. | Unhandled errors or unexpected results appear. | ☐ |
| API-10 | High | API keys | Check storage, scope, rotation, and whether a key works from any source. | One leaked key gives broad, lasting access. | ☐ |
| API-11 | High | Webhooks | Replay and alter an incoming webhook without a valid signature. | The event is processed. | ☐ |
| API-12 | Medium | Trust in upstream APIs | Review how third-party responses are validated. | Upstream content is trusted without checks. | ☐ |

**How to fix it**

- Validate against a strict schema and reject unknown properties. Publish an inventory and retirement date for every version.

**What the SOC should see**

Calls to retired versions, one key used from many networks, and sequential object access.

#### GQL. GraphQL

*OWASP Top 10:2025: A01, A02, A06 | WSTG APIT-01 | CWE-862, CWE-770, CWE-200*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| GQL-01 | Medium | Introspection | Query the schema. If disabled, check field suggestions in errors. | The full schema is available to anonymous users in production. | ☐ |
| GQL-02 | Critical | Inconsistent authorisation | Reach the same object through every path: node lookup, nested relation, search and mutation. | One path skips the check. | ☐ |
| GQL-03 | High | Mutations | Call each mutation with a low-privilege token. | Restricted mutations run. | ☐ |
| GQL-04 | Medium | Depth and complexity | Raise nesting in small steps and measure the response. | No limit is enforced. | ☐ |
| GQL-05 | High | Batching and aliases | Place several login or code attempts in one request, within the agreed cap. | Rate limits count requests and not operations. | ☐ |
| GQL-06 | Medium | Custom scalars | Send malformed values for custom types such as dates, JSON and URLs. | Values reach the back end unvalidated. | ☐ |
| GQL-07 | High | Injection through arguments | Run the injection tests on resolver arguments. | A resolver concatenates input. | ☐ |
| GQL-08 | Medium | CSRF over GraphQL | Send queries by GET and with form content types. | A mutation runs cross-site. | ☐ |

**How to fix it**

- Authorise in the business layer for each object, and enforce depth, cost and alias limits. Prefer persisted queries.

**What the SOC should see**

Introspection in production, very large queries and high alias counts.

#### WSK. WebSockets

*OWASP Top 10:2025: A01, A07 | WSTG CLNT-10 | CWE-1385, CWE-319*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| WSK-01 | High | Cross-site WebSocket hijacking | Open the socket from a foreign origin with the user's cookies. | The connection is authenticated and usable. | ☐ |
| WSK-02 | High | Message tampering | Intercept and modify messages, applying the injection and access tests to each field. | The server trusts message content. | ☐ |
| WSK-03 | High | Authorisation per message | Subscribe to another user's channel or send privileged actions. | Only the handshake is checked. | ☐ |
| WSK-04 | Medium | Unencrypted transport | Look for `ws://`, and check certificate validation in native clients. | Messages can be read or altered in transit. | ☐ |
| WSK-05 | Medium | Token handling | Check tokens in the URL, expiry during a live connection, and behaviour after logout. | The socket outlives the session. | ☐ |
| WSK-06 | Medium | Handshake headers | Change `Origin`, forwarding headers and any custom secret header. | A client-set header grants access. | ☐ |
| WSK-07 | Medium | Limits | Check message size, rate and connection count at modest levels. | No limits apply. | ☐ |

**How to fix it**

- Verify `Origin`, use a per-connection token, authorise each message and close sockets on logout.

**What the SOC should see**

Handshakes from unknown origins and sockets that remain open after a session ends.

#### COR. CORS and cross-origin messaging

*OWASP Top 10:2025: A01, A02 | WSTG CLNT-07, CLNT-11, CLNT-13 | CWE-942, CWE-346*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| COR-01 | High | Reflected origin | Send an arbitrary `Origin`. | It is echoed with `Access-Control-Allow-Credentials: true`. | ☐ |
| COR-02 | High | Null origin | Send `Origin: null`. | It is allowed with credentials. | ☐ |
| COR-03 | High | Origin parsing | Try prefixes, suffixes, unescaped dots and unusual characters around the trusted name. | A lookalike origin passes. | ☐ |
| COR-04 | Medium | Trusted subdomains | Review whether an allowed subdomain has XSS, takeover risk or plain HTTP. | A weak subdomain opens the main API. | ☐ |
| COR-05 | Medium | Internal wildcard | Check for `*` on internal services with no authentication. | Any site visited by staff can read them. | ☐ |
| COR-06 | High | postMessage handlers | Send messages from another window. | The handler does not check the sender's origin. | ☐ |

**How to fix it**

- Compare origins exactly against a list and never reflect them. CORS relaxes browser rules and is not access control.

**What the SOC should see**

Unfamiliar `Origin` values on authenticated API calls.

#### CMS. WordPress and CMS platforms

*OWASP Top 10:2025: A02, A03 | WSTG INFO-08, CONF-05 | CWE-1104, CWE-200, CWE-307*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CMS-01 | Medium | Core, theme and plugin versions | Enumerate with WPScan and compare with its vulnerability data. | A component has a known, reachable flaw. | ☐ |
| CMS-02 | Medium | User disclosure | Check author archives, the REST users endpoint and login messages. | Usernames can be listed. | ☐ |
| CMS-03 | High | Login brute force | Test `wp-login.php` and XML-RPC against a test account within the cap. | No throttle or MFA is present. | ☐ |
| CMS-04 | Medium | XML-RPC | Check `xmlrpc.php` for multicall and pingback. | Multicall multiplies guesses, or pingback allows port probing (XSPA) and use in DDoS. | ☐ |
| CMS-05 | Critical | Configuration backups | Request common backup names for `wp-config.php`. | Database credentials are exposed. | ☐ |
| CMS-06 | Medium | Logs | Check `debug.log` and plugin log paths. | Logs are public. | ☐ |
| CMS-07 | Medium | Script concatenation endpoints | Check whether `load-scripts.php` and `load-styles.php` are open to anonymous users. Send a single request, never a flood. | Expensive requests are available without login. | ☐ |
| CMS-08 | Medium | Administration hardening | Check admin exposure, the file editor and automatic updates. | One stolen admin login leads straight to code execution. | ☐ |

**How to fix it**

- Reduce the plugin count, patch on a schedule, disable XML-RPC if unused, and restrict admin access.

**What the SOC should see**

XML-RPC POST bursts, new admin users, and plugin or theme file changes outside a release.

#### SCA. Software supply chain and third-party code

*OWASP Top 10:2025: A03, A08 | WSTG INFO-08 (extended) | CWE-1104, CWE-1395, CWE-829, CWE-494*

Supply chain failure became its own category in the OWASP Top 10:2025.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| SCA-01 | Medium | Client-side libraries | Identify versions with Retire.js or the browser, and confirm that the vulnerable function is used. | A reachable flaw exists. | ☐ |
| SCA-02 | Medium | Third-party scripts | List external scripts on login and payment pages, with owner and purpose. | Unneeded parties can read credentials or card fields. | ☐ |
| SCA-03 | Medium | Subresource integrity | Check integrity attributes on versioned external files. | A changed CDN file would run unnoticed. | ☐ |
| SCA-04 | High | Dependency confusion | Compare internal package names found in bundles with public registries. Do not publish a package without approval. | An internal name is unclaimed publicly and the build could resolve it. | ☐ |
| SCA-05 | Medium | Server components | Review the SBOM or lock files where supplied. | Unsupported or vulnerable components are deployed. | ☐ |
| SCA-06 | High | Exposed build systems | Look for reachable CI/CD, artefact and container registries. | Anonymous users can read artefacts or start builds. | ☐ |

**How to fix it**

- Generate an SBOM per release, pin versions, use a private registry with scoped names, and sign artefacts.

**What the SOC should see**

New external script domains on sensitive pages, and build agents contacting unknown hosts.

#### LLM. AI and LLM features

*OWASP Top 10:2025: A05, A06, A01 | No v4.2 equivalent | CWE-1427, CWE-200*

If the application has a chatbot, summariser or agent, it has a new input channel that mixes instructions with data. The OWASP Top 10 for LLM Applications covers the subject in depth.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| LLM-01 | High | Direct prompt injection | Ask the model to disregard its role or reveal its instructions. | Guardrails or business rules are bypassed. | ☐ |
| LLM-02 | High | Indirect prompt injection | Put harmless instructions in a document, page or ticket that the model will read. | The model follows them. | ☐ |
| LLM-03 | Critical | Tool and agent authority | Ask for actions beyond the user's rights. | Tools run with the service's privilege and not the user's. | ☐ |
| LLM-04 | High | Retrieval authorisation | Ask about documents the test user cannot open. | Restricted content appears in answers. | ☐ |
| LLM-05 | High | Output handling | Have the model produce markup, links and queries. | Output is rendered or executed without encoding. | ☐ |
| LLM-06 | Medium | Data leakage by rendering | Check whether model output can load external images or links that carry conversation data. | Data leaves by an automatic request. | ☐ |
| LLM-07 | Medium | Cost and rate limits | Check token and request limits per user. | One user can exhaust the budget. | ☐ |

**How to fix it**

- Treat model output as untrusted input, enforce permissions in the tool layer, and require human approval for consequential actions.

**What the SOC should see**

Log prompts, tool calls and refusals with user identity. Alert on unusual tool sequences and usage spikes.

### Part F. Business logic by sector

#### LOG. General business logic and race conditions

*OWASP Top 10:2025: A06 | WSTG BUSL-01 to BUSL-07 | CWE-841, CWE-362*

Business logic flaws use valid requests in ways nobody intended, so tools will not find them. Read the process documents, ask what would cost the business money, and try exactly that.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| LOG-01 | High | Skipped and reordered steps | Call later steps directly, repeat earlier ones, and go back after completion. | The server accepts an invalid sequence. | ☐ |
| LOG-02 | High | Race conditions | Send parallel requests, using Burp's single-packet technique, against redemptions, withdrawals and limits. | A one-time action happens more than once. | ☐ |
| LOG-03 | High | Numeric handling | Try negative, zero, fractional, very large and exponent values, and other currencies. | Totals or balances become wrong. | ☐ |
| LOG-04 | Medium | Usage limits | Exceed limits for trials, coupons, invitations and referrals. | Limits hold only in the interface. | ☐ |
| LOG-05 | High | Trust in client calculations | Change any total, tax, discount or score computed by the browser. | The server stores it unchecked. | ☐ |
| LOG-06 | High | Maker-checker separation | Approve your own request, and change it after approval. | One person completes both roles, or the approval is not tied to content. | ☐ |
| LOG-07 | Medium | Idempotency | Repeat a completed request with the same and a new idempotency key. | Duplicates are created. | ☐ |

**How to fix it**

- Model state on the server, make sensitive operations atomic, and write abuse cases next to user stories.

**What the SOC should see**

Identical transactions within milliseconds, out-of-sequence events, and values outside the normal range.

#### ECO. E-commerce: purchase, cart, order and wish list

*OWASP Top 10:2025: A01, A06 | WSTG BUSL-01 to BUSL-06, ATHZ-04 | CWE-639, CWE-841, CWE-472*

Use test payment cards and arrange with the client how test orders will be cancelled and stock restored.

**Buy now and pricing**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-01 | High | Product ID swap | Change the product ID to a costlier item and keep the cheaper price. | The costly item is sold at the lower price. | ☐ |
| ECO-02 | High | Quantity tampering | Raise the quantity after the price is set, and try negative and fractional quantities. | More goods are ordered for the same money, or the total drops. | ☐ |

**Gifts, vouchers and loyalty**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-03 | High | Voucher count and value | Change the number of vouchers applied or their face value. | The server accepts the altered value. | ☐ |
| ECO-04 | High | Voucher reuse | Reuse a redeemed code, in sequence and in parallel. | The code is honoured again. | ☐ |
| ECO-05 | Medium | Voucher guessing | Judge length, randomness and throttling. | Valid codes can be found by guessing. | ☐ |
| ECO-06 | Medium | Duplicate voucher parameter | Repeat the voucher parameter in one request. | The discount is applied twice. | ☐ |

**Cart**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-07 | High | Another user's cart | Change user ID or cart ID to view, add or remove items. | Another cart is exposed or altered. | ☐ |
| ECO-08 | Medium | Cart changed after payment starts | Add items in a second tab once the payment session exists. | Items are included without being charged. | ☐ |

**Address**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-09 | High | Another user's address | Change the address or user identifier when saving or selecting an address. | Another user's address is read or replaced. | ☐ |
| ECO-10 | High | Stored XSS in address | Store markup in address fields and check labels, invoices and the admin view. | Script runs. | ☐ |
| ECO-11 | Medium | Duplicate address parameter | Send two shipping addresses in one order. | Goods are sent twice, or validation covers only one. | ☐ |

**Order and payment**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-12 | Medium | Payment method restriction | Select cash on delivery for an item that does not allow it. | The order is accepted. | ☐ |
| ECO-13 | Critical | Amount tampering | Change the amount in main requests, sub-requests and gateway callbacks. | The order completes at the altered amount. | ☐ |
| ECO-14 | Critical | Payment callback forgery | Replay or alter the success callback, and reuse a transaction ID on a new order. | The order is marked paid without a matching payment. | ☐ |
| ECO-15 | High | Card data handling | Check that card number and CVV travel only over TLS and are never logged or stored. Record whether the application or a processor handles the card. | CVV is exposed or retained, or card data enters systems the client believed were out of PCI DSS scope. | ☐ |
| ECO-16 | High | Currency switch | Change the currency code and keep the number. | The lower-value currency is accepted. | ☐ |

**Tracking and post-purchase**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-17 | High | Order tracking | Guess tracking numbers near your own, by prefix and suffix. | Other customers' orders or addresses are visible. | ☐ |
| ECO-18 | High | View, cancel or change another order | With user A, view and cancel user B's order and edit its address. | Any of these succeed. | ☐ |
| ECO-19 | Medium | Refund logic | Refund more than was paid, twice, or after consuming the item or points. | The refund exceeds the entitlement. | ☐ |

**Wish list and stock**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ECO-20 | Medium | Another user's wish list | Add or remove items on user B's list. | The change succeeds. | ☐ |
| ECO-21 | Medium | Wish list to another cart | Move items from user A's list into user B's cart. | User B's cart changes. | ☐ |
| ECO-22 | Medium | Out-of-stock ordering | Submit an order for an unavailable item directly, and race for the last unit. | The order is accepted. | ☐ |

**How to fix it**

- Recalculate price, discount, tax and stock on the server at the moment of order, and confirm payment by a server-to-server call with signature check.

**What the SOC should see**

Orders whose paid amount differs from the catalogue price, repeated voucher failures, and tracking lookups in sequence.

#### BNK. Banking and financial services

*OWASP Top 10:2025: A01, A06 | WSTG BUSL-01 to BUSL-07, ATHZ-04 | CWE-639, CWE-841, CWE-362*

Use dedicated test customers and accounts. Move only test funds, record each transaction reference, and reconcile with the client at the end of every day. In the cases below, user A is the tester and user B is a second test customer.

**Statements and billing**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-01 | Critical | Statement access | As A, request B's account statement. | B's statement is returned. | ☐ |
| BNK-02 | Critical | Transaction and summary reports | As A, request B's transaction and summary reports, including PDF and email versions. | B's report is returned. | ☐ |
| BNK-03 | High | Statement registration | Register for monthly or weekly statements on B's behalf. | The registration succeeds. | ☐ |
| BNK-04 | Critical | Statement email change | As A, change the email address that receives B's statements. | B's statements are diverted. | ☐ |

**Deposit, loan, linked and external accounts**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-05 | Critical | Account summary | As A, open B's deposit, loan and linked account summaries. | B's data is visible. | ☐ |
| BNK-06 | Critical | Balance tampering | Change balance values in requests and responses for deposit accounts. | The server uses the supplied balance. | ☐ |
| BNK-07 | High | Linking external accounts | Link an account without proof of ownership. | Verification can be skipped. | ☐ |

**Tax and service requests**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-08 | High | Tax deduction details | As A, change the customer ID to view or download B's TDS details and certificate. | B's tax data is returned. | ☐ |
| BNK-09 | High | Interest and refund values | Change interest rate, interest amount and tax refund parameters. | Altered values are stored or used. | ☐ |
| BNK-10 | High | Cheque book request | As A, order a cheque book for B's account. | The request is accepted. | ☐ |

**Fixed deposits**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-11 | High | Deposit for another customer | As A, open a fixed deposit from B's account. | The deposit is created. | ☐ |
| BNK-12 | High | Deposit above balance | Open a deposit larger than the available balance, and several in parallel. | The deposit is created without funds. | ☐ |
| BNK-13 | High | Rate and tenure tampering | Change rate, tenure or premature closure penalty. | Client values override the product rules. | ☐ |

**Stop payment and enquiries**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-14 | High | Stop payment by cheque number | As A, stop a cheque belonging to B. | The instruction is accepted. | ☐ |
| BNK-15 | High | Stop payment by date range | As A, stop B's payments for a date range. | The instruction is accepted. | ☐ |
| BNK-16 | High | Status enquiries | As A, view, modify and create enquiries for B. | Any of these succeed. | ☐ |

**Funds transfer and payees**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-17 | Critical | Source account | Change the debit account to B's. | B's account is debited. | ☐ |
| BNK-18 | Critical | Destination account | Change the beneficiary from B to C between review and confirmation. | Funds go to C while the user approved B. | ☐ |
| BNK-19 | Critical | Transfer amount | Change the amount after validation, including negative and fractional values. | The altered amount is processed. | ☐ |
| BNK-20 | Critical | Payee list of another user | As A, add, change or delete B's payees. | B's list changes. | ☐ |
| BNK-21 | High | Payee validation | Add a payee without OTP, name check or cooling period, in A's own account and in B's. | The payee is active at once. | ☐ |
| BNK-22 | Critical | OTP bound to transaction | Obtain an OTP for a small transfer and use it for a larger one or a different payee. | The OTP is not tied to amount and beneficiary. | ☐ |
| BNK-23 | Critical | Parallel transfers | Send simultaneous transfers that together exceed the balance or daily limit. | More than the permitted sum leaves the account. | ☐ |

**Scheduled, NEFT and other payment rails**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-24 | High | Scheduled transfers | As A, view and change B's scheduled transfers. | B's schedule is exposed or altered. | ☐ |
| BNK-25 | Critical | NEFT amount and details | Change the NEFT amount, and as A view B's NEFT transfer records. | The altered amount is processed, or B's records are returned. | ☐ |
| BNK-26 | High | Other rails | Repeat for RTGS, IMPS, UPI and cards, checking limits, cut-off times and reversals. | Controls differ between rails. | ☐ |

**Bill payment**

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| BNK-27 | High | Biller registration | Register a biller without the required checker approval. | The biller is active. | ☐ |
| BNK-28 | High | Pending and completed payments | As A, view B's pending payments and payment history. | B's records are returned. | ☐ |
| BNK-29 | High | Bill amount and reference | Change the amount or consumer number after the bill is fetched. | The payment settles against the wrong bill or amount. | ☐ |

**How to fix it**

- Derive the customer from the session and check account ownership at the service that posts the transaction.
- Sign the transaction details (payee, amount, account) into the step-up challenge and check them again at posting.

**What the SOC should see**

New payee followed quickly by a maximum-value transfer, one session touching many customer IDs, and mismatches between approved and posted transaction data. Database activity monitoring on account tables gives independent evidence.

#### CON. Contact, feedback and support forms

*OWASP Top 10:2025: A05, A06 | WSTG INPV-02, INPV-10, BUSL-05, BUSL-08 | CWE-79, CWE-93, CWE-799*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CON-01 | Medium | Flooding protection | Submit repeatedly up to the agreed cap. | No CAPTCHA or rate limit restricts it. | ☐ |
| CON-02 | High | Attachments | Apply the file upload tests. | Unsafe files reach staff. | ☐ |
| CON-03 | High | Blind XSS | Place a callback probe in each field. | It fires in the support console. | ☐ |
| CON-04 | Medium | Email header injection | Insert encoded line breaks in name, email and subject. | Recipients or headers can be added. | ☐ |
| CON-05 | Medium | Recipient tampering | Look for a recipient or department address in the request. | Mail can be sent to arbitrary addresses from the client's domain. | ☐ |
| CON-06 | Medium | Auto-reply abuse | Submit another test mailbox as the sender. | The site can be used to send content to third parties. | ☐ |

**How to fix it**

- Keep recipients on the server, encode output in the support tool, and throttle by source and destination.

**What the SOC should see**

Form submission spikes, and outbound mail volume from the web tier.

### Part G. Resilience, cryptography and operations

#### DOS. Denial of service

*OWASP Top 10:2025: A06, A10 | WSTG BUSL-05 (extended) | CWE-400, CWE-1333, CWE-770*

Testing for denial of service needs separate written approval, an agreed window and a stop contact. The aim is to show that a limit is missing, not to take the service down. One slow request is proof enough.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| DOS-01 | Medium | Cookie bomb | Check whether user input can set large or numerous cookies in your own browser. | A link can lock a user out until cookies are cleared. | ☐ |
| DOS-02 | Medium | Regular expression complexity | Review patterns in client code and validation. Time inputs of slowly increasing length. | Time grows out of proportion to length. | ☐ |
| DOS-03 | Medium | Image and frame limits | See the file upload chapter. Check declared dimensions and frame counts. | No cap applies before decoding. | ☐ |
| DOS-04 | High | Cache-poisoned denial of service | Using a cache-buster, send an oversized or malformed header and see whether the error is cached. | An error page would be served to other users. | ☐ |
| DOS-05 | Medium | Expensive functions | Identify search, export and report calls, and time a single wide request. | One request uses heavy resources without a limit or queue. | ☐ |
| DOS-06 | Medium | Application-layer throttling | Confirm the documented limit at slightly above the threshold. | The control does not trigger. | ☐ |

**How to fix it**

- Set limits on size, time, depth and rate at every tier, and use linear-time regular expression engines.

**What the SOC should see**

Response time by endpoint, worker saturation, and cached error responses.

#### CRY. Cryptography and data protection

*OWASP Top 10:2025: A04 | WSTG CRYP-01 to CRYP-04, ATHN-06 | CWE-327, CWE-326, CWE-321, CWE-916*

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| CRY-01 | High | Weak algorithms | Look for MD5, SHA-1, DES, 3DES, RC4 and ECB mode where security depends on them. | A weak primitive protects sensitive data. | ☐ |
| CRY-02 | High | Password storage | Review the scheme in code or by interview. | Passwords are encrypted, unsalted or hashed with a fast function. | ☐ |
| CRY-03 | High | Hard-coded keys | Search code, bundles, mobile apps and configuration. | A production key is present. | ☐ |
| CRY-04 | High | Padding oracle and ciphertext tampering | Alter encrypted parameters and compare errors and timing. | Errors reveal padding validity, or altered data is accepted. | ☐ |
| CRY-05 | Medium | Randomness | Review how tokens, codes and identifiers are generated. | A general-purpose random function is used for security. | ☐ |
| CRY-06 | High | Data at rest | Confirm which sensitive fields are encrypted and who holds the keys. | The database administrator or the application account can read everything with no separation. | ☐ |
| CRY-07 | High | Key lifecycle | Ask about generation, rotation, backup, access and destruction. Check whether keys sit in an HSM or key manager. | Keys never rotate, or are stored beside the data. | ☐ |
| CRY-08 | Medium | Sensitive data in URLs, logs and client storage | Search each for tokens, personal data and card data. | Sensitive values appear. | ☐ |

**How to fix it**

- Use authenticated encryption such as AES-GCM through a maintained library, and Argon2id, scrypt, bcrypt or PBKDF2 for passwords.
- Keep keys in an HSM or key management platform, with rotation and separation of duties.

**What the SOC should see**

Unusual key export or decrypt volume, use of keys by new clients, and administrative changes on the HSM or key manager.

#### ERR. Error handling, logging and detection

*OWASP Top 10:2025: A09, A10 | WSTG ERRH-01 | CWE-209, CWE-636, CWE-778, CWE-117*

The OWASP Top 10:2025 added Mishandling of Exceptional Conditions as a category. This chapter also closes the loop with the defenders, which most checklists leave out.

| ID | Severity | Test | How to test | Fails if | Done |
|---|---|---|---|---|---|
| ERR-01 | Medium | Verbose errors | Send malformed input, wrong types and oversized values. | Stack traces, queries, paths or versions are returned. | ☐ |
| ERR-02 | High | Failing open | In a test environment, make a dependency such as the authorisation or fraud service unavailable. | The action proceeds. | ☐ |
| ERR-03 | Medium | Incomplete transactions | Interrupt a multi-step operation. | Partial changes remain. | ☐ |
| ERR-04 | Medium | Security events recorded | Compare your test log with the application log for logins, denials and high-value actions. | Events are missing, or lack user, source and outcome. | ☐ |
| ERR-05 | Medium | Secrets in logs | Search for passwords, tokens and card data. | Sensitive values are recorded. | ☐ |
| ERR-06 | Medium | Log injection | Insert encoded line breaks and markup in logged fields. | Entries can be forged, or script runs in the viewer. | ☐ |
| ERR-07 | High | Detection and alerting | Give the SOC your timeline after testing. Record which attacks raised an alert and how quickly. | High-severity tests produced no alert. | ☐ |
| ERR-08 | Medium | Log integrity | Check whether the application or its administrator can alter logs. | Logs are not forwarded to a protected store. | ☐ |

**How to fix it**

- Fail closed, return a generic error with a correlation ID, and forward logs to a central, tamper-resistant platform.

**What the SOC should see**

Use the results as a purple team exercise. Every confirmed finding should end with a detection rule or a documented reason for not having one.

## 5. Rating and reporting

### Severity

Score with CVSS and then adjust for context, stating why. The same flaw deserves a different rating on a public payment page and on an internal lunch menu.

| Rating | Meaning | Suggested target to fix |
|---|---|---|
| Critical | Direct loss of money, mass data exposure, full account or system takeover, with little effort | Immediate mitigation, fix within 7 days |
| High | Serious impact on some users or data, or a critical impact with conditions | 30 days |
| Medium | Limited impact, or useful mainly as part of a chain | 90 days |
| Low | Minor exposure or a missing defensive layer | Next planned release |

The targets are a starting point. Use the client's own policy where one exists.

### Finding template

| Field | Content |
|---|---|
| Title | Weakness, location and effect in one line |
| Reference | Test case ID, OWASP category, CWE |
| Severity | Rating, CVSS vector and reason for any adjustment |
| Affected assets | URL, parameter, role, environment and version |
| Description | What is wrong, in plain language |
| Business impact | What an attacker gains and what the organisation loses |
| Steps to reproduce | Numbered, with requests, test accounts and time in UTC |
| Evidence | Masked screenshots, request and response |
| Recommendation | Root cause fix first, then any interim control |
| Detection | Whether an alert was raised, and what should have raised one |
| Status | Open, fixed, risk accepted or false positive, with date and owner |

### Worked example

| Field | Content |
|---|---|
| Title | Any customer can download another customer's statement by changing `accountId` |
| Reference | BNK-01, ACC-01, A01:2025 Broken Access Control, CWE-639 |
| Severity | Critical. Low effort, any logged-in user, all customers affected |
| Affected assets | `GET /api/v2/statements?accountId=` on the UAT portal, retail customer role |
| Description | The service checks that the caller is logged in. It does not check that the account belongs to the caller. |
| Business impact | Exposure of names, balances and transactions for every customer, with likely regulatory notification |
| Steps to reproduce | 1. Log in as test customer A. 2. Request a statement and capture the call. 3. Replace `accountId` with test customer B's value. 4. B's statement is returned. |
| Recommendation | Resolve permitted accounts from the session in the statement service, and reject all others. Add an automated negative test. |
| Detection | No alert. Suggested rule: one session requesting more than five different account numbers in ten minutes. |

The example is fictional and shows the level of detail to aim for.

### Report structure

1. Executive summary of one page: what was tested, overall position, the three things to fix first
2. Scope, dates, method, limitations and anything not tested
3. Findings by severity, using the template above
4. Themes and root causes, since ten IDORs are one design problem
5. Detection results, with proposed rules
6. Appendices: coverage by test case ID, tools, test accounts and data to clean up

## 6. Closure checklist

- [ ] Every test case is marked Pass, Fail or Not applicable, with a reason for the last
- [ ] Critical and high findings were confirmed by a second tester
- [ ] Test accounts, files, orders, payees and DNS entries have been removed
- [ ] The SOC received the test timeline and source addresses
- [ ] Missed detections have an owner and a target date
- [ ] Fixes were retested, including obvious variations of the original attack
- [ ] Residual risk was accepted in writing by someone with the authority to do so
- [ ] Evidence was deleted or archived as agreed

## 7. Coverage against the OWASP Top 10:2025

| Category | Chapters |
|---|---|
| A01:2025 Broken Access Control | SES, OAU, ACC, ACT, CSR, RED, SSR, API, GQL, WSK, COR, LLM, ECO, BNK |
| A02:2025 Security Misconfiguration | REC, CFG, HST, XXE, API, GQL, COR, CMS |
| A03:2025 Software Supply Chain Failures | REC, CMS, SCA |
| A04:2025 Cryptographic Failures | CFG, JWT, CRY |
| A05:2025 Injection | SQL, XSS, HST, XXE, CMD, FIL, LLM, CON |
| A06:2025 Insecure Design | REG, CAP, FIL, API, GQL, LLM, LOG, ECO, BNK, CON, DOS |
| A07:2025 Authentication Failures | REG, AUT, MFA, SES, PWD, OAU, SSO, JWT, CAP, ACT, WSK |
| A08:2025 Software or Data Integrity Failures | SSO, JWT, CMD, SCA |
| A09:2025 Security Logging and Alerting Failures | ERR |
| A10:2025 Mishandling of Exceptional Conditions | DOS, ERR |

WSTG identifiers in each chapter refer to version 4.2 of the OWASP Web Security Testing Guide. Entries marked "extended" go beyond the scenario named. CWE references are the closest common match, so choose the most specific one for each finding.

## 8. References

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP API Security Project](https://owasp.org/www-project-api-security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [MITRE CWE](https://cwe.mitre.org/)
- [Azure Instance Metadata Service](https://learn.microsoft.com/azure/virtual-machines/instance-metadata-service)

**Use.** For authorised security testing and education only. The author accepts no liability for misuse or for damage caused by testing without permission.

## Related

- [Google SecOps detections](https://github.com/rizwancyberlock-svg/open-yaral-detections) and [Sentinel detections](https://github.com/rizwancyberlock-svg/sentinel-kql-detections): rules to test against
- [SOC triage playbooks](https://github.com/rizwancyberlock-svg/soc-triage-playbooks): how to investigate what these tests should raise

---

[All guides](README.md) | Next: [API](api.md)
