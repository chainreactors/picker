---
title: How I Hack with AI
url: https://www.hahwul.com/posts/2027/security-testing-with-amethyst-and-gori/
source: HAHWUL
date: 2027-01-01
fetch_date: 2027-01-02T08:41:00.375402
---

# How I Hack with AI

[Skip to content](#main-content)

[HAHWUL](https://www.hahwul.com/)

[Posts](/posts/)
[Notes](/notes/)
[Projects](/projects/)
[About](/about/)

⌘K

# How I Hack with AI

2027.01.01

EN

[KO](/ko/posts/2027/security-testing-with-amethyst-and-gori/ "How I Hack with AI")

My Security Testing Workflow with Amethyst and Gori

![A gold ring around a purple amethyst crystal](images/cover.webp)

AI agents have had a huge impact on the programming world. They've changed the way a lot of developers work, and I think my own habits have changed quite a bit too.

It's been much the same with security testing and pentesting. The big change for me came in 2026. I'd used Burp Suite, ZAP, and Caido for most of my time in security. That year I switched to using Gori and Amethyst, two tools I built myself, for most of my work.

In this post, I'm going to share how I've been doing my analysis lately and how my workflow is changing.

## From Old School to New School

In security testing and pentesting, we'd go through the same process over and over. We'd explore, analyze what we found, and put the results together ourselves. We'd usually build tools for the repetitive parts.

Of course, even back then, there were all kinds of methodologies and personal styles. Part of the fun was figuring out what worked for you in your field and developing your own style.

I think things started changing quite a bit for developers in late 2025, and by 2026 I was seeing that across the security field too. Now we hand off most of the exploration and analysis to AI agents, and our role has shifted to checking the results and deciding how to set the whole thing up.

---
config:
flowchart:
nodeSpacing: 16
rankSpacing: 28
padding: 12
subGraphTitleMargin: { top: 6, bottom: 10 }
---
flowchart LR
accTitle: From Old School to New School
accDescr: I used to explore, analyze and report. Now I plan and review, and AI does most of the exploration and analysis.
subgraph before["Old School"]
direction TB
A("Me · Explore") --> B("Me · Analyze") --> C("Me · Report")
end
subgraph now["New School"]
direction TB
D("Me · Plan") --> E("AI · Explore and analyze") --> F("Me · Review")
end
before ~~~ now
classDef person fill:#221f19,stroke:#aa9161,color:#f4dfa9
classDef agent fill:#261d35,stroke:#b191df,color:#e4d2ff
class A,B,C,D,F person
class E agent

Of course, reading just that might make it sound like you can hack and test everything with AI agents, but that's not actually how it works. Personally, I feel like the models make a lot fewer mistakes these days. Still, AI can lose track of what's going on halfway through a complicated authentication flow. It can also misunderstand a service's business logic and mistake normal behavior for a problem.

In the end, other people need to be able to use those results, so we still have to review them and put them in order. Plus, someone who designs this kind of setup well can get much better results even using the same AI.

Anyway, that's how much our role has changed. So to adapt in my own way, I changed my analysis style quite a bit and ended up building tools for it too.

## Gori

Gori is an intercepting proxy with a TUI. When I first designed it, I dreamed of an environment where humans and AI could work side by side on security testing. If I remember right, I released it in mid-2026. I'm really grateful that so many people use it. I think that's how Gori has come this far.

![Gori wallpaper with a gold ring logo floating between the sun and the moon](images/gori-wallpaper.webp)

It has a lot of features, but what I want to share here is how I work with AI through MCP.

### Installing Gori MCP

Gori MCP mode is available through the `gori mcp` subcommand, and you can connect it directly to your AI agent (e.g., Claude Code or Codex) using flags like `--install-x`.

```
gori mcp --install-claude --install-codex
```

Once connected, the AI agent can control Gori through MCP. The tools exposed cover most of Gori's features, and you can enable only the ones you want in the Settings > AI tab.

![Scrolling from MCP Permissions to MCP Features in Gori's AI settings](images/01-gori-mcp.webp)*MCP Permissions → MCP Features*

### Testing with AI

That's it for setup. Now you just send one line to the AI.

> Identify vulnerabilities on TARGET and log the results as Gori issues.

Of course, it doesn't stop at that one line. From there, you chat back and forth to analyze the actual target while keeping your testing history and results in Gori. That way, both you and the AI can look at and analyze the results in the same tool. This is the direction I dreamed of when I designed Gori, and it's my favorite workflow right now.

### Scope and Sandbox

Gori comes with Scope and Sandbox. Scope is just what you're testing, like the domains and addresses. Sandbox restricts requests so they can only go to those targets.

![www.hahwul.com registered in Scope for a Gori demo project, with Scope lens and Sandbox enabled in Settings](images/02-gori-scope-sandbox.webp)*Scope → Settings → Sandbox*

You can configure these in each Project's Settings to prevent unintended actions by the AI. If the AI wants to lift the Sandbox or expand the Scope, it can request permission from the user through Ask in MCP.

![Gori's Agent Asks window asking whether to keep the current Scope](images/03-gori-ask.webp)

### Etc.

There are many other features and ways to use it, but this post isn't just about Gori, so I'll stop here and move on.

## Amethyst

Back when I mainly used Gori, I still did quite a bit of the work myself. Gori alone is plenty fast, but Claude Code and Codex were built for development, so using them for security analysis takes a lot of hands-on work.

I started wondering if, in the long run, doing all that analysis by hand might become more of a hobby. So I built another tool that sits one level above Gori and lets me manage the whole workflow. That's Amethyst, which I recently released in open beta.

Like an ADE, Amethyst lets me manage multiple agent sessions in one place. For example, I can see how the service fits together in the Threat Model and find everything I need to review in Candidates without going back through each conversation.

I'm still deciding whether to open-source it, but it's free to use, so you can download it from the link below.

<https://amethyst.hahwul.com/download/>

![The Amethyst homepage with a purple crystal and a download button](images/amethyst-home.jpg)

### Workspace and Targets

Once you create a Workspace in Amethyst, you can start chatting right away or set up a Target. I usually set up the Target first and put in the details of what I'm analyzing. You can add a path to your source code, a GitHub repository, a URL, and so on. The AI agent refers directly to that information during the session.

![Entering https://www.hahwul.com as the Target in an Amethyst demo Workspace](images/04-amethyst-target.webp)

### Attack Surface and Threat Modeling

From here on, it's very similar to using Gori. There are a few differences, though. First, I run Attack Surface analysis and Threat Modeling through a Preset.

You can chat directly in a Preset session, though by default it follows its built-in instructions. The results show up in the Surface and Threats tabs. Amethyst uses them to draw a threat model I can check as I go.

![Diagram in Amethyst's Threat model tab showing data flows and trust boundaries between services](images/amethyst-threat-model.webp)*Threat model for the Acme shop sample project*

### Chat

Once the Preset analysis is done, I open a regular Chat session for the actual analysis. I ask for source code analysis or dynamic testing as needed. If Gori is enabled in Amethyst's External Tools, it starts testing through Gori.

![Gori connection entry shown under External tools in Amethyst settings](images/05-amethyst-external-tools.webp)

At that point, Gori's Scope and Sandbox settings are wired directly into Amethyst.

You can also open Gori or a b...