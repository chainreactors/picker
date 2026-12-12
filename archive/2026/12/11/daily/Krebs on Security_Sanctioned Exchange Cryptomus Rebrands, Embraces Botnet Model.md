---
title: Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model
url: https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/
source: Krebs on Security
date: 2026-12-11
fetch_date: 2026-12-12T16:14:01.693352
---

# Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model

Advertisement

[![](/b-spycloud/1.png)](https://spycloud.com/check-your-exposure/?utm_medium=paid-ads&utm_source=third-party&utm_term=banner&utm_campaign=ads-cye-krebs-2026&cid=701UM00000o23RgYAI)

Advertisement

[![](/b-spycloud/2.png)](https://spycloud.com/check-your-exposure/?utm_medium=paid-ads&utm_source=third-party&utm_term=banner&utm_campaign=ads-cye-krebs-2026&cid=701UM00000o23RgYAI)

[![Krebs on Security](https://krebsonsecurity.com/wp-content/uploads/2021/03/kos-27-03-2021.jpg)](https://krebsonsecurity.com/ "Krebs on Security")

[Skip to content](#content "Skip to content")

* [Home](https://krebsonsecurity.com/)
* [About the Author](https://krebsonsecurity.com/about/)
* [Advertising/Speaking](https://krebsonsecurity.com/cpm/)

# Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model

December 11, 2026

[6 Comments](https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/#comments)

**Cryptomus**, a cybercrime-friendly cryptocurrency exchange recently sanctioned by the United Kingdom for processing billions of dollars in transactions benefiting Russian banks, is now undertaking its fifth reincarnation. In the weeks since the U.K. sanctions, Cryptomus — currently transitioning to a new brand name “**Enigmoss**” — has adopted a botnet-like infrastructure that can rapidly swap in a new customer-facing storefront and brand if the exchange’s domains are seized or sanctioned.

On October 8, the U.K. [issued sanctions](https://assets.publishing.service.gov.uk/media/6ac767c6e8ef5609e7c93369/Sanctions_Notice__Russia__8_October_2026.pdf) (PDF) against Cryptomus — previously known as **Xeltox Enterprises** and **Certa Payments** — for processing payments that benefit the Russian government and its financial institutions. The sanctions froze Cryptomus assets at U.K. banks, and barred British companies from offering it any business, virtual or otherwise.

As noted in our 2024 investigation [How Cryptocurrency Turns to Cash in Russian Banks](https://krebsonsecurity.com/2024/12/how-cryptocurrency-turns-to-cash-in-russian-banks/), Cryptomus has long been a key payment processor for dozens of cryptocurrency exchanges and websites hawking services advertised on cybercrime forums. The company has changed its name several times since emerging in 2022, most recently to “**Heleket**” last year after the Canadian government levied [a record CAD $176 million fine](https://krebsonsecurity.com/2025/10/canada-fines-cybercrime-friendly-cryptomus-176m/) against the platform for anti-money laundering (AML) violations.

Canada’s financial regulators charged that Xeltox/Cryptomus emerged as a frequent conduit for payments originating from Iran in the latter half of 2024, and that it failed to report thousands of transactions linked to sanctions evasion, fraud, ransomware, darknet markets, and child exploitation.

![](https://krebsonsecurity.com/wp-content/uploads/2026/12/cryptomus-heleket-appeal.png)

A table taken from a 2,000-page “appeal book” filed in August 2026 by Xeltox Enterprises Ltd., contesting a record CAD $176 million fine from Canadian regulators.

In April 2026, the blockchain analysis firm **TRM Labs** [found](https://www.trmlabs.com/resources/intel-library/cryptomus) Cryptomus had processed more than $7 billion in transactions since its inception in 2022. TRM noted that Cryptomus’s transaction volume cratered after the platform instituted new “know your customer” or KYC rules, and that the cryptocurrency platform responded to the Canadian fines by launching Heleket as a parallel service that continued to offer no-KYC payment processing.

Xeltox has [appealed the record penalty](https://www.theglobeandmail.com/business/economy/article-cryptocurrency-firm-appeals-176-million-fine-by-fintrac/) with Canada’s Federal Court, arguing that regulators erred in concluding that Xeltox and Cryptomus are “functionally the same entity.” Xeltox said it merely licenses the Cryptomus platform from a Panama-based company called Padel West S.A., and maintains that Xeltox shouldn’t be held responsible for transactions conducted by other licensees. Attorneys for Xeltox did not respond to a request for comment.

An analysis of the domains invoked by Heleket’s mobile payment apps and APIs indicates that in the days surrounding the U.K. sanctions, the Heleket organization registered several dozen new payment-related names, including enigmoss[.]com, rootpeek[.]com, cryptomire[.]com, noctapay[.]com, amlkey[.]com, flagaml[.]com, tokenaml[.]com, zlatopay[.]com and zlatocard[.]com.

All of the domains were registered in rapid bursts through **Global Domain Group LLC**, and most are currently pointing to the same Internet address — 70.34.245,42 — which is registered to a Florida internet provider and maps to a server in Poland, according to **DomainTools.com**.

Between November 2 and 3, initial code commits landed in a brand new [Enigmoss account on GitHub](http://github.com/enigmoss), advertising four “**Enigmoss Project API v4**” software development kits (SDKs) that integrate the exchange’s payment platform into mobile apps and websites. The Enigmoss SDK files are identical in name to the four SDKs on [Heleket’s GitHub page](https://github.com/Heleket).

On or around November 9, Heleket began halting withdrawals, with its Telegram account citing a “technical issue” amid [press reports](https://blog.globalledger.io/research-investigations/heleket-wallets-drained) of unauthorized attempted withdrawals. On November 13, Heleket’s registrar Namecheap placed heleket[.]com on client hold status, which blocked the domain from resolving.

The following day, **heleket[.]hk** was registered at **Eranet International Ltd.**, the same registrar used by cryptomus[.]com. Less than 48 hours after Namecheap suspended Heleket’s .com domain, the [new Enigmoss SDKs](https://github.com/enigmoss/python-sdk/blob/main/CHANGELOG.md) — published across **GitHub**, **Packagist**, **npm** and **PyPI** — all added a fallback domain: **tavrion[.]org**.

The new SDKs make it so that if a payment API or domain is seized or blocked, any merchant servers using the platform to process payments will automatically query tavrion[.]org within a few seconds to pull a signed replacement payment API domain while simultaneously swapping the customer-facing checkout brand. Curiously, this fallback domain is currently parked at the Russian-language domain and virtual private server reseller **HQClouds**, where the rest of Heleket’s new payment-themed domains reside.

![](https://krebsonsecurity.com/wp-content/uploads/2026/12/enigmoss-python-sdk-tavrion.png)

The Tavrion fallback domain can be seen in the SDKs for Enigmoss, the new rebranded Cryptomus. Image: github.com/enigmoss

Certificate transparency logs for the newly registered rootpeek[.]com and cryptomire[.]com show several live public API documentation portals for these domains that are verbatim from the documentation pages at heleket[.]hk, with the same five language options for the website and all set to Moscow Time (UTC+3).

![](https://krebsonsecurity.com/wp-content/uploads/2026/12/sslmate-rootpeek.png)

Certificate transparency logs from sslmate.com reveal documentation portals with texts taken verbatim from Heleket documentation.

Historical DNS records from DomainTools reveal a number of online merchants which previously relied on Heleket to process cryptocurrency transactions recently shifted to using and publicly referencing Enigmoss instead. For example, the disposable SMS number service **MistSMS** still references Heleket in its DNS records, but recent posts on the site state that payments are now being processed through Enigmoss. Ditto for the mobile number service **eSIMgrove**, which names Enigmoss and Cryptomus while its homepage HTML still carries meta tags for Heleket.

There is a business in the United Kingdom named **Tavrion Ltd** that was incorporated just 12 days after Canada fined Cryptomus for ...