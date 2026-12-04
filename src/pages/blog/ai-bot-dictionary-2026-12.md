---
layout: ../../layouts/Article.astro
title: "AI Bot Dictionary, December 2026: RiverBot Added, Bytespider Restored After We Corrected Our Call"
description: What changed in the December 2026 edition of the EdgeShaping AI bot dictionary. We added RiverBot and restored Bytespider, which we had removed in October in error. The dictionary grew from 60 to 63 entries. We also cover the gap between user agents and genuine bots that showed up in November's logs.
date: 2026-12-04
lang: en
path: /blog/ai-bot-dictionary-2026-12
altPath: /ja/blog/ai-bot-dictionary-2026-12
---

EdgeShaping updates its AI bot dictionary — the list it uses to identify AI bots visiting a site — every month. Here is what changed in the December 2026 edition, and why.

## 1. Changes this month

| Change | Bot | Operator | Category |
| --- | --- | --- | --- |
| Added | RiverBot | River AI | Training |
| Added (correcting our October call) | Bytespider | ByteDance | General crawl |
| Added | Sogou web spider | Sogou | General crawl |
| Updated | Perplexity's official IP list now referenced at www.perplexity.ai | Perplexity | — |

The dictionary grew from 60 to 63 entries.

## 2. Why we made each call

### RiverBot: added

River AI publishes everything on its official page: the bot's purpose (training and evaluating its AI models), its IP list, and how to verify that a request is genuine. RiverBot made 157 requests to our own site in November, up from zero in October.

### Bytespider: restored after we corrected our October call

In the October edition, we removed Bytespider on the grounds that its operator had made no official statement about it. That was wrong. The official page of Toutiao Search (头条搜索) lists its user agents, ten IP ranges, and the hostnames its IPs resolve to.

Its stated purpose is search, with no mention of AI. Still, it sends a lot of traffic and is worth knowing about, so we added it under "General crawl." Only requests from its official IP ranges count as genuine.

### Sogou web spider: added, but cannot be verified

Sogou states on its official page that the crawler exists and serves its search engine. It does not, however, say how to verify that a request is genuine — there is no IP list or reverse-DNS check. Like Baiduspider and PetalBot, it is in the dictionary, but we cannot tell genuine requests from fake ones.

### Storebot-Google: not added

Storebot-Google is an official Google bot, but it serves Google Shopping, not AI. This dictionary is for seeing whether AI has visited a site, so we left it out.

## 3. User agents vs. genuine bots

A bot's name in the user agent (UA — the string a client sends to identify itself) does not make the request genuine. Our own site's November logs showed the following:

- **A burst of AI-bot user agents**: from November 1 to 20, 1,592 requests arrived using 28 different AI-bot UAs, such as DeepSeekBot, GrokBot, and Qwenbot. Each UA came from about ten IP addresses.
- **Bots with no requests from official IPs**: every November request carrying the UA of Claude-SearchBot, DuckAssistBot, Perplexity-User, or meta-externalfetcher came from outside the official IP ranges.
- **Bytespider**: of 1,830 requests, 528 (28.9%) came from its official IP ranges. Even the well-behaved requests that checked robots.txt every time came from outside them.

Anyone can imitate polite behavior like following robots.txt. The only basis for calling a bot genuine is the verification method its operator publishes, such as an IP list or reverse DNS.

None of these requests are counted in the [AI Bot Observation Report, November 2026](/blog/ai-bot-report-2026-11).

## 4. Changes to official information

Perplexity's IP list now redirects from www.perplexity.com to www.perplexity.ai, and its official page now lists the .ai address. We updated the dictionary to point there.

The official information used to verify bots changes little by little like this, which is why we review the dictionary every month.

## 5. Inclusion criteria

- We include only bots whose operators acknowledge them on their own websites.
- Categories follow each operator's official description.
- We verify genuine requests using what operators publish, such as IP lists.

## Start checking AI bots for free

- **On WordPress**: install [EdgeShaping Lite](https://wordpress.org/plugins/edgeshaping-lite/) (free) to see, based on this dictionary, which AI bots fetch which pages.
- **For ongoing monitoring from CDN or server logs, or to have us analyze it for you**: we offer EdgeShaping PRO deployment and monthly analysis. [Contact mare interno](https://mareinterno.com/).

The dictionary is updated monthly.

## Sources

- [RiverBot](https://river.ai/bot) (River AI)
- [关于Bytespider (About Bytespider)](https://zhanzhang.toutiao.com/docs/intro/26899) (Toutiao Search Webmaster Platform, in Chinese)
- [搜狗spider的FAQ (Sogou spider FAQ)](https://www.sogou.com/docs/help/webmasters.htm) (Sogou, in Chinese)
- [Perplexity Crawlers](https://docs.perplexity.ai/guides/bots) (Perplexity)
