---
title: Study: Growing IP Address Sharing Raises Collateral Damage Risks for Pirate Site Blocking
url: https://torrentfreak.com/study-growing-ip-address-sharing-raises-collateral-damage-risks-for-pirate-site-blocking/
source: TorrentFreak
date: 2026-11-28
fetch_date: 2026-11-29T09:41:16.728157
---

# Study: Growing IP Address Sharing Raises Collateral Damage Risks for Pirate Site Blocking

[![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/logo.svg)](/)

![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/search.svg)

* News
  + [Piracy](https://torrentfreak.com/category/piracy/)
  + [Piracy Research](https://torrentfreak.com/category/research/)
  + [Law and Politics](https://torrentfreak.com/category/law-politics/)
  + [Lawsuits](https://torrentfreak.com/category/lawsuits/)
  + [Anti-Piracy](https://torrentfreak.com/category/anti-piracy/)
  + [Technology](https://torrentfreak.com/category/technology/)
* [Contact](https://torrentfreak.com/contact/)
* [Subscribe](https://torrentfreak.com/subscriptions/)

![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/x.svg)

# Study: Growing IP Address Sharing Raises Collateral Damage Risks for Pirate Site Blocking

today by
[Ernesto Van der Sar](https://torrentfreak.com/author/ernesto/)

[Home](https://torrentfreak.com "Go to TorrentFreak.") > [Piracy Research](https://torrentfreak.com/category/research/ "Go to the Piracy Research category archives.") >

Rightsholders frequently request domain and IP address blockades to curb piracy, but academic research warns that the latter can cause significant collateral damage through overblocking. With U.S. lawmakers weighing new site-blocking bills, Stanford and Cloudflare researchers present data showing that almost no domain name has its own IP address, while some addresses serve millions of domains.

![stop danger](https://torrentfreak.com/images/stop-danger-600x439.jpg)In the summer of 2022, Austrian Internet providers were [ordered to block](https://torrentfreak.com/austrian-isps-had-no-choice-but-to-block-pirate-sites-and-cloudflare-220829/) a list of pirate site domains, as well as several IP addresses that belonged to Cloudflare.

These IP address blocks didn’t just target pirate sites. Through shared addresses, thousands of unrelated websites became inaccessible as well.

That incident is highlighted as a key example in a paper presented at an [Internet policy research conference](https://www.tprcweb.com/) in Washington DC this September. In the paper, researchers from Stanford University and Cloudflare examine whether IP addresses are a good tool to identify the websites and people behind them.

Their answer is negative. As an example, they point out that the Austrian ISPs had effectively been ordered to block Cloudflare addresses that hosted both pirate sites and legitimate ones.

“Unfortunately, the IP addresses belonged to Cloudflare, a large content distribution network, and the policy resulted in citizens losing access to thousands of unrelated websites,” the researchers write.

Cloudflare’s own operations were affected by these blocks, and the research has a link to the company as well. The paper discloses that one of the four authors works for Cloudflare and another worked there previously. The data for the research is also partly from Cloudflare’s traffic logs.

## Millions of Domains, One Address

To see how common IP sharing has become, the researchers analyzed a decade of DNS records for .com, .net and .org domain names. In addition, they ran their own DNS queries for the most popular domains on the web.

The researchers found that, as of February 2025, only 0.2% of the .com, .net and .org domains had a unique IP address. Even among the top million most popular domains, only 9% used an IP address exclusively.

At the other end of the spectrum, a handful of IP addresses serve millions of domains. The ten IP addresses that host the most live domain names, operated by Squarespace, Amazon, Google Cloud and Wix, serve more than 80 million domains combined.

*Millions of domains per address*

![Millions of domains per address](https://torrentfreak.com/images/ip-sharing-table1.png)

Large CDN services, Cloudflare included, distribute their customers over more IPs, but these addresses are still heavily shared.

“In contrast, Amazon, Cloudflare, and Google Cloud (all of which provide CDN services) consistently host thousands of domains under a single IP address,” the researchers note, adding that their calculations do not even take subdomains into account.

The researchers found that, over the past decade, IP sharing has only become more prevalent. In 2015, 0.9% of the IP addresses in the dataset accounted for 80% of domains. By 2024, the same share of domains was concentrated on just 0.2% of the addresses.

*A decade of IP sharing*
[![A decade of IP sharing](https://torrentfreak.com/images/ip-sharing-fig3.png)](https://torrentfreak.com/images/ip-sharing-fig3.png)

“If history is a predictor of the future, we can expect IP addresses to continue to lose their role as a service identifier,” the paper reads.

## An IP Address Is Not a Person

All websites on the web need an IP address, but one server can host many sites on a single address. When a browser connects, it tells the server which site it wants through a field called the Server Name Indication (SNI). An IP address is therefore not a unique identifier.

The paper compares an IP address to a street address, which also says little about a single person.

“Grounded in our analysis, we argue that IP addresses should be regarded as the online equivalents of street addresses. They are necessarily public so that they can be found, but little else is known about them. Looking at a street address does not reveal the number of suites, business, or people who use it, nor its purpose; IP addresses share the same form,” they write.

According to the researchers, this means that blocking implementations at the IP address level can often block much more than intended.

## Collateral Damage in Europe

Overblocking incidents have surfaced regularly over the past years. In Spain, for example, football league LaLiga obtained a court order that requires ISPs to block IP addresses used by pirate streams. Since early last year, the blocks applied during matches have regularly included [Cloudflare addresses](https://torrentfreak.com/judge-confirms-laligas-right-to-block-cloudflare-in-pursuit-of-iptv-pirates-250328/).

Earlier this month, these blocks even made Movistar’s own [support forum](https://torrentfreak.com/movistar-blocks-its-own-support-forum-under-laliga-anti-piracy-order/) unreachable.

[Research](https://ooni.org/post/2026-laliga-collateral/) from the Open Observatory of Network Interference ([OONI](https://ooni.org/)), which the paper cites, found that more than 550,000 of the 9.2 million domains it tested were blocked at some point during LaLiga broadcasts between January and June this year. That research was partly sponsored by Cloudflare.

LaLiga has [questioned](https://bandaancha.eu/articulos/rectificacion-laliga-11892) OONI’s methodology. Last year, the league told TorrentFreak that its blocking is “[focused, precise, and without collateral impact on legitimate services](https://torrentfreak.com/laliga-says-blocking-cut-piracy-by-40-60-focused-precise-without-collateral-impact-250528/).”

According to the paper, the collateral damage of IP blocking is real and it has triggered a shift toward blocking by domain name instead. However, this isn’t perfect either as technologies such as Encrypted Client Hello (ECH) hide that name from Internet providers. LaLiga’s own court case [cited ECH](https://torrentfreak.com/cloudflare-asks-court-to-end-laligas-illegal-blocking-response-to-encrypted-client-hello-250220/) as a hurdle for domain blocking.

Whether ECH will keep blocking efforts at the IP level relevant remains an open question, the researchers note, but their paper shows that blocking is not always straightforward.

## U.S. Bills Leave the Method Open

The same questions are now relevant in the United States too. In September, two competing bills were introduced in Congress that would allow rightsholders to obtain court orders requiring Internet providers to block foreign pirate sites.

These bills don’t rule out I...