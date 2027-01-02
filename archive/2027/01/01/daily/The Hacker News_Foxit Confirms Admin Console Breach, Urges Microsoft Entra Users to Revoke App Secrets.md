---
title: Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets
url: https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html
source: The Hacker News
date: 2027-01-01
fetch_date: 2027-01-02T08:41:50.072963
---

# Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets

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

# [Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)

**Ravie Lakshmanan**Jan 01, 2027Vulnerability / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhuabpgWW_P8VyF_uVYeygyI5lNKB6wkjg_yOjtwMrpdc6TZ6ehnpPXfgOPgkR7RwYwOROtN96BbIF-UhxklIsOmjbRr5tBTpoByHb2_d5yvOCF7fyKUSUth9BgaH1Gz0bow2pF2TEQu0cp1mo8fxAT_2AJyLy0QWqmZWSW1_Tp9bHp6OXnU775w00e_xBI/s1700-nu-rw-lo-l85-e365/1000136494.png)

Foxit has [disclosed](https://www.foxit.com/support/security-advisories/) that it has been the target of a coordinated cyber attack targeting its systems, including Foxit Admin Console, following [reports of mass malicious sign-ins](https://www.reddit.com/r/sysadmin/comments/1yy5ddw/foxit_pdf_sso_aad_integration_enterprise_app/) to FoxIT PDF SSO applications.

"Attackers exploited a cross-tenant authorization vulnerability in Foxit Admin Console and accessed certain customer integration settings and credentials," the company said in an advisory.

"Foxit is working to contain the incident, monitoring its production systems, and investigating the full scope. Foxit has released an emergency hotfix for the Foxit Admin Console vulnerability."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/attack-surface-report-1)

Foxit also noted that the hotfix does not revoke existing credentials, requiring Admin Console customers to perform the following actions -

* Check for unauthorized sign-ins from the IP address "149.88.98[.]71," a Windscribe VPN exit on Datacamp (AS212238).
* Revoke the client secret on the app registration created for Foxit single sign-on (SSO) / directory synchronization, along with any older Foxit secrets that are no longer in use.
* Pause directory sync, and do not add a new secret until further notice.
* Review the application's permissions and activity.
* Export and preserve audit and sign-in logs before their retention period expires.

Foxit said that deleting the secret stops directory sync, but pointed out SSO sign-in keeps working unless users also disable the enterprise app. It's also recommending that users review their SAML SSO configuration with their identity provider administrator and identify any affected credentials that need to be replaced.

"Check what the app could reach," it said in a Reddit comment. "Review its API permissions and admin consent, any Entra directory roles, and any Azure role assignments. If it holds only directory read permissions (User.Read.All, Group.Read.All, GroupMember.Read.All), the likely exposure is directory data such as your user and group list. An Azure role or mail permission warrants a full investigation.

"Check what it did. Review the Entra audit log and Microsoft Graph activity logs for that app on December 31, plus the Azure Activity Log if the app holds an Azure role. Look for data access, new credentials or permission changes."

The development comes after Huntress, in a post shared on Reddit, said it has seen 400 attempts with 237 successful logins thus far across its fleet.

"On Dec. 31, from 07:18 to 07:34 UTC, one address (149.88.98[.]71, user agent python-requests/2.34.2) signed in with client secrets to Foxit apps in 100 different tenants. That is 591 sign-ins in 16 minutes," it [said](https://www.reddit.com/r/msp/comments/1yy8a9h/psa_foxit_sso_directory_sync_compromise/).

"It ran in two passes. First, one Microsoft Graph token request per tenant to test each secret (07:18 to 07:26 UTC). Then, where the secret worked, token requests for Azure Resource Manager, Key Vault, Storage, Cognitive Services, Machine Learning and Exchange Online (07:27 to 07:34 UTC)."

According to a timeline of events shared by Foxit, the first sign of unauthorized activity linked to the incident dates back to November 24, 2026, with unusual activity detected in the Foxit Admin Console on December 29 at 2:52 p.m. Pacific Time.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/executive-ir-guide)

On December 31, 2026, Foxit said it blocked known IP addresses used in the attack and began notifying customers. It's currently not known how many users are affected.

"An exposed client secret could allow access to directory information through Microsoft Graph, depending on the application's permissions," it noted.

"Foxit also observed unauthorized sign-ins to Microsoft Entra ID applications. Foxit is still investigating which customers were affected, what other data was accessed, and whether other integrations or Foxit systems were affected."

*(This is a developing story. Please check back for more information.)*

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[Cloud security](https://thehackernews.com/search/label/Cloud%20security), [Cyber Attack](https://thehackernews.com/search/label/Cyber%20Attack), [data breach](https://thehackernews.com/search/label/data%20breach), [Identity and Access Management](https://thehackernews.com/search/label/Identity%20and%20Access%20Management), [Microsoft Azure](https://thehackernews.com/search/label/Microsoft%20Azure), [Vulnerability](https://t...