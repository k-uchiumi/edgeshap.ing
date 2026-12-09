---
layout: ../layouts/Page.astro
title: "A Guide to AI Bot Purposes: The Five Reasons AI Bots Visit Your Site"
description: AI bots don't only come to collect training data. Some build the indexes that AI answers draw on, some fetch a page because a person asked for it, and some check ad landing pages. Each purpose has a different reason to visit and a different consequence when you block it. This guide explains the five purposes, using the 63 bots that their operators have publicly documented as examples.
date: 2026-12-09
updated: 2026-12-09
eyebrow: Guide
lang: en
path: /ai-bots
altPath: /ja/ai-bots
---

## About this page

A bot's name rarely tells you why it came. GPTBot and ChatGPT-User both belong to OpenAI, but one collects content for model training and the other fetches a page because someone asked ChatGPT to look at it. Different reasons for visiting mean different consequences when you block them in robots.txt.

This page sorts AI bots into five **purposes** and explains, for each one, what the bots come to do, what people tend to get wrong about them, and what happens if you block them. Each section ends with examples from the EdgeShaping bot dictionary.

The dictionary only includes bots that their operators have documented on their own pages, and each bot's purpose follows the operator's own description. It currently covers 63 bots from 33 operators.

## What EdgeShaping shows you

EdgeShaping records the requests to your site that come from AI bots, so you can see:

- which bot came
- when
- to which page
- for what purpose

The AI Ready screen lists the AI bots that are actually reaching your site.

Analytics tools such as GA4 count visits by running JavaScript in a browser. Most AI bots don't run JavaScript, so they never show up there. Everything on this page happens in a layer that your analytics can't see.

## The five purposes

| Purpose | In short | Bots in the dictionary |
| --- | --- | --- |
| Training | Collecting material to build AI models | 10 |
| Search / RAG | Building the indexes AI answers draw on | 14 |
| User-triggered | Fetching a page because a person asked | 13 |
| General crawl | Indexing for search engines and open datasets (the layer AI builds on) | 23 |
| Ads | Checking pages submitted as ads | 3 |

The first thing to take away: **most AI bots are not there for training.** Only 10 of the 63 are training bots. The rest come to answer people's questions, to act on someone's request, to put your pages in search results, or to check ads.

## Training: collecting material to build AI models

**What they come to do**

They collect text to train foundation models. What they gather becomes part of a future model's knowledge. A visit from a training bot doesn't mean your page is about to be used to answer anyone's question.

**What people get wrong**

Because "AI bot" so often means "training crawler," it's tempting to block every AI bot at once. Training bots are only part of the picture, and most major operators run separate bots for training and for search or user requests. OpenAI, for example, says disallowing GPTBot signals that your content shouldn't be used for training, while whether you appear in ChatGPT search is controlled by a different bot, OAI-SearchBot.

**What happens if you block them**

Your content stops being used for future training. With operators that run separate bots, blocking only the training bot doesn't affect that operator's AI search or the pages people ask it to fetch.

**Examples in the dictionary (10)**

GPTBot (OpenAI) / ClaudeBot (Anthropic) / meta-externalagent (Meta) / Amazonbot (Amazon) / AI2Bot (Allen Institute) / MistralAI-Training (Mistral AI) / KimiBot (Moonshot AI) / Reflectionbot (Reflection AI) / ElevenlabsCrawler (ElevenLabs) / RiverBot (River AI)

## Search / RAG: building the indexes AI answers draw on

**What they come to do**

They gather pages for the search index an AI consults when it answers questions. Whether your site appears as a cited source in an AI's search features depends mainly on what these bots have collected.

**What people get wrong**

Bots with the same purpose don't all visit at the same moment. Some collect pages ahead of time, regardless of any question, and keep them in an index. Others arrive when a person asks something, alongside that operator's user-triggered bot, and pick up related pages around it. Operators' documentation describes the purpose (search) but generally not the timing. You can't infer how a bot behaves from its purpose alone; you have to look at the actual requests.

**What happens if you block them**

You become less likely to appear as a source in that AI's search results and answers. OpenAI says sites that block OAI-SearchBot won't be shown in ChatGPT search answers. Anthropic says blocking Claude-SearchBot keeps your content out of its search index.

**Examples in the dictionary (14)**

OAI-SearchBot (OpenAI) / Claude-SearchBot (Anthropic) / Google-CloudVertexBot (Google) / meta-webindexer (Meta) / PerplexityBot (Perplexity) / Amzn-SearchBot (Amazon) / DuckAssistBot (DuckDuckGo) / MistralAI-Index (Mistral AI) / IbouBot (Ibou) / Kimi-SearchBot (Moonshot AI) / PetalBot (Huawei) / IsonSearchBot (Ison Search) / SofyaBot (Sofya) / KeenableBot (Keenable)

## User-triggered: fetching a page because a person asked

**What they come to do**

They visit when a person asks an AI to read a page, or when an AI needs to look at a page right then to answer someone's question. The trigger is a person's action. It helps to think of these as an AI visiting your site on a person's behalf.

**What people get wrong**

The word "bot" suggests automatic crawling, but user-triggered bots don't crawl. OpenAI, Perplexity, Mistral AI, Exa and Moonshot AI (Kimi) all state that these bots are not used for automatic crawling. Since most of them come because a person asked, you can read these visits as **traces of a person's interest in that page**.

Not every trigger is a person asking in the moment, though.

- ElevenlabsBot (ElevenLabs): fetches a page when a customer adds it to their AI agent's knowledge base, and again when that content is refreshed
- ExaUser (Exa): fetches on request from users, and also from applications built on the Exa API
- meta-externalfetcher (Meta): fetches at a user's request, and is also used to evaluate and improve AI agents

