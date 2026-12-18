---
title: Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest Diary&#x5d;, (Thu, Dec 17th)
url: https://isc.sans.edu/diary/rss/33596
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-17
fetch_date: 2026-12-18T07:28:46.194862
---

# Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest Diary&#x5d;, (Thu, Dec 17th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Rick Wanner](/handler_list.html#rick-wanner "Rick Wanner")

Threat Level: [green](/infocon.html)

* [previous](/diary/33594)
* [next](/diary/33600)

Click HERE to learn more about classes Guy is teaching for SANS

# [Probing for AI Tooling: MCP Scans and AI-Named SSH Logins [Guest Diary]](/forums/diary/Probing%2Bfor%2BAI%2BTooling%2BMCP%2BScans%2Band%2BAINamed%2BSSH%2BLogins%2BGuest%2BDiary/33596/)

**Published**: 2026-12-17. **Last Updated**: 2026-12-17 11:41:08 UTC
**by** [Mishal Thomas, SANS.edu BACS Student](/handler_list.html#mishal-thomas,-sans.edu-bacs-student) (Version: 1)

[0 comment(s)](/diary/Probing%2Bfor%2BAI%2BTooling%2BMCP%2BScans%2Band%2BAINamed%2BSSH%2BLogins%2BGuest%2BDiary/33596/#comments)

[This is a Guest Diary by Mishal Thomas, an ISC intern as part of the SANS.edu [BACS](https://www.sans.edu/cyber-security-programs/bachelors-degree/) program]

**Introduction**

In July 2026, an ISC diary described scanners looking for Model Context Protocol (MCP) servers on an ordinary web host: about 200 requests from 49 addresses in two weeks [[1](https://isc.sans.edu/diary/33150)] (hereafter referred to as the July diary). MCP is the protocol that lets an AI assistant call tools and read data sources, so an exposed MCP server is a menu of everything an agent can do, offered to whoever asks.

I ran two DShield honeypots [[2](https://isc.sans.edu/tools/honeypot/)], a Raspberry Pi on a residential connection in Qatar and a VM in Azure UAE North. Neither runs an MCP server. Between 21st of August and 11th of November 2026, they logged 2,969 MCP-related requests from 877 source addresses. That is enough data to ask four questions the July diary could not answer from one host: who is doing this, who is left once the scanners that name themselves are set aside, what do they send after the first request, and what do they get back? The same sensors also record SSH logins, where the names of AI tools turn up in a different way.

**The data**

I selected every web honeypot request whose path was an MCP endpoint or config file (/mcp, /mcp/, /api/mcp, /sse, /mcp\_message, mcp.json variants) or whose body was JSON-RPC. The source IP addresses split into two groups. 614 only requested paths: they sent a plain GET for an MCP-related URL and nothing else. I called these path-only. The other 263 sent a JSON-RPC body, an actual MCP message. The specification named the opening exchange initialization, and I called it a handshake in this post. I left out JSON-RPC requests aimed at other services (a MinIO console, a database-listing API and Ethereum node probes), which a search for jsonrpc also catches. The Azure sensor also kept daily packet captures from 11th of October, which I used to see full request and response pairs.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic1.png)
Figure 1: MCP-related requests per week on each sensor, 21 August to 11 November 2026, with the Pi's times converted to UTC. The first and last weeks are partial.

The Azure sensor logged every day except 4th of October, for which I had no web log. From 13th to 28th of September it was quiet: total web traffic was about a third of its usual level, and MCP requests fell to 8 a week.

My two sensors were a small part of a larger picture. The ISC published a URL history built from the reports of all DShield sensors, and for the path /mcp it showed a handful of isolated reports from 2022 onward and the first days with more than ten reports in June 2025. From December 2025 to April 2026 the daily count stayed mostly below about 150. It rose through June and July 2026 and was close to 1,000 a day in early November (Figure 2).
![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic2.png)

**Who is asking**

I checked every address attributed to a named operator with forward-confirmed reverse DNS: the address resolves to a name in the operator's domain, and that name resolves back to the same address. That confirmed 799 of the 877 source IP addresses: all 234 Reposify addresses, all 23 internet-census addresses, 472 of the 499 that sent the Infrawatch user-agent, and 70 of a further 71 that sent a bare Mozilla/5.0 user-agent from Infrawatch's ranges. The other 28 had no matching name. Infrawatch does not publish its ranges, but all 28 falls in networks that a community-maintained scanner list attributes to it [[10](https://github.com/OpenFilters/internet-scanners)], and that list also contains every one of the 542 I could confirm. I count the 28 as likely, not confirmed.

I first labelled Infrawatch by user-agent alone, which left 117 sources unattributed. I checked those 117 against the 32 Infrawatch ranges in that list and against reverse DNS, and that moved 71 of them to Infrawatch: sources with a bare Mozilla/5.0 user-agent that made 88 requests between them. 61 asked for a single endpoint path, 9 for two and 1 for more. In total, Infrawatch accounted for 570 sources and 1,396 requests. The other 46 matched no known scanner, and the next section covers them.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic3.png)

All 23 addresses that sent the client’s name internet-census-mcp-scanner belong to internet-census.org, in a range the ISC marks as used for internet-wide research scans [[5](https://isc.sans.edu/ipinfo/185.180.141.13)].

The protocol version is the revision of the MCP specification a client says it speaks. Revisions are named by date, so 2025-03-26 identifies a version of the protocol and not the day of the request.

Infrawatch spreads its work across addresses. At 23:36:43 UTC on 12th of October, four hosts in 69.5.169.0/24 each asked for one of the four paths within three milliseconds. In a log sorted by source address that looks like four unrelated visitors. Sorted by time it is one probe.

Reposify's scanner was the heaviest handshake sender, and it leaned hard on one sensor: 522 of its 538 handshakes went to the Pi and 16 to Azure. On Azure they stopped after 28th of September; on the Pi they continued up to the end of the window on 11th of November.

**Sources that match no known scanner**

Of the 877 sources, 46 matched no known scanner: 43 made no MCP-related request except for client config files, and 3 asked for MCP endpoints.

The 43 config-file sources behaved like secrets scanners. They sent all 397 of the config-file requests, and no named scanner asked for a config file. All 397 received the default page. The same 43 addresses made 58,091 other web requests, led by appsettings.json, credentials.json, .env and its variants, config.json and terraform.tfvars. In that traffic the MCP config files looked like entries in a secrets wordlist. Three things set these 43 apart from the named scanners. They matched no scanner that publishes who it is. They asked for files that can hold access tokens, while the named scanners probed MCP endpoints and asked for no file. And the rest of their traffic was a search for other files that hold secrets.

The list of config paths they asked for grew during the window. On 23rd of August the requests were for /.cursor/mcp.json and /.mcp.json. On 7th of September five more appeared: /mcp.json, /mcp\_config.json, /.vscode/mcp.json, /.windsurf/mcp.json and /.claude/mcp.json. On 15th of October /.amazonq/mcp.json and /.junie/mcp.json followed, which made nine in all. These are first-seen dates on my sensors only: the Pi's web logs start on 21st of August and the Azure web logs on 29th of August. The ISC URL history, which counts reports from all DShield sensors, showed that six of the nine paths had first been reported in February or March 2026, so my dates for those six mark when they reached my sensors [17]. The other three were new across DShield as well: /.windsurf/mcp.json was first reported on 4th of September, /.amazonq/mcp.json on 13th of September and /.junie/mcp.json on 14th of October, which shows the l...