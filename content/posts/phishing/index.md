---
title: "Understanding What the Phishing Attacker Wants"
date : 2026-11-23T11:29:58+08:00
tags : [ "attack", "passkeys", "phishing"  ]
categories : [ "Posts" ]
summary: "A practical model for understanding attacker's objectives in phishing attacks."
draft: false
---

{{< lead >}}
*Phishing is a social-engineering attack in which an attacker uses a deceptive message, website, form, phone call, or other communication to persuade a victim to take an unsafe action.*
{{< /lead >}}

This article is to provide a practical model for understanding the 4 objectives of phishing.

## Phishing Objectives

Phishing is often discussed as if it were a single type of attack. 
In practice, phishing can pursue different objectives, and those objectives require different security controls.

Here, we separates phishing into 4 primary forms based on their objectives:

 1. **Credential phishing**: steal authentication information.
 1. **Phishing for information**: obtain sensitive or actionable information.
 1. **Malware-based phishing**: compromise an endpoint or system by causing malicious code to execute.
 1. **Action or transaction phishing**: socially engineer an authorized user into intentionally performing a fraudulent or otherwise harmful action.

> This objective-based model should be kept separate from delivery methods such as email phishing, spear phishing, smishing, vishing, and QR-code phishing. 
> Those terms describe **how the attacker reaches the victim**, while the four categories above describe **what the attacker ultimately wants the victim to do**.

{{< alert icon="fire" >}}
**What is phishing?**

*Phishing is a social-engineering attack in which an attacker uses a deceptive message, website, form, phone call, or other communication to persuade a victim to take an unsafe action.*

*The unsafe action may include:*

- *Entering login credentials into a fake website*
- *Disclosing personal, financial, customer, or corporate information*
- *Approving an unexpected authentication request*
- *Authorizing access through a malicious consent page*
- *Making a fraudulent payment*
- *Opening a malicious attachment or installing software*

{{< /alert  >}}


## Form 1

**Objective**
: Credential phishing.
: The attacker wants to obtain information that can be used to authenticate as the victim, such as:

     - Username and password
     - One-time password
     - Authentication recovery code
     - Security question answers
     - Session token or authenticated browser session

#### Attack Flow

```text
Phishing message
       ↓
Link to a fake version of a familiar login page
       ↓
Victim enters authentication information
       ↓
Attacker captures or relays the information
       ↓
Attacker attempts to access the real service
```

For example, an email may *claim* that the victim's Microsoft 365 account requires urgent verification. 
The link leads to a website designed to resemble the genuine Microsoft sign-in page in which is a faked-login page. 
Login credential (username/password) entered by victim into that page is *sent* to the attacker.

{{< alert icon="fire" >}}
**Credential Phishing**

This is also commonly known as: **Credential phishing**, **Credential harvesting**, **Credential-harvesting phishing**, **Phishing to obtain login credentials**
{{< /alert >}}

#### Mitigation

This form of phishing can be mitigated by **Password Managers** and **Passkeys**.

**Password managers**

A password manager normally associates a saved password with the legitimate website's domain.

If the victim visits an imitation domain, the password manager should not automatically fill the saved credentials.

This provides a useful warning, but it is not absolute protection. 
A user may still manually copy or type a password into the fake website.

**Passkeys**

Passkeys provide stronger protection because authentication is cryptographically bound to the legitimate website or service. 
A passkey ***registered*** for the legitimate site cannot normally be used on a look-alike phishing domain.

Unlike a password, there is no reusable passkey secret that the user can type into a phishing form.

| Control | Protection against conventional credential phishing |
|---|---|
| Password manager | Strong mitigation, but users may bypass it |
| Passkey | Very strong, phishing-resistant mitigation |

Passkeys do not eliminate every account-takeover technique. 

Attackers may still use social engineering, account recovery abuse, malicious OAuth consent, endpoint compromise, or session theft. 
However, passkeys significantly reduce the classic fake-login-page attack path.

## Form 2

**Objective**
: Phishing for information.
: The attacker wants the victim to disclose sensitive or actionable information directly.

Examples include:

 - Identity card or passport details
 - Date of birth and home address
 - secret questions and answers
 - Bank account or payment-card information
 - Customer records
 - Employee information
 - Salary details or payslips
 - Internal documents
 - Business plans or confidential project information
 - One-time passwords or account recovery information

#### Attack Flow

```text
Phishing message
       ↓
Link to a deceptive website or online form
       ↓
Victim is asked to provide sensitive information
       ↓
Victim submits the information
       ↓
Attacker collects and abuses it
```

The website does not need to be completely unknown. 
It may be:

 - A look-alike domain
 - A compromised legitimate website
 - An abused cloud-hosted form
 - A page hosted on a normally trusted service
 - A newly registered domain with no established reputation

The important distinction is the attacker's objective, not whether the website is familiar.

