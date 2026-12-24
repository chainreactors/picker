---
title: Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code
url: https://thehackernews.com/2026/12/grafana-patches-critical-sql.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:43.756138
---

# Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code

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

# [Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html)

**Swati Khandelwal**Dec 23, 2026Vulnerability / Server Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgEO8WRdCTZoeeenkxoAL7mi1mp_PdB4O58c0nYj-mCTm8omixTOP1rGVo_ttvQ_Fd_djlc-OowxNIu5uhRS20xHE52M_Gvf1iPmj83EOmg-8HyZhyMtqk9E0Mz_V7BLbqWTQ3j67q2TcRE6gGZ6yM3UWvzkoBD8imhgFnrijyJoEXFyH0N5QoldPArb_k/s1700-nu-rw-lo-l85-e365/grafana.jpg)

**Grafana Labs** has patched a critical vulnerability in **Grafana**, its monitoring and dashboard software, that could crash a server and "could be used to execute arbitrary code as the Grafana process," the company said in an advisory yesterday.

The flaw is reachable by any user with the Viewer role, which lets someone view dashboards but not edit them, and by visitors without accounts on installations that grant anonymous users Viewer access.

The vulnerability, tracked as **CVE-2026-142621** (CVSS score: 9.2), is a race condition in SQL Expressions, a feature that runs SQL against data source query results on the Grafana server itself.

The feature is enabled by default in Grafana 13.1.0, and earlier versions are vulnerable only when the sqlExpressions toggle is turned on.

Fixed builds are available for six release lines, and the company credited OpenAI with reporting the flaw.

Viewers can query data sources directly, even when they cannot edit a dashboard, and, by default, a user can query any data source in the organization, according to Grafana's [roles documentation](https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/). Enterprise data source permissions can restrict which accounts may query a data source, so effective access varies by setup.

A separate setting allows a Grafana instance to be accessed without a login and assigns those visitors an organization role, as described in the [anonymous access documentation](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/anonymous-auth/). Where that role is Viewer, the advisory's no-account scenario applies.

A dashboard shared through an external link is a narrower kind of access. "Arbitrary queries cannot be run against your data sources through externally shared dashboards," the [external sharing documentation](https://grafana.com/docs/grafana/latest/visualizations/dashboards/share-dashboards-panels/shared-dashboards/) says, so a link alone does not give someone the query access the advisory describes.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

SQL Expressions evaluates its queries on the Grafana server, after the data source returns results and before anything reaches the browser. The advisory says a crafted expression that uses a recursive common table expression inside a grouped query could corrupt the server's memory.

The public advisory does not include a demonstration that code execution works in practice. As of yesterday, the U.S. Cybersecurity and Infrastructure Security Agency had recorded no known exploitation and judged the flaw not automatable, in a [vulnerability assessment](https://github.com/cisagov/vulnrichment/blob/develop/2026/142xxx/CVE-2026-142621.json).

### Fixed Versions and Workaround

The flaw is detailed in the company's [security advisory](https://grafana.com/security/security-advisories/cve-2026-142621/), and each of the six fixed builds names CVE-2026-142621 in its release notes.

The new releases include no fix for the 12.1, 12.2, and 12.3 lines, which stopped receiving updates between April 22 and August 19 and, per the [support schedule](https://grafana.com/docs/grafana/latest/upgrade-guide/when-to-upgrade/), should be upgraded. Support for the 13.0 line ends on January 9, 2027.

Installations that cannot update yet can switch the feature off, since disabling the sqlExpressions feature toggle prevents the issue, the company says. Generally available toggles like this one are disabled by setting the flag to false in Grafana's configuration, per the [feature toggle list](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/feature-toggles/).

For a self-managed installation that uses a configuration file, the entry goes in the file's feature\_toggles section, as shown in the [configuration guide](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/):

```
[feature_toggles]
sqlExpressions = false
```

SQL Expressions is also used in panels, alerting, and recording rules, as the [feature documentation](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/sql-expressions/) notes, so check which dashboards and alerts depend on it before turning it off.

The CVE record names Grafana OSS and Grafana Enterprise, and neither it nor the advisory says anything either way about hosted services. Teams on a managed Grafana should confirm the fix status with their provider.

The machine-readable [CVE record](https://db.gcve.eu/vuln/cve-2026-142621) is narrower than the fixes. It lists exactly five versions as affected, 12.1.10, 12.2.8, 12.3.6, 12.4.2, and 13.0.0, with no version ranges.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

Read literally, that list omits the four release lines where SQL Expressions is on by default, all of which received fixes. Treat absence from the record as no clearance, and prioritize pre-fix builds on the six patched lines wherever the feature is active.

The flaw was the most severe of nine CVEs fixed across the six releases, eight disclosed yesterday and one, CVE-2026-111006, on December 8, according to the company's [advisory index](https://grafana.com/security/security-advisories/). The highest-rated of the rest are a cross-site scripting flaw in Explore's node graph view (CVE-2026-130389, CVSS...