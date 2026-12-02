---
title: SPN Validation
url: https://trustedsec.com/blog/spn-validation
source: TrustedSec
date: 2026-12-01
fetch_date: 2026-12-02T23:31:55.277922
---

# SPN Validation

[Skip to Main Content](#main)

[TrustedSec](https://trustedsec.com/)

* [Solutions](https://trustedsec.com/solutions)

  ## Solutions

  Our custom solutions are tailored to address the unique challenges of different roles in security.

  [Solutions](https://trustedsec.com/solutions)

  + [01

    For Leadership

    We understand the challenges facing modern executives and develop solutions unique to leaders.](https://trustedsec.com/solutions/for-leadership)
  + [02

    For Operations

    We stay one step ahead to proactively safeguard our clients and partners.](https://trustedsec.com/solutions/for-operations)
  + [03

    For Infrastructure

    From architecture to resiliency and maintainability, we keep your tech aligned to best practices.](https://trustedsec.com/solutions/for-infrastructure)
  + [04

    For Assurance

    Our compliance experts guide partners through regulatory requirements to ensure standards are met.](https://trustedsec.com/solutions/for-assurance)
* [Services](https://trustedsec.com/services)

  ## Services

  From building to testing to hardening, our services support security at every stage.

  [Services](https://trustedsec.com/services)

  + [01

    Design

    Design an exceptional, custom security program alongside our security experts.](https://trustedsec.com/services/design)
  + [02

    Evaluate

    Evaluate your security program with proven assessment methodologies.](https://trustedsec.com/services/evaluate)
  + [03

    Harden

    Harden your security program with the help of our security experts.](https://trustedsec.com/services/harden)
  + [04

    Respond

    Respond to threats to your security program with the help of our security experts.](https://trustedsec.com/services/respond)
* [Research](https://trustedsec.com/research)
* [Blog](https://trustedsec.com/blog)
* [Resources](https://trustedsec.com/resources)
* [About Us](https://trustedsec.com/about-us)

  ## About Us

  Driven by purpose, fueled by experts.

  [About Us](https://trustedsec.com/about-us)

  + [01

    Our Team

    Meet our security experts.](https://trustedsec.com/about-us/our-team)
  + [02

    Our Partners

    Become a TrustedSec partner to help your customers anticipate and prepare for potential attacks.](https://trustedsec.com/about-us/our-partners)
  + [03

    News

    Our team is trusted by local and national media to be the subject matter experts for security news.](https://trustedsec.com/about-us/news)
  + [04

    Events

    See our upcoming webinars, conferences, talks, trainings, and more!](https://trustedsec.com/about-us/events)

Search

Menu

Search Input

Search

* [Contact Us](https://trustedsec.com/contact)
* [Report a breach](https://trustedsec.com/report-a-breach)

* [Solutions](https://trustedsec.com/solutions)
* [Services](https://trustedsec.com/services)
* [Research](https://trustedsec.com/research)
* [Blog](https://trustedsec.com/blog)
* [Resources](https://trustedsec.com/resources)
* [About Us](https://trustedsec.com/about-us)

Search

* [Contact Us](https://trustedsec.com/contact)
* [Report a breach](https://trustedsec.com/report-a-breach)

* [Blog](https://trustedsec.com/blog)
* [SPN Validation](https://trustedsec.com/blog/spn-validation)

December 01, 2026

# SPN Validation

Written by
Alex Ball

Research
Penetration Testing
Active Directory Security Review

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-Covers/SPNValidation_WebHero.jpg?w=320&h=320&q=90&auto=format&fit=crop&dm=1794580530&s=d84124c71b91f8508b60e4c2e92f6078)

Table of contents

* [Enter Server SPN Target Name Validation](#Enter)
* [What It Does](#What)
* [Why It Matters](#Why)

Share

* Share URL
* [Share via Email](/cdn-cgi/l/email-protection#1b24686e79717e786f2658737e78703e292b746e6f3e292b6f7372683e292b7a696f7278777e3e292b7d6974763e292b4f696e686f7e7f487e783e292a3d7a766b2079747f6226484b553e292b4d7a77727f7a6f7274753e285a3e292b736f6f6b683e285a3e295d3e295d6f696e686f7e7f687e78357874763e295d7977747c3e295d686b75366d7a77727f7a6f727475 "Share via Email")
* [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fspn-validation "Share on Facebook")
* [Share on X](https://twitter.com/share?text=SPN%20Validation%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fspn-validation "Share on X")
* [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fspn-validation&mini=true "Share on LinkedIn")

## A Brief Kerberos Recap

Within an Active Directory environment, users authenticate to resources using Kerberos. It usually goes something like this:

1. Determine which service to connect to on which host, and derive an SPN of the form *service*/*host*.
2. Ask the KDC for a ticket to this SPN.
   a. The KDC searches for an account matching the SPN and fetches the long-term key.
   b. The KDC composes a ticket encrypted with this key.
3. Send the SPN to the target host.
4. If the server can decrypt the ticket with its key, the user is authenticated.

This is greatly simplified. For a more detailed analysis, see [my blog article on Kerberos](https://trustedsec.com/blog/kerberos-with-titanis). In Active Directory, the SPN maps to a computer account with a long-term key, just like a normal user account. A computer account usually has several SPN mappings, most notably **host/***hostname*. All SPNs mapping to the same account share the same key, so they can usually be used interchangeably. The only thing the host usually cares about is whether or not it can decrypt the ticket. In fact, you can request a ticket with the SPN **SERVER$** or even use U2U authentication with SMB.

For example, on Titanis, you could use these:

```
Smb2Client ls //lumon-fs1/c$ -UserName … -SpnOverride cifs/lumon-fs1=LUMON-FS1$ -Password … -Kdc lumon-dc1
Smb2Client ls //lumon-fs1/c$ -UserName … -U2u LUMON-FS1$ -Password … -Kdc lumon-dc1
```

Since both commands result in a ticket with a key matching that of the computer account, the server accepts them.

### Quick NTLM Note

Although NTLM doesn’t require SPNs like Kerberos does, NTLMv2 optionally provides the SPN within the NTLM\_AUTHENTICATE packet. This SPN is evaluated in the same manner as if Kerberos had been used. In Titanis, -SpnOverride affects NTLM as well.

## Enter Server SPN Target Name Validation

Windows offers a policy that requires the SPN on the ticket to match both the service class and the host name. This may be configured either as a group policy:

|  |  |  |
| --- | --- | --- |
| Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options > Microsoft network server: Server SPN target name validation level | | |

Or as a registry value:

|  |  |  |
| --- | --- | --- |
| HKEY\_LOCAL\_MACHINE\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters Value: SmbServerNameHardeningLevel (REG\_DWORD) 1 or 2 | | |

The policy offers three (3) settings:

1. Disabled: The server does not require that an SPN be specified, nor does it verify any SPN that is provided.
2. Accept (1): If the client provides an SPN, validate it, and fail the authentication if the provided SPN doesn’t match what the server expects.
3. Require (2): The client must provide an SPN, and the SPN must be valid.

When using Kerberos, the SPN validation occurs after the ticket itself is validated. That is, if the ticket is invalid, the server rejects the authentication request with KRB5KRB\_AP\_ERROR\_MODIFIED (41) to indicate that the server cannot decrypt the ticket.

This policy only affects SMB. It does not affect other protocols, such as RPC. RPC bindings over named pipes are affected, while RPC bindings over TCP are not. While there is a similar-sounding policy for Kerberos named “Require strict target SPN match on remote procedure calls”, it is unrelated and does not perform the same validation.

## What It Does

With this policy enabled, the server accepts SPNs matching:

1. The NetBIOS computer name: **cifs/LUMON-F...