**Phishing for Information**
: This is also the name used by MITRE ATT&CK for technique **T1598**. 
: MITRE's category includes attempts to obtain credentials or other actionable information, so it overlaps with credential phishing.

Sometimes, this form of phishing is also known as **Sensitive-information phishing**.

#### Mitigation

This most effective mitigation to this form of phishing attack is **Education**.

Users are trained not to disclose sensitive information to any website during company trainings.
And users must have a channel to ***challenge*** the source if there is any suspicious form of request (to fill up information or survey forms).

## Form 3

**Objective**
: Malware-based phishing.
: The attacker uses phishing as the initial delivery mechanism to compromise the victim's endpoint or system. 
: The user may be persuaded to open an attachment, download and install a malicious package, or visit a malicious website. 

In some cases, simply loading malicious web content may be sufficient if the browser or another component contains an exploitable vulnerability.

#### Attack Flow

```text
Phishing message
       ↓
User opens a link or attachment
       ↓
Malicious download, installer, document, or browser exploit
       ↓
Code executes on the endpoint
       ↓
Endpoint compromise
       ↓
Possible credential theft, lateral movement, data theft, or ransomware
```

The phishing attack is the **delivery or social-engineering stage**. 
Ransomware is a possible downstream payload or impact.

Often, this is also known as **drive-by attack** (most often a drive-by download or drive-by install). 
It is a cyberattack that silently downloads or installs malicious software onto a device just because you visited a webpage—often with zero clicks or consent. [^1]

