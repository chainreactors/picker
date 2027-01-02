---
title: How to Tell If a WordPress Site Has Been Compromised and How to Clean It Up
url: https://0x3a.com/signs-your-wordpress-site-is-compromised/
source: Everyday Computer Safety
date: 2027-01-01
fetch_date: 2027-01-02T08:41:44.585930
---

# How to Tell If a WordPress Site Has Been Compromised and How to Clean It Up

January 1, 2027

[EEveryday Computer Safety](/)[Home](/)[Our Story](/our-story/)[Get in Touch](/contact-us/)

[Small Website Care](/section/small-website-care/)

# How to Tell If a WordPress Site Has Been Compromised and How to Clean It Up

By Everyday Computer Safety · January 1, 2027 · 4 min read

![How to Tell If a WordPress Site Has Been Compromised and How to Clean It Up](/media/signs-your-wordpress-site-is-compromised.svg)

A hacked WordPress site rarely announces itself with a dramatic screen. More often it gives small clues: a page you did not create, a redirect that only happens on phones, or a warning email you almost delete. The trick is to treat those clues as serious and check the site in a calm, ordered way.

## Visible signs visitors see

Start by looking at the site the way a visitor would. Open the home page, a few posts, and the login page on both a computer and a phone. Then check the following:

* **Strange redirects.** A normal page suddenly sends visitors to a different domain, a survey, a prize page, or a download. Redirects may only trigger for mobile visitors or for visitors arriving from search engines.
* **Unfamiliar pages or posts.** Look through the Pages and Posts lists for titles you did not write, especially short, keyword-heavy titles with no real content.
* **Search results you did not write.** Search for your site name and a few phrases from your pages. Results showing gambling, pharmacy, or unrelated product pages mean the site is serving content you are not aware of.
* **New files or folders in the uploads area.** Unexpected PHP files inside wp-content/uploads are a common sign of an upload.

## Warnings from Search Console, browsers and hosting

Warnings are often the first reliable signal. Google Search Console may report a security issue, a manual action, or a sudden drop in indexed pages. Browsers may show a “dangerous site” or “deceptive site ahead” screen. Your hosting provider may suspend outgoing email or send a malware notice because the account is sending spam.

Do not dismiss these as false alarms without checking. At the same time, do not panic-delete files before you have a backup. A warning tells you where to look, not necessarily what to remove.

## Checking the pieces

### Core files

WordPress core files should match a fresh copy of the same version. Look for odd files in the site root, changes to wp-config.php, and unfamiliar code in index.php or wp-settings.php. If you are not sure what to compare, reinstall the core files from a fresh download while keeping wp-content and wp-config.php.

### Plugins and themes

Check the plugin list for anything you did not install, anything deactivated but still present, and anything that has not been updated in years. Do the same for themes, including inactive ones. Old or abandoned plugins are a common way in. Compare theme files with the original package; a modified footer.php or functions.php is a red flag.

### Scheduled tasks and user accounts

Malware often hides in scheduled tasks. Look for unfamiliar entries in the WordPress cron list, and in the hosting panel’s cron jobs if it has them. Then check Users: any account you do not recognise, any new administrator, and any account with a strange email address. Also check the database for extra rows in the user tables if you can do so safely.

## Back up and save logs before changing anything

Before you delete, reinstall, or change passwords, take a full backup and keep it somewhere outside the hosting account. That means files and the database. Also download a copy of the access logs, error logs, and any security logs the host provides. They are evidence and they often show when and how the site was entered.

1. Create a full backup of files and database.
2. Download the backup to your own computer or another storage location.
3. Save logs for the last 30 days if available.
4. Note the date and time you first noticed the problem.

> If the site is actively sending spam or redirecting visitors, ask the host to restrict public access temporarily while you work. A short maintenance window is better than letting the problem spread.

## Close the way back in

Cleaning files without changing access details usually leaves the intruder a way back. After the backup is safe, change:

* **All WordPress user passwords,** especially administrators, and log out all sessions.
* **Hosting panel, FTP, SFTP and database passwords.** Remove FTP accounts you no longer use.
* **WordPress salts and keys** in wp-config.php so existing cookies stop working.
* **API keys and plugin connections,** such as mailing list or backup service credentials.
* **Search Console and other account access** if you suspect the intruder reached them.

Then remove unused plugins and themes, update everything that remains, and turn on two-factor authentication for administrator accounts.

## Work with your hosting provider

Hosting support can help with things you cannot do yourself: restoring a clean backup, scanning the server, checking mail queues, or blocking a malicious IP range. Ask them directly if the site is sending spam, if you see files you cannot delete, or if you suspect the server itself was accessed. Give them a clear summary: what you saw, when it started, and what you have already changed.

## Rebuild cleanly and watch for weeks

If the infection is widespread, rebuilding is often faster than cleaning. Install fresh WordPress core, reinstall plugins and themes from their official sources, and import only content you have checked. Reupload media only after scanning it.

For the next few weeks, check Search Console, user accounts, and the uploads folder regularly. Watch for new redirects, unexpected admin accounts, and sudden changes to files. Small checks now are much easier than a second cleanup later.

## Keep exploring

* [How Software Updates Are Kept Safe: Signed Code, HTTPS and Automatic Updates](/how-software-updates-are-kept-safe/)
* [How Ransomware Reaches a Computer and Why Offline Backups Matter](/how-ransomware-reaches-your-computer/)
* [Malicious Word and Office Attachments: How to Handle Them Safely](/handling-suspicious-office-attachments/)

© Everyday Computer Safety 2027

[Privacy](/privacy-policy/)[Get in Touch](/contact-us/)[Our Story](/our-story/)