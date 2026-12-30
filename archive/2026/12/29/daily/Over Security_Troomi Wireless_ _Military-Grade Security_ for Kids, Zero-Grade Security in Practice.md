---
title: Troomi Wireless: "Military-Grade Security" for Kids, Zero-Grade Security in Practice
url: https://pentester.ca/blog/troomi
source: Over Security
date: 2026-12-29
fetch_date: 2026-12-30T08:51:48.623926
---

# Troomi Wireless: "Military-Grade Security" for Kids, Zero-Grade Security in Practice

[Skip to main content](#main)

[](/assets/images/Orbs/PT_Orb_LoopDark.webm)
![](/assets/images/Logos/Pentester.ca_Full_Logo_Dark.svg)

[](/assets/images/Orbs/PT_DarkPink_Orb.webm)

* Based in Tokyo,
  [E: [email protected]](/cdn-cgi/l/email-protection#493e21203d2c21283d09392c273d2c3a3d2c3b672a28)
* Japan
  --:--:-- (GMT+9)

* [Home](/)
* [What You Get](/#what-you-get)
* [Why Hire Me?](/#why-hire-me)
* [Who Have I Helped?](/#who-helped)
* [Talks & Events](/#talks)
* [The Feedback](/#feedback)
* [Blog](/blog)
* [Contact](#contact)

[![Pentester.ca - home](/assets/images/Logos/Pentester.ca_Full_Logo_Light.svg)](/)

[![](/assets/images/Title_Element_Black.svg)
BLOG](/blog)

# Troomi Wireless: "Military-Grade Security" for Kids, Zero-Grade Security in Practice

By Kae | Pentester.ca | December 29, 2026

*I reported this in December 2025. They said they'd compensate me and explore ongoing audits. Then they stopped responding. A year later they sent me a marketing email titled "Troomi Wrapped: A Year of Protecting Childhood 💛". So here we are.*

## What is Troomi?

Troomi Wireless is a Utah-based company that sells Samsung phones loaded with their proprietary "KidSmart OS" to parents of children ages 5-17. They've raised $11 million in venture capital, were recognized on Utah Business's Fast 50 fastest-growing companies list, and won Safewise's "Best First Phone" in their Kids Safety Awards. Their whole pitch is safety. Their marketing says **"military-grade security to combat predators and intrusions"** and **"defense-grade security to safeguard privacy."** They claim COPPA compliance. Plans start at $14.95/month.

In December 2025, I found that their entire backend API didn't check if you owned the thing you were asking about.

## The Vulnerability

Troomi's parent portal API (`parent.troomi.com`) had a systemic [BOLA](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) across nearly every endpoint. Device IDs were sequential integers. User IDs were predictable. The API validated that you had a token, but never validated that the token belonged to the user or device you were requesting.

Every endpoint. Every resource. Any authenticated user could access, modify, or control any other user's account and any child's device on the platform.

## Privilege Escalation

Most of the vulnerabilities below didn't require admin access. The endpoints were wide open to any authenticated user. But privesc was possible and gave access to additional admin-only endpoints, so let's start there.

`PUT /api/v1/user` accepted arbitrary field updates with no server-side validation. `{"id": 59466, "data": {"roleId": 5}}` and you're an admin.

![Privilege escalation via roleId patch](/assets/images/blogs/troomi/privesc-roleid.png)

Once escalated, the "Super User" dashboard exposed the entire customer database: names, emails, phone numbers, referral codes. The sidebar had Customers, Device, Phone Settings, Mobile Data, Parent Portal Content Management, Shop Content Management, Fulfillment, Fraud Order Review, Config Change History, Support, Display Manager, Troomi Apps, Troomi Store Blocklist, Super User Settings, and Business Stats. The works.

![Troomi Super User admin panel showing customer list](/assets/images/blogs/troomi/admin-panel.png)

The Troomi "Super User" admin panel.

But again, most of what follows didn't need this. The endpoints below were open to any authenticated user.

## Reading Any Child's Call Logs and Contacts

`GET /api/v1/device/communication-stats` accepted a `deviceId` parameter and returned the full call log for that device. No ownership check. Sequential device IDs.

![Child's call log showing calls to Mom and Dad](/assets/images/blogs/troomi/call-log.png)

GET to `/api/v1/device/communication-stats?deviceId=64610`. A child's call log: contact names, phone numbers, geocoded locations, duration, timestamps.

Same pattern on `GET /api/v1/deviceAddedContact?deviceId=`: every contact on a child's device. Names, phone numbers, approval status.

`PUT /api/v1/deviceAddedContact` was worse. It let you **approve pending contact requests on any device**. Silently allow strangers to contact someone else's child.

## Reading and Modifying Any Device

Nearly every device endpoint was affected. All took a `deviceId`, all returned 200, none validated ownership:

| Endpoint | Method | What It Did |
| --- | --- | --- |
| `/api/v1/device/settings` | GET | Full device config: MDM version, GPS interval, parental control flags, contact list, parent name |
| `/api/v1/device/settings` | PUT | **Write access** to any device's settings (enable/disable calls, apps, web browser, screen time, etc.) |
| `/api/v1/deviceApplication/statuses` | GET | App install status for every app on the device |
| `/api/v1/deviceApplication/app-usage-breakdown/dashboard` | GET | Detailed app usage data |
| `/api/v1/deviceConfig/get-total-app-time-for-day` | GET | Daily screen time |
| `/api/v1/deviceConfig/set-device-usage-limit` | PUT | **Write access** to any device's usage limits |
| `/api/v1/deviceConfig/app-store-status` | POST | **Toggle the app store** on any device |
| `/api/v1/device/google-account-names` | GET | Google account emails linked to the device |
| `/api/v1/device/command-restart` | PUT | **Restart any device** (response also leaked full device info) |
| `/api/v1/notification` | GET | All notifications for any user |
| `/api/v1/onboardingProgress/send-error` | POST | Send fake error reports to any device |

The restart endpoint was the gift that kept on giving. Restart someone else's child's phone, and the response dumps the device record: **child's name, age, phone number, IMEI, ICCID, and Firebase push token**.

![Device restart response leaking child's personal information](/assets/images/blogs/troomi/restart-leak.png)

PUT to `/api/v1/device/command-restart` with `{"id": 64600}`. Response: child's name, age 11, phone number, IMEI, ICCID, Firebase token, line ID, device plan.

## Malware Distribution to Every Troomi Phone

This one's the scariest. `PUT /api/v1/registeredApplication` let any authenticated user edit any app in Troomi's catalog, including system apps force-installed on every device.

![Editing a registered system application](/assets/images/blogs/troomi/registered-app.png)

PUT to `/api/v1/registeredApplication` modifying the "Mdm Updater" app (id: 4). `isSystemApp: true`, APK URL at `troomi-apk.b-cdn.net`, bundle ID `com.troomi.mdmupdater`.

Change the APK URL of a system app to a malicious binary. Mark any app as a system app. Change an app's icon URL to a tracking pixel. **Push malware to every Troomi phone in existence by replacing a core system app's APK.** Every device downloads and installs it automatically. On a platform for children. Military-grade security.

## User Data Exfiltration and Account Takeover

`PUT /api/v1/user` with an empty data object (`{"id": 59465, "data": {}}`) returned the full profile of any user without modifying anything. Write endpoint, read behavior.

Response: full name, email, phone, billing address, shipping address, credit card last 4 + expiry, auth token, role ID, referral code, timestamps.

The auth token is the important part. **Any user's session token, harvestable through this endpoint.** Full account takeover, no password needed. Military-grade.

## Disclosure

I found this in early December 2025. My first messages to Troomi were filtered into spam (their words, not mine). I eventually got through to the right channels.

| Date | What |
| --- | --- |
| December 8, 2025 | First attempted contact. Filtered into spam. |
| December 11, 2025 | Reached the right channels. Sent detailed report with screenshots for every affected endpoint. |
| December 12, 2025 | Troomi partially patched (restricted PATCHable profile fields). Core BOLA still unfixed. Reported remaining issues. |
| December 13, 2025 | Troomi security team responded. Acknowledged vulns. Noted some testing went beyond aut...