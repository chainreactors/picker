---
title: curl 8.24.0
url: https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/
source: daniel.haxx.se
date: 2026-12-09
fetch_date: 2026-12-10T16:06:14.839552
---

# curl 8.24.0

[Skip to content](#content)

[![daniel.haxx.se](https://daniel.haxx.se/blog/wp-content/uploads/2024/11/Daniel-blog-header-colonslash-thin.jpg)](https://daniel.haxx.se/blog/)

# [daniel.haxx.se](https://daniel.haxx.se/blog/)

[Search](#search-container)

Primary Menu

* [About](https://daniel.haxx.se/blog/about/)
* [Privacy](https://daniel.haxx.se/blog/privacy-policy/)

Search for:

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/curl-8-.24.0.jpg)

[cURL and libcurl](https://daniel.haxx.se/blog/category/floss/curl/)

# curl 8.24.0

[December 9, 2026](https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [Leave a comment](https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/#respond)

## Release presentation

## Numbers

the 278th release
3 changes
56 days (total: 10,985)
448 bugfixes (total: 15,220)
642 commits (total: 40,729)
0 new public libcurl function (total: 100)
0 new curl\_easy\_setopt() option (total: 312)
0 new curl command line option (total: 278)
150 contributors, 109 new (total: 3,953)
93 authors, 67 new (total: 1,614)
19 security fixes (total: 258)

## Security

This time we announce *nineteen* fixed vulnerabilities. Go check them on [the curl security page](https://curl.se/docs/security.html). It could also be noted that we have changed our vulnerability reporting policy since the previous release and [we now handle LOW and MEDIUM reports completely in the public](https://daniel.haxx.se/blog/2026/10/20/do-minor-curl-vulnerabilities-in-the-open/).

## Changes

* We removed NTLM support in curl
* No more Common Name (CN) fallback when verifying names in TLS server certificates when curl is built to use OpenSSL (and forks)
* No more local crypto implementations. Make sure to build with a TLS library if you want crypto algorithms supported.

## Bugfixes

More than *four hundred* bugs were fixed in this cycle. We improved performance, hardened behavior and we removed lots of tiny frictions. See the [full changelog](https://curl.se/changes.html).

[cURL and libcurl](https://daniel.haxx.se/blog/tag/curl-and-libcurl/)[release](https://daniel.haxx.se/blog/tag/release/)

# Post navigation

[Previous PostA fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/)

### Leave a Reply [Cancel reply](/blog/2026/12/09/curl-8-24-0/#respond)

Your email address will not be published. Required fields are marked \*

Comment \*

Name \*

Email \*

Website

Time limit is exhausted. Please reload CAPTCHA.
3fivefivetwo9

Δ

This site uses Akismet to reduce spam. [Learn how your comment data is processed.](https://akismet.com/privacy/)

# Recent Posts

* [curl 8.24.0](https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/)
  December 9, 2026
* [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/)
  December 8, 2026
* [curl on OSS-Scanner](https://daniel.haxx.se/blog/2026/11/18/curl-on-oss-scanner/)
  November 18, 2026
* [The curl 30 years gource](https://daniel.haxx.se/blog/2026/11/18/the-curl-30-years-gource/)
  November 18, 2026
* [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/)
  November 17, 2026
* [30 years of Internet transfers with curl](https://daniel.haxx.se/blog/2026/11/11/30-years-of-internet-transfers-with-curl/)
  November 11, 2026

# Recent Comments

* Willy on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27622)
* bert on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27619)
* Frank Gevaerts on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27618)
* Benny Thomas on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27617)
* Barut on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27616)
* rogue\_cells on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27615)
* Alex on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27614)
* [Daniel Stenberg](https://daniel.haxx.se/) on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27613)
* [Daniel Stenberg](https://daniel.haxx.se/) on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27612)
* [Ben](https://heidemann.dev) on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27611)

## curl, open source and networking

##

![](https://daniel.haxx.se/blog/wp-content/uploads/2022/03/final-12-1000x1000-1.jpg)

Sponsor me: [on GitHub](https://github.com/users/bagder/sponsorship)
Follow me: [@bagder](https://mastodon.social/%40bagder)
Keep up: [RSS-feed](https://daniel.haxx.se/blog/feed/)
Email: [weekly reports](https://lists.haxx.se/listinfo/daniel)

December 2026

| M | T | W | T | F | S | S |
| --- | --- | --- | --- | --- | --- | --- |
|  | 1 | 2 | 3 | 4 | 5 | 6 |
| 7 | [8](https://daniel.haxx.se/blog/2026/12/08/) | [9](https://daniel.haxx.se/blog/2026/12/09/) | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 |  | | |

[« Nov](https://daniel.haxx.se/blog/2026/11/)

[Privacy](https://daniel.haxx.se/blog/privacy-policy/) [Proudly powered by WordPress](https://wordpress.org/)