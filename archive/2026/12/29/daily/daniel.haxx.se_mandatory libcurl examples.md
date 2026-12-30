---
title: mandatory libcurl examples
url: https://daniel.haxx.se/blog/2026/12/29/mandatory-libcurl-examples/
source: daniel.haxx.se
date: 2026-12-29
fetch_date: 2026-12-30T08:50:26.878950
---

# mandatory libcurl examples

[Skip to content](#content)

[![daniel.haxx.se](https://daniel.haxx.se/blog/wp-content/uploads/2024/11/Daniel-blog-header-colonslash-thin.jpg)](https://daniel.haxx.se/blog/)

# [daniel.haxx.se](https://daniel.haxx.se/blog/)

[Search](#search-container)

Primary Menu

* [About](https://daniel.haxx.se/blog/about/)
* [Privacy](https://daniel.haxx.se/blog/privacy-policy/)

Search for:

![](https://daniel.haxx.se/blog/wp-content/uploads/2022/05/old-document.jpg)

[cURL and libcurl](https://daniel.haxx.se/blog/category/floss/curl/)

# mandatory libcurl examples

[December 29, 2026](https://daniel.haxx.se/blog/2026/12/29/mandatory-libcurl-examples/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [Leave a comment](https://daniel.haxx.se/blog/2026/12/29/mandatory-libcurl-examples/#respond)

Starting now, every libcurl related man page for non-deprecated functionality must list at least one stand-alone example source code that shows its use.

## History

Back in 2023 we made it mandatory to have an example section in every such man page – the build fails it there is a man page without it. We also compile the examples used in all the man pages in our CI setup to make sure they are syntactically correct C code. The snippets used in the man pages are however never full programs so they can’t be verified much more than so.

## Examples

Decades ago we created [the examples](https://curl.se/libcurl/c/example.html) folder where we have slowly and patiently gathered small but complete stand-alone examples to help users figure out how to use the various aspects of the libcurl API. Tiny programs that compile and run fine.

Recently I’ve done a bit of a sprint and I added almost one hundred new such test programs in an attempt to help explain options and API details never previously exercised in these examples.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/12/Screenshot-2026-12-29-at-09-05-47-curl-Project-status-dashboard.png)

Number of provided stand-alone libcurl examples

## Mandatory

When every still supported option to curl\_easy\_setopt() (all 287 of them) is used in at least one example I figured it was about time to make this a mandatory requirement for libcurl options: they **must** be used and shown used in at least one of the stand-alone examples. This makes sure that future options won’t be missed.

This new requirement is now verified by the tool we use to render man pages which checks that there is at least one example provided that exits with an error if that condition is not met.

## All the others as well

Adding the requirement to the setup of course also made me realize I had missed a few that still weren’t used in any examples, excellently proving the point with the check even to myself. So I fixed that.

## Next steps

As every libcurl related man page now has the name of one to five related examples, I plan to use this data when rendering the documentation on the curl web site. Linking to these highly related and on-topic examples from each API man page only seems appropriate.

I might also experiment to see if we can add this information to the regular text man pages as plain URLs – assuming it feels good and readable. I don’t think rendering the full examples in the plain man pages is a good idea. They’re slightly too big for that and they also are not suitable for the narrow layout regular man pages should adapt to.

[cURL and libcurl](https://daniel.haxx.se/blog/tag/curl-and-libcurl/)[documentation](https://daniel.haxx.se/blog/tag/documentation/)

# Post navigation

[Previous Postcurl 2026 unwrapped with graphs](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/)

### Leave a Reply [Cancel reply](/blog/2026/12/29/mandatory-libcurl-examples/#respond)

Your email address will not be published. Required fields are marked \*

Comment \*

Name \*

Email \*

Website

Time limit is exhausted. Please reload CAPTCHA.
45seven7five

Δ

This site uses Akismet to reduce spam. [Learn how your comment data is processed.](https://akismet.com/privacy/)

# Recent Posts

* [mandatory libcurl examples](https://daniel.haxx.se/blog/2026/12/29/mandatory-libcurl-examples/)
  December 29, 2026
* [curl 2026 unwrapped with graphs](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/)
  December 21, 2026
* [curl 8.24.0](https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/)
  December 9, 2026
* [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/)
  December 8, 2026
* [curl on OSS-Scanner](https://daniel.haxx.se/blog/2026/11/18/curl-on-oss-scanner/)
  November 18, 2026
* [The curl 30 years gource](https://daniel.haxx.se/blog/2026/11/18/the-curl-30-years-gource/)
  November 18, 2026

# Recent Comments

* Francesco on [curl 2026 unwrapped with graphs](https://daniel.haxx.se/blog/2026/12/21/curl-2026-unwrapped-with-graphs/comment-page-1/#comment-27627)
* Willy on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27622)
* bert on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27619)
* Frank Gevaerts on [A fellow of the royal engineering academy](https://daniel.haxx.se/blog/2026/12/08/a-fellow-of-the-royal-engineering-academy/comment-page-1/#comment-27618)
* Benny Thomas on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27617)
* Barut on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27616)
* rogue\_cells on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27615)
* Alex on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27614)
* [Daniel Stenberg](https://daniel.haxx.se/) on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27613)
* [Daniel Stenberg](https://daniel.haxx.se/) on [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/comment-page-1/#comment-27612)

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
| [21](https://daniel.haxx.se/blog/2026/12/21/) | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | [29](https://daniel.haxx.se/blog/2026/12/29/) | 30 | 31 |  | | |

[« Nov](https://daniel.haxx.se/blog/2026/11/)

[Privacy](https://daniel.haxx.se/blog/privacy-policy/) [Proudly powered by WordPress](https://wordpress.org/)

Close

Previous

![]()

![]()

Next