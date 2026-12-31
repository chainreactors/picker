---
title: The Spyware Supply Chain behind Intellexa’s zero-day arsenal
url: https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/
source: Instapaper: Unread
date: 2026-12-30
fetch_date: 2026-12-31T08:50:18.321955
---

# The Spyware Supply Chain behind Intellexa’s zero-day arsenal

[![Amnesty International Security Lab](https://securitylab.amnesty.org/wp-content/uploads/2024/10/Untitled-design-243x72.png)![Amnesty International Security Lab](https://securitylab.amnesty.org/wp-content/uploads/2018/08/amnesty-international-logomark.jpg)](https://securitylab.amnesty.org)

* English
  + [Español](https://securitylab.amnesty.org/es/)
  + [Français](https://securitylab.amnesty.org/fr/)
  + [العربية](https://securitylab.amnesty.org/ar/)

* [About Us](https://securitylab.amnesty.org/about/)
  + [Campaigns and Research](https://securitylab.amnesty.org/campaigns/)
  + [Case study: The Pegasus Project](https://securitylab.amnesty.org/case-study-the-pegasus-project/)
  + [Case Study: The Predator Files](https://securitylab.amnesty.org/case-study-the-predator-files/)
  + [Digital Forensics Fellowship](https://securitylab.amnesty.org/digital-forensics-fellowship/)
  + [Partners and Support](https://securitylab.amnesty.org/partners-and-support/)
* Resources
  + [What is spyware?](https://securitylab.amnesty.org/latest/2023/12/what-is-spyware-and-what-can-you-do-to-stay-protected/)
  + [What are firewalls?](https://securitylab.amnesty.org/latest/2024/11/understanding-national-firewalls-and-other-tools-for-internet-control/)
  + [Glossary](https://securitylab.amnesty.org/glossary/)
  + [Digital Security Hub](https://securitylab.amnesty.org/digital-resources/)
  + [External Resources](https://securitylab.amnesty.org/external-resources/)
  + [Amnesty on Tor](https://securitylab.amnesty.org/amnesty-on-tor/)
  + [Tools and Guides](https://securitylab.amnesty.org/tools-and-guides/)
* [Publications](https://securitylab.amnesty.org/latest/)
* [Contact Us](https://securitylab.amnesty.org/contact-us/)
* [Get Help](https://securitylab.amnesty.org/get-help/)
* [Search](https://securitylab.amnesty.org/search/)

* About Us
  + [About Us](https://securitylab.amnesty.org/about/)
  + [Campaigns and Research](https://securitylab.amnesty.org/campaigns/)
  + [Case study: The Pegasus Project](https://securitylab.amnesty.org/case-study-the-pegasus-project/)
  + [Case Study: The Predator Files](https://securitylab.amnesty.org/case-study-the-predator-files/)
  + [Digital Forensics Fellowship](https://securitylab.amnesty.org/digital-forensics-fellowship/)
  + [Partners and Support](https://securitylab.amnesty.org/partners-and-support/)
* Resources
  + Resources
  + [What is spyware?](https://securitylab.amnesty.org/latest/2023/12/what-is-spyware-and-what-can-you-do-to-stay-protected/)
  + [What are firewalls?](https://securitylab.amnesty.org/latest/2024/11/understanding-national-firewalls-and-other-tools-for-internet-control/)
  + [Glossary](https://securitylab.amnesty.org/glossary/)
  + [Digital Security Hub](https://securitylab.amnesty.org/digital-resources/)
  + [External Resources](https://securitylab.amnesty.org/external-resources/)
  + [Amnesty on Tor](https://securitylab.amnesty.org/amnesty-on-tor/)
  + [Tools and Guides](https://securitylab.amnesty.org/tools-and-guides/)
* [Publications](https://securitylab.amnesty.org/latest/)
* [Contact Us](https://securitylab.amnesty.org/contact-us/)
* [Get Help](https://securitylab.amnesty.org/get-help/)
* [Search](https://securitylab.amnesty.org/search/)

![](https://securitylab.amnesty.org/wp-content/uploads/2026/12/dissolve-blacklight-1-1468x710.png)

© Gabriel Geiger / Lighthouse Reports

[Blog](https://securitylab.amnesty.org/latest/category/blog/)

* [![Facebook Logo](https://securitylab.amnesty.org/wp-content/themes/humanity-theme/assets/images/icon-facebook.svg)](https://www.facebook.com/sharer.php?u=https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/ "Share on Facebook")
* [![Twitter Logo](https://securitylab.amnesty.org/wp-content/themes/humanity-theme/assets/images/icon-twitter.svg)](https://twitter.com/intent/tweet?url=https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/&text=The Spyware Supply Chain: behind Intellexa’s zero-day arsenal "Share on Twitter")

14 December 2026

# The Spyware Supply Chain: behind Intellexa’s zero-day arsenal

**UPDATE, 15 SEPTEMBER:** This briefing has been revised to include a new statement and additional comment from Kryptos Logic, emailed after the it was published on 14 September. The new statement can be read in full [here](https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/#Annex).

*This technical briefing is published as part of the collaborative investigation “[Hidden Exploits](https://www.lighthousereports.com/investigation/hidden-exploits)“, conducted in partnership with [Lighthouse Reports](https://www.lighthousereports.com/investigation/hidden-exploits), [Inside Story](https://insidestory.gr/article/i-mystiki-alysida-efodiasmoy-piso-apo-predator), [Haaretz](https://www.haaretz.com/000001a2-6a26-d4c5-a9aa-ea670edb0000) and [Mother Jones](https://www.motherjones.com/politics/2026/12/kryptos-logic-intellexa-predator-spyware-zero-day-exploits-surveillance/). The research draws extensively on testimony, documentation and technical material shared by trusted partners and industry insiders knowledgeable about the activities of Intellexa and the wider exploit development ecosystem. This work also benefits from previous technical reporting on in-the-wild exploits published by Google Threat Intelligence Group, and further information provided by Google in support of this investigation. All of the vulnerabilities mentioned in this briefing have been patched between 2021 and 2025 to prevent further exploitation.*

*We would like to acknowledge and express our gratitude to all the sources who provided material in support of this investigation.*

1. [Executive summary](#executive-summary)
2. [Methodology](#methodology)
3. [The role of Kryptos Logic in supplying exploits to Intellexa](#role-of-kryptos-logic)
   * [3.1 How a naming convention links Kryptos Logic to Intellexa](#naming-convention)
   * [3.2 Two in-the-wild exploits provide insight into Intellexa’s exploit supplier](#in-the-wild-exploits)
   * [3.3 Further Intellexa exploits match Kryptos Logic’s exploit codename pattern](#Further-Intellexa-exploits)
   * [3.4 Intellexa’s Android chains also tie back to Kryptos Logic](#Intellexa's-Android-chains)
   * [3.5 Intellexa’s exploits and the Coruna connection](#Coruna-connection)
4. [Out of control: Kryptos Logic exploits and code spread beyond Intellexa](#Out-of-control)
   * [4.1 Kryptos Logic iOS and Android exploits used by Russian state-backed attackers and others](#Kryptos-Logic-iOS-and-Android-exploits)
   * [4.2 Shining new light on the mysterious origins of DarkSword](#DarkSword)
5. [ToughBrass: a Snapchat zero-day exploit marketed by a UK broker to Intellexa](#ToughBrass)
   * [5.1 Claritas Insights offers ToughBrass to Intellexa in 2024](#Claritas-Insights)
6. [Implications of these findings for spyware accountability](#Implications)
7. [Annex: replies from Intellexa and Kryptos Logic](#Annex)

## Executive summary

“[Hidden Exploits](https://www.lighthousereports.com/investigation/hidden-exploits)” reveals how US- and UK-based zero-day exploit developers and brokers have fuelled the rise of Intellexa, a mercenary spyware company linked to numerous cases of abuse worldwide.  Through analysis of two companies, this report offers insight into a wider ecosystem of commercial surveillance actors that continues to operate with limited transparency and accountability.

Zero-day exploits are the essential component that enables spyware like Intellexa’s Predator to remotely and covertly break into a target’s phone. Zero-day exploits take advantage of unpatched software vulnerabilities often unknown to vendors like Apple and Google. Exploits can have a short shelf life, and the vulnerabilities they rely on can be fixed or otherwise become inoperable as new software updates and patches are released. Without a s...