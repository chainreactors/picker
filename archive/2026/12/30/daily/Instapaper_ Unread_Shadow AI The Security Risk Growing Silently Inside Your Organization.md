---
title: Shadow AI The Security Risk Growing Silently Inside Your Organization
url: https://www.hackerspot.net/p/shadow-ai-the-security-risk-growing
source: Instapaper: Unread
date: 2026-12-30
fetch_date: 2026-12-31T08:50:16.002219
---

# Shadow AI The Security Risk Growing Silently Inside Your Organization

[![Hackerspot](https://substackcdn.com/image/fetch/$s_!o8CQ!,w_40,h_40,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9d62e87e-ddb5-4613-87de-9c210c430032_160x160.png)](/)

# [Hackerspot](/)

SubscribeSign in

[AI Security](https://www.hackerspot.net/s/ai-security/?utm_source=substack&utm_medium=menu)

Translate

# Shadow AI: The Security Risk Growing Silently Inside Your Organization

### Your employees are already using AI tools you haven't approved. Here's what goes wrong, and why a ban usually backfires.

[![Hackerspot Team's avatar](https://substackcdn.com/image/fetch/$s_!qJM1!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2bbf46c3-2ada-4170-bea3-c92e60459589_160x160.jpeg)](https://substack.com/%40hackerspotteam)

[Hackerspot Team](https://substack.com/%40hackerspotteam)

Dec 28, 2026

4

1

Share

In this post, I want to look at shadow AI, why people use it, what goes wrong, and how to find it without banning it.

[![](https://substackcdn.com/image/fetch/$s_!n860!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9acc13b1-61fd-4320-9f6c-a383c751f8e6_1115x724.webp)](https://substackcdn.com/image/fetch/%24s_%21n860%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A//substack-post-media.s3.amazonaws.com/public/images/9acc13b1-61fd-4320-9f6c-a383c751f8e6_1115x724.webp)

Someone in finance pastes a spreadsheet into a chatbot to clean it up. An engineer runs a new open-weights model on a laptop the day it comes out. A product manager installs a browser extension that summarizes meetings. None of it went through procurement or security review. That’s shadow AI: AI tools used for work without the organization’s approval or oversight. It’s the old shadow IT pattern, but these tools also read whatever you paste into them.

It’s common. In Microsoft and LinkedIn’s [2024 Work Trend Index](https://www.microsoft.com/en-us/worklab/work-trend-index/ai-at-work-is-here-now-comes-the-hard-part), a survey of 31,000 knowledge workers in 31 countries, 78% of people using AI at work said they brought their own tools. It’s a vendor survey, so don’t lean on the exact number. But it’s safe to assume the number at your company is not zero.

## Why people go around you

Usually the approved path is slow or worse than the free option, or there isn’t one. If getting a tool approved takes weeks and the deadline is Friday, people use whatever works today. If the approved tool is rate-limited or missing a feature they need, they’ll find one that isn’t.

New model releases make it worse. When a capable open-weights model comes out, engineers can have it running locally within hours. A review process measured in weeks will always be behind.

## What goes wrong

The first problem is data leaving the company. The best-known case is Samsung. In March 2023, less than 20 days after Samsung’s semiconductor division allowed ChatGPT, engineers pasted internal source code into it to fix bugs. Another employee turned a recorded meeting into text and pasted the meeting transcript in to get minutes. [Economist Korea reported it](https://economist.co.kr/article/view/ecn202303300057) on 30 March. In May, Samsung [banned employees from using tools like ChatGPT in their work](https://fortune.com/2023/05/02/samsung-bans-employee-use-chatgpt-data-leak/) while it built its own.

Whether that data trains someone’s model depends on the tool and the plan. OpenAI’s consumer ChatGPT [may train on conversations unless the user opts out](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance). Its business plans and API don’t by default. Either way, the data now sits on a third party’s servers under terms you didn’t negotiate, and you have no record it went there.

Compliance is the second problem. GDPR, HIPAA, and financial rules limit where personal data can go and who can process it. A healthcare company that sends patient data to a cloud service without a [business associate agreement](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html) has a HIPAA problem, whatever the tool’s quality.

Unreviewed models also end up on company hardware. A model file from a public hub can carry malicious code. JFrog [found about 100 such models on Hugging Face](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/) in 2024. Nobody scanned the one on that laptop. [The Pickle Problem](https://www.hackerspot.net/p/the-pickle-problem-loading-an-ai) explains how loading a model file can run code.

And you lose track of what AI produced. If you can’t tell which code, emails, or analyses came from an AI tool, you can’t review them or explain a decision later. A code reviewer who doesn’t know a function came from a chatbot reviews it like code a colleague wrote and tested.

## How to find it

Start with what you already have. Look at DNS and proxy logs for traffic to AI services. Check browser extension inventories on managed devices. Search repositories and dependency files for AI SDKs and model downloads. Look at expense reports for AI subscriptions.

Two more places are easy to miss. The first is OAuth app grants in your identity provider. In Google Workspace (API controls in the Admin console) and Microsoft Entra ID (Enterprise applications, then an app’s Permissions page), many AI tools show up as third-party apps that users connected themselves, often with access to mail or files. The second is AI features inside SaaS you already approved. A meeting assistant or writing helper switched on in an existing tool sends data to a new place, and often nobody reviews it, because the tool itself was approved years ago.

Then ask. An anonymous survey about which tools people use and why tells you the need behind the traffic.

Treat what you find as demand. If half of marketing uses the same writing tool, that’s a good candidate for your next purchase, not a reason for a disciplinary memo.

## What works better than a ban

A ban doesn’t remove the deadline that made people use the tool. So, the likely result is that the same work moves to personal phones and laptops, where you see even less. Even Samsung said its ban was temporary and that it would build its own tools.

Offer a sanctioned option that’s at least as good: an enterprise plan with training turned off, SSO, and logging. Publish a short list of approved tools and what data each one is cleared for. Keep the review for new tools short. Put data loss prevention on the paths that matter most, such as customer data going to unapproved AI domains, instead of blocking everything. And write a one-page policy people can follow: what’s allowed, what data never goes into an external tool, and who to ask.

So, spend one week finding out what’s in use (logs, OAuth grants, a short survey), then give people an approved way to do the most common thing you find.

The next post goes deeper on the design side: why hard-to-use controls get bypassed, and how to make the secure path the easy one.

4

1

Share

#### Discussion about this post

CommentsRestacks

![User's avatar](https://substackcdn.com/image/fetch/$s_!TnFC!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack.com%2Fimg%2Favatars%2Fdefault-light.png)

TopLatestDiscussions

### Ready for more?

Subscribe

© 2026 Hackerspot · [Privacy](https://substack.com/privacy) ∙ [Terms](https://substack.com/tos) ∙ [Collection notice](https://substack.com/ccpa#personal-data-collected)

[Start your Substack](https://substack.com/signup?utm_source=substack&utm_medium=web&utm_content=footer)[Get the app](https://substack.com/app/app-store-redirect?utm_campaign=app-marketing&utm_content=web-footer-button)

[Substack](https://sub...