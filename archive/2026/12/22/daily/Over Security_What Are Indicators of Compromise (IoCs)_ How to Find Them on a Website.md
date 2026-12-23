---
title: What Are Indicators of Compromise (IoCs)? How to Find Them on a Website
url: https://blog.sucuri.net/2026/12/what-are-indicators-of-compromise-iocs-how-to-find-them-on-a-website.html
source: Over Security
date: 2026-12-22
fetch_date: 2026-12-23T08:03:05.631424
---

# What Are Indicators of Compromise (IoCs)? How to Find Them on a Website

[![Sucuri Blog](https://blog.sucuri.net/wp-content/uploads/2023/04/Sucuri_Blog_Header_Logo_342x60.png)](https://blog.sucuri.net/)

* Products
  + [Website Security Platform](https://sucuri.net/website-security-platform/)
  + [Website Firewall (WAF)](https://sucuri.net/website-firewall/)
  + [Multi-Site plans](https://sucuri.net/custom/agency/)
  + [Custom & Enterprise Plans](https://sucuri.net/custom/enterprise/)
  + [Partnerships](https://sucuri.net/partners/)
* Features
  + [Detection  Website Monitoring & Alerts](https://sucuri.net/malware-detection-scanning/)
  + [Protection  Future Website Hacks](https://sucuri.net/website-hack-protection/)
  + [Performance  Speed Up Your Website](https://sucuri.net/website-performance/)
  + [Response  Help For Hacked Websites](https://sucuri.net/website-malware-removal/)
  + [Backups  Disaster Recovery Plan](https://sucuri.net/website-backups/)
* Resources
  + [Guides](https://sucuri.net/guides/)
  + [Webinars](https://sucuri.net/webinars/)
  + [Infographics](https://sucuri.net/infographics/)
  + [Blog](/)
  + [SiteCheck](https://sitecheck.sucuri.net/)
  + [Reports](https://sucuri.net/reports/)
  + [Email Courses](https://sucuri.net/email-courses/)
* [Pricing](https://sucuri.net/website-security-platform/signup)
* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)
* [Login](https://sucuri.net/website-security-platform/signup/)

[![Sucuri Blog](https://blog.sucuri.net/wp-content/uploads/2023/04/Sucuri_Blog_Header_Logo_342x60.png)](https://blog.sucuri.net/)

* Products
  + [Website Security Platform](https://sucuri.net/website-security-platform/)
  + [Website Firewall (WAF)](https://sucuri.net/website-firewall/)
  + [Multi-Site plans](https://sucuri.net/custom/agency/)
  + [Custom & Enterprise Plans](https://sucuri.net/custom/enterprise/)
  + [Partnerships](https://sucuri.net/partners/)
* Features
  + [Detection  Website Monitoring & Alerts](https://sucuri.net/malware-detection-scanning/)
  + [Protection  Future Website Hacks](https://sucuri.net/website-hack-protection/)
  + [Performance  Speed Up Your Website](https://sucuri.net/website-performance/)
  + [Response  Help For Hacked Websites](https://sucuri.net/website-malware-removal/)
  + [Backups  Disaster Recovery Plan](https://sucuri.net/website-backups/)
* Resources
  + [Guides](https://sucuri.net/guides/)
  + [Webinars](https://sucuri.net/webinars/)
  + [Infographics](https://sucuri.net/infographics/)
  + [Blog](/)
  + [SiteCheck](https://sitecheck.sucuri.net/)
  + [Reports](https://sucuri.net/reports/)
  + [Email Courses](https://sucuri.net/email-courses/)
* [Pricing](https://sucuri.net/website-security-platform/signup)
* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)
* [Login](https://sucuri.net/website-security-platform/signup/)

* [Immediate Help](https://sucuri.net/website-security-platform/help-now/)

[Login](https://dashboard.sucuri.net/login/)

[Login](https://dashboard.sucuri.net/login)

New Customer?

[Sign up now.](https://sucuri.net/website-security-platform/signup/)

* [Submit a ticket](https://support.sucuri.net/support/?new)
* [Knowledge base](https://docs.sucuri.net/)
* [Chat now](https://sucuri.net/live-chat/)

Search for:

Search

* [Security Education](https://blog.sucuri.net/category/security-education)
* [Website Security](https://blog.sucuri.net/category/website-security)

# What Are Indicators of Compromise (IoCs)? How to Find Them on a Website

[![](https://blog.sucuri.net/wp-content/uploads/2026/01/avatar_user_116_1769198545-60x60.png)](https://blog.sucuri.net/author/sucuriblog)

[Sucuri](https://blog.sucuri.net/author/sucuriblog)

* December 22, 2026

![What Are Indicators of Compromise (IoCs)? How to Find Them on a Website](https://blog.sucuri.net/wp-content/uploads/2026/12/What-Are-Indicators-of-Compromise-IoCs-How-to-Find-Them-on-a-Website-820x385.png)

Something seems wrong with your website. Maybe a scanner flagged a suspicious file, your host sent a warning, or visitors are reporting unexpected redirects. These are signs of a potential compromise, but investigating the cause requires more concrete evidence.

That’s where **indicators of compromise (IoCs)** come in. IoCs are identifiable traces of malicious activity, such as suspicious files, injected code, or unauthorized database changes. They help you determine what happened, where to look, and how far an infection may have spread.

In this post, we’ll explain what IoCs are, how to recognize them on your website, and how to use them to investigate a potential compromise. If you’re still looking for signs of trouble, start with our Is [My Site Hacked? | 13 Signs & How to Fix](https://blog.sucuri.net/2023/02/is-my-website-hacked.html) guide.

**Contents:**

* [What is an indicator of compromise?](#what-is-an-indicator-of-compromise)
* [Website IoC categories, with examples](#website-ioc-categories-with-examples)
* [Where to look for each type of IoC](#where-to-look-for-each-type-of-ioc)
* [How to triage an IoC, step by step](#how-to-triage-an-ioc-step-by-step)
* [Turning one finding into a sitewide search](#turning-one-finding-into-a-sitewide-sear)
* [How IoCs feed prevention and reinfection checks](#how-iocs-feed-prevention-and-reinfection)
* [What IoCs can’t tell you](#what-iocs-can-t-tell-you)
* [Putting it together](#putting-it-together)
* [Frequently asked questions](#faq)

## What is an indicator of compromise?

An indicator of compromise is a piece of forensic evidence that a system has been breached. On a website that usually means one of four things: a file that shouldn’t exist (or has changed), a database record that was modified, a log entry showing a request or login that doesn’t belong, or a configuration value someone altered.

The defining quality of an IoC is that it’s searchable. A redirect is a problem; the string an attacker injected into your theme’s header to cause it is an IoC, because you can grep every file on the server for that same string. That’s what makes IoCs the working unit of a cleanup.

## Website IoC categories, with examples

Generic security glossaries list IoCs as “unusual outbound traffic” and “anomalous privileged account activity.” True, and almost useless when you’re staring at a WordPress install. Here’s what the same categories look like on a website.

### File-level IoCs

* A `.php` file inside a directory that should only hold media, like `wp-content/uploads/2023/08/`. Uploads directories have no legitimate reason to execute PHP.
* Core files whose contents no longer match the official release. The same goes for theme and plugin files.
* Obfuscated code: long `base64_decode()` strings passed to `eval()`, `gzinflate()` wrappers, `str_rot13()`, variable-function calls built from concatenated characters, or a single line thousands of characters wide at the end of an otherwise normal file.
* A file that reads parameters straight from `$_REQUEST`, `$_POST`, or a cookie and passes them to something that executes – the shape of a web shell (a script that gives an attacker a remote command interface) or a backdoor.
* Odd `.htaccess` rules: conditional redirects keyed on `HTTP_USER_AGENT` or `HTTP_REFERER`, a `php_value auto_prepend_file` directive, rewrite rules pointing at a file you don’t recognize.
* Files with mismatched timestamps: one plugin file modified weeks after the rest, or a modification time that predates the install.

### Database-level IoCs

* `<script>` tags or `<iframe>` elements inside `post_content` in `wp_posts`, often on old posts you haven’t touched in years.
* Hidden spam links wrapped in `display:none` styling. They get injected into post bodies, widgets, or theme options.
* A changed `siteurl` or `home` value in `wp_options`.
* An autoloaded row in `wp_options` holding a long encoded blob, which malware uses to survive file cleanups.
* An administrator account in `wp_users` you didn’t create, or an existing user whose `wp_capabilities` in `wp_usermeta` was quietly...