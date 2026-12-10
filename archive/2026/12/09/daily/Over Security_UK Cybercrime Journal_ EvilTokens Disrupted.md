---
title: UK Cybercrime Journal: EvilTokens Disrupted
url: https://blog.bushidotoken.net/2026/12/uk-cybercrime-journal-eviltokens.html
source: Over Security
date: 2026-12-09
fetch_date: 2026-12-10T16:07:28.207166
---

# UK Cybercrime Journal: EvilTokens Disrupted

[Skip to main content](#main)

### Search This Blog

# [@BushidoToken Threat Intel](https://blog.bushidotoken.net/)

### UK Cybercrime Journal: EvilTokens Disrupted

* Get link
* Facebook
* X
* Pinterest
* Email
* Other Apps

-
[December 09, 2026](https://blog.bushidotoken.net/2026/12/uk-cybercrime-journal-eviltokens.html "permanent link")

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhErjTr-S0KSo0ClpZQtsJagnAUQ5lW8e5aK7OeVz0qOzAmVlUEg6sRI7oC7oT3c38ky494DRfnJ3iV3VItxaeCOYHWk7Jad6W2zlO58swW3M-i4l1P-OB3i9QXGc0GgSna1QO_451QDnbJQOkkmWyYjIacnIw_4xg9chuoh5rZOacoMJgZ34JFh3YVsIe4/s1600/et.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhErjTr-S0KSo0ClpZQtsJagnAUQ5lW8e5aK7OeVz0qOzAmVlUEg6sRI7oC7oT3c38ky494DRfnJ3iV3VItxaeCOYHWk7Jad6W2zlO58swW3M-i4l1P-OB3i9QXGc0GgSna1QO_451QDnbJQOkkmWyYjIacnIw_4xg9chuoh5rZOacoMJgZ34JFh3YVsIe4/s1344/et.jpg)

****What Happened****

* In September 2026, officers from the London Met Police arrested two men, aged 32 and 38 for their roles running EvilTokens, a turnkey, AI-powered Phishing-as-a-Service (PhaaS) platform designed to bypass Multi-Factor Authentication (MFA) and compromise Microsoft accounts.
* Unlike standard credential harvesters, it abused OAuth device code authentication flows so victims authenticated directly on legitimate Microsoft sign-in pages while attackers received valid access and authentication tokens.
* The EvilTokens platform incorporated AI across the attack chain. This included generating lures, dynamically issuing real-time device codes upon user click, poll authentication endpoints, analysing compromised mailboxes for payment workflows and approvers, and drafting convincing follow-up fraud.
* Prior to disruption, EvilTokens was linked to compromising more than 12,000 Microsoft accounts across over 10,000 organisations globally.
* Microsoft's [Digital Crimes Unit (DCU)](https://blogs.microsoft.com/on-the-issues/2026/09/22/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/) led a coordinated legal and technical disruption with partners including [Cloudflare](https://www.cloudflare.com/threat-intelligence/research/report/cloudflare-participates-in-global-operation-to-disrupt-eviltokens-phishing-as-a-service/), [TRM Labs](https://www.trmlabs.com/resources/blog/trm-labs-supports-microsofts-disruption-of-eviltokens-an-ai-powered-cybercrime-service), [Health-ISAC](https://health-isac.org/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/), law enforcement, and other industry participants.
* Disruptive actions included domain seizures, takedowns against abused cloud/edge infrastructure (such as Cloudflare domains and Workers), and blockchain/financial tracing.

**Analyst Comment**

EvilTokens represents a shift and improvement from cybercriminals using AI to merely writing better phishing lures to AI operating as an end-to-end operational layer across reconnaissance, execution, and post-compromise monetisation. These types of phishing kits increasingly bundle commoditised infrastructure, AI automation, and token-theft tradecraft so lower-skill buyers can achieve high-impact access at scale.

One of the most interesting aspects of EvilTokens was that its AI tools reduced the technical bar and labour required to triage stolen inboxes and execute high-value business email compromise (BEC) and payment diversion fraud that could net an operator vast sums from their victims.

The operation against EvilTokens is yet another demonstration of how international public-private coalitions combining platform telemetry, edge/hosting providers, blockchain intelligence, information sharing and analysis centers (ISACs), and law enforcement can pair technical infrastructure disruption with physical arrests.

**Defensive Takeaways**

* **Focus on Device Code Phishing:** Defenders must treat device code authentication events as high-signal triage items, and pair incident response with full session/token revocation, inbox rule audits, and app/device registration checks, not just password resets alone.
* **Establish Baselines:** Encourage identity security baselines that discourage legacy or high-risk authentication flows in enterprise environments when safer alternatives exist.

**Relevant Sources**

1. <https://therecord.media/two-arrested-in-uk-after-microsoft-takedown-eviltokens>
2. <https://www.bleepingcomputer.com/news/security/eviltokens-phaas-disrupted-after-compromising-12-000-microsoft-accounts/>

**Relevant CTI Sources**

1. <https://blogs.microsoft.com/on-the-issues/2026/09/22/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/>
2. <https://www.cloudflare.com/threat-intelligence/research/report/cloudflare-participates-in-global-operation-to-disrupt-eviltokens-phishing-as-a-service/>
3. <https://www.trmlabs.com/resources/blog/trm-labs-supports-microsofts-disruption-of-eviltokens-an-ai-powered-cybercrime-service>
4. <https://health-isac.org/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/>

[Cloudflare](https://blog.bushidotoken.net/search/label/Cloudflare)
[Cybercrime](https://blog.bushidotoken.net/search/label/Cybercrime)
[DCU](https://blog.bushidotoken.net/search/label/DCU)
[EvilTokens](https://blog.bushidotoken.net/search/label/EvilTokens)
[Health-ISAC](https://blog.bushidotoken.net/search/label/Health-ISAC)
[London Metropolitan Police](https://blog.bushidotoken.net/search/label/London%20Metropolitan%20Police)
[Met Police](https://blog.bushidotoken.net/search/label/Met%20Police)
[MFA](https://blog.bushidotoken.net/search/label/MFA)
[Microsoft](https://blog.bushidotoken.net/search/label/Microsoft)
[OAuth](https://blog.bushidotoken.net/search/label/OAuth)
[phishing](https://blog.bushidotoken.net/search/label/phishing)
[TRM Labs](https://blog.bushidotoken.net/search/label/TRM%20Labs)
[UK](https://blog.bushidotoken.net/search/label/UK)
[UK Cybercrime Journal](https://blog.bushidotoken.net/search/label/UK%20Cybercrime%20Journal)

* Get link
* Facebook
* X
* Pinterest
* Email
* Other Apps

### Popular posts from this blog

### [Ransomware Tool Matrix Project Updates: May 2025](https://blog.bushidotoken.net/2025/05/ransomware-tool-matrix-project-updates.html)

-
[May 05, 2025](https://blog.bushidotoken.net/2025/05/ransomware-tool-matrix-project-updates.html "permanent link")

[![Image](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi_BpTZksj9aZ67Y0MoiVTbyhuF2ZNK6mjoCeIlkF5MIjc7DlouoqPLYd-7XXsHgxT6Vytvvo-gY5b8JO3Ujab_8XLnSo1LbYrBUW78GrP2U8wx3ZT-B2ZwMGLO2aVCovVuIX3qZWYIN3X-GCw470E7tr2aiI0CPIgi9bkXbvDldhDL1hNZEc48rVTPyvxY/s320/OIG2.jpg)](https://blog.bushidotoken.net/2025/05/ransomware-tool-matrix-project-updates.html)

Introduction This blog is a summary and analysis of recent additions to the Ransomware Tool Matrix (RTM) as well as the Ransomware Vulnerability Matrix (RVM) .  Feedback from the infosec community about these projects has been overwhelmingly positive and many researchers have contacted me to tell me how helpful they have found these to be.  It makes me happy to hear how doing something in my spare time can help stop ransomware attacks and cybercriminals from exploiting our society’s systems. And it is for that reason, I shall continue to maintain these projects as long as ransomware is still around.  For anyone new to these projects, please read the descriptions on GitHub or feel free to watch my talk explaining the project at BSides London . Background on the current ransomware ecosystem as of May 2025 Following the impact of Operation Cronos against LockBit and the exit scam by ALPHV/BlackCat, the ransomware ecosystem has been even more unstable than usual.  The e...

[Read more](https://blog.bushidotoken.net/2025/05/ransomware-tool-matrix-project-updates.html "Ransomware Tool Matrix Project Updates: May 2025")

### [Lessons from the BlackBasta Ransomware Attack on Capita](https://blog.bushidotoken.net/2025/10/lessons-from-blackbasta-ransomware.html)

-
[October 18, 2025](https://blog.bushidotoken.net/2025/10/lessons-from-blackb...