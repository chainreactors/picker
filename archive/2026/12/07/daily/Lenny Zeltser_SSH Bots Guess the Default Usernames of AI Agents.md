---
title: SSH Bots Guess the Default Usernames of AI Agents
url: https://zeltser.com/ssh-bots-ai-agent-accounts
source: Lenny Zeltser
date: 2026-12-07
fetch_date: 2026-12-08T12:31:09.319360
---

# SSH Bots Guess the Default Usernames of AI Agents

[Skip to main content](#main-content)

[Lenny Zeltser](/)Security builder & leader

 [Projects](/projects) [Writing](/writing) [About](/about)

×

# SSH Bots Guess the Default Usernames of AI Agents

A Linux account created for an AI agent may be on the lists that SSH bots use to guess passwords. If the account also has sudo access, as setup guides advise, an intruder who guesses its password can take over the server.

![A gouache painting of five front doors in a row along an orange wall, each with a doormat on the pavement and a brass key showing from under it. At the light blue door on the right, a hand lifts the corner of the mat to show another key.](/assets/ssh-bots-ai-agent-accounts.B7hELOMK_1WNXbA.webp)

People who’ve set up an AI agent on a Linux server in 2026 may have created a local account for it using the account name from a setup guide. Bots that guess SSH passwords on port 22 have been trying two of those usernames, `claude` and `openclaw`, far more often than before.

## Both names are on ISC’s top 100 list.

The SANS Internet Storm Center (ISC) publishes the [top 100 usernames](https://isc.sans.edu/ssh_usernames.html?p=year) that DShield sensors, its network of honeypots, recorded in SSH and Telnet login attempts in 2026. As of December 2, 2026, `claude` was 20th on that list, and `openclaw` was 84th. Here are selected ranks:

| Rank | Username | Attempts in 2026 |
| --- | --- | --- |
| 1 | `root` | 147.6 million |
| 2 | `admin` | 36.4 million |
| 8 | `postgres` | 3.4 million |
| 18 | `mysql` | 1.7 million |
| **20** | **`claude`** | **1.4 million** |
| 24 | `pi` | 1.3 million |
| **84** | **`openclaw`** | **445,000** |

DShield had little to record for either username before 2026. Perhaps because Claude is a first name that existed before Anthropic used it for its AI assistant, DShield sensors saw roughly 36,000 login attempts for it from March 2015 through the end of 2025. The sensors first saw `openclaw` on February 21, 2026, 23 days after Peter Steinberger [renamed his project](https://openclaw.ai/blog/introducing-openclaw) to OpenClaw.

## Login attempts for “claude” rose sharply on January 3.

DShield sensors recorded just about 100 login attempts for the username `claude` on January 2, 2026, then saw a spike to about 32,000 the next day. Bots from over 2,000 IPs tried the username on January 3, nearly 50 times as many as the day before. The reason for the sudden jump is unclear. The numbers decreased after five days, but remained high (at 70,000 to 120,000 per month) from March through November. Thanks to [Johannes Ullrich](https://www.linkedin.com/in/johannesullrich/) for the DShield counts of the IPs behind these attempts.

![Login attempts for “claude” rose sharply in January 2026 and stayed high, in a chart of monthly attempts for “claude” and “openclaw” recorded by DShield sensors.](/assets/dshield-claude-openclaw-monthly.CeqOjYcI_Z202EkV.webp)

## The bots used the same list of usernames.

My SSH honeypot observed repeated login attempts that included `claude` and `openclaw` every day from November 6 to December 2. Bots from at least 44 IPs used the same list of usernames and passwords. I pieced together this list from those login attempts and posted the [421 usernames](https://share.zeltser.com/45f5z7ysmtshy7kkcjnx); the CSV file includes the number of passwords the bots used for each username.

The bots tried 11 passwords for `claude`, including `claude`, `claude123`, `password`, and `123456`. They tried six for `openclaw`, including `openclaw`, `1`, and `123456`. About three quarters of the 421 usernames were paired with a single password. Only seven, including `root`, `ubuntu`, and `admin`, were paired with more passwords than `claude`, while `openclaw` was paired with as many as `mysql`, `oracle`, and `git`.

![Only seven usernames had more passwords than “claude” on the bots’ list, in a chart of the passwords tried for each username.](/assets/ssh-guess-list-passwords-per-username.QcrQYooB_vyiqY.webp)

## The agent’s account gets sudo in the setup guides.

Guides for setting up AI agents on Linux often advise setting up dedicated user accounts for the agents, suggesting the agent’s name as the username. They also give the account sudo access, which allows it to run privileged commands on the system.

All five guides I reviewed ([1](https://www.ssdnodes.com/blog/how-to-install-openclaw-on-a-vps/), [2](https://cybernews.com/vps/how-to-deploy-openclaw-on-a-vps/), [3](https://blog.radwebhosting.com/deploy-claude-code-on-ubuntu-vps/), [4](https://www.neoserv.com/blog/claude-code-vps), [5](https://www.virtua.cloud/learn/en/tutorials/run-claude-code-vps)) included the following commands, with `openclaw` or `claude` as the username:

```
adduser openclaw
usermod -aG sudo openclaw
```

Unfortunately, only two of the five guides included steps for disabling SSH password logins. The bots that logged into my SSH honeypot often tried to use sudo for the user account that they logged in with. If the account also has sudo access, a bot that manages to SSH into the AI agent’s system can reuse the guessed password with sudo to run commands as root.

## Check your servers for these accounts.

Look for local accounts named after the AI agents that you run on Linux servers. Besides `claude` and `openclaw`, the bots’ list of 421 usernames has other names tied to AI tools: `clawdbot`, `claw`, `cursor`, `codex`, `hermes`, `aiuser`, `agent`, `ai`, `bot`, and `nvidia`.

For the accounts you find, disable password-based authentication with `PasswordAuthentication no` in the SSH server’s configuration, if practical, or set up a long, complex password. If the agent only works locally, remove SSH access from its account altogether by adding it to `DenyUsers`. While you’re at it, check whether you can remove sudo privileges from the AI agents’ accounts. And check your SSH logs for anomalous logins, starting with “Accepted password” entries for these accounts.

To catch an intruder who gets as far as the agent’s configuration, consider planting a [decoy MCP server](/decoy-mcp-server-honeypot) entry there.

Receive my blog posts by email.

Email address   Subscribe

### Related Articles

[![](/assets/delegating-security-work-to-ai-agents-tips-preview.Di4qr-wM_Z18TPrJ.webp) Tips for Leaders on Delegating Security Work to AI Agents](/delegating-security-to-ai-agents-tips)  [![](/assets/cyber-deception-again.BZxDjY6J_qcjjQ.webp) Is Cyber Deception a Must-Have This Time?](/cyber-deception-again)

### About the Author

Lenny Zeltser is a cybersecurity executive with deep technical roots, product management experience, and a business mindset. He has built security products and programs from early stage to enterprise scale. He is also a Faculty Fellow at SANS Institute and the creator of REMnux, a popular Linux toolkit for malware analysis. Lenny shares his perspectives on security leadership and technology at [zeltser.com](/).

Get posts by email   Email address   Subscribe

  Copy link

More on

[Artificial Intelligence](/topic/artificial-intelligence)[Authentication](/topic/authentication)

A version of this article was [originally published as a SANS Internet Storm Center diary](https://isc.sans.edu/diary/33570).

4 min to read

December 7, 2026

   [Projects](/projects) [Writing](/writing) [About](/about) [Newsletter](/newsletter) [RSS](/rss.xml)

© 2026 [Lenny Zeltser](/)