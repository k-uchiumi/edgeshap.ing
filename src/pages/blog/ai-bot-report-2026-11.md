---
layout: ../../layouts/Article.astro
title: "AI Bot Observation Report, November 2026: OAI-SearchBot Refetches the Pages ChatGPT Uses Most, More Often"
description: A monthly, bot-by-bot report on AI crawler behavior for November 2026. The more a page was used inside ChatGPT, the more often OAI-SearchBot came back for it, and the shorter the gap between visits. We also cover month-over-month changes for the major bots and how many of the bots named in user agents were genuine.
date: 2026-12-03
lang: en
path: /blog/ai-bot-report-2026-11
altPath: /ja/blog/ai-bot-report-2026-11
---

This report breaks down AI bot behavior in November 2026, bot by bot. The pattern that stood out this month was how OAI-SearchBot refetches pages. The more a page was used inside ChatGPT, the more often OAI-SearchBot came back for it, and the shorter the gap between visits.

## 1. Scope and method

- **Sites**: three Japanese sites — one large, one mid-sized, and our own.
- **Period**: November 2026.
- **What we counted**: fetches of public pages (status 200) by AI bots verified against their operators' published IP ranges.
- **Categories**: search/RAG, user-triggered, and the other categories follow the EdgeShaping bot dictionary, which is based on each operator's official documentation.

## 2. This month: OAI-SearchBot refetches the pages ChatGPT uses most, more often

For each page, we compared how many times ChatGPT-User fetched it (the bot that fetches pages in response to ChatGPT users' questions) with how many times OAI-SearchBot fetched it (the bot that fetches pages ahead of time for search).

**Large site**

| Fetched by ChatGPT-User | Pages | OAI-SearchBot fetches per page | Intervals around 6 hours | Median interval |
| --- | --- | --- | --- | --- |
| 0 times | 2,733 | 7.8 | 7% | 24 hours |
| 1–2 times | 665 | 10.0 | 12% | 24 hours |
| 3–10 times | 331 | 12.6 | 29% | 24 hours |
| 11–50 times | 75 | 16.7 | 34% | 24 hours |
| 51 or more | 7 | 25.1 | 44% | 6 hours |

**Mid-sized site**

| Fetched by ChatGPT-User | Pages | OAI-SearchBot fetches per page | Intervals around 6 hours | Median interval |
| --- | --- | --- | --- | --- |
| 0 times | 357 | 1.6 | 0% | 24 hours |
| 1–2 times | 78 | 4.5 | 0% | 24 hours |
| 3–10 times | 48 | 10.6 | 0.4% | 24 hours |
| 11 or more | 25 | 15.0 | 5.7% | 24 hours |

On both sites, the more a page was used inside ChatGPT, the more often OAI-SearchBot fetched it. On the large site, the most-used pages were fetched every 6 hours rather than every 24. On the mid-sized site, 6-hour fetching barely appears yet.

OpenAI does not publish how it decides how often to refetch a page. On these two sites in November, refetch frequency moved together with how much each page was used inside ChatGPT.

## 3. Monthly checkpoints

These are the measures we track the same way every month.

| Bot | Category | Observed in November |
| --- | --- | --- |
| OAI-SearchBot | Search/RAG | Intervals between fetches of the same page fell around 24 hours 50% of the time on the large site and 64% on the mid-sized site. Median: 24 hours on both |
| PerplexityBot | Search/RAG | Around 24 hours: 7% on the large site, 5% on the mid-sized site. Still no fixed cycle |
| ChatGPT-User | User-triggered | On the large site, 0.1% of intervals were between 1 and 30 minutes and 3.8% between 30 and 40 minutes. Still about once per 30 minutes per page |
| Claude-User | User-triggered | On the large site, 0.4% of intervals were between 1 and 30 minutes. No 30-minute ceiling |

## 4. Changes since last month (October)

We compared the large site's October and November, using periods of the same length and the same counting rules.

| Bot | Change in fetches |
| --- | --- |
| Meta-WebIndexer | Up about 3.1× |
| OAI-SearchBot | Up about 1.5× |
| PerplexityBot | Down about 20% |
| Claude-User | Down about 30% |
| ChatGPT-User | Down about 50% |

## 5. How many bots named in user agents were genuine

This is the share of requests to our own site in November whose user agent (UA — the string a client sends to identify itself) named a bot, and that came from that bot's official IP ranges.

| Bot | Share from official IPs |
| --- | --- |
| Claude-User | 97% |
| Meta-WebIndexer | 97% |
| OAI-SearchBot | 79% |
| PerplexityBot | 45% |
| ChatGPT-User | 16% |
| Claude-SearchBot, DuckAssistBot, Perplexity-User, meta-externalfetcher | 0% |

For the last four, every request with that UA in November came from outside the official IP ranges. Count by UA alone, and bots that never visited show up as visitors.

## 6. Takeaway: look at individual bots, on your own site

OAI-SearchBot's refetching moved together with how much each page was used inside ChatGPT. The differences between the large and mid-sized sites also look like a matter of demand, not industry.

Which pages on your site get fetched, by which AI bots, and how often, only shows up in your own logs.

- **On WordPress**: install [EdgeShaping Lite](https://wordpress.org/plugins/edgeshaping-lite/) (free) to see which AI bots fetch which pages.
- **For ongoing monitoring from CDN or server logs, or to have us analyze it for you**: we offer EdgeShaping PRO deployment and monthly analysis. [Contact mare interno](https://mareinterno.com/).

This report is updated monthly.

## Sources

- [Overview of OpenAI Crawlers](https://developers.openai.com/docs/gptbot) (OpenAI)
- [Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518) (Anthropic)
- [Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) (Perplexity)
- [Meta Web Crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers) (Meta)