The other little-known point is robots.txt. For this purpose, more operators say their bots may not follow it than say they do.

| robots.txt (per the operator's documentation) | Operator (bot) |
| --- | --- |
| May not follow / generally ignores | OpenAI (ChatGPT-User), Perplexity (Perplexity-User), Google (Google-Agent, Google-GeminiNotebook and others), Meta (meta-externalfetcher), Amazon (Amzn-User), Exa (ExaUser), Moonshot AI (Kimi-User) |
| Follows | Anthropic (Claude-User), ElevenLabs (ElevenlabsBot) |
| Not stated | Diffbot (Diffbot-User), Mistral AI (MistralAI-User) |

The operators that don't follow it all give the same reason: the fetch was started by a person.

**What happens if you block them**

Blocking them means **turning down a person's request** to see your page through an AI. Anthropic says blocking Claude-User can reduce your visibility in user-directed web search.

And as the table shows, for most operators a robots.txt rule alone won't stop these bots.

**Examples in the dictionary (13)**

ChatGPT-User (OpenAI) / Claude-User (Anthropic) / Google-Agent (Google) / Google-GeminiNotebook (Google) / Google-NotebookLM (Google, former name) / meta-externalfetcher (Meta) / Perplexity-User (Perplexity) / Amzn-User (Amazon) / Diffbot-User (Diffbot) / MistralAI-User (Mistral AI) / ExaUser (Exa) / Kimi-User (Moonshot AI) / ElevenlabsBot (ElevenLabs)

## General crawl: indexing for search engines and open datasets

**What they come to do**

They crawl the web broadly for search engines or for publicly available datasets. Long-standing search engine crawlers such as Googlebot and bingbot belong here.

**What people get wrong**

It's easy to assume these don't matter because they aren't "AI," but this is the layer AI is built on. Google Search's AI Overviews, for example, draw on the search index that Googlebot builds. If Googlebot isn't reaching you, you won't appear in AI Overviews either.

**What happens if you block them**

You drop out of that search engine's results. Block Googlebot and your site disappears from both Google Search and Search Console.

Some of these bots serve search engines used mainly in particular regions. Bytespider (ByteDance) crawls for Toutiao Search, and Sogou web spider crawls for Sogou; both are search engines used in China. If that region isn't one you serve, blocking them is unlikely to cause problems. If people there are among your intended audience, keep in mind that blocking them removes you from search results in that region.

**Examples in the dictionary (23)**

Googlebot, GoogleOther, Google-BusinessLinkVerification (Google) / bingbot (Microsoft) / facebookexternalhit (Meta) / Applebot (Apple) / CCBot (Common Crawl) / Diffbot (Diffbot) / ExaSearchBot (Exa) / ibou-search, ibou-discovery, ibou-news, ibou-images (Ibou) / YouBot (You.com) / LinerBot (Liner) / Baiduspider (Baidu) / Bytespider (ByteDance) / Sogou web spider (Sogou) / Cotoyogi (Research Organization of Information and Systems, Japan) / ShapBot (Parallel Web Systems) / Luxxlebot (Luxxle) / AIWebIndex (Lyrenth) / LohiSoftBot (LohiSoft)

## Ads: checking pages submitted as ads

**What they come to do**

They check pages that have been submitted as ad landing pages. OpenAI says OAI-AdsBot only visits pages submitted as ads on ChatGPT, and that its data is not used for training.

**What people get wrong**

These bots don't crawl the web. They only visit the pages you submitted, so any page they appear on in your logs corresponds directly to one of your ads.

**What happens if you block them**

Ad review and quality checks can't reach your page. If you're running ads and suspect security settings are blocking them by mistake, checking whether these visits are being recorded will tell you.

**Examples in the dictionary (3)**

OAI-AdsBot (OpenAI) / AdsBot-Google (Google) / meta-externalads (Meta)

## Note 1: bots with two purposes

Some operators describe a single bot as serving two purposes.

| Bot | Operator's description | Purpose in the dictionary |
| --- | --- | --- |
| Applebot (Apple) | Powers search in Spotlight, Siri, Safari and more; may also be used to train Apple's foundation models | General crawl |
| Amazonbot (Amazon) | Improves Amazon products and services; may also be used to train Amazon's AI models | Training |
| meta-externalagent (Meta) | Training foundation AI models, or improving products by indexing content | Training |
| PetalBot (Huawei) | Indexing for Petal Search; also used for recommendations in Huawei Assistant and AI Search | Search / RAG |

Blocking one of these blocks both purposes at once. Block Applebot and you also drop out of Apple's search features.

## Note 2: names that never show up as visitors

Some names exist only for robots.txt and never appear as actual requests.

- **Google-Extended**: tells Google whether your content may be used for its generative AI training. Google says it has no separate user agent for requests; crawling is done by its existing bots
- **Applebot-Extended**: tells Apple whether content collected by Applebot may be used to train its foundation models. Apple says Applebot-Extended does not crawl pages

If you want to stay out of training but still appear in search, list these names in robots.txt. You won't find them in your access logs.

## Note 3: bot names change

Operators sometimes rename their bots. Google's fetcher for NotebookLM, for example, was renamed from **Google-NotebookLM** to **Google-GeminiNotebook**, with the old name supported until August 2026.

Around a rename, both the old and the new name show up in your access logs. If your server or WAF allows or blocks bots by name, you'll need to add the new name as well.

## See it on your own site

Everything above is what operators say their bots are for. Which bots actually reach your site, how often, and which pages they fetch varies from site to site. Even bots with the same purpose differ by operator in how often they come and what they tend to fetch.

That's why the starting point is seeing what's reaching your own site. Install EdgeShaping Lite and the AI Ready screen shows you the AI bots that are actually arriving. We cover how individual bots really behave in our monthly [AI bot observation reports](/blog).
