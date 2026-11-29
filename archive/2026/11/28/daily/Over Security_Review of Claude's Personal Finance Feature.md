---
title: Review of Claude's Personal Finance Feature
url: https://catchingphish.com/claude-personal-finance-review/
source: Over Security
date: 2026-11-28
fetch_date: 2026-11-29T09:41:07.267309
---

# Review of Claude's Personal Finance Feature

[![](/logo.png)CatchingPhish](https://catchingphish.com/ "CatchingPhish (Alt + H)")

* [Posts](https://catchingphish.com/ "Posts")
* [About](https://catchingphish.com/about/ "About")
* [Categories](https://catchingphish.com/categories/ "Categories")

[Home](/)

# Review of Claude's Personal Finance Feature

By Jeffrey · November 28, 2026 · 4 min read

Table of Contents

* [Onboarding: linking your accounts](#onboarding-linking-your-accounts)
* [Dashboard](#dashboard)
* [Widgets](#widgets)
* [Areas for Improvement](#areas-for-improvement)
* [Final Thoughts](#final-thoughts)

On Black Friday, a new module in Beta appeared in my Claude account: Personal Finance.

![The Claude sidebar with Personal Finance (Beta) highlighted](/images/claude-personal-finance-sidebar.png)

I have spent the past few years learning economics in my free time, mostly to understand my own finances (and Fed rate decisions, kinda).

The idea of a subscription-based model for every single service irks me. That is a completely different tirade, but the point is that I avoid subscriptions wherever possible. That has meant I have never taken advantage of any budgeting/tracking app like EveryDollar, Monarch, or Rocket Money due to their model of a paid subscription to access “premium” features.

So when I read the announcement in Plaid’s [blog post](https://plaid.com/blog/plaid-anthropic-financial-insights-in-claude/) at the beginning of November about an upcoming personal finance feature, I was excited to see if it could compete.

***Note: For privacy, all institutions/vendors/balances are changed.***

## Onboarding: linking your accounts[#](#onboarding-linking-your-accounts)

Adding my credit cards and bank accounts was really easy and was all handled through [Plaid](https://plaid.com/) (Plaid sends data to Claude as JSON, which gets loaded into Claude’s context when you ask a question).

Regarding security and privacy: Claude’s Plaid access is read-only and never sees your bank password, though some non-OAuth bank links let Plaid store your credentials. Neither Plaid nor Anthropic uses your identifiable financial data for marketing without consent, but both reserve broad rights over anonymised data.

You can view your accounts by clicking the **⋯** menu and choosing **Manage linked accounts**.

![The Personal Finance landing page with the Manage linked accounts menu open](/images/claude-personal-finance-landing.png)

![The Linked accounts panel](/images/claude-personal-finance-linked-accounts.png)

## Dashboard[#](#dashboard)

Once you have connected your accounts, it takes a few minutes for Plaid to pull transaction history and start to populate widgets, which we will discuss in the next section.

![The full Personal Finance dashboard](/images/claude-personal-finance-full-page.png)

![The Budget widget](/images/claude-personal-finance-budget.png)

## Widgets[#](#widgets)

Widgets are cards you can choose to add to or remove from your dashboard (some exist by default), each summarising one part of your finances: spending, cash flow, accounts, subscriptions, upcoming bills, budgets, or insights from Claude.

![The Add widget picker](/images/claude-personal-finance-add-widget.png)

I counted 16 widgets:

* **Ask Claude:** Questions to ask about your finances
* **Categories:** Spending by category
* **Spending:** Where your money went
* **Cash and investments:** Your account balances
* **Budget:** Spending against each monthly limit
* **Upcoming bills:** What’s due next and when
* **Subscriptions:** Recurring charges you can trim
* **Cash flow:** Money in vs. out
* **Habit tracker:** The days you spent on a habit
* **Loans and cards:** What you still owe, and where
* **Recent transactions:** Your latest charges and deposits
* **Top merchants:** Who you paid the most
* **Daily review:** Go over yesterday or last week with Claude
* **Insights from Claude:** Things in your finances worth a look
* **Recent chats:** Your latest chats about your finances
* **Investments:** Your investment balances

One thing I wanted to highlight was the *Ask Claude* feature. LLMs excel at sifting through data, reasoning about it, and presenting a conclusion. Our patterned, structured financial information plays to their strengths. Both of my credit card providers have built their own “Ask AI” feature into their apps that I can use on my transactions, but each is still isolated from my other accounts.

![Claude comparing this month’s spending against the summer](/images/claude-personal-finance-spending-analysis.png)

## Areas for Improvement[#](#areas-for-improvement)

It is important to mention that this feature is in Beta, so improvement can be assumed. So far, some of the gaps I have identified are that you can’t make custom widgets (I demand a [Sankey chart](https://www.getrichslowly.org/wp-content/uploads/27088874629_7702f2f6a2.jpg)) or edit a transaction category (as this comes from Plaid). A workaround would be creating your desired widgets as artifacts in another chat, but that would require manual refreshes using the Plaid plugin. You also cannot agentically fill out fields in the Budget widget; you have to manually enter each value (Claude in Chrome does not let you modify widgets either). This seems to be designed for one person, so a couple cannot sync their two Personal Finance accounts.

My advice for Anthropic is to make this as customisable as possible. Personal finance is not a one-size-fits-all thing; let people create what works for them and their lifestyle.

## Final Thoughts[#](#final-thoughts)

If you are using another budgeting app, you should try this out and possibly save yourself a monthly subscription payment. If this Plaid integration eventually costs money, I am giving up.

[« Prev
Dimension of Retrospection: What The Twilight Zone Can Teach Us About Our Own Technological Age](https://catchingphish.com/dimension-of-retrospection/)[Next »
You're not that guy, PAL](https://catchingphish.com/youre-not-that-guy-pal/)

© 2026 [CatchingPhish](https://catchingphish.com/) ·
Powered by
[Hugo](https://gohugo.io/?utm_source=papermod) &
[PaperMod](https://github.com/adityatelange/hugo-PaperMod/)