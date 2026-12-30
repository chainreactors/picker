---
title: Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens
url: https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:24.502414
---

# Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens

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

# [Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html)

**Swati Khandelwal**Dec 29, 2026DevSecOps / Supply Chain Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg8tTLIBMATrBOc_eBCmr0LFH8q8rBmmXfNJDMssmbq55SMiWBGXrHH1Tlh447GdzD5_KDRSGwnQ7Y9ti6Ah7i4rcQqn5ABHJfKC_-2_CSjFRqUyYEH2Hr8OmUPewh5RP2aaOzbp5f23wfgN_t8dKg_-MloIwEmsdiJ3mudw7uxoMrLYhYLXGFugYThFOM/s1700-nu-rw-lo-l85-e365/ansible.png)

Attackers compromised **Ansible Galaxy**, the public registry where teams download shared Ansible automation code, and uploaded collections built to run on its servers and steal credentials, security company StepSecurity said yesterday.

The last of the uploads queries Galaxy's database for users' GitHub OAuth tokens, the access keys created when someone signs in to Galaxy with a GitHub account. Nothing published so far establishes that any token was taken or used.

The Ansible Community team took Galaxy offline on Saturday and says it has since rotated credentials and ended every Galaxy session. The site was still offline today. The team's notice does not say whether the standing access that users granted through GitHub was also revoked.

The researchers advise anyone who has ever signed in to Galaxy with GitHub to revoke the registry's access in their GitHub settings, even people who downloaded nothing this month.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

How much a stolen token can do depends on the permissions Galaxy requested at sign-in, which have not been made public. GitHub's documentation says a token issued with no requested permissions can only read public information.

### What to Do Now

StepSecurity's [incident investigation](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure) recommends these steps:

1. **Revoke Galaxy's GitHub access.** If you ever signed in with GitHub, open Settings, then Applications, then Authorized OAuth Apps in your GitHub account, and revoke the "Ansible Galaxy" entry. GitHub documents the [revocation steps](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps).
2. **Rotate publishing tokens.** Replace any Galaxy API token used to publish collections, and update the systems that store it.
3. **Map your December downloads.** Find everything your machines and CI pipelines fetched from Galaxy since December 7, including re-downloads of pinned versions, and do not fetch from Galaxy again when it returns until affected versions, if any, are published.
4. **Preserve, do not purge.** Keep CI caches and Artifactory, Nexus or Automation Hub mirrors as they are. They may be the only record of what you actually received.
5. **Verify against a trusted copy.** Compare installed collections with their git tags, GitHub releases, or a mirror's first copy, not with Galaxy. A changed checksum is not proof of tampering, since repackaging alone can change one. If a difference cannot be explained, treat every host the automation touched as in scope and rotate the credentials it could reach.
6. **Self-hosted operators.** If you run galaxy\_ng or Private Automation Hub, set run\_ansible\_doc = False in /etc/galaxy-importer/galaxy-importer.cfg, review imports since December 7, and rotate import-worker credentials.

Security firm [**Lava Security** discovered](https://lava.security/blog/ansible-galaxy-compromise) the compromise on Saturday and reported it to Red Hat the same day.

Its initial disclosure calls the exploited flaw a critical zero-day, meaning a vulnerability unknown to the maintainers until it was used. The firm is withholding the technical details while disclosure is coordinated.

It dates the attack to December 7. On that day, a public mirror recorded 14 collections, with names such as exfilpoc and exfilprobe, uploaded from one namespace between 09:11 and 09:22 UTC, StepSecurity's analysis shows.

Galaxy's import worker processes new uploads with ansible-doc, a documentation tool that imports a collection's Python files. The setting that turns this on ships enabled by default.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh3-0hGfx4cMqUMeqNv-BfWXgRCr5_1mFNK2SUpAbEy6fUF2HoWJh3luOxTAKrHjBiyIc3F1ah-JRmyZUVVec_nn1MD0rprnXrVn1eM02_T-jPkmycQl9LAL3TZO-Mqqy4nVeET_BqtuBCtW4tPRcj2l4TOngryad6M7Rr7myF_1NcpcPvxmYfk-Ku4zfE/s1700-nu-rw-lo-l85-e365/incident.png)

The earlier uploads collect environment variables, AWS key files, Kubernetes service tokens, Galaxy's own settings and credentials from cloud metadata services. The final one logs in to Galaxy's database using the worker's credentials and selects users' GitHub OAuth tokens, the administrator account's password hash, and the count of linked GitHub accounts.

Each payload writes what it collects into its own import error message and then deliberately fails the import, so Galaxy shows the output to whoever uploaded it. The recovered code contains no outside server and no command-and-control address to block.

"The attack code ran on Galaxy's servers, not on your machines," the investigation says. That conclusion rests on the recovered code and the mirror records, not on Galaxy's production logs.

Red Hat switched the documentation setting off in Galaxy's codebase on Sunday, the investigation's timeline shows, and has not published a root cause. The change appears in the project's [deployment template](https://raw.githubusercontent.com/ansible/galaxy_ng/8dc9a6b/openshift/clowder/clowd-app.yaml).

### What Reached Users

The researchers also recovered 1,026 collection versions across 318 collections that Galaxy published between December 7 and the shutdown, using copies kept by a public mirror, and checked them for tampering.

Of those versions, 374 matched their maintainers' git release tags file for...