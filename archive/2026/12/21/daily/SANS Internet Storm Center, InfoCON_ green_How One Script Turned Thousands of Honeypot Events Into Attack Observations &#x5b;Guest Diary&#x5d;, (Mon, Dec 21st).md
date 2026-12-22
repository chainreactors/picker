---
title: How One Script Turned Thousands of Honeypot Events Into Attack Observations &#x5b;Guest Diary&#x5d;, (Mon, Dec 21st)
url: https://isc.sans.edu/diary/rss/33644
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-21
fetch_date: 2026-12-22T08:10:13.914975
---

# How One Script Turned Thousands of Honeypot Events Into Attack Observations &#x5b;Guest Diary&#x5d;, (Mon, Dec 21st)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Xavier Mertens](/handler_list.html#xavier-mertens "Xavier Mertens")

Threat Level: [green](/infocon.html)

* [previous](/diary/33638)
* [next](/diary/33648)

Click HERE to learn more about classes Guy is teaching for SANS

# [How One Script Turned Thousands of Honeypot Events Into Attack Observations [Guest Diary]](/forums/diary/How%2BOne%2BScript%2BTurned%2BThousands%2Bof%2BHoneypot%2BEvents%2BInto%2BAttack%2BObservations%2BGuest%2BDiary/33644/)

