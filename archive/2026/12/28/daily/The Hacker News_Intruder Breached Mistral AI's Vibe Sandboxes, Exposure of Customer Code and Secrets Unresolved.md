---
title: Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved
url: https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:07.237628
---

# Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved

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

# [Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

**Swati Khandelwal**Dec 28, 2026Data Breach / AI Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjtW8O3HgmtWeY1ndp7d5OYijfB9pWGkghbf_AaklfBARbOzm1NX2FterhcEOM4aOqK_4j77UA5tEst36jpAsQH2uXOM4QrsXyOMTBa_7J875os3ieuK-sX6InddyJYPz_YsyT_MOibgAN6Yz-2BPqOfyYppwiBGniO8LMNtSAG46_PwnYvBmtv3Ij0WLQ/s1700-nu-rw-lo-l85-e365/mistral.jpg)

An unidentified intruder accessed a limited number of Vibe sandboxes in early November, the French company **Mistral AI** told affected customers in an email last week.

The sandboxes are temporary cloud workspaces where its Vibe assistant runs coding and office tasks. Depending on the task, an affected sandbox may have held a customer's source code from GitHub repositories, files uploaded to Vibe, and the content and history of their Vibe sessions.

Only sandboxes created on November 3 and 4 and active during the attack could be reached, and nothing shared with Vibe after November 4 is affected.

"We cannot confirm precisely what data was present in each sandbox or what was actually copied," the company wrote. As a precaution, it told affected users to revoke and replace any credentials or secrets that may have been stored in an affected sandbox, and to check their accounts for unusual activity.

The company said yesterday that it contained the access within hours, revoked the stolen credentials, and shut down every affected sandbox. It described the credentials as "system credentials," in comments carried in an [AFP report](https://www.lefigaro.fr/secteur/high-tech/ia-incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme-20261227), translated from French, and did not identify the systems they belonged to.

The customer's email does not mention stolen credentials, stating only that the company revoked access that was unauthorized.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The company has not published an advisory. Nothing about the incident appeared on its [security advisories](https://docs.mistral.ai/resources/security-advisories) page or in its trust center updates as of Monday.

An "independent investigation was conducted with the relevant authorities," the company said in a statement reported by [Bloomberg](https://www.business-standard.com/world-news/france-s-mistral-ai-says-it-was-hit-by-security-incident-in-november-126122800106_1.html), without naming them.

Certain features of Vibe Code, the coding agent, and Vibe Work, the office assistant, use the sandboxes. The company's [sandbox documentation](https://docs.mistral.ai/vibe/code/web/sandbox-environment) says that every session has its own isolated environment, which is deleted when the session ends, and that the session has no access to the user's own computer.

For coding tasks, the sandbox includes a GitHub token that allows the agent to clone the user-selected repositories, read their files, push commits, and open pull requests in the user's name. The token's reach is capped at the narrower of the user's own repository permissions and the grants given to the Mistral GitHub App, according to the [permissions guide](https://docs.mistral.ai/vibe/code/web/github-repositories-permissions), and it cannot bypass branch protections.

That cloned copy is the evidence problem. Reading code that is already inside a sandbox needs no new request to GitHub, so no new entry appears in GitHub's logs, and a clean history there cannot rule out that the working copy was read.

### What Affected Teams Can Still Check

The most direct records are already gone. GitHub's organization [audit log documentation](https://docs.github.com/en/enterprise-cloud%40latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) says Git events, which cover actions such as cloning and pushing, are kept for seven days, so entries from November 3 and 4 were gone from that log by mid-November, weeks before Mistral's email went out.

Longer windows remain. Organization audit events other than Git activity are retained for 180 days in the web interface and for up to 7 months via the API. The [personal security log](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log) lists account actions from the last 90 days, which still covers early November.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

Organizations that exported or streamed their logs elsewhere may also still hold November's Git events.

Shutting down a sandbox does not take back the keys that were stored in it, because a password or API key issued by another service stays valid until that service revokes it. For teams that ran Vibe tasks in early November, the steps that remain are these:

1. Map the exposure: list the tasks that ran in sandboxes created on November 3 and 4, and the repositories, uploaded files, and connected services each one touched.
2. Replace, at the issuing service, every credential or secret those tasks could have used or stored, and review that service's logs for activity after November 4. GitHub's [remediation guidance](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) covers secrets tied to repositories.
3. Review the Mistral GitHub App's access in GitHub's account settings, and remove repository grants and authorizations the assistant no longer needs.
4. Save the log history that still exists before its windows close. Mistral's [audit log reference](https://docs.mistral.ai/admin/monitor-comply/audit-logs) lists what Enterprise customers can see, such as sign-ins and API key changes, though it does not mention records of sandbo...