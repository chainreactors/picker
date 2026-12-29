---
title: Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled
url: https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:07.340937
---

# Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled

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

# [Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)

**Swati Khandelwal**Dec 28, 2026Vulnerability / Software Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8mer-0He-iARnEp2YtRHZN9ESmCxTyeaVte-p0r8NKElnDC0FqTJmHAgxKCadvtMOIfKMKMeR_Q3ST8YQoGHPGhiW06QMxSyV6tjVdm-Qk5teh0aBi1TVgX74bp0FXD0_Qop1qlCnK_-PmOZkEwVSZ62NLu215v2j-MKesia5B-zMJWkxwCGaeTADTB0/s1700-nu-rw-lo-l85-e365/activemq.jpg)

A critical flaw in the **Apache ActiveMQ Classic** message broker can allow an attacker to run code without logging in on any installation that keeps a WebSocket connector enabled and reachable.

The fixed releases, 5.19.13 and 6.4.1, were already out when Apache disclosed the flaw over the weekend, alongside 11 advisories for Apache Airflow provider packages.

The vulnerability, tracked as **CVE-2026-149118**, affects versions 5.14.0 through 5.19.12 and 6.0.0 through 6.4.0. The project rates it critical, and the CVE record carries no CVSS score yet.

A crafted connection request can make the broker load configuration the attacker controls, and the broker processes that request before it checks who is connecting. Passwords and access rules do not stop an attack, and any resulting code would run with the privileges of the broker process.

In its [security advisory](https://lists.apache.org/thread/6lfpmrkq32xy9k93md6k12jyjo7fnltq), the project said a WS or WSS connector must be enabled and reachable for an attack to work, and that WebSocket transport is "disabled by default in the standard broker configuration." It credits security researcher Kimheng Lim, under the handle scarface, with the find.

The shipped defaults have not always had the connector off. The [5.19.6](https://raw.githubusercontent.com/apache/activemq/activemq-5.19.6/assembly/src/release/conf/activemq.xml) and [6.2.5 configurations](https://raw.githubusercontent.com/apache/activemq/activemq-6.2.5/assembly/src/release/conf/activemq.xml) define the connector as active and listening on port 61614 across all interfaces. In 5.19.7 and 6.2.6 the same line is commented out, under a note that the extra transports are off by default to reduce the attack surface, and the files shipped with 5.19.12 and 6.4.0 keep it off.

An administrator who kept a configuration file from those releases through later upgrades can still have the connector enabled, regardless of which version the broker runs now. The version number alone does not say whether a broker can be attacked. The effective configuration and who can access the connector's port determine that.

A broker on 5.19.13 or 6.4.1 is fixed, whichever configuration it carries, so the check matters most for brokers that are not patched yet and whose operators assume WebSockets are off. Both fixed versions shipped late last week, according to the project's [release announcements](https://activemq.apache.org/news/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The advisory names no workaround. But an attack needs a reachable connector, so disabling an unneeded WS or WSS connector, or restricting which clients can reach it, closes that path until the update is in place.

Searches by The Hacker News found no public reports of attacks exploiting the flaw, and CISA's Known Exploited Vulnerabilities catalog had no entry for it as of today.

ActiveMQ has been a target before. An [earlier ActiveMQ flaw](https://thehackernews.com/2026/04/apache-activemq-cve-2026-34197-added-to.html) was added to that catalog on April 17, amid active exploitation.

The flaw is one of 17 CVE records Apache published for ActiveMQ Classic over the same weekend.

One of them, CVE-2026-149146, rated important, allows an authenticated subscriber to receive messages from topics it has no permission to read via wildcard durable subscriptions.

The new releases check the subscriber's permissions when a newly created topic attaches to its subscription. For reactivated subscriptions, a [separate advisory](https://lists.apache.org/thread/tk177lc5cwg8cd8551fgrcsw9yngwq6l) calls for enabling the opt-in WildcardAuthorizationPlugin, which the upgrade does not enable by default.

### Airflow Provider Fixes

The Apache Airflow project published 11 advisories for nine of its provider packages over the weekend, all listed in its [advisory index](https://airflow.apache.org/security/providers/). Providers are separately versioned add-on packages, so a deployment is affected only where it uses one, and each fix is a separate package update.

In the Keycloak provider, default roles let a Viewer read the audit log, Variable values and Connection details (CVE-2026-137445). The flaw affects versions 0.7.2 through 0.14.0, and only single-team deployments that set up permissions with the provider's command line tool under its AFFIRMATIVE decision strategy.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

Version 0.15.0 narrows the roles, and existing realms pick up the change only after the administrator runs `airflow keycloak-auth-manager create-permissions` again, according to the [Keycloak advisory](https://airflow.apache.org/security/cve-2026-137445/).

The Kafka provider treated any broker address containing `managedkafka` and `cloud.goog` as Google Managed Kafka, without checking that the host belongs to Google, and sent it the OAuth access token from the `google_cloud_default` connection (CVE-2026-146890). A user who can edit a Kafka connection, but cannot read that Google connection, could point the broker address at a host they control and collect the token.

The token works against Google Cloud APIs with the service account's permissions until it expires. The flaw affects provider versions from 1.8.0 before 3.2.0, which fixes it. Only connections that use SASL\_SSL with OAUTHBEARER are affected, acc...