**Published**: 2026-12-21. **Last Updated**: 2026-12-21 12:07:47 UTC
**by** [Alain Jesulus, SANS.edu BACS Student](/handler_list.html#alain-jesulus,-sans.edu-bacs-student) (Version: 1)

[0 comment(s)](/diary/How%2BOne%2BScript%2BTurned%2BThousands%2Bof%2BHoneypot%2BEvents%2BInto%2BAttack%2BObservations%2BGuest%2BDiary/33644/#comments)

[This is a Guest Diary by Alain Jesulus (The Tech Dr.), an ISC intern as part of the SANS.edu [BACS](http://https://www.sans.edu/cyber-security-programs/bachelors-degree/) program]

I struggled to find interesting activity in the logs and make sense of thousands of events to identify patterns or indicators of compromise. Eventually, after a message from my handler, I stopped overthinking it and used the tools at my disposal. As such, I designed the [script](https://github.com/AJTheTechDr/dshield-hunt) with help from an AI assistant (Claude) and tested and used it on my DShield sensor for different observations. How can an analyst quickly find the activities worth investigating across a DShield sensor with web, SSH, Telnet, and firewall logs?

**The struggles with reading my honeypot logs**

I learned the hard way that reading honeypot logs by hand is inefficient and mind-numbing, making it hard to identify useful activities worth pursuing. This was especially true when I had 33 daily web log files with up to 2,400 requests on peak days, Cowrie files with more than 50,000 events from a single IP, and firewall logs. Another issue I had to resolve was the time zone difference between the web logs (local time) and the Cowrie logs (UTC). All of these issues led to the hunt.py script, which made finding interesting activities much more efficient, especially after a few rounds of refinements and improvements.

Figure 1: Two raw Cowrie events from my sensor show how much detail a single Telnet connection carries before any processing, and the Cowrie file I used held thousands of events like these.

![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic1.png)

hunt.py and how it changed my whole internship experience
I made the design choices for the script based on the issues I was having. So, I ended up with short report files that fit on one screen, everything converted to UTC for consistency and clarity, full request bodies, and a backup folder to point to. The script is split into 4 modes based on my needs.

What each mode produces:

![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic7.png)

**The four-step workflow, from overview to details**

Step 1: top 150. I used the script to find 75 IPs with over 150 hits across about 32 days of web logs and 9 days of Cowrie logs, and I chose observations to focus on by category: most overall, most web, most days.
Step 1, top 150:
![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic2.png)

Step 2: It found 184 identical React2Shell POSTs over 22 days, and the full body revealed a reverse shell back to the same IP, 91.92.40.12, on TCP 12323.
Step 2.1, the summary for 91.92.40.12:
![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic3.png)

Step 2.2, the full body that shows the reverse shell:
![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic4.png)

Step 3: r2ss. The script found four actors with escalating intent, from a marker probe to JavaScript math to an OS command to a reverse shell.

Step 3, r2s:
![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic5.png)

Step 4: cowrie 160.119.66.206. It found 10,096 Telnet connections using Mirai's default passwords list and shell-escape pairs and showed that the "successful" logins came from AuthRandom in cowrie.cfg.

Step 4, cowrie 160.119.66.206:
![](https://isc.sans.edu/diaryimages/images/Alain_Jesulus_pic6.png)

**The mistakes that had to be made**

A truncated body hid the reverse shell, and I briefly called it a scan as a result, without the full picture. The web logs were in local time, while Cowrie used UTC, which made it difficult to match activities, see how they connected, and find IoCs.

AuthRandom made 159 logins look like cracked passwords, but it was interesting to see that, out of 30k attempts, about 20,000 of those "failures" were actually shell-escape commands.

**Defenders and Analysts: how can you make the best use of this tool?**

For analysts: back up the logs first, run top, then drill down with ip, r2s, and cowrie, and add your own signature pattern for new CVEs.

For defenders, drawn from my findings: patch React and Next.js and filter outbound traffic; disable Telnet and change default passwords; keep router admin pages and SSH off the WAN. In your specific environment, focus on the remediations that apply based on the analysts' results.

**Why this matters, and who benefits**

New DShield operators/students can quickly review their own sensor logs without getting overwhelmed or wasting time searching for interesting activity.
Defenders can get real-world examples of how quickly CVEs, such as React2Shell, get sprayed, and how old botnet credentials, such as Mirai's, still circulate

**Conclusion**

In conclusion, this experience taught me the beauty of logs and how simple it can be to find activities worth pursuing with the right tools. I certainly could have gone through the process of installing an open-source SIEM and using an open-source AI model to help review and manage the traffic. I could have stayed on that route and built an agentic SOC, but building a custom tool that continued to evolve as issues or opportunities arose was a better learning experience. Doing it myself after manually reviewing and trying to read the logs was a great experience overall. Next time, I would love to add a few more things to the script, such as automatic IP reputation lookups to minimize research and review time; I might even consider implementing APIs to access an AI model.

**References**

* React2Shell
* NVD, CVE-2025-55182: https://nvd.nist.gov/vuln/detail/CVE-2025-55182
* React Team, "Critical Security Vulnerability in React Server Components": https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components
* CISA KEV entry: https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field\_cve=CVE-2025-55182
* Assetnote react2shell-scanner, the source of the 41\*271 check: https://github.com/assetnote/react2shell-scanner
* The Telnet and router activity
* SANS ISC, "The Passwords You Should Never Use" (Mirai credentials): https://isc.sans.edu/diary.html?date=2016-12-07
* SecurityWeek, Mirai and root/xc3511: https://www.securityweek.com/over-500000-iot-devices-vulnerable-mirai-botnet
* Okayama University, IoT Telnet command analysis (enable → system → shell → sh): https://ousar.lib.okayama-u.ac.jp/files/public/6/62292/20240105102426727183/fulltext20210802-2.pdf
* NVD, CVE-2018-14714 (ASUS appGet.cgi hook injection): https://nvd.nist.gov/vuln/detail/CVE-2018-14714

**MITRE ATT&CK**

* T1190, Exploit Public-Facing Application: https://attack.mitre.org/techniques/T1190/
* T1059.007, JavaScript: https://attack.mitre.org/techniques/T1059/007/
* T1095, Non-Application Layer Protocol: https://attack.mitre.org/techniques/T1095/
* T1110.001, Password Guessing: https://attack.mitre.org/techniques/T1110/001/
* T1078.001, Default Accounts: https://attack.mitre.org/techniques/T1078/001/

[1] https://github.com/AJTheTechDr/dshield-hunt
[2] https://www.sans.edu/cyber-security-programs/bachelors-degree/

--------...