[^1]: [Drive-by Download](https://en.wikipedia.org/wiki/Drive-by_download)

#### Mitigation

Important controls include secure email and web filtering, browser and operating-system patching, application control, endpoint detection and response, least privilege, attack-surface reduction, and network segmentation.

## Form 4

**Objective**
: Action or transaction phishing
: The attacker does not necessarily need to steal credentials, collect sensitive data, or execute malware. Instead, the attacker persuades an authorized person to perform a legitimate function for a fraudulent purpose.

Examples include:

 - Approving a fraudulent payment
 - Changing a supplier's bank-account details
 - Purchasing gift cards for an impersonated executive
 - Approving an unexpected business request
 - Redirecting an invoice payment
 - Authorizing access that the victim believes is legitimate

#### Attack Flow

```text
Impersonated executive, supplier, colleague, or business partner
       ↓
Urgent or convincing request
       ↓
Victim independently logs in to the legitimate business system
       ↓
Victim intentionally performs an authorized action
       ↓
Fraudulent business outcome
```

This category is common in business email compromise and payment fraud. 
Strong authentication alone cannot prevent it because the real, authorized user may perform the action.

#### Mitigation

Important controls therefore include independent verification, segregation of duties, dual approval, transaction limits, payment-change verification, fraud monitoring, and user awareness.

#### Form 4 != CSRF

Action or transaction phishing means the **human is socially engineered into intentionally performing the action**.

If a crafted link instead exploits a web application so that the victim's authenticated browser automatically submits an unintended request, that is a technical exploitation scenario such as **Cross-Site Request Forgery (CSRF)**. 

Phishing may have delivered the malicious link, but CSRF is the vulnerability/exploitation mechanism.

```text
Phishing link → victim clicks 
                          ↓
           vulnerable application / CSRF → unintended request
```

That is different from:

```text
Phishing request → victim is deceived 
                          ↓
           victim intentionally approves transaction
```

> Nonetheless, phishing may serve as the delivery or social-engineering technique used to trigger exploitation of a CSRF vulnerability.


## The FAQ

**1. Why passkeys do not solve the second form?**

A passkey protects an authentication exchange. 
It does not decide whether a person should disclose information in an ordinary web form.

For example, a fraudulent website may ask the victim to enter:

- Full name
- Identity card number
- Mobile number
- Salary
- Bank details
- A copy of a payslip

There may be no login process for the passkey to protect. A password manager may also have no role because the requested information is not a saved password.

This makes sensitive-information phishing a broader data-protection and human-decision problem.

**2. Is user education the only protection?**

No. Education remains important, but it should not be the only control. 

The most effective way of protection should be to prevent attacks from reaching users, restrict inappropriate data disclosure, and make mistakes less damaging.

**3. How about other delivery methods?** 

Objective and delivery method are separate dimensions.

Spear phishing, whaling, smishing, vishing, QR-code phishing and phishing through collaboration or social-media services should not be treated as additional objectives. They describe targeting or delivery.

For example:

```text
QR code → fake login page → Credential phishing
SMS → deceptive form → Phishing for information
Email attachment → malware → Malware-based phishing
Voice call → fraudulent payment request → Action / transaction phishing
```

## Defensive Layers

Here, we try to cover 6 security controls that can provide as additional defensive layers.

#### 1. Stop the phishing message

Use controls such as:

 - Email authentication using SPF, DKIM, and DMARC
 - Secure email gateways and cloud email protection
 - Attachment and URL analysis
 - Detection of impersonation, display-name abuse, and look-alike domains
 - External-sender warnings where appropriate

These controls reduce exposure but cannot identify every deceptive message.

#### 2. Prevent access to malicious destinations

Use controls such as:

 - DNS filtering
 - Secure web gateways
 - URL reputation services
 - Browser reputation and safe-browsing features
 - Endpoint detection and response
 - Isolation or detonation of suspicious web content

These controls are strongest when a domain or page is already known to be malicious. 
Newly created or compromised websites may evade reputation-based detection.

#### 3. Restrict sensitive data leaving the organization

Data loss prevention can detect or block activities such as:

 - Uploading classified documents to unapproved websites
 - Copying customer information into unmanaged services
 - Sending sensitive files through personal email or cloud storage
 - Uploading corporate documents from a managed endpoint

However, data loss prevention has limits. 
It is usually more effective for corporate documents and structured data than for information that exists only in a user's memory. 
It may not reliably stop someone from manually entering a date of birth, identity number, or other personal fact into a website.

#### 4. Establish clear information-handling rules

Users need simple and verifiable rules, for example:

 - Do not provide confidential data through a link received in an unsolicited message.
 - Access business services through approved bookmarks, portals, or applications.
 - Verify unusual requests through a separate, trusted communication channel.
 - Do not share passwords, passkeys, one-time passwords, or recovery codes.
 - Treat unexpected requests for identity documents, payment information, or file uploads as suspicious.

#### 5. Make reporting easy

Provide a visible phishing-reporting function in the email client and a clear security contact. 
Fast reporting helps the security team block related messages, domains, and indicators before more users are affected.

#### 6. Use realistic awareness exercises

Awareness exercises should test more than fake login pages. 
They should also cover:

 - Requests for customer or employee data
 - Fake surveys and benefit forms
 - Invoice and payment redirection
 - QR-code phishing
 - Malicious OAuth consent
 - Requests to upload documents
 - Social engineering through phone calls or messaging platforms

The purpose should be to improve recognition and reporting, not merely to count link clicks.

## Comparison

Here're the recommended four-objective model for an internal control framework.

| Objective | Practical category | What the attacker wants | Main defensive focus |
|---|---|---|---|
| **Steal authentication** | **Credential phishing** | Credentials, authentication codes, or account access | Passkeys, password managers, phishing-resistant authentication, email/web filtering, session and recovery protection |
| **Steal information** | **Phishing for information** | Sensitive or actionable information | Email/web filtering, data loss prevention, data-handling rules, verification, awareness |
| **Compromise a system** | **Malware-based phishing** | Malicious code execution or endpoint compromise | Patching, application control, EDR, secure email/web controls, least privilege, segmentation |
| **Induce a fraudulent action** | **Action / transaction phishing** | An authorized human performs a harmful business action | Independent verification, segregation of duties, dual approval, transaction controls, fraud monitoring |

Formal frameworks do not necessarily use these four categories as a single taxonomy. 
This model deliberately classifies phishing by **attacker objective** because each objective maps cleanly to a different set of enterprise controls.

## Key Takeaways

A phishing defence should not focus only on whether a user clicks a link. 

A click can lead to very different outcomes. 

The more useful question is: **what does the attacker want to achieve after contact with the victim?**

```text
                         PHISHING
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
 Steal authentication   Steal information   Compromise system
 Credential phishing    Phishing for info   Malware-based phishing
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                            ▼
                 Induce fraudulent action
                 Action / transaction phishing
```

The 4 forms of phishing attack require different defensive strengths:

 1. **Credential phishing**: passkeys, password managers and phishing-resistant authentication can provide particularly strong protection.
 1. **Phishing for information**: data controls, verification, web/email protection and user judgment remain important.
 1. **Malware-based phishing**: secure configuration, rapid patching, application control and endpoint detection are critical.
 1. **Action/transaction phishing**: business-process controls such as independent verification and dual authorization are essential.

Across all four, secure email, web filtering, endpoint controls and easy phishing reporting provide common defensive layers.

The strategic goal is not to expect users to recognize every attack. 
It is to combine authentication, data, endpoint and business-process controls so that human mistakes are less likely to become security incidents.

## References

 - CISA, NSA, FBI and MS-ISAC, [Phishing Guidance: Stopping the Attack Cycle at Phase One](https://www.cisa.gov/sites/default/files/2025-03/Phishing%20Guidance%20-%20Stopping%20the%20Attack%20Cycle%20at%20Phase%20One%20508.pdf)
 - CISA / MITRE ATT&CK mapping, [Phishing for Information (T1598)](https://www.cisa.gov/eviction-strategies-tool/info-attack/T1598)

