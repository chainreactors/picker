---
title: iPhone Stealer Hides Its Server List in Nike and Facebook Logos
url: https://www.iverify.com/blog/iphone-stealer-hides-server-list-nike-facebook-telegram-logos
source: Over Security
date: 2026-12-29
fetch_date: 2026-12-30T08:51:47.453016
---

# iPhone Stealer Hides Its Server List in Nike and Facebook Logos

[Blog](../blog)

# iPhone Stealer Hides Its Server List Inside Nike, Facebook and Telegram Logos

![](https://framerusercontent.com/images/6lkLaarJFSqDaUtuTy6rEmSAlM.png?width=1200&height=1200)

Austin

Larsen

![](https://framerusercontent.com/images/SZrWi8MA9J3OXH2njgCfwmxMEM.png?width=400&height=400)

iVerify Threat Intelligence Team

Published Dec 29, 2026

![Illustration of a phone in front of server racks, with a magnifying glass over its app icons revealing red servers made of pixels, and the iVerify logo](https://framerusercontent.com/images/eKxahGLbtsT9uvn2VKmGErxClY.jpg?width=1920&height=1080)

## TL;DR

* The P7 iPhone stealer now hides its server list inside Nike, Facebook and Telegram logos on 25 cloud storage buckets, so the operator can change servers by replacing an image.
* The same servers collect data from a second stealer on older iPhones, which we link to the Coruna exploit kit. In late December, we identified thousands of infected iPhones across more than 90 countries and territories sending data to them.
* AWS disabled its six buckets. The other 19, at Alibaba and Tencent, were still online at the time of publication.
* Update to iOS 27.3.1 or iOS 18.7.13. Older iPhones need iOS 16.7.16 or iOS 15.8.8. Security teams should block the listed domains and exact bucket hostnames.

## **Executive Summary**

iVerify is tracking an active campaign that uses stolen images of well-known logos to hide the command-and-control (C2) servers of an iPhone data stealer. The stealer, [which we call P7](./darksword-variant-threat-research), takes saved passwords, cryptocurrency wallet data and WeChat messages and sends them to those C2 servers. Earlier versions had the server address written into the code. The new version downloads a logo from public cloud storage and reads the current list of C2 servers from data hidden in its pixels. The same servers also collect data from a second stealer on older iPhones, which report iOS 13 to 17. We assess with high confidence that it comes from Coruna, the iOS exploit kit that [Google described in March 2026](https://cloud.google.com/blog/topics/threat-intelligence/coruna-powerful-ios-exploit-kit).

We decoded three of these images, a Nike swoosh, a Facebook logo and a Telegram logo. Each belongs to a different channel, or customer account, of the same DarkSword-derived exploit kit. Report URI has since decoded the lists of 33 more channels, which brings the total to 36, all stored in the same set of 25 buckets at Amazon, Alibaba and Tencent. The operator can replace every C2 server by uploading a new picture, so blocking todayâs servers is not enough.

[Report URI](https://report-uri.com/) recovered the stealer and first decoded the images. We analyzed 18 stealer files and the three images ourselves and reached the same C2 server lists. We also observed network traffic in late December from iPhones sending data to upload servers on these lists. We assess with high confidence that most of it comes from infected phones. The buckets rank among the most requested names in public DNS, and their names are encrypted inside the stealer, so we assess with moderate confidence that infected phones cause much of that traffic.

We reported the buckets to all three providers on December 22, 2026. AWS disabled all six buckets on its platform. At the time of publication, we had not received a response from Alibaba or Tencent about the other 19, and the stealer can still fall back to any bucket that remains online.

We recommend users update to iOS 27.3.1, or to iOS 18.7.13 on iPhones that cannot run iOS 27. The oldest supported iPhones, which cannot run iOS 18, need [iOS 16.7.16 or iOS 15.8.8](https://support.apple.com/en-us/100100). Apple fixed flaws used by Coruna on those phones in March 2026. The flaws that the iOS 18 stealer relies on were fixed by iOS 26.3 and iOS 18.7.7, but other DarkSword-based kits began trying public iOS 27 exploits in late December. Security teams should block the C2 servers and the exact bucket hostnames listed below, and search DNS logs for them back to June 19, 2026.

## **How the Image Drop Works**

![Diagram of the image drop: a fake video site loads the exploit kit, the stealer requests a logo from 25 cloud buckets, reads the server list hidden in its pixels, then sends stolen data to the upload servers](https://framerusercontent.com/images/h2uzuAn3S5dztLxznVR1FLLYGzw.png?width=1600&height=900)

*Figure 1: The stealer reads its server list from an image before it sends any data*

The stealer carries 25 encrypted bucket addresses and no server address. It picks a bucket at random, downloads a 512 by 512 pixel PNG, and falls back to the other buckets if that one does not answer. To anyone watching the network, this is a phone fetching a valid image from a well-known cloud provider.

![The stolen Nike, Facebook and Telegram logos, the hidden data in the lowest bit of each color value, and some of the servers each one decrypts to](https://framerusercontent.com/images/MxEvsxEX2NXGJ4uNvXdhh2Ym5E.png?width=1600&height=900)

*Figure 2: The three stolen logos as a user sees them, the lowest bit of each color value, and some of the servers each one decrypts to. The band of noise at the top is the encrypted list*

The code takes the lowest bit of every red, green and blue value and joins the bits together. Changing that bit alters a color too little to see.

```
for (var c = 0; c < 3; c++) {
    var byteIdx = (bitIdx / 8) | 0;
    var bitOff = 7 - (bitIdx % 8);
    bits[byteIdx] |= (row[base + c] & 1) << bitOff;
    bitIdx++;
}
```

```
for (var c = 0; c < 3; c++) {
    var byteIdx = (bitIdx / 8) | 0;
    var bitOff = 7 - (bitIdx % 8);
    bits[byteIdx] |= (row[base + c] & 1) << bitOff;
    bitIdx++;
}
```

```
for (var c = 0; c < 3; c++) {
    var byteIdx = (bitIdx / 8) | 0;
    var bitOff = 7 - (bitIdx % 8);
    bits[byteIdx] |= (row[base + c] & 1) << bitOff;
    bitIdx++;
}
```

*Figure 3: The stealer code that collects the hidden bits, one per color value*

The first four bytes give the length of the hidden data, and a checksum follows it. The data fills only the first 39 to 49 rows. Once decrypted, it holds an expiry date, a list of C2 servers that receive the stolen data, which we call upload servers, and a list of domains for deploying the kit. Each customer has its own encryption key, so the key from one stealer build does not open another customerâs image.

The expiry date does nothing. The stealer reads it into a variable that no other line uses. Two of the three images had already expired when we examined them, on December 10 for `business-parent` and October 28 for `prealloc-22-inner-tuiliu`. The signed download links also expire, and a developer comment explains how the stealer gets around that.

```
/* Fetch a pool blob URL. The baked presigned URL is tried first (authoritative
 * path); if the signature has expired the provider answers 403 with a body the
 * raw reader drops, so the same object is then requested WITHOUT the signature
 * query - the pool buckets are anonymously readable (verified from the build
 * host: unsigned GET = 200 + the 23808 B PNG carrier). [...] */
```

```
/* Fetch a pool blob URL. The baked presigned URL is tried first (authoritative
 * path); if the signature has expired the provider answers 403 with a body the
 * raw reader drops, so the same object is then requested WITHOUT the signature
 * query - the pool buckets are anonymously readable (verified from the build
 * host: unsigned GET = 200 + the 23808 B PNG carrier). [...] */
```

```
/* Fetch a pool blob URL. The baked presigned URL is tried first (authoritative
 * path); if the signature has expired the provider answers 403 with a body the
 * raw reader drops, so the same object is then requested WITHOUT the signature
 * query - the pool buckets are anonymously readable (verified from the build
 * host: unsigned GET = 200 + the 23808 B PNG carrier). [...] */
```

*Figure 4: A developer commen...