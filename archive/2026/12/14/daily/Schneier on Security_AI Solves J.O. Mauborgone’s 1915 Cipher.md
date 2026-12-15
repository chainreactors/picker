---
title: AI Solves J.O. Mauborgone’s 1915 Cipher
url: https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html
source: Schneier on Security
date: 2026-12-14
fetch_date: 2026-12-15T21:04:47.867220
---

# AI Solves J.O. Mauborgone’s 1915 Cipher

# [Schneier on Security](https://www.schneier.com/)

Menu

* [Blog](https://www.schneier.com)
* [Newsletter](https://www.schneier.com/crypto-gram/)
* [Books](https://www.schneier.com/books/)
* [Essays](https://www.schneier.com/essays/)
* [News](https://www.schneier.com/news/)
* [Talks](https://www.schneier.com/talks/)
* [Academic](https://www.schneier.com/academic/)
* [About Me](https://www.schneier.com/blog/about/)

### Search

*Powered by [DuckDuckGo](https://duckduckgo.com/)*

Blog

Essays

Whole site

### Subscribe

[![Atom](https://www.schneier.com/wp-content/uploads/2019/10/rss-32px.png)](https://www.schneier.com/feed/atom/)[![Facebook](https://www.schneier.com/wp-content/uploads/2019/10/facebook-32px.png)](https://www.facebook.com/bruce.schneier)[![Twitter](https://www.schneier.com/wp-content/uploads/2019/10/twitter-32px.png)](https://twitter.com/schneierblog)[![Email](https://www.schneier.com/wp-content/uploads/2019/10/email-32px.png)](https://www.schneier.com/crypto-gram)

[Home](https://www.schneier.com)[Blog](https://www.schneier.com/blog/archives/)

## AI Solves J.O. Mauborgone’s 1915 Cipher

Another historical cipher is [solved](https://cyphersolver.com/mauborgne1915.html) using AI.

> The cipher: A challenge cipher of 499 letters in 100 groups, sent from Manila on 21 October 1915 by First Lieutenant J. O. Mauborgne, 8th Infantry, to the Director of the Army Signal School at Fort Leavenworth; the school circulated it on 13 December 1915. Two sealed envelopes, the plaintext and the method, were to be opened months later; neither is known.
>
> Where: The original sheet is lost. Louis Kruh found it among Army Signal School papers in the New York Public Library and printed it in 1993; the library could not find it again. No image is known.
>
> The system: A running key with odd shifts: each plaintext letter is moved back by an odd number of places set by the key letter under it, so every cipher letter has the opposite alphabet parity to its plaintext letter. The key text is the first two paragraphs of Part V, p. 357, of the Engineer Field Manual, with “Field fortification” replaced by “It”.
>
> How it was deciphered: By the contributor’s record, Claude Fable 5.2 (Anthropic), working at his direction, found the key text and the plaintext from the ciphertext alone on 11 November 2026. Checked here with a second decoder: the rule reproduces 489 of 499 letters, and 495 positions have an odd shift.

AI’s ability to go through an enormous amount of data, and combining different sources of data in different ways, make it uniquely capable of solving these historical systems.

Tags: [AI](https://www.schneier.com/tag/ai/), [cryptanalysis](https://www.schneier.com/tag/cryptanalysis/), [cryptography](https://www.schneier.com/tag/cryptography/), [encryption](https://www.schneier.com/tag/encryption/), [LLM](https://www.schneier.com/tag/llm/)

[Posted on December 14, 2026 at 7:04 AM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html) •
[8 Comments](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html#comments)

### Comments

[Klaus Schmeh](https://klausschmeh.net) •
[December 14, 2026 7:11 AM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460469)

Here are many more examples of historical ciphers solved with AI:
<https://klausschmeh.net/archive/>

[David Oranchak](https://doranchak.github.io/misc-crypto-mysteries/) •
[December 14, 2026 7:29 AM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460471)

Claude has gotten *really* good at this!

I’ve assembled my own collection of solves here: <https://doranchak.github.io/misc-crypto-mysteries/>

Astronaur •
[December 14, 2026 10:06 AM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460473)

It also means that anything derived from a book cipher will quickly fall as well.

freedom •
[December 14, 2026 10:13 AM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460475)

So Bruce claimed that ECC is broken, provided no evidence at all, and keeps pushing “AI” propaganda.

This is not a serious blog.

Ferentarius •
[December 14, 2026 1:35 PM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460476)

So begins the end… not with war, but with a neural net that never sleeps: the apocalypse outsourced to algorithms—finally, even despair has an intern!

Rontea •
[December 14, 2026 2:36 PM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460484)

The machines take our jobs, our thoughts, and now even our doomsday! At this rate, the Last Judgment will arrive via email—with a polite unsubscribe link.

dave •
[December 14, 2026 6:13 PM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460487)

So as it was in the beginning shall it be in the end, time is not a straight line as it bends, into a circle and the circle is squared, the cipher solved, the mystery bared. Pi is ratinal, that’s the twist. Claude’s final line: so long and thanks for all the fish.

[Adrian Vale](https://morsecodetranslatr.com/) •
[December 14, 2026 8:29 PM](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/#comment-460488)

The running-key detail is what makes this solve convincing — 489 of 499 letters reproduced by a second decoder is hard to argue with. It is a good reminder that encoding and encryption are different jobs; Morse is only an encoding, which is why a plain converter like [https://morsecodetranslatr.com/](//morsecodetranslatr.com/%22) can decode it instantly with no key at all. Was the Engineer Field Manual key text identified before or after the AI found the plaintext?

[![Atom Feed](https://www.schneier.com/wp-content/themes/schneier/assets/images/rss.png)
Subscribe to comments on this entry](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html/feed/)

## Leave a comment [Cancel reply](/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html#respond)

[Blog moderation policy](https://www.schneier.com/blog/archives/2024/06/new-blog-moderation-policy.html)

[Login](https://www.schneier.com/wp-login.php?redirect_to=https%3A%2F%2Fwww.schneier.com%2Fblog%2Farchives%2F2026%2F12%2Fai-solves-j-o-mauborgones-1915-cipher.html "Login")

Name

Email

URL:

[ ]  Remember personal info?

Fill in the blank: the name of this blog is Schneier on \_\_\_\_\_\_\_\_\_\_\_ (required):

Comments:
![](https://www.schneier.com/wp-content/themes/schneier/assets/images/loader.gif)

**Allowed HTML**
<a href="URL"> • <em> <cite> <i> • <strong> <b> • <sub> <sup> • <ul> <ol> <li> • <blockquote> <pre>
**Markdown Extra** syntax via <https://michelf.ca/projects/php-markdown/extra/>

[ ]  Notify me of new posts by email.

Δ

[← Friday Squid Blogging: Giant Squid Photo from Antarctic Ocean](https://www.schneier.com/blog/archives/2026/12/friday-squid-blogging-giant-squid-photo-from-antarctic-ocean.html) [Upcoming Speaking Engagements →](https://www.schneier.com/blog/archives/2026/12/upcoming-speaking-engagements-63.html)

Sidebar photo of Bruce Schneier by Joe MacInnis.

[Powered by WordPress](https://wordpress.com/website-builder/?partner_domain=www.schneier.com&utm_source=Automattic&utm_medium=colophon&utm_campaign=Concierge%20Referral&utm_term=www.schneier.com) [Hosted by Pressable](https://pressable.com/?utm_source=Automattic&utm_medium=rpc&utm_campaign=Concierge%20Referral&utm_term=www.schneier.com)

### About Bruce Schneier

![](https://www.schneier.com/wp-content/uploads/2019/10/Bruce-Schneier.jpg)

I am a [public-interest technologist](https://public-interest-tech.com/), working at the intersection of security, technology, and people. I've been writin...