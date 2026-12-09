---
title: HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack
url: https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html
source: The Hacker News
date: 2026-12-08
fetch_date: 2026-12-09T13:51:21.955349
---

# HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack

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

# [HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)

**Swati Khandelwal**Dec 08, 2026Supply Chain Security / DevOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEimfTLr9hV2X7YqF1gNxzfb63YO0bKa8rn60R2Yzn_tzYAaxfMMu82-DHHi_qOKrzwfsodvGePX2kmDp7h_bZUkayYWSkulZStqwUc_tDnKbJ-SN_1nB8snsv7tpcvwuZEZA_V1hyUxURqfKwDQ0qAcWo2S92JyYweoRm-9X4EsFxgAxGLA02eelYsRT-w/s1700-nu-rw-lo-l85-e365/hashicorp.jpg)

**HashiCorp** has restricted new software releases and advised users to temporarily avoid automated upgrades of **Terraform**, **Vault**, and its other products.

The move follows an attack late last week in which the infrastructure software maker's own automation accounts were used to run credential-stealing code in its repositories, researchers found.

So far, "we have not identified evidence that published community or enterprise releases of HashiCorp products have been compromised," the company said.

In its security bulletin yesterday, the company said it identified potentially malicious activity in its continuous integration (CI) systems late last week. It is investigating potential unauthorized access to credentials used to build, sign, and distribute its software, and will update its assessment as that work continues.

The attack ran for about six hours on Saturday, according to application security firm Aikido Security, which first reported it. Two automation accounts, hc-github-team-secure-vault-core and hashibot-web, pushed branches to 12 of the company's GitHub repositories, including those for Vault, Packer, and the Terraform providers for AWS, Google Cloud, and Azure.

The branches carried workflow and test code built to read repository secrets and send them to outside servers, or to write them into workflow artifacts and job logs. Nothing was merged.

"Two legitimate bots did the pushing," said supply chain security firm SafeDep, whose [follow-up analysis](https://safedep.io/blog/hashicorp-ci-bot-secret-theft) tied each finding to a public commit or workflow run. The bots deleted the branches within minutes, and three pull requests were closed unmerged.

Its review of GitHub's run logs shows secrets reaching attacker-controlled servers from four repositories: `vault`, `terraform-provider-azurerm`, `go-discover`, and `enos`.

Some defenses pushed back: GitHub held several runs and flagged the most obvious secret-stealing pattern. The attacker adapted within about two minutes, changing technique six times in roughly 80 minutes, CI security company StepSecurity found.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Its [timeline reconstruction](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline), built only from public GitHub records, recovered 25 attacker files across 29 commits and tied them to more than 80 workflow runs.

A malicious job in the Google Cloud provider's repository wrote release and signing credentials into downloadable workflow artifacts, SafeDep found, including client credentials for the Signore signing service, production and staging release keys, and a token used to sync providers to the Terraform Registry. Those credentials are close to the way the company signs and publishes its releases, it said.

Aikido's [technical analysis](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) counts at least six repositories where credentials appear to have left CI, with the company's HCP provider very likely a seventh. Its wider list of likely exposed material includes Artifactory and GitHub tokens and Azure and AWS credentials.

Every credential in those lists belongs to the company's own CI environment. Nothing in the public findings involves the secrets organizations keep in their own Vault servers.

Whether anyone collected what was exposed is the open question. The artifacts have since expired and GitHub does not show who downloaded them, so misuse cannot be ruled out.

No stolen token had been seen used to publish anything as of the researchers' reviews yesterday. Whether anyone has used the credentials at all is a question SafeDep says only the company's internal logs can answer.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEipeOKSHw4JzFMvHRdCbmuRHbNKf5mkD87bRVNNiRBINz2gRyajRw9aBBq_RxjNt5rqGhW-8PnpkQBuef8m-KdNTrfxTVoc8i3HaoQHQdEiTUEtBAz83_OpgEJ2h98qfSRSHbhTkACj5SN7moiSvrmdDAd0_OKprBx8dp1n_zQClBHNryXd3euV2br19pQ/s1700-nu-rw-lo-l85-e365/hash.jpg)

One attack wave referenced a branch in the company's private vault-enterprise repository, and the run failed instantly, StepSecurity found. "The attacker either created that branch in the private Vault Enterprise repository or expected to be able to," it said. Public records cannot show which, or whether anything was pushed to a private repository.

Its check of 30 of the company's GitHub Actions repositories found no tag pushes, tag moves, or new releases, and no affected project had published a release since the attack, as of its review yesterday.

### What HashiCorp Users Should Do Now

The company's [security bulletin](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) asks users to temporarily avoid automated upgrades of Terraform, providers, and its other software until the investigation is complete and potentially affected signing credentials have been rotated.

It also tells them to pin provider versions with dependency lock files, obtain software only through official channels such as the Terraform Registry, and review activity logs for suspicious activity.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

A lock file protects what a team already trusts. Terraform records checksums for each selected provider and refuses to install a package that matches no...