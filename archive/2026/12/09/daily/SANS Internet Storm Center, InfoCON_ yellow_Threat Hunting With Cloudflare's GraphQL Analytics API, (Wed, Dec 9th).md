---
title: Threat Hunting With Cloudflare's GraphQL Analytics API, (Wed, Dec 9th)
url: https://isc.sans.edu/diary/rss/33594
source: SANS Internet Storm Center, InfoCON: yellow
date: 2026-12-09
fetch_date: 2026-12-10T16:07:37.214971
---

# Threat Hunting With Cloudflare's GraphQL Analytics API, (Wed, Dec 9th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Guy Bruneau](/handler_list.html#guy-bruneau "Guy Bruneau")

Threat Level: [yellow](/infocon.html)

* [previous](/diary/33592)

Click HERE to learn more about classes Manuel Humberto is teaching for SANS

# [Threat Hunting With Cloudflare's GraphQL Analytics API](/forums/diary/Threat%2BHunting%2BWith%2BCloudflares%2BGraphQL%2BAnalytics%2BAPI/33594/)

**Published**: 2026-12-09. **Last Updated**: 2026-12-09 18:12:08 UTC
**by** [Manuel Humberto Santander Pelaez](/handler_list.html#manuel-humberto-santander-pelaez) (Version: 1)

[0 comment(s)](/diary/Threat%2BHunting%2BWith%2BCloudflares%2BGraphQL%2BAnalytics%2BAPI/33594/#comments)

How can you know if you are being targeted with attacks like NemesIIS if you have a CloudFlare Web Application Firewall (WAF)?
Everything in this diary assumes one thing about your setup. Your site sits behind a WAF, and the origin server only accepts requests that come through it. By origin, I mean the server that actually hosts the site. Anything that tries to reach the origin on its own IP address, on another port or by any other route around the WAF gets no answer.
If that is not the case yet, the GraphQL datasets will be missing whatever an attacker chooses to send directly. The techniques below lose most of their value in that situation, so it is worth closing that gap first. The What to Do section near the end explains how to close it and how to check it from the outside.

# Why use the GraphQL API

When performing investigations, many teams go straight to the Security Events and Security Analytics dashboards. For hunting, I find those dashboards limited because Security Events exports are capped at 500 events or unavailable depending on the plan, and there is no way to join what you see there with the logs from your own servers. The GraphQL Analytics API gets around both problems by giving you programmatic access to the same data and to many other datasets through a single endpoint.
During a client engagement, I had to work out which of those datasets are really useful for security work. This diary shares what I ended up with and three things worth knowing before you start. It also covers the requests that go straight to your origin. No query can show you those, so for that part I brought data.

# How the API is organized

Every query is sent as a POST request to https://api.cloudflare.com/client/v4/graphql and is authenticated with an API token. Cloudflare's setup guide gives that token the Account Analytics permission with Read access. All queries share the same shape. The root node is named viewer. Below it are zones and accounts. A zone is what Cloudflare calls a domain added to an account. Web security data lives mainly under zones, and Zero Trust data lives under accounts. A zone query can cover up to ten zones at once while an account query is limited to one account. On top of that, the default rate limit is 300 queries every five minutes.
Cloudflare's documentation calls each dataset a node, and I use both words here. The name of a dataset tells you what comes back. A name ending in Adaptive returns raw records with one object per record. A name ending in AdaptiveGroups returns aggregates you can group and count. Names such as httpRequests1hGroups return fixed rollups by minute, hour or day. Filters follow a convention as well and are written as suffixes on field names such as \_gt, \_geq, \_neq, \_in and \_like. Conditions inside one filter object are combined with AND, while OR has to be written out explicitly.

# The datasets that matter for security

The table below lists the datasets I use most in an investigation. The Scope column shows where I query each one. One of them has a second option because Cloudflare also offers firewallEventsAdaptiveGroups at account level to Enterprise accounts.

| **Dataset** | **Scope** | **What it holds** |
| --- | --- | --- |
| firewallEventsAdaptive | Zone | One record per security event with action, source, client IP, ASN, country, path, query string, user agent and Ray ID in the field rayName. Powers Security Events. |
| firewallEventsAdaptiveGroups | Zone | The same events aggregated by any of those dimensions. Not available on Free zones. |
| httpRequestsAdaptive | Zone | Individual requests regardless of whether a security product touched them. One of the two datasets behind Security Analytics. |
| httpRequestsAdaptiveGroups | Zone | All requests aggregated by the dimensions you choose. Available on every plan. |
| httpRequests1mGroups, httpRequests1hGroups, httpRequests1dGroups | Zone | Fixed rollups by minute, hour and day. Useful for baselines and volume comparisons. |
| dnsAnalyticsAdaptiveGroups | Zone or account | DNS queries Cloudflare answered for your zones. It can be queried for one zone or across the whole account. |
| accessLoginRequestsAdaptiveGroups | Account | Logins through Cloudflare Access. |
| gatewayL7RequestsAdaptiveGroups | Account | HTTP requests inspected by Gateway. |
| gatewayResolverQueriesAdaptiveGroups | Account | DNS queries that went through the Gateway resolver. |

# Three things to know before you query

The first is that firewallEventsAdaptive only holds security events. Cloudflare describes them as requests its security products acted on or flagged, and one request can produce several events when it triggers several features. In one engagement, the first extraction from this dataset returned only blocked requests, and the first question afterward was where the allowed requests had gone. The answer is that the full population of requests lives in httpRequestsAdaptive and httpRequestsAdaptiveGroups. Security Analytics runs on those two and is included on every plan. It keeps 31 days of data on Free, Pro and Business and 90 days on Enterprise. The settings node will tell you whether your token can query the raw httpRequestsAdaptive node directly.
The second is that the adaptive datasets are sampled with what Cloudflare calls Adaptive Bit Rate sampling. Small result sets come back whole, while larger ones are sampled and their totals are extrapolated. That is why the same query run twice can return slightly different counts. Cloudflare recommends the Groups nodes over the raw adaptive datasets for more consistent results, and a Groups query can ask for confidence(level: 0.95) to get an estimate with lower and upper bounds and the sample size behind it. In practice, I use raw records as proof that something happened and the Groups nodes whenever I need a number.
The third is that your limits depend on your zone and the API will tell you what they are. Every node caps how far back you can read, how wide a time range one query can cover, how many records come back and how many fields you can ask for. I ask the settings node before anything else, and the first example in the next section shows how.

# Running the queries with curl

You can try all of this with nothing more than curl. The examples below read everything they need from five environment variables so that neither the token nor the zone ID ends up inside a script. The last two set the time window to today from midnight UTC until now. The output goes through jq only to make it readable.

```

export CF_API_TOKEN="your-analytics-token"
export CF_ZONE_TAG="your-zone-id"
export CF_HOST="www.example.com"
export CF_START=$(date -u +%Y-%m-%dT00:00:00Z)
export CF_END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
```

Each request is one JSON document with the query as a string and the values in a separate variables object. The query has to travel as a single line, and that is the job of the tr command. The first example asks the settings node what the zone is allowed to read.

```

echo '{ "query":
  "query Limits($zoneTag: string) {
    viewer { zones(filter: { zoneTag: $zoneTag }) {
      settings { firewallEventsAdaptive {
        enabled maxDuration maxPageSize maxNumberOfFields notOlderThan
      } ...