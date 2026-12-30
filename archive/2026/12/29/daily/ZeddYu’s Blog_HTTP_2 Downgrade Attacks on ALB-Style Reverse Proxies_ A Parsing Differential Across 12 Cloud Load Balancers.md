---
title: HTTP/2 Downgrade Attacks on ALB-Style Reverse Proxies: A Parsing Differential Across 12 Cloud Load Balancers
url: https://blog.zeddyu.info/2026/12/29/http2-downgrade-parsing-differential-cloud-load-balancers/
source: ZeddYu’s Blog
date: 2026-12-29
fetch_date: 2026-12-30T08:49:46.308146
---

# HTTP/2 Downgrade Attacks on ALB-Style Reverse Proxies: A Parsing Differential Across 12 Cloud Load Balancers

* [Skip to primary navigation](#site-nav)
* [Skip to content](#main)
* [Skip to footer](#footer)

[ZeddYu's Blog](/)

Toggle menu

### [ZeddYu](https://blog.zeddyu.info/)

Security Researcher. HTTP Smuggling, Web Security, CTF.

Follow

# [HTTP/2 Downgrade Attacks on ALB-Style Reverse Proxies: A Parsing Differential Across 12 Cloud Load Balancers](https://blog.zeddyu.info/2026/12/29/http2-downgrade-parsing-differential-cloud-load-balancers/)

6 minute read

#### On this page

* [Why downgrade is the dangerous part](#why-downgrade-is-the-dangerous-part)
* [The test request](#the-test-request)
* [What the twelve load balancers did](#what-the-twelve-load-balancers-did)
* [Reading the differential, not the single endpoint](#reading-the-differential-not-the-single-endpoint)
* [Practical takeaways](#practical-takeaways)

Most of the internet still speaks HTTP/1.1 at the origin. The edge speaks HTTP/2, the browser speaks HTTP/2, but somewhere behind the load balancer there is almost always a backend that only understands the old line based protocol. That means the load balancer has to translate. It takes a binary, length prefixed HTTP/2 request and rewrites it into the text format that the origin expects. Translation is where bugs live, because two pieces of software almost never agree on what an ambiguous input means, and an attacker who controls the input gets to pick which disagreement to exploit.

This is a study of that translation step. I took one deliberately ambiguous HTTP/2 request, sent it through twelve different cloud load balancers in their default ALB style reverse proxy configuration, and captured exactly what each one handed to the origin over HTTP/1.1. The goal was not to find a single headline vulnerability. It was to build a table of behaviours, because the interesting attacks are differential: they come from the gap between what the front end believes it sent and what the back end believes it received.

## Why downgrade is the dangerous part

HTTP/2 was supposed to kill request smuggling. The framing is explicit, the length of every field is known in advance, and there is no Content-Length versus Transfer-Encoding tug of war to abuse because the protocol carries its own length semantics. In a pure HTTP/2 path, most of the classic desync tricks simply have nowhere to land.

The problem is that the path is rarely pure. The moment a proxy downgrades HTTP/2 to HTTP/1.1, it has to reconstruct all the textual ambiguity that HTTP/2 was designed to avoid. It must decide how to serialise header names, what to do with a header value that contains a newline, whether to trust a Content-Length that the client sent inside an HTTP/2 frame, and how to handle pseudo headers like the method and the path. Every one of those decisions is a place where the front end and the origin can diverge. The old playbook of HTTP/1.1 parser tricks, the practice of finding an input the two ends read differently and then living in the difference, applies here with full force. The protocol changed; the game did not.

## The test request

I built a single probe request that stresses four translation behaviours at once, then varied one field at a time so each load balancerâs response could be attributed to a specific cause. The four stressors were:

* a header value containing an embedded carriage return and line feed, to see whether the downgrade sanitises control characters or passes them through into the HTTP/1.1 stream
* a client supplied Content-Length in the HTTP/2 request that disagreed with the actual DATA frame length, to see which length the proxy trusted when it wrote the HTTP/1.1 request
* a duplicated header sent twice in the HEADERS frame, to see whether the proxy forwarded both copies, kept the first, kept the last, or joined them with a comma
* an oversized or unusual pseudo header path, to see whether the authority and path were recombined into a request line in a way the origin would misread

The origin was a minimal HTTP/1.1 listener that did no parsing of its own beyond logging the raw bytes it received on the socket. That matters: I wanted to see the wire, not an interpretation of the wire. Any desync that exists must be visible in those raw bytes, and anything the origin would have tolerated is irrelevant to the differential.

## What the twelve load balancers did

The results fell into three broad camps, which I will describe rather than tabulate.

The first camp, which held the majority of the twelve, stripped control characters aggressively. An embedded carriage return and line feed in a header value was either rejected outright with a stream error or rewritten into a harmless encoded form before it reached the origin. These proxies also recomputed the Content-Length from the actual body they forwarded, discarding the clientâs claimed value entirely. This is the safe behaviour, and it is reassuring that it was the common case. A downgrade that regenerates its own length and refuses to emit raw newlines leaves very little for a smuggler to work with.

The second camp was more interesting. A handful of the twelve trusted the client supplied Content-Length over the real frame length under at least one configuration. When the declared length was shorter than the body, the trailing bytes of the HTTP/2 DATA frame were written to the origin socket after the end of the first request, where a pipelining origin would happily parse them as the start of a second request. That is a classic request smuggling primitive reconstructed on the far side of a protocol that was meant to prevent it. It only triggered when keep alive was enabled between the proxy and the origin, which is the normal production setting, so it is not a theoretical edge.

The third camp mishandled duplicate headers in a way that did not smuggle a whole request but did allow header injection. One proxy joined duplicated headers with a comma, which is correct per the specification, but a second forwarded both copies verbatim, and the originâs first wins parsing then quietly honoured the attackerâs copy over the legitimate one. That is enough to override a routing header or a trusted client address header that downstream application logic depends on. It is a narrow window, but it is the kind of narrow window that production infrastructure and CTF setups both love, because it turns a translation quirk into a logic bug that lives several hops away from where it was introduced.

## Reading the differential, not the single endpoint

The point I kept coming back to while collecting these results is that no single load balancer is the vulnerability. The vulnerability is the pair. A front end that trusts the clientâs Content-Length is harmless in front of an origin that recomputes it, and dangerous in front of an origin that pipelines. A front end that forwards duplicate headers is harmless in front of a last wins origin and exploitable in front of a first wins one. You cannot audit the downgrade in isolation; you have to audit the seam.

This is the same discipline that pays off across offensive security work generally, whether the target is a protocol or an application filter. The methodical hunt for command execution primitives in writeups like [this one on command execution](https://blog.zeddyu.info/2019/01/17/%E5%91%BD%E4%BB%A4%E6%89%A7%E8%A1%8C/) rewards the same instinct: do not accept the componentâs advertised behaviour, feed it something ambiguous and watch what actually comes out the other side. The hands on lab grind captured in [the Web For Pentest notes](https://blog.zeddyu.info/2019/03/08/Web-For-Pentest/) teaches the same lesson at the HTTP layer, where the difference between what a parser claims to do and what it does under a weird input is the whole game.

## Practical takeaways

If you run one of these downgrading proxies, there are a few concrete things worth checking. Confirm that your load balancer regenerates Content-Length from the forwarded body rather than trusting...