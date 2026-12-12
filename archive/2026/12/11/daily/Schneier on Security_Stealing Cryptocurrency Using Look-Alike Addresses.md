---
title: Stealing Cryptocurrency Using Look-Alike Addresses
url: https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html
source: Schneier on Security
date: 2026-12-11
fetch_date: 2026-12-12T16:13:59.150439
---

# Stealing Cryptocurrency Using Look-Alike Addresses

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

## Stealing Cryptocurrency Using Look-Alike Addresses

One of the worst aspects of cryptocurrency is the inability to undo transaction mistakes. This means that if a scammer convinces you to transfer money to them, you have no recourse. You’ve lost the money.

This scam is new to me. Imagine that your cryptocurrency wallet has a list of recent accounts you’ve given money to. If I can slip an account that looks almost identical to an account you’re used to paying, then you might accidentally pay that account instead of the account you intend to pay.

The way this works in practice is that scammers find accounts that repeatedly send payments to particular wallets—this is cryptocurrency, remember, so there is no transaction privacy, only anonymity—and send worthless transactions to potential victims from look-alike accounts, hoping that the victim will make the mistake.

This scam exploits the fact that addresses are long and unreadable, so people copy them from their own transaction history. The attacker generates an address whose first and last few characters match an address the victim paid before, then sends the victim a worthless transfer from it so the fake appears in their history.

This is happening. [Here’s a report](https://freezecheck.org/research/poisoning-losses-en.html).

> Key findings:
>
> * At least 89.0 million USDT in under three years. 3,894 payments of 10 USDT or more from 3,833 wallets went to 3,817 look-alike addresses. The counting rules are strict, so this is a lower bound: in a multi-victim TRON case reported publicly in August 2026, 10.2M in stablecoins reached the collection wallet, and the payments that pass these rules account for 1.8M of it.* Fewer victims, the same money. 2024: 2,155 payments, 33.9M USDT. 2025: 1,247 payments, 27.6M. 2026 through November 10: 449 payments, 26.9M. About five times fewer payments than in 2024 and almost the same sum.* A few large payments carry the total. The median loss is 3,200 USDT. 165 payments of 100,000 USDT or more make up 55.2M (62%); 9 payments of 1M or more make up 21.0M (24%).* The largest: 4,500,000 USDT on March 22, 2024, less than a minute after a lure arrived. The same wallet had sent 5M USDT to the real address two minutes earlier.* Three characters at the start, five at the end. In almost all cases the fake matches the real address in the first 3­4 characters after T and the last 5­7. The most common match, 3 and 5, accounts for 2,077 payments.* Half the mistakes come within a day. Median time from the last lure to the mistaken payment is about 25 hours; 20% happen within an hour, 49% within a day.* Many notice right away. In 1,552 cases (23.4M USDT) the victim then sent the same amount to the real address.* Tether froze none of the 3,817 look-alike addresses that received the money,

Yet another reason to stay far, far away from cryptocurrencies.

Tags: [cryptocurrency](https://www.schneier.com/tag/cryptocurrency/), [scams](https://www.schneier.com/tag/scams/), [theft](https://www.schneier.com/tag/theft/)

[Posted on December 11, 2026 at 7:04 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html) •
[25 Comments](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html#comments)

### Comments

Billy Jack •
[December 11, 2026 7:31 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html/#comment-460396)

The fact that you can’t unravel a transaction is one of the most concerning thing about cryptocurrencies.

I have a relative who is very pro-cryptocurrency and he believes that if you get scammed out of money, you have no right to expect to get it back. As far as he is concerned, all scams should be legal — that if you are stupid enough to be scammed, then the issue is with your own stupidity, not the scammers tactics.

I was truly shocked when he told me that one evening.

Consistency •
[December 11, 2026 7:53 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html/#comment-460397)

Seems like cryptocurrencies are tailor-made for nefarious uses.
I wonder if Satoshi Nakamoto did not realize that.

John •
[December 11, 2026 7:57 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html/#comment-460398)

Reversing a faulty transaction. Proper identification of the recipient.

The public is learning lots about banking, details which were dealt with by professionals decades and more ago.

Clive Robinson •
[December 11, 2026 8:04 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html/#comment-460399)

@ Billy Jack, ALL,

With regards,

> “As far as he is concerned, all scams should be legal — that if you are stupid enough to be scammed, then the issue is with your own stupidity, not the scammers tactics.”

He is in the eyes of many and the Bible correct in his viewpoint.

It’s known as,

“The law of the jungle”

And one of the reasons behind the saying of,

“Keep the faith Brother”

But being a humanist in outlook my view is that,

“You can not be smart at everything, thus by logic, in somethings there will be people smarter than you. Who may or may not have your best interests at heart. And in fact act in ways you and others find abhorrent or reprehensible and cause you harm.”

Such people are often asocial and self entitled, with the belief that,

“What is theres is theres and what is yours is theres by right of entitlement.”

In effect they see you as having stolen what is by rights theres and they are fully entitled to take it from you.

Depending on who you ask and about where 5-20% of the population apparently think this way…

John E •
[December 11, 2026 8:16 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html/#comment-460401)

The fact that you can’t cancel a transaction is a good thing, and a bad thing. It is a trade-off.

One of the main values of certain cryptocurrencies with sufficient desentralization is the property that centralized censorship can not be done outright. A transaction cancellation feature may allow just that. Also the feature that a transaction is considered final once it is confirmed in the network is good for settlement efficiency and prevents many other sorts of scams. The traditional finance system is not exactly scam free either, despite centralized control and widespread censorship.

With Bitcoin, one option is to use RBF (Replace-By-Fee) to “cancel” the transaction to the lookalike address and rather send to the correct address, using a higher fee in order for the miners to pick it up sooner. This must be done before the first transaction is confirmed, typically around 10 minutes after it was sent, depending on traffic and fees.

So it i...