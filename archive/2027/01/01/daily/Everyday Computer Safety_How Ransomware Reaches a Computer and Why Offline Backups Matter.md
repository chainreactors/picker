---
title: How Ransomware Reaches a Computer and Why Offline Backups Matter
url: https://0x3a.com/how-ransomware-reaches-your-computer/
source: Everyday Computer Safety
date: 2027-01-01
fetch_date: 2027-01-02T08:41:44.673379
---

# How Ransomware Reaches a Computer and Why Offline Backups Matter

January 1, 2027

[EEveryday Computer Safety](/)[Home](/)[Our Story](/our-story/)[Get in Touch](/contact-us/)

[Everyday Safety](/section/everyday-safety/)

# How Ransomware Reaches a Computer and Why Offline Backups Matter

By Everyday Computer Safety · January 1, 2027 · 5 min read

![How Ransomware Reaches a Computer and Why Offline Backups Matter](/media/how-ransomware-reaches-your-computer.svg)

Most ransomware stories start with something ordinary: a file someone clicked, a prompt someone trusted, or a program someone installed because it was free. The encryption is the dramatic part, but the way in is usually boring. Understanding those entry points makes the rest of the advice easier to follow.

## The usual entry points

**Attachments and links.** A message that looks like an invoice, a delivery notice, or a shared document often carries a file with a double extension, like *invoice.pdf.exe*, or a macro-enabled document that asks you to enable content. If you were not expecting the file, confirm with the sender through a different channel before opening it.

**Fake update prompts.** A page claims your browser, video player, or security tool is out of date and offers a download button. Real updates come from the browser's own menu or the operating system's update screen, not from a pop-up on a website.

**Cracked software.** Free versions of paid programs, key generators, and activators are a common delivery route. The cost of pirated software is rarely the license price; it is the extra program installed alongside it.

**Exposed remote access.** A remote desktop service reachable from the internet with a weak password, or a router forwarding a port to a PC, gives an attacker a direct way in. If you do not need remote access, turn it off. If you do, put it behind a VPN or a service that requires two-step sign-in, and limit who can connect.

## Why it spreads to connected drives and shared folders

Ransomware is not usually satisfied with one folder. Once it runs, it looks for other places it can write to: mapped network drives, shared folders, attached USB drives, and cloud sync folders. From the attacker's view, the more data that gets encrypted, the stronger the pressure to pay.

That is why an infected computer can damage files stored on a family NAS or a work share even if those files were never opened on that PC. Permissions matter too. If your everyday account has write access to everything, so does the malware running under that account. Keeping separate accounts and limiting write access to shares you actually need is a quiet but useful barrier. Disconnecting external drives when you are not using them removes another target.

## The difference between a synced copy and a real backup

A synced folder keeps the same changes flowing in both directions. That is great for working across devices and terrible as a backup. If the file on your laptop is encrypted, the sync service faithfully copies the encrypted version to the cloud and to your other devices. Some services keep version history, but the window may be short and the cleanup process after an infection can push older versions out.

A real backup is a separate copy you can restore from after the original is gone, damaged, or locked. It should not be continuously writable from the machine it protects. The practical test is simple: if your laptop is compromised right now, can the attacker or the sync client reach and overwrite every copy of your important files? If yes, you have synchronization, not backup.

## One copy offline and one copy elsewhere

In practice, keep at least two useful copies with different exposure. One copy can live on an external drive that stays unplugged after the backup finishes. Unplugging matters: a drive that is connected is just another writable target. The other copy belongs somewhere else, such as a cloud backup service that stores versions and is not mapped as a normal folder, or a drive kept at another location.

Do not make the offline copy your only copy, and do not make the cloud copy your only copy. Alternate between them, check that both completed, and label the drives so you know which is which. If a backup runs nightly and you plug the drive in only for that run, you have a reasonable chance that a Friday infection does not take out Thursday's copy. If you leave the drive plugged in permanently, you have a second live drive, not an offline backup.

## Test a restore before you need it

An untested backup is a hope. Once in a while, restore a few important files to a temporary folder on a different machine and open them. Check that the files are not zero bytes, that the folder structure is intact, and that you know the password or recovery key for an encrypted backup. Write down the steps you used so future-you does not have to remember them under pressure.

Also check the boring parts: does the backup include the documents folder and photos, or only the desktop? Are application settings and license keys stored somewhere you can reach? A restore that recovers files but not the thing you actually need is only half a backup.

## First minutes after an incident

If files are suddenly renamed with strange extensions or a ransom note is on the screen, slow down. Disconnect the computer from Wi-Fi or unplug the network cable, and unplug external drives. That may stop the spread to shared folders. Do not pay, and do not wipe the machine before someone who can help has looked at it; the encrypted files and logs may be useful for recovery.

Use a different, clean device to change important account passwords and to contact your workplace IT team, a repair professional, or a local authority that handles cybercrime. Telling people early is better than trying to fix it quietly. If the machine holds business or client data, report it according to whatever rules apply to you.

## Everyday habits that lower the chance

* Install updates through the operating system and browser menus, not pop-ups.
* Turn on two-step verification for email, cloud storage, and remote access accounts.
* Use a standard account for daily work and keep an administrator account for installs.
* Check the file extension before opening an unexpected attachment; confirm by phone or another app.
* Keep backups on a schedule and unplug the offline drive when the job is done.
* Reduce what an attacker can reach: remove old shares, close unused remote access, and disconnect drives you are not using.

None of this is exotic. It is mostly about breaking the easy paths in and making sure that at least one copy of your data sits somewhere the infection cannot follow. That combination is what turns a bad afternoon into a recoverable one.

## Keep exploring

* [Malicious Word and Office Attachments: How to Handle Them Safely](/handling-suspicious-office-attachments/)
* [How Software Updates Are Kept Safe: Signed Code, HTTPS and Automatic Updates](/how-software-updates-are-kept-safe/)
* [How to Tell If a WordPress Site Has Been Compromised and How to Clean It Up](/signs-your-wordpress-site-is-compromised/)

© Everyday Computer Safety 2027

[Privacy](/privacy-policy/)[Get in Touch](/contact-us/)[Our Story](/our-story/)