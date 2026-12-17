---
title: Enrolling macOS Golden Gate virtual machines with MDM servers now works as of 27.3.0
url: https://derflounder.wordpress.com/2026/12/16/enrolling-macos-golden-gate-virtual-machines-with-mdm-servers-now-works-as-of-27-3-0/
source: Der Flounder
date: 2026-12-16
fetch_date: 2026-12-17T07:57:23.046062
---

# Enrolling macOS Golden Gate virtual machines with MDM servers now works as of 27.3.0

# [Der Flounder](https://derflounder.wordpress.com/)

Seldom updated, occasionally insightful.

* [Home](https://derflounder.wordpress.com/ "Home")
* [About](https://derflounder.wordpress.com/about-2/)
* [Contact](https://derflounder.wordpress.com/contact/)

[Home](https://derflounder.wordpress.com/ "Go to homepage")
> [Apple Push Notification Service](https://derflounder.wordpress.com/category/apple-push-notification-service/), [Mac administration](https://derflounder.wordpress.com/category/mac-administration/), [Mobile Device Management](https://derflounder.wordpress.com/category/mobile-device-management/), [Virtualization](https://derflounder.wordpress.com/category/virtualization/) > Enrolling macOS Golden Gate virtual machines with MDM servers now works as of 27.3.0

## Enrolling macOS Golden Gate virtual machines with MDM servers now works as of 27.3.0

December 16, 2026
[rtrouton](https://derflounder.wordpress.com/author/rtrouton/) [Leave a comment](#respond)
[Go to comments](#comments)

To follow up on [an earlier post about problems enrolling macOS Golden Gate virtual machines with MDM servers](https://derflounder.wordpress.com/2026/09/15/enrolling-macos-golden-gate-27-0-0-virtual-machines-with-mdm-servers-does-not-work-correctly/), MDM enrollment of virtual machines now works correctly as of macOS Golden Gate 27.3.0. When I check the logs, I’m seeing the following logging:

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | 2026-12-14 11:36:45.547793-0800 0x291 Default 0x0 72 0 apsd: <private> APS server bag started loading for environment production URL <private> |
|  | 2026-12-14 11:36:45.550817-0800 0x3ae Default 0x0 72 0 apsd: <private> APS server bag request {environment: production, URL: <private>, headers: <private>} |
|  | 2026-12-14 11:36:47.355144-0800 0x37c Default 0x0 72 0 apsd: <private> APS server bag finished loading {observedError: NO, environment: production, URL <private>, error: (null)} |
|  | 2026-12-14 11:36:47.355489-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] <private>: Identity provider has processed server bag update, user courier finished processing config |
|  | 2026-12-14 11:36:47.355493-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] <private> user courier finished processing server bag (1/1) |
|  | 2026-12-14 11:36:47.355493-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] <private> all couriers have finished processing server bag |
|  | 2026-12-14 11:36:47.355494-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:stream] <private>: Delegates have processed server bag update, checking if stream should connect |
|  | 2026-12-14 11:36:47.355716-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider attempting to fetch BAA certs |
|  | 2026-12-14 11:36:47.355787-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider fetching BAA cert |
|  | 2026-12-14 11:36:51.679812-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider obtained BAA certs! |
|  | 2026-12-14 11:36:51.786214-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider attempting to fetch BAA certs |
|  | 2026-12-14 11:36:51.786287-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider fetching BAA cert |
|  | 2026-12-14 11:36:51.789673-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider obtained BAA certs! |
|  | 2026-12-14 11:36:51.828933-0800 0x291 Default 0x0 72 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider signed nonce data with host VM identity! |

[view raw](https://gist.github.com/rtrouton/4af6a3d584e09cb80f5a7f82ae3ce0b0/raw/2e6cf2ac5881c6f5fa62a9e63119246d83ed8edd/gistfile1.txt)
[gistfile1.txt](https://gist.github.com/rtrouton/4af6a3d584e09cb80f5a7f82ae3ce0b0#file-gistfile1-txt)
hosted with ❤ by [GitHub](https://github.com)

This appears to show the following:

1. The macOS VM successfully retrieves a [BAA device identity certificate](https://support.apple.com/en-ca/guide/security/sec1f90fbad1/web).
2. The macOS VM specifically identifies itself as a virtual machine.
3. The macOS VM is able to communicate successfully with the [Apple Push Notification service (APNs)](https://en.wikipedia.org/wiki/Apple_Push_Notification_service).

This is different from the previous behavior for macOS 27.2.1 and earlier, where the macOS VM was not able to successfully retrieve a BAA device identity certificate or communicate successfully with APNs (logging shown is from macOS Golden Gate 27.0.0):

This file contains hidden or bidirectional Unicode text that may be interpreted or compiled differently than what appears below. To review, open the file in an editor that reveals hidden Unicode characters.
[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

[Show hidden characters](%7B%7B%20revealButtonHref%20%7D%7D)

|  |  |
| --- | --- |
|  | 2026-09-15 08:35:55.176162-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] <private>: Identity provider has processed server bag update, user courier finished processing config |
|  | 2026-09-15 08:35:55.176162-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] <private> user courier finished processing server bag (1/2) |
|  | 2026-09-15 08:35:55.176163-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] <private>: Identity provider has processed server bag update, user courier finished processing config |
|  | 2026-09-15 08:35:55.176164-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] <private> user courier finished processing server bag (2/2) |
|  | 2026-09-15 08:35:55.176164-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] <private> all couriers have finished processing server bag |
|  | 2026-09-15 08:35:55.176164-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:stream] <private>: Delegates have processed server bag update, checking if stream should connect |
|  | 2026-09-15 08:35:55.176582-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider attempting to fetch BAA certs |
|  | 2026-09-15 08:35:55.176632-0700 0x2b5 Default 0x0 133 0 apsd: [com.apple.apsd:courier] APSBAAClientIdentityProvider fetching BAA cert |
|  | 2026-09-15 08:35:55.178997-0700 0x3e8 Error 0x176f 133 0 apsd: (CryptoTokenKit) [com.apple.CryptoTokenKit:sepkey] <sepk:\* kid=0000000000000000>: (apsd) unable to generate key: error e00002e2(-536870174) ACL=<SecAccessControlRef: dk;ock(true);odel(true);osgn(true);oa(true);okd(true)> params=<AKSp:{acmh:###,ag:[],ed:{acl:{ock:true,odel:true,osgn:true,oa:true,okd:true}}}> |
|  | 2026-09-15 08:35:55.179032-0700 0x3e8 Error 0x176e 133 0 apsd: (Security) [com.apple.security:seckey] SecKeyCreateRandomKey\_ios failed: Error Domain=NSOSStatusErrorDomain Code=-25308 "Failed to generate keypair" (errKCInteractionNotAllowed / errSecInteractionNotAllowed: / Interaction is not allowed with the Security Server.) UserInfo={numberOfErrorsDeep=0, NSDescription=Failed to generate keypair, NSUnderlyingError=0x7c56d55fe0 {Error Domain=NSOSStatusErrorDomain Code=-25308 "<sepk:\* kid=0000000000000000>: unable to generate key" UserInfo={NSDebugDescription=<sepk:\* kid=0000000000000000>: unable to generate key, AKSError=-536870174}}} |
|  | 2026-09-15 08:35:55.179085-0700 0x2b5 Default 0x0 133 0 apsd: (DeviceIdentity) Error Domain=com.apple.MobileActivation.ErrorDomain Code=-1 "Failed to create reference key." UserInfo={NSLocalizedDescription=Failed to create reference key., NSUnderlyingError=0x7c56d560d0 {Error Domain=com.apple.MobileActivation....