---
title: Getting Started With Microsoft Cloud Services
url: https://trustedsec.com/blog/getting-started-microsoft-cloud-services
source: TrustedSec
date: 2026-12-17
fetch_date: 2026-12-18T07:28:17.149635
---

# Getting Started With Microsoft Cloud Services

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
* [Getting Started With Microsoft Cloud Services](https://trustedsec.com/blog/getting-started-microsoft-cloud-services)

December 17, 2026

# Getting Started With Microsoft Cloud Services

Written by
Ryan Boyle

Cloud Assessment
Cloud Baseline Configuration Review
Office 365 Security Assessment

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-Covers/GettingStartedMicrosoftCloudServ_WebHero.jpg?w=320&h=320&q=90&auto=format&fit=crop&dm=1796755071&s=0ded8c2271a190d35896128f43dceb8c)

Table of contents

* [The Basics](#Basics)
* [Managing Your Environment](#Managing)
* [The Hardening Aspect](#Aspect)
* [Conditional Access: The Inverse of a Firewall](#Conditional)
* [Managing It All With PowerShell](#PowerShell)
* [Wrapping Up](#Up)

Share

* Share URL
* [Share via Email](/cdn-cgi/l/email-protection#4f703c3a2d252a2c3b720c272a2c246a7d7f203a3b6a7d7f3b27263c6a7d7f2e3d3b262c232a6a7d7f293d20226a7d7f1b3d3a3c3b2a2b1c2a2c6a7d7e692e223f742d202b3672082a3b3b2621286a7d7f1c3b2e3d3b2a2b6a7d7f18263b276a7d7f02262c3d203c20293b6a7d7f0c23203a2b6a7d7f1c2a3d39262c2a3c6a7c0e6a7d7f273b3b3f3c6a7c0e6a7d096a7d093b3d3a3c3b2a2b3c2a2c612c20226a7d092d2320286a7d09282a3b3b262128623c3b2e3d3b2a2b6222262c3d203c20293b622c23203a2b623c2a3d39262c2a3c "Share via Email")
* [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fgetting-started-microsoft-cloud-services "Share on Facebook")
* [Share on X](https://twitter.com/share?text=Getting%20Started%20With%20Microsoft%20Cloud%20Services%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fgetting-started-microsoft-cloud-services "Share on X")
* [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fgetting-started-microsoft-cloud-services&mini=true "Share on LinkedIn")

As a Security Consultant at TrustedSec, I recently transitioned from performing external and internal network penetration tests to a green team perspective, providing hardening and remediation services for Microsoft 365 (M365) environments. My goal with this post is to share what I've learned so far: the resources available to you, and the things worth keeping in mind when you start securing a Microsoft Cloud tenant.

A lot of organizations rely heavily on Microsoft's cloud services, and even more are in the middle of adopting them, whether as a hybrid model or a full migration. The benefits are easy to see: scalability, centralized management, reduced reliance on physical infrastructure, and extensive documentation and support. But being widely adopted is not the same as being well configured. It is still very common to find misconfigurations that carry serious, tenant-wide impact. Hopefully after reading this general overview, you'll have a better understanding of M365 as a whole.

## Everything is Fine

There is an enormous amount you could learn about the Microsoft ecosystem. The certifications alone for M365 + Azure can take a substantial amount of time, and it will only grow. The good news is that a lot of the information is available for free through [Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/?view=o365-worldwide), which offers training and technical documentation directly from Microsoft.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/GettingStartedMicroCloudServices_Boyle/Fig01_Boyle_MicroCloudServices.jpg?w=320&q=90&auto=format&fit=max&dm=1796755492&s=234cee8278c53234ea5de637ae7699ca)

The tricky part is usually not finding information but figuring out which of it is relevant to your specific organization. Security is almost always a trade-off between convenience, speed, cost, and availability. Organizations in the middle of a migration often struggle to apply best practice in the context of their actual requirements. Something that sounds simple, like setting up external guest access, can be surprisingly confusing the first time, because it is managed through several settings across multiple admin portals. It also depends on how external users exist in your environment, how they authenticate or get invited, and how long their accounts should stick around. It is not always obvious which settings your organization actually needs, and which ones are quietly creating additional attack vectors through permissive controls. Being informed on the security features available, and lining them up with best practice, is most of what keeps you secure.

## The Basics

The easiest way to look at M365 is to understand the model, because it tells you who is responsible for securing what.

M365 operates as Software as a Service (SaaS). You get a range of finished productivity apps like SharePoint, Teams, OneDrive, and Exchange Online. Most of the security responsibility surrounds configuring the application settings throu...