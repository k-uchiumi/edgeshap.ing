---
layout: ../../layouts/Article.astro
title: "How to Read EdgeShaping Lite: Is AI Visiting Your Site, and Which Pages Does It View?"
description: Once EdgeShaping Lite shows you the AI bots on your site, what next? Check whether AI is visiting with AI Ready, then use AHTG to compare views through AI with direct visits by people — things GA4 never showed you.
date: 2026-12-14
lang: en
path: /blog/how-to-read-edgeshaping-lite
altPath: /ja/blog/how-to-read-edgeshaping-lite
---

## Introduction: you can see them — now what?

With EdgeShaping Lite installed, you can see which AI bots visit your site. You've probably noticed there are quite a few of them. So how do you put that to use?

Here's a simple way to walk through the Lite screens:

1. **AI Ready**: check whether AI is visiting your site
2. **AHTG / AHQG**: compare how often pages are viewed through AI with how often people visit directly
3. Back to **AI Ready**: see which bots are coming

None of these could be seen in GA4.

## The first day: AHTG / AHQG start the next day

AHTG and AHQG show data gathered once a day, up to yesterday. So they're empty on the day you install Lite, and numbers appear from the next day. Nothing is broken.

AI Ready shows today's records as they come in, so you can use it from day one.

## 1. AI Ready: is AI visiting your site?

Start with AI Ready. It lists the AI bots that visited your site in the selected period, in alphabetical order.

![The AI Ready screen, listing the AI bots that reached this site today](/images/blog/lite-ai-ready-en.webp)

- **Period**: today by default. Use "Last 7 days" or "Custom range" to look back up to 30 days, including today
- **What it shows**: bot names only, no counts
- **What you learn**: whether AI is visiting your site at all, something GA4 couldn't show you

Start simple: are the AIs you've heard of, like ChatGPT and Claude, visiting? ChatGPT shows up as names like GPTBot and ChatGPT-User, and Claude as ClaudeBot and Claude-User.

How much each page is viewed comes next, in AHTG.

## 2. AHTG: views through AI vs direct visits by people

GA4 shows how often people visit a page in their browser. But more and more, people ask ChatGPT or Claude a question, and the AI reads the page for them. Those views through AI don't show up in GA4.

AHTG puts the two side by side, page by page.

![The AHTG screen. Four panels, LATENT GAP, ALIGNED, INCUBATION and STANDARD, list each page with its AI and human counts](/images/blog/lite-ahtg-matrix-2026-12-en.webp)

| | Through AI | People directly | What kind of page |
| --- | --- | --- | --- |
| ALIGNED | Many | Many | Viewed a lot both ways |
| LATENT GAP | Many | Few | Looks unread in GA4, but is actually viewed through AI |
| STANDARD | Few | Many | People come, but AI isn't viewing it |
| INCUBATION | Few | Few | Not viewed much either way |

Look at LATENT GAP first. Pages you thought nobody read, judging by GA4 alone, may be sitting here.

Set up Search Console, and AHQG lets you look from another angle as well: Google Search.

## 3. Back to AI Ready: the bots that come shape what you see

The "views through AI" in AHTG / AHQG are counted from the AI bots that actually visit your site. Bots that don't appear in AI Ready aren't in the numbers at all.

For example, if ChatGPT's bots aren't coming, the AI side stays flat even when people asking ChatGPT need that page. A page that is really in demand through AI can end up looking like it's "not viewed much either way".

So to read AHTG / AHQG properly, it helps to know first which bots visit your site. Check back in AI Ready now and then to see if the lineup has changed.

If a bot you need isn't showing up, talk to your IT team or your web agency. You can find what each bot does in our [guide to AI bot roles](/ai-bots).

## Summary

There are two things to look at in Lite:

1. Whether AI is visiting your site (AI Ready)
2. The difference between views through AI and direct visits by people (AHTG / AHQG)

Knowing which bots come lets you read what AI sees. Before asking whether AI cites you, check whether AI is visiting at all. Take a peek at AI Ready every so often.
