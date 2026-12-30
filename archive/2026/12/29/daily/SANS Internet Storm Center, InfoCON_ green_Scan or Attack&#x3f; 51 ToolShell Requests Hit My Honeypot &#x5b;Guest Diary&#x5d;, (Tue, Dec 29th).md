---
title: Scan or Attack&#x3f; 51 ToolShell Requests Hit My Honeypot &#x5b;Guest Diary&#x5d;, (Tue, Dec 29th)
url: https://isc.sans.edu/diary/rss/33658
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-29
fetch_date: 2026-12-30T08:52:13.340037
---

# Scan or Attack&#x3f; 51 ToolShell Requests Hit My Honeypot &#x5b;Guest Diary&#x5d;, (Tue, Dec 29th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Richard Porter](/handler_list.html#richard-porter "Richard Porter")

Threat Level: [green](/infocon.html)

* [previous](/diary/33656)

Click HERE to learn more about classes Guy is teaching for SANS

# [Scan or Attack? 51 ToolShell Requests Hit My Honeypot [Guest Diary]](/forums/diary/Scan%2Bor%2BAttack%2B51%2BToolShell%2BRequests%2BHit%2BMy%2BHoneypot%2BGuest%2BDiary/33658/)

**Published**: 2026-12-29. **Last Updated**: 2026-12-29 11:22:43 UTC
**by** [Trevor Baumann, SANS.edu BACS Student](/handler_list.html#trevor-baumann,-sans.edu-bacs-student) (Version: 1)

[0 comment(s)](/diary/Scan%2Bor%2BAttack%2B51%2BToolShell%2BRequests%2BHit%2BMy%2BHoneypot%2BGuest%2BDiary/33658/#comments)

[This is a Guest Diary by Trevor Baumann, an ISC intern as part of the SANS.edu [BACS](https://www.sans.edu/cyber-security-programs/bachelors-degree/) program]

**Introduction**

ToolShell made headlines in July 2025, when attackers chained an authentication bypass with a code execution bug to take over on-premises SharePoint servers. Three of its four CVEs are in CISA's Known Exploited Vulnerabilities (KEV) catalog with known ransomware use [[2](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)][[3](https://www.cisa.gov/news-events/alerts/2025/07/20/cisa-adds-one-known-exploited-vulnerability-cve-2025-53770-toolshell-catalog)].

Sixteen months later it's still showing up. My DShield web honeypot received SharePoint requests on 32 out of 32 days between 4 November and 5 December 2026, 519 in total, and 51 of them were the exploit itself.

So who is still sending it? Is it attackers exploiting SharePoint or scanners checking for it, and can you tell the difference from one request? I decoded one payload of every size that reached my sensor, and none of them was trying to take over a server.

**What ToolShell is?**

ToolShell only affects on-premises SharePoint Server. SharePoint Online isn't impacted [[4](https://www.microsoft.com/en-us/msrc/blog/2025/07/customer-guidance-for-sharepoint-vulnerability-cve-2025-53770)].

The exploit is a single POST to /\_layouts/15/ToolPane.aspx. Setting the Referer header to /\_layouts/SignOut.aspx is the authentication bypass. The body's MSOTlPn\_DWP field then passes a PerformancePoint ExcelDataSet control, and its CompressedDataTable attribute holds a base64, gzip-compressed serialized object. SharePoint deserializes that object, and that's where the code runs [[5](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/)][[6](https://rapid7.com/blog/post/etr-zero-day-exploitation-of-microsoft-sharepoint-servers-cve-2025-53770)].

It covers four CVEs, the original pair and the two that bypassed Microsoft's first patches.

![](https://isc.sans.edu/diaryimages/images/Trevor_Baumann_pic1.png)

Table 1. The four ToolShell CVEs. Scores are Microsoft's, from each CVE's NVD page (53770's is [[7](https://nvd.nist.gov/vuln/detail/CVE-2025-53770)]). KEV status from catalog version 2026.12.04 [2].

The same request shape works against both pairs, so I call it the ToolShell chain and don't pin a request to one CVE unless the payload says which.

In the 2025 attacks the POST uploaded a script named spinstall0.aspx. Microsoft says it retrieves the server's ASP.NET machine key data and returns it through a GET request [[5](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/)].

**What hit my honeypot?**
![](https://isc.sans.edu/diaryimages/images/Trevor_Baumann_pic2.png)

Figure 1. Top, requests to SharePoint's /\_layouts/ paths per day (519 total). Bottom, the 51 ToolShell exploit POSTs by sender.

There were two kinds of request that matter here.
• 361 GETs for spinstall0.aspx. These don't exploit anything. They look for servers that someone else already backdoored
• 51 POSTs to ToolPane.aspx. This is the exploit. One was an empty probe and 50 carried a payload

The rest were other SharePoint paths like start.aspx. The 51 POSTs came from four senders.
![](https://isc.sans.edu/diaryimages/images/Trevor_Baumann_pic3.png)

Table 2. Who sent the 51 exploit POSTs.

ONYPHE is an internet-wide scanning and search service [[8](https://www.onyphe.io/about.html)]. All 42 of its POSTs were 1,086 bytes, and the bursts landed 2 days apart, then 5 days apart, then 2 again, switching /24 every time. That reads as a scheduled job. Three sources name those networks as ONYPHE's (the ISC threat feed tag, Netify and GreyNoise) [[9](https://isc.sans.edu/api/ip/195.184.76.41?json)][[10](https://www.netify.ai/resources/applications/onyphe)][[11](https://viz.greynoise.io/ip/195.184.76.41)].

The most interesting sender was 220.235.41.138. It sent an empty probe and then the full payload one second later. The body is URL-decoded and cut.
2026-11-15T13:30:08.352520Z  POST /\_layouts/15/ToolPane.aspx?DisplayMode=Edit&a=/ToolPane.aspx

  Content-Length 25, no Referer
  body  MSOTlPn\_Uri=&MSOTlPn\_DWP=

2026-11-15T13:30:09.398486Z  POST /\_layouts/15/ToolPane.aspx/?DisplayMode=Edit&a=/ToolPane.aspx
  Referer /\_layouts/SignOut.aspx
  Content-Length 7585
  body  MSOTlPn\_Uri=http://<sensor>/\_controltemplates/15/AclEditor.ascx&MSOTlPn\_DWP=
        <%@ Register Tagprefix="gizpnozlcjfutvbn" Namespace="System.Web.UI" ... %>
        <%@ Register Tagprefix="sjqjboucouuj"
            Namespace="Microsoft.PerformancePoint.Scorecards" ... %> ...
Listing 1. The empty probe and the first full payload from 220.235.41.138.

**Opening the payloads**

The 50 payloads came in seven sizes, so I decoded one of each size offline in Python. URL decode, base64, gunzip, then pull the printable strings. Nothing was executed. The gadget names come from ysoserial.net, the public .NET deserialization tool [[12](https://github.com/pwntester/ysoserial.net)].

![](https://isc.sans.edu/diaryimages/images/Trevor_Baumann_pic4.png)

Table 3. The gadget in each payload and what it does, with two of the seven sizes sharing the last row.

A UNC path is a Windows network path like \\server\share. Writing to one makes the server connect out to that host, and that connection is the callback.

None of them drops a web shell or runs anything destructive. The 1,086-byte one only tests whether the request gets parsed. Every other payload proves that code ran and then stops.
• Nuclei is a free vulnerability scanner that runs one template per CVE, and anyone can download it. oast.me is one of the default public Interactsh servers, the out-of-band service nuclei uses to catch callbacks [[13](https://github.com/projectdiscovery/interactsh)]
• The 4,116-byte payload writes a marker file, and my logs also have GETs for that exact file name. It writes the file, then fetches it to see if the write worked
• The header that 220.235.41.138's DLLs set is X-Nuclei, with the value CVE-2025-53770 in one payload and CVE-2025-53771 in another

That header is the strongest evidence in this post. I read the public nuclei ToolShell templates [[14](https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2025/CVE-2025-53770.yaml)]. They send this same POST with the SignOut.aspx Referer, set X-Nuclei to the CVE ID, and report a hit only if that header comes back. The two Register tag prefixes in Listing 1 are fixed strings in those templates, and both are in the body I decoded for each of this sender's three sizes. So it ran the nuclei templates or a copy of them. This is a template match and not a byte-for-byte match, since the template builds the gadget at run time.

The other payloads don't match those templates, and I couldn't attribute their tools.

**One scanner, many CVEs**

ToolShell was a small part of what 220.235.41.138 did. On 15 November it sent 8,388 web requests in 3 hours 37 minutes, which was 87.9% of everything my web honeypot received that day....