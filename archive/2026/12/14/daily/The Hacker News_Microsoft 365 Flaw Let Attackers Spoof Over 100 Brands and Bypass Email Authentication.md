---
title: Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication
url: https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html
source: The Hacker News
date: 2026-12-14
fetch_date: 2026-12-15T21:05:00.372954
---

# Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)

**Ravie Lakshmanan**Dec 14, 2026Email Security / Cybercrime

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgPHNN-yaPi2Su1tbICIkeq-ommC1Gx_Uz1PVNmZYOGfx9Nrj4T1_rsxZM-klq1WFgSifWSkhSWvwGQnq3GOBGLW1bO-_yVQDothWn8QtiTdeCjqLgFEXpxBryv6jnizQ6KpWSwJNq8joN4ycnfDDTCSfPKdd5AdDaV6Dd3HyENN30xX_1xWnnz-gThMu04/s1700-nu-rw-lo-l85-e365/gmail-spoof.jpg)

Attackers impersonated over 100 trusted brands, including GitHub, Cisco, Accenture, Hilton, American Airlines, and UBS, in a months-long malicious campaign that abused Microsoft 365 to bypass email authentication checks and land on users' inboxes.

The campaign, which started in October 2026, has been [codenamed](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands) **SoftSeal** by Guardio. The activity is estimated to have sent tens of millions of fully authenticated emails.

"Using a malicious Microsoft 365 tenant, the attackers found a way to make Microsoft seal their forged emails as genuine. The emails passed every security check (SPF, DMARC, and ARC), even though every impersonated brand had properly configured email authentication," Guardio security researcher Shaked Biner said in a report shared with The Hacker News.

Following responsible disclosure on November 9, 2026, Microsoft [shipped](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002) an out-of-band fix for Microsoft Defender for Office 365 on December 6, 2026. The Windows maker said it has also taken action against the tenants used in this activity. There is no evidence of unauthorized access to customer tenants, mailboxes or data, it stressed.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

At the heart of the attack lies an impersonation technique that allows an attacker who controls a Microsoft 365 tenant to exploit a quirk in Enhanced Filtering in Exchange Online Protection to send email that claims to originate from another organization's domain and is relayed through Microsoft's outbound mail infrastructure.

The technique could "allow an attacker to send email from an attacker-controlled Microsoft 365 tenant that appears to come from a domain the attacker does not own," Microsoft said, adding these messages could pass sender authentication checks such as SPF and DMARC at the receiving mail system under certain inbound connector configurations.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhWt6kz_2CBCHtc2S_9oY-gfTkYZZZyl4Wlg4RZ7j1HEnxDulyqiYbTYLb3TS61mC14-XPdN4u-saDet-35yW8kVIL9w29k9Yuy2iV1S4DFJTPZyQyLL3SET75i0IBuaGIdWKH3kJP9RTZLLXzbOIjL5Y_jLINTMeHZhzNfS-qU8dI_WX0wKN4knlzZQrMu/s1700-nu-rw-lo-l85-e365/soft-2.png)

According to Guardio, the attack is a four-step process -

* The attacker opens a free Microsoft 365 account and links their own mail server via an [inbound connector](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/use-connectors-to-configure-mail-flow).
* The attacker adds a forged header with an IP copied from the brand's Sender Policy Framework (SPF), causing Enhanced Filtering to mark "spf=pass."
* Microsoft cryptographically signs the bogus SPF verdict and forwards the email through its shared outbound servers.
* Because the email comes from a trusted infrastructure (i.e., Microsoft), the recipient email system, say Gmail, implicitly marks the message as safe (i.e., DMARC is passed) and sends it to their inbox.

"Microsoft built on-premises inbound connectors (-ConnectorType OnPremises) for hybrid organizations that operate their own mail servers, so Exchange treats traffic from those servers as internal to the org," Biner said. "The attacker sets up a rented VPS as one of these servers."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjBx6q7kUDXs5ON3eabznuyMuzJKSDoRviJSlh8JWenSO4nA5FyHAD68o_AB-nVzytvM70HIZ3D6e0Fq9Y1nvi2f7tYohLFT1jPHroElbpRhqZ2uWK8JC2DE2RReZYsNz2TJOYx4OvLfXZEZXMS6LUVtStwMuA_yeGkKgZSiMtTeqt12Kyd07sy4PaSRDVf/s1700-nu-rw-lo-l85-e365/soft-1.png)

"Once mail enters the tenant from the VPS, Exchange stamps it with FromEntityHeader: HybridOnPrem, an internal marker indicating the message came from the organization's own server. With that stamp applied, Exchange relays the message while keeping the forged brand domain in the envelope sender (the MAIL FROM routing address), even for domains like @github.com that the attacker doesn't own."

As a result, a spoofed mail sent by the attacker can appear legitimate to recipients at other organizations. In response, Microsoft has deployed a containment rule worldwide in Microsoft Defender for Office 365 that causes messages matching this pattern to fail authentication checks.

In a FAQ document, Microsoft further [explains](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/inbound-connector-faq) that inbound connectors from on-premises organizations aren't designed to relay bulk email to the internet, pointing out that doing so is a "misuse of the feature." These connectors are created as "Disabled" by default, requiring customers to contact Microsoft support with a business justification to turn it on.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

"If you believe your organization has a business justification for an Inbound connector from your on-premises organization, contact Microsoft Support with your business justification," the document notes. "Our service engineers will review your information. If approved, we'll enable the Inbound connector from your on-premises organization."

However, Yuval Barkan, vice president of research and innovation at Guardio, ...