---
title: Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens
url: https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html
source: The Hacker News
date: 2027-01-01
fetch_date: 2027-01-02T08:41:50.170902
---

# Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8LFyS-4lUgG54DwAEPpPTQMeP9GBt6lq2HD9z6-VoPwYM3Ct_DskIgieVQS1QFJJOY666uHN6qekW2SyyPRnhe364u1BV_w7vhm9DH3D8izmfJlCrfGzDILPIK0aH7rWKwcMDo4wCMBFJHdhWlJHrD058gl4heSMzpDAlbeJDSqpZ1oRdKGeitjuYNnw5/s727-nu-rw-lo-l85-e365/tl-d.jpg)](https://thehackernews.uk/trust-agent-guide-d)

# [Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)

**Ravie Lakshmanan**Jan 01, 2027Data Breach / Cloud Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjjVjoQWi8FlRBkkjeN8NKIswsJIN4xUiOiyX9V6mW8OgmzB0Zks3szkC598MAU6al8hk6oDyTwPi2iQdDNUfEy8Y6WH6O1JZr3T0hFH8KIO4TiovIMmtNV87RYprSbvebXRpq5-LfZ_hbqVzJTmypkDlSGU_I6VknzGBvYoXaFI6kSM9R2phlKShonKA46/s1700-nu-rw-lo-l85-e365/1000136492.jpg)

Business process automation platform Zapier has [disclosed](https://help.zapier.com/hc/en-us/articles/51564498263181-Security-Bulletin-December-31-2026-Unauthorized-access-to-internal-analytics-tool) a security incident involving customer records and configuration data.

The company said an unauthorized third-party used a Zapier team member's account to gain access to Looker, its analytics tool, and abused its existing permissions to query customer records and Zap configuration data between March 30 and July 27, 2026. It did not disclose how the account was compromised.

In response to the incident, Zapier has disabled the compromised access, revoked associated sessions, hardened authentication controls to enforce single sign-on (SSO) and multi-factor authentication (MFA), and released a [credential cleanup tool](https://zapier.com/app/assets/connections/credential-cleanup) to help affected customers identify and rotate potentially exposed credentials.

It's currently not known how many users are affected by the breach, but Zapier said the exposure of credentials depends on its configuration.

Users should consider them as potentially exposed if API keys, bearer tokens, authorization headers, or passwords in Webhooks steps, Code by Zapier steps (including the StoreClient utility), or URLs have been entered directly into Zap configurations rather than using Zapier's secure credential storage functionality.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/frontier-security-2)

"This is not a recommended security practice, as credentials entered directly into Zap steps are stored as part of the Zap configuration data rather than in Zapier's encrypted credential store," Zapier said. "While we cannot confirm which individual values were retained or used, you should treat any credentials entered directly into Zap steps as exposed."

There is no evidence of exposure if credentials stored through Zapier's [standard App Connections](https://zapier.com/app/assets/connections), including official app integrations, API by Zapier, and private apps, have been affected by the breach. Users do not need to take any action unless the same credentials were also entered directly into a Zap step.

Zapier also noted that the incident did not lead to unauthorized access of customer records or payloads processed during Zap execution, and that the attacker has not logged directly into individual customer Zapier accounts.

Affected organizations who may have entered their credentials directly into Zap steps are being notified, the company added.

Customers are also advised to perform the following actions -

* Use the credential cleanup tool to locate and replace plaintext credentials.
* Rotate and revoke any credentials entered directly into Zap steps.
* Store credentials in standard App Connections.
* Audit third-party activity logs for any services whose credentials have been rotated, and check for unexpected API calls or unauthorized access.
* Enable MFA on Zapier accounts.

"Our investigation also identified unauthorized queries involving customer names, email addresses, hashed passwords (not readable passwords), and a subset of customer support ticket content," Zapier said. "We are continuing to determine the exact scope of those records and will contact customers directly if there is anything they need to do."

### String of Security Breaches

The disclosure comes as cybersecurity firm Datadog disclosed that it addressed a security issue affecting some partner network accounts after an employee's credentials were leaked.

"We notified a small number of partners of an issue affecting some accounts related to the Datadog Partner Network as a result of the leak of an employee's credentials," a Datadog spokesperson [told](https://www.reuters.com/technology/hackers-breached-datadog-system-accessed-partner-data-information-reports-2026-12-31/) Reuters. "The issue has been identified and remediated, and other systems or customers remain unaffected."

In a public notice, Datadog said it detected that an unauthorized third-party had accessed a system containing Datadog API and application keys used to provision and manage Datadog organizations in the Datadog Partner Network.

"The third-party used those keys to read limited data from the affected Datadog organizations," it [said](https://trust.datadoghq.com/?tcuUid=0d092cfd-1dca-41d5-b3e6-f35e1d4ebb59). "Those keys were the only credentials retrieved and used, and our backend infrastructure was not impacted."

The company also said the incident, which it detected on December 29, 2026, only affected the Datadog Partner Network environment and its associated organizations. GovCloud customers are not impacted and there is no evidence that other Datadog systems were accessed.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/executive-ir-guide)

Datadog has removed the unauthorized system access, revoked the affected application keys, and blocked the IP addresses involved in the activity to contain the breach. Customers who have received a notice are advised to follow the steps outlined, including rotating API keys. The company did not disclose how many users were affected.

This week, enterprise software provider Zoho also [said](https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html) it was the target of a data breach impacting customer information after two of its emplo...