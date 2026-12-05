---
title: Types of SSL certificates explained: DV, OV, EV, wildcard and SAN
url: https://blog.sucuri.net/2026/12/types-of-ssl-certificates-explained-dv-ov-ev-wildcard-and-san.html
source: Over Security
date: 2026-12-04
fetch_date: 2026-12-05T10:02:47.296328
---

# Types of SSL certificates explained: DV, OV, EV, wildcard and SAN

[![Sucuri Blog](https://blog.sucuri.net/wp-content/uploads/2023/04/Sucuri_Blog_Header_Logo_342x60.png)](https://blog.sucuri.net/)

* Products
  + [Website Security Platform](https://sucuri.net/website-security-platform/)
  + [Website Firewall (WAF)](https://sucuri.net/website-firewall/)
  + [Multi-Site plans](https://sucuri.net/custom/agency/)
  + [Custom & Enterprise Plans](https://sucuri.net/custom/enterprise/)
  + [Partnerships](https://sucuri.net/partners/)
* Features
  + [Detection  Website Monitoring & Alerts](https://sucuri.net/malware-detection-scanning/)
  + [Protection  Future Website Hacks](https://sucuri.net/website-hack-protection/)
  + [Performance  Speed Up Your Website](https://sucuri.net/website-performance/)
  + [Response  Help For Hacked Websites](https://sucuri.net/website-malware-removal/)
  + [Backups  Disaster Recovery Plan](https://sucuri.net/website-backups/)
* Resources
  + [Guides](https://sucuri.net/guides/)
  + [Webinars](https://sucuri.net/webinars/)
  + [Infographics](https://sucuri.net/infographics/)
  + [Blog](/)
  + [SiteCheck](https://sitecheck.sucuri.net/)
  + [Reports](https://sucuri.net/reports/)
  + [Email Courses](https://sucuri.net/email-courses/)
* [Pricing](https://sucuri.net/website-security-platform/signup)
* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)
* [Login](https://sucuri.net/website-security-platform/signup/)

[![Sucuri Blog](https://blog.sucuri.net/wp-content/uploads/2023/04/Sucuri_Blog_Header_Logo_342x60.png)](https://blog.sucuri.net/)

* Products
  + [Website Security Platform](https://sucuri.net/website-security-platform/)
  + [Website Firewall (WAF)](https://sucuri.net/website-firewall/)
  + [Multi-Site plans](https://sucuri.net/custom/agency/)
  + [Custom & Enterprise Plans](https://sucuri.net/custom/enterprise/)
  + [Partnerships](https://sucuri.net/partners/)
* Features
  + [Detection  Website Monitoring & Alerts](https://sucuri.net/malware-detection-scanning/)
  + [Protection  Future Website Hacks](https://sucuri.net/website-hack-protection/)
  + [Performance  Speed Up Your Website](https://sucuri.net/website-performance/)
  + [Response  Help For Hacked Websites](https://sucuri.net/website-malware-removal/)
  + [Backups  Disaster Recovery Plan](https://sucuri.net/website-backups/)
* Resources
  + [Guides](https://sucuri.net/guides/)
  + [Webinars](https://sucuri.net/webinars/)
  + [Infographics](https://sucuri.net/infographics/)
  + [Blog](/)
  + [SiteCheck](https://sitecheck.sucuri.net/)
  + [Reports](https://sucuri.net/reports/)
  + [Email Courses](https://sucuri.net/email-courses/)
* [Pricing](https://sucuri.net/website-security-platform/signup)
* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)
* [Login](https://sucuri.net/website-security-platform/signup/)

* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)

[Login](https://dashboard.sucuri.net/login/)

[Login](https://dashboard.sucuri.net/login)

New Customer?

[Sign up now.](https://sucuri.net/website-security-platform/signup/)

* [Submit a ticket](https://support.sucuri.net/support/?new)
* [Knowledge base](https://docs.sucuri.net/)
* [Chat now](https://sucuri.net/live-chat/)

Search for:

Search

* [Website Security](https://blog.sucuri.net/category/website-security)

# Types of SSL certificates explained: DV, OV, EV, wildcard and SAN

[![](https://blog.sucuri.net/wp-content/uploads/2026/01/avatar_user_116_1769198545-60x60.png)](https://blog.sucuri.net/author/sucuriblog)

[Sucuri](https://blog.sucuri.net/author/sucuriblog)

* December 4, 2026

![Types of SSL certificates explained: DV, OV, EV, wildcard and SAN](https://blog.sucuri.net/wp-content/uploads/2026/12/Types-of-SSL-certificates-explained-DV-OV-EV-wildcard-and-SAN-820x385.png)

Certificate shopping tends to look like a tiered menu, with the most reassuring words sitting next to the most expensive option. That layout implies the expensive certificate encrypts better, which it doesn’t. Every certificate from a trusted certificate authority (CA) gives your visitors the same TLS encryption; what changes between tiers is how much work the CA did to confirm who you are, and how many hostnames the certificate covers.

In this post we’ll separate validation level (DV, OV, EV) from coverage (single-domain, wildcard, SAN), then give a plain verdict on which combination most sites actually need.

**Contents:**

* [What does an SSL/TLS certificate actually do?](#what-does-an-ssl-tls-certificate-actuall)
* [DV vs. OV vs. EV at a glance](#dv-vs-ov-vs-ev-at-a-glance)
* [What is a DV (domain validation) certificate?](#what-is-a-dv-domain-validation-certifica)
* [What is an OV (organization validation) certificate?](#what-is-an-ov-organization-validation-ce)
* [What is an EV (extended validation) certificate?](#what-is-an-ev-extended-validation-certif)
* [Validation level vs. coverage: single-domain, wildcard and multi-domain (SAN)](#validation-level-vs-coverage-single-doma)
* [Which certificate type do you need?](#which-certificate-type-do-you-need)
* [Common misconceptions about SSL certificate types](#common-misconceptions-about-ssl-certific)
* [What to check before you buy or renew](#what-to-check-before-you-buy-or-renew)
* [Frequently asked questions](#faq)

## What does an SSL/TLS certificate actually do?

An SSL/TLS certificate is a small file issued by a certificate authority that ties a public key to one or more hostnames, such as example.com or shop.example.com. When a browser connects, it checks that the name it typed matches a name on the certificate and that the certificate hasn’t expired. It also checks that the certificate chains up to a CA the browser already trusts.

Two things come out of that. The connection is encrypted. That means session cookies, form submissions and page content can’t be read in transit by someone on the same coffee-shop Wi-Fi or sitting on a network hop between your visitor and your server. And the browser has some assurance it’s talking to the right server.

The encryption itself comes from the TLS version and cipher suite your server and the visitor’s browser agree on during the handshake. That’s a server configuration matter. It isn’t affected by which validation tier you bought, which is why a free certificate and an expensive one produce the same padlock and, on an identically configured server, the same connection security.

## DV vs. OV vs. EV at a glance

|  | Domain validation (DV) | Organization validation (OV) | Extended validation (EV) |
| --- | --- | --- | --- |
| What the CA verifies | That you control the domain name | Domain control, plus basic checks that the organization exists | Domain control, plus a more thorough vetting of the legal entity |
| How you prove it | An automated check: a DNS record, a file placed on the site, or an email to a domain contact | Automated domain check plus paperwork and, often, a phone or registry lookup | The above plus additional documentation and manual review |
| Issuance time | Usually automated and fast | Longer; a human reviews the request | Longest of the three |
| What a visitor sees in the browser | Padlock | Padlock; organization name appears inside the certificate details | Padlock; organization name appears inside the certificate details |
| Typical use | Blogs, personal sites, apps, most business sites | Organizations that want their verified name inside the certificate | Sites with a procurement, policy, or auditor requirement for EV |
| Cost tier | Free to low | Mid | Highest |

The row worth staring at is “what a visitor sees.” On current desktop and mobile browsers, a normal visitor sees the same padlock for all three. The difference in what was verified is real, but it lives in the certificate details panel that almost nobody opens.

## What is a DV (domain validation) certificate?

A DV certificate proves one thing: whoever requested it could demonstrate control over the domain. You prove it by publishing a...