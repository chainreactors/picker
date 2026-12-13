---
title: Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps
url: https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
source: The Hacker News
date: 2026-12-12
fetch_date: 2026-12-13T15:11:02.585349
---

# Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps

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

# [Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)

**Swati Khandelwal**Dec 12, 2026Vulnerability / Cryptocurrency

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhB0c1n3jza7Gj12G5r3LvSPBre5oa2CVFKTGzkEe7tDQuS7UsL5MNZgBqtm8NO4sOHS2X7QEF-Qm7SxsLS3rnVnHaMKzKS48C5kWrVzbWetJiVyBmlIFJayWiK_VeaZphL7jfJ7UOKjRq3yg3WCiSqNaO8SZpqlAQZx9je-q9eD2BvfVhroKo8i7t3DB3o/s1700-nu-rw-lo-l85-e365/leger.png)

A flaw in Ledger devices can allow an attacker to derive a private key once that key has signed enough transactions, the hardware wallet maker said yesterday.

It affects **Taproot** accounts that sent bitcoin using a Ledger Bitcoin app older than version 2.6.0, as well as 7 other apps that run on the devices. Updates are available, and users at risk are advised to install them and then move their funds, while their recovery phrases are unaffected.

The company said it had found about 1 BTC in transactions "consistent with potential exploitation" and that the figure could change. Two outside firms are more significant, and one says hundreds of Taproot addresses have been emptied since a researcher's public warning earlier this week.

The blockchain does not show which device signed a transaction, so their counts are based on withdrawal patterns and reports from some owners.

The cause is a randomness API in the company's software development kit (SDK), the shared code its device apps call when they sign. In addition to the Bitcoin app, the affected apps include Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi, and Solar.

On Bitcoin, the risk is limited to Taproot accounts whose addresses start with bc1p and that sent funds with the older app. Native SegWit (bc1q), nested SegWit, and legacy accounts are not at risk, and neither are Taproot accounts that have only received bitcoin, according to the company.

### What Ledger Users Should Do

Ledger's [security update](https://x.com/Ledger/status/2131432810787283039) and its [Taproot guidance](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot) give two sets of steps. In both, the update comes first and the move second.

For a Taproot account that sent bitcoin with a Bitcoin app older than 2.6.0, on a Nano S Plus, Nano X, Nano Gen5, Flex, or Stax:

1. In Ledger Wallet, update the Bitcoin app to version 2.6.0. Install a Ledger OS update first if one is required to get that version.
2. Only then move the Taproot funds. The recommended destination is a new recovery phrase generated on the device running version 2.6.0.
3. At minimum, move the funds to a different Bitcoin account or to a bc1q address. The next address in the same Taproot account is not enough.
4. Check the destination address on the device screen.

Nano S owners get a different instruction. They should move Taproot funds now to a Native SegWit (bc1q) account, with a fee high enough to confirm quickly, and not use Taproot on the old account again.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Holders of Ordinals, inscriptions, or Runes should first move those to a new recovery phrase with a wallet that supports Ordinals, and then move the remaining bitcoin. The guidance says this prevents those assets from being permanently lost.

For the 7 other apps:

1. Install the Ledger OS update through Ledger Wallet and confirm on the device screen that it is genuine.
2. Reinstall the device apps and check that each is the latest version.
3. If you signed many transactions from the same address with one of the 7 apps, move those funds to a new account created after the update.

Updating alone does not protect an account that has already signed. Past signatures remain public on the blockchain, so a key derived from them remains at risk after the fix. Moving the funds puts them under a key those signatures do not expose.

Anyone who believes they have already lost funds is asked to contact the company's support team.

Updates should be installed only through Ledger Wallet. The company says it will never send a direct message or an update link, or ask for the 24-word recovery phrase.

### What Is Known About the Flaw and the Suspected Thefts

Some signature schemes require a secret random value used once per signature. In the SDK, those values were not spread evenly across their range.

"The bias is small but with enough signatures from the same key, it can be exploited to recover that key.," the company said.

The fault lay in how the SDK converted the output of the device's Secure Element's hardware random number generator into values within the required range. That generator itself is not the cause, according to the company.

The company gives no number for how many signatures are enough, and its move instruction for Taproot accounts applies whatever the count. It advises against reusing Bitcoin addresses because doing so puts more signatures on a single key. Galaxy Research, the research arm of digital asset firm Galaxy, said a key appears to have been exposed after roughly 55 signed inputs from a single address were observed.

Robert Clarke, co-founder of Satflow, issued a [public warning](https://x.com/robertjfclarke/status/2131155113192329631) on X earlier this week. He said he had spent several days helping people whose Taproot addresses had been emptied, and that in each case other balances under the same recovery phrase were untouched.

He sent his technical findings to the company's security team and plans to publish a write-up. Neither that write-up nor the technical report the company has promised has been published.

The company confirmed the Taproot issue yesterday, about 11 hours after that warning, and published the wider finding the same day.

The Bitcoin app's code had changed earlier. A [code change](https://github.com/LedgerHQ/app-bitcoin/pull/574) proposed in public ...