---
title: Cookies refreshed: RFC 10025
url: https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/
source: daniel.haxx.se
date: 2026-12-31
fetch_date: 2027-01-01T09:05:42.742119
---

# Cookies refreshed: RFC 10025

[Skip to content](#content)

[![daniel.haxx.se](https://daniel.haxx.se/blog/wp-content/uploads/2024/11/Daniel-blog-header-colonslash-thin.jpg)](https://daniel.haxx.se/blog/)

# [daniel.haxx.se](https://daniel.haxx.se/blog/)

[Search](#search-container)

Primary Menu

* [About](https://daniel.haxx.se/blog/about/)
* [Privacy](https://daniel.haxx.se/blog/privacy-policy/)

Search for:

![](https://daniel.haxx.se/blog/wp-content/uploads/2022/10/chocolate-chip-cookies.jpg)

[cURL and libcurl](https://daniel.haxx.se/blog/category/floss/curl/)

# Cookies refreshed: RFC 10025

[January 1, 2027](https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [1 Comment](https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/#comments)

I first implemented cookie support in curl 4.9, October 1998. Back then there was only the sparse [original Netscape document](https://curl.se/rfc/cookie_spec.html) how they should work.

The [RFC 6265](https://daniel.haxx.se/blog/2011/04/28/the-cookie-rfc-6265/) was published in April 2011 after a long process in the IETF to document how HTTP cookies truly works and they should be used. For the first time, and after two previous published cookie RFCs that attempted to change cookies in ways that were never adopted by the world. RFC 6265 finally made it possible to actually read a single spec and at least mostly understand how cookies should work and how the syntax should be managed.

Now, fifteen years later a refreshed and updated version of the cookie RFC has been published: [RFC 10025](https://www.rfc-editor.org/info/rfc10025/). The new document to refer to in the years to come.

A convenient service to highlight the exact differences between the documents is [provided here](https://author-tools.ietf.org/iddiff?url1=rfc6265&url2=draft-ietf-httpbis-rfc6265bis-19&difftype=--html), but I have looked at the diff already and below I list the changes I found worth highlighting. They are all manageable and no biggies.

## Changes

Listed in the order from top to bottom where I found them or came to think about them.

* “header fields” is now used as a term instead of just “headers” all over. The spec of course has switched to use the updated current HTTP terminology.
* explicit BWS documentation (“bad whitespace”). This is whitespace that *might* be used in the protocol but that serves no particular meaning and can be left out when the protocol is passed on. An [explainer exists in HTTP 9110](https://www.rfc-editor.org/rfc/rfc9110.html#name-whitespace).
* “site.example” is used instead of “example.com” as the example host name for all the example snippets.
* There is now explicit mention that cookie names are *case sensitive* which was lacking before, but there is also a clear mention that other cookie properties are *case insensitive*; for example *httponly* and *HTTPONLY* are to be treated the same.
* There are now chapters explaining that the spec separates the documentation for “producers” (section 4) vs “consumers” (section 5). Personally I think [this is the weakest part of how the spec is written](https://daniel.haxx.se/blog/2025/03/01/my-cookie-spec-problem/) and I was against it already when 6265 was made. Unfortunately I seem to be fairly alone in thinking this so it was impossible to get it changed in the version as well. You can count on me objecting to this in the next future round as well.
* *SameSite* is a new concept, and the idea is clearly very browser focused, or for cookie consumers using a “document” where this is a concept of other sites. I need to reread that section a number of more times to figure out if there is anything for curl to do there.
* “nameless cookies should not be sent”. Now made explicit so there are no doubts left. It was only implied previously.
* cookie values consist of US-ASCII letters. There have been confusions, questions and doubts about exact content you can use in cookies and this should help clarify. We need to encode the data if we want to transport UTF-8 or binary data *safely*.
* It now mentions that cookies may be evicted before the expire date. It was implied previously and makes perfect sense to me. Of course a cookie player can decide to drop cookies at will.
* The \_\_Secure- and \_\_Host- prefixes are now included in the spec. These cookie name prefixes were invented and deployed into the world after the previous cookie RFC was published. curl already supports them – since 2019.
* Words on suggested cookie length limits. One of the remarks from me that made it into the update. Both ends in a cookie interchange better limit the lengths of the names and values so that they can safely be sent in subsequent requests proper.
* Tabs (byte octet 9) is explicitly mentioned as a problematic octet to use but even though I specifically highlighted the team how browsers and other cookie users already fail to interoperate when this is used in cookie names, my concerns were shot down and were not particularly addressed. I don’t understand why. Maybe next time!
* Cookie expiration times should now be capped at no more than 400 days into the future. This is brand new in this document version, curl adapted its implementation not long ago (shipped since curl 8.12.0). It took some time and thinking to get the testing of this worked out.

## No more acknowledgements

The new spec dropped most acknowledgements, so all the contributors of 6265 whose work is still the basis for this update are gone (including, but not limited to, my name) and none the new helpers of this new update is mentioned. Personally I don’t mind. I don’t need my name in another RFC. I’m just not sure I approve of the approach as a matter of courtesy and giving credit. I have been involved in the process all the way (since the [http-state working group was created in early 2009](https://daniel.haxx.se/blog/2009/01/09/ietf-http-state-group-created/)) and I know a lot of people have contributed and helped out over the years. This is not only the work of a few single authors.

I personally submitted eleven separate issues in the 6265bis process. Most of them ended up as clarifications or edits of the draft.

## Next

There is already a new cookie spec document being worked on that is planned and meant to supersede this new one. Clearly there is more work to do. Presumably for several more years into the future at least.

[cookies](https://daniel.haxx.se/blog/tag/cookies/)[cURL and libcurl](https://daniel.haxx.se/blog/tag/curl-and-libcurl/)[HTTP](https://daniel.haxx.se/blog/tag/http/)[RFC](https://daniel.haxx.se/blog/tag/rfc/)

# Post navigation

[Previous Postare we anacron-attack safe?](https://daniel.haxx.se/blog/2026/12/30/are-we-anacron-attack-safe/)

## One thought on “Cookies refreshed: RFC 10025”

1. ![](https://secure.gravatar.com/avatar/e3728bb535d8309361a2e541df14e3383d9e946cf97417a14e0ae3bbed09daf0?s=34&d=monsterid&r=g) **Willy** says:

   [January 1, 2027 at 09:42](https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/#comment-27633)

   Thanks for the review Daniel, now I know I have to change an strcmp(“hostonly”) to an strcasecmp() 🙂

   BTW you’re not alone to dislike the dual-side approach, I already mentioned that I really dislike it as well. It’s the best way to lead to misinterpretations because one doesn’t need to see how the other side is expected to handle it in the real world. Well, maybe we’re two…

   [Reply](https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/?replytocom=27633#respond)

### Leave a Reply [Cancel reply](/blog/2027/01/01/cookies-refreshed-rfc-10025/#respond)

Your email address will not be published. Required fields are marked \*

Comment \*

Name \*

Email \*

Website

Time limit is exhausted. Please reload CAPTCHA.
nine3315

Δ

This site uses Akismet to reduce spam. [Learn how your comment data is processed.](https://akismet.com/privacy/)

# Recent Posts

* [Cookies refreshed:...