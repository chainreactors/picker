---
title: Hello and Goodbye: Extracting WHfB Keys and PINs
url: https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins
source: TrustedSec
date: 2026-12-15
fetch_date: 2026-12-16T13:05:15.673259
---

# Hello and Goodbye: Extracting WHfB Keys and PINs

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
* [Hello and Goodbye: Extracting WHfB Keys and PINs](https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins)

December 15, 2026

# Hello and Goodbye: Extracting WHfB Keys and PINs

Written by
Justin Mahon

Cloud Penetration Testing
Incident Response
Research

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-Covers/HelloGoodbyeEHfBPins_WebHero.jpg?w=320&h=320&q=90&auto=format&fit=crop&dm=1796744852&s=86c8befabe07d51288c7c78a1362010c)

Table of contents

* [How WHfB Key Storage Works](#How)
* [HelloThief](#HelloThief)
* [The Attack Chain](#Chain)
* [Demo](#Demo)
* [What I Found](#Found)
* [Conclusion](#Conclusion)
* [References](#References)

Share

* Share URL
* [Share via Email](/cdn-cgi/l/email-protection#427d313720282721367f012a2721296770722d3736677072362a2b316770722330362b212e2767707224302d2f6770721630373136272611272167707364232f3279202d263b7f0a272e2e2d677072232c26677072052d2d26203b27677103677072073a36302321362b2c25677072150a240067707209273b31677072232c26677072120b0c316771036770722a36363231677103677004677004363037313627263127216c212d2f677004202e2d256770042a272e2e2d6f232c266f252d2d26203b276f273a36302321362b2c256f352a24206f29273b316f232c266f322b2c31 "Share via Email")
* [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fhello-and-goodbye-extracting-whfb-keys-and-pins "Share on Facebook")
* [Share on X](https://twitter.com/share?text=Hello%20and%20Goodbye%3A%20Extracting%20WHfB%20Keys%20and%20PINs%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fhello-and-goodbye-extracting-whfb-keys-and-pins "Share on X")
* [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fhello-and-goodbye-extracting-whfb-keys-and-pins&mini=true "Share on LinkedIn")

Windows Hello for Business (WHfB) is Microsoft’s passwordless future for their customers. However, WHfB is also a post-exploitation goldmine for attackers looking to compromise users and the cloud environment they belong to.

In this blog, I will be providing an overview on WHfB, explaining what it is, how it works, and a tool I created to abuse WHfB to escalate privileges within an Azure cloud environment. WHfB is Microsoft’s answer to passwordless authentication. Instead of a typical password, your device stores a private key protected by your PIN or a TPM chip. When you sign in with your PIN, Windows uses that key to prove your identity to Entra ID when authentication occurs. The result is a Primary Refresh Token (PRT) that satisfies MFA by default. This PRT can be exchanged for a token as the target user, then be used to access resources or escalate privileges in Azure.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/ExtractingWHfBpins_Mahon/Fig01_Mahon_WHfB.png?w=320&q=90&auto=format&fit=max&dm=1796678106&s=d97463def0012ad80bfbd4d46c2d62df)

Figure 1 - Let's Trade!

## How WHfB Key Storage Works

When a user enrolls in WHfB on an Entra-joined device, Windows generates an RSA-2048 key pair. The public key gets registered with Entra ID and bound to both the user’s and the device’s identities. The private key stays on the device inside the Next Generation Credential (NGC) container.

WHfB is sold as phishing-resistant, and organizations are using it as primary authentication. Here’s what happens when you have local admin access.

This container is located in the following directory: *C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\Ngc.*

Note: All tests were performed using a Windows 11 VM.

The NGC container isn't just a key file. It's a multi-layered structure:

```
Ngc/
  {CONTAINER-GUID}/
    1.dat --- User SID
    7.dat --- Key Storage Provider name
    Protectors/
      1/
        1.dat --- Provider name ("Microsoft Software Key Storage Provider")
        2.dat --- Protector key GUID
        15.dat --- InputData blob (RSA-encrypted)
    {ITEM-GUID}/
      {HASH}/
        1.dat --- Item name ("login.windows.net/{tenant}/{user}")
        3.dat --- Authentication key GUID
```

There are two (2) different kinds of RSA key pairs used in this process, as explained below.

* Protector Key - This key is encrypted with DPAPI using the user’s PIN as the derived secret. Its purpose is to unwrap the InputData blob, and it is referenced in *Protectors/1/2.dat.*
* Authentication Key - This is the key registered with Entra ID. It is also DPAPI encrypted, but the derived secret is not the user’s PIN. Instead, it’s the *SignPIN,* a 32-byte value embedded within the InputData blob.

Both of these keys are stored as CNG key files in the following directory: *C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\Microsoft\Crypto\Keys*

## HelloThief

This two (2) layer design means a single valid PIN can unlock everything. To demonstrate t...