---
title: Hermes Agent Handoff File Cuts Claude Usage After 100 Calls
url: https://www.blackmoreops.com/hermes-agent-handoff-file/
source: blackMORE Ops
date: 2026-12-22
fetch_date: 2026-12-23T08:03:28.616974
---

# Hermes Agent Handoff File Cuts Claude Usage After 100 Calls

[![blackMORE Ops](https://www.blackmoreops.com/wp-content/uploads/2025/06/Logo_tinified_400x300_20121218_073230000_iOS.webp)](https://www.blackmoreops.com/)

* [Home](https://www.blackmoreops.com/)
* [Linux](https://www.blackmoreops.com/category/systems/linux/)
  + [Linux Administration](https://www.blackmoreops.com/category/tutorials/administration/)
  + [Command Line](https://www.blackmoreops.com/category/networking/cli/)
  + [Ubuntu](https://www.blackmoreops.com/category/systems/ubuntu-linux/)
  + [Windows](https://www.blackmoreops.com/category/systems/microsoft-windows/)
* [Security](https://www.blackmoreops.com/category/security/)
  + [Hacking](https://www.blackmoreops.com/category/security/hacking/)
  + [Wi-Fi](https://www.blackmoreops.com/category/networking/wireless-lan-wi-fi/)
  + [DoS Attacks](https://www.blackmoreops.com/category/security/denial-of-service/)
  + [VPN](https://www.blackmoreops.com/category/security/virtual-private-network-vpn/)
* [Kali Linux](https://www.blackmoreops.com/category/systems/kali-linux/)
* [Homelab](https://www.blackmoreops.com/category/unraid/)
  + [Unraid](https://www.blackmoreops.com/category/systems/unraid/)
  + [Virtualization](https://www.blackmoreops.com/category/networking/virtualization/)
  + [WordPress](https://www.blackmoreops.com/category/systems/wordpress/)
  + [Networking](https://www.blackmoreops.com/category/networking/)
* [AI](https://www.blackmoreops.com/category/tutorials/artificial-intelligence/)
* [How-to](https://www.blackmoreops.com/category/tutorials/how-to/)

Search

[![blackMORE Ops](https://www.blackmoreops.com/wp-content/uploads/2025/06/Logo_tinified_400x300_20121218_073230000_iOS.webp)](https://www.blackmoreops.com/)

* [Home](https://www.blackmoreops.com/)
* [Linux](https://www.blackmoreops.com/category/systems/linux/)
  + [Linux Administration](https://www.blackmoreops.com/category/tutorials/administration/)
  + [Command Line](https://www.blackmoreops.com/category/networking/cli/)
  + [Ubuntu](https://www.blackmoreops.com/category/systems/ubuntu-linux/)
  + [Windows](https://www.blackmoreops.com/category/systems/microsoft-windows/)
* [Security](https://www.blackmoreops.com/category/security/)
  + [Hacking](https://www.blackmoreops.com/category/security/hacking/)
  + [Wi-Fi](https://www.blackmoreops.com/category/networking/wireless-lan-wi-fi/)
  + [DoS Attacks](https://www.blackmoreops.com/category/security/denial-of-service/)
  + [VPN](https://www.blackmoreops.com/category/security/virtual-private-network-vpn/)
* [Kali Linux](https://www.blackmoreops.com/category/systems/kali-linux/)
* [Homelab](https://www.blackmoreops.com/category/unraid/)
  + [Unraid](https://www.blackmoreops.com/category/systems/unraid/)
  + [Virtualization](https://www.blackmoreops.com/category/networking/virtualization/)
  + [WordPress](https://www.blackmoreops.com/category/systems/wordpress/)
  + [Networking](https://www.blackmoreops.com/category/networking/)
* [AI](https://www.blackmoreops.com/category/tutorials/artificial-intelligence/)
* [How-to](https://www.blackmoreops.com/category/tutorials/how-to/)

Tuesday, December 22, 2026

Search

[![blackMORE Ops](https://www.blackmoreops.com/wp-content/uploads/2025/06/Logo_tinified_400x300_20121218_073230000_iOS.webp)](https://www.blackmoreops.com/)

Search

[![blackMORE Ops](https://www.blackmoreops.com/wp-content/uploads/2025/06/Logo_tinified_400x300_20121218_073230000_iOS.webp)](https://www.blackmoreops.com/)

Search

* [Linux](https://www.blackmoreops.com/category/systems/linux/)
* [Security](https://www.blackmoreops.com/category/security/)
* [Kali Linux](https://www.blackmoreops.com/category/systems/kali-linux/)
* [Homelab](https://www.blackmoreops.com/category/unraid/)
* [AI](https://www.blackmoreops.com/category/tutorials/artificial-intelligence/)
* [How-to](https://www.blackmoreops.com/category/tutorials/how-to/)

[Home](https://www.blackmoreops.com) > [Artificial Intelligence](https://www.blackmoreops.com/category/tutorials/artificial-intelligence/) > Hermes Agent Handoff File Cuts Claude Usage After 100 Calls

[Artificial Intelligence](https://www.blackmoreops.com/category/tutorials/artificial-intelligence/)

# Hermes Agent Handoff File Cuts Claude Usage After 100 Calls

## Cut Claude Pro Usage With a Hermes Agent Resume Prompt and SOUL.md Rule

1 hour ago

*7*

A handoff file cut the context per Claude Opus call by 71% in our Hermes Agent setup. When a session passes about 100 model calls, the agent writes the task state to a small markdown file and gives a one-line resume prompt. We paste it into a new session and carry on. We measured 27 handoffs between 10 and 22 December 2026. In every one, the new session was cheaper.

[![Hermes Agent handoff file cut context per Claude Opus call by 71 percent, from 188K to 54K tokens](data:image/svg+xml...)](https://www.blackmoreops.com/wp-content/uploads/2026/12/hermes-agent-handoff-file-71-percent-less-context.webp)

Context per Opus call before and after a handoff, averaged over 27 handoffs.

[![Bar chart of context read and weighted quota per Claude Opus call before and after a Hermes Agent handoff](data:image/svg+xml...)](https://www.blackmoreops.com/wp-content/uploads/2026/12/hermes-agent-handoff-file-before-after-v2.webp)

Last 20 calls before each handoff against the first 20 after it.

| Opus calls | Last 20 before handoff | First 20 after | Change |
| --- | --- | --- | --- |
| Context read per call | 188.4K | 53.9K | down 71% |
| Weighted quota per call | 28.6K | 11.8K | down 59% |

Table of Contents

* [Why a handoff file saves usage](#penci-Why_a_handoff_file_saves_usage "Why a handoff file saves usage")
* [The two lines in SOUL.md](#penci-The_two_lines_in_SOULmd "The two lines in SOUL.md")
* [Pitfalls](#penci-Pitfalls "Pitfalls")

## Why a handoff file saves usage

Every agent call resends the whole conversation. In our 39 sessions that ran past 100 calls, context per call grew from 57K over the first 20 calls to about 200K after call 100. A new session goes back to the start of that curve. Compression trims long sessions too, but it summarises loaded skill instructions away. So we keep it as a backstop (threshold 0.35) and use the handoff as the main reset. This follows our earlier post on how we [cut Claude Pro usage per Opus call with Hermes Agent](https://www.blackmoreops.com/claude-pro-usage-hermes-agent/).

## The two lines in SOUL.md

It needs no plugin or script. Hermes Agent loads `~/.hermes/SOUL.md` into every session ([docs](https://hermesagent.com/docs/user-guide/features/context-files)), so add this:

```
cat >> ~/.hermes/SOUL.md <<'EOF'

## Keeping track
- Long task: keep its state in a file or the issue tracker, not only in the conversation, so a new session can resume from it.
- When a session changes topic or passes about 100 model calls, suggest a new session and give the one-line resume prompt.
EOF
```

The snippets, a handoff file template, install steps for Claude Code, Codex, Gemini CLI, Cursor and Aider, and the script we used to measure all of this are in the [hermes-agent-handoff-file repository on GitHub](https://github.com/bitofsecurity/hermes-agent-handoff-file).

The agent then keeps the file itself: what is done, what is open, and the next step. At about 100 calls it says so in the chat and hands over the resume prompt.

[![Impression of the Hermes Agent web UI where the agent saves a handoff file and gives a resume prompt](https://www.blackmoreops.com/wp-content/uploads/2026/12/hermes-agent-web-ui-handoff-resume-prompt.webp)](https://www.blackmoreops.com/wp-content/uploads/2026/12/hermes-agent-web-ui-handoff-resume-prompt.webp)

An impression of the Hermes web UI, not a screenshot: the agent saves the handoff file and hands over the resume prompt.

## Pitfalls

* Close the old session. In 4 of the 27 handoffs the old session kept running, so the work was paid for twice.
* The new session grows again. The rule only works if it fires every time.
* State files contain ...