---
layout: ../../../layouts/Article.astro
title: AIボット観測レポート 2026年11月：OAI-SearchBotは、よく聞かれるページほど頻繁に取り直す
description: 2026年11月のAIボットの動きをボット別にまとめた月次レポート。OAI-SearchBotは、ChatGPTの中でよく使われるページほど、取りに来る回数が多く、間隔も短くなっていました。あわせて、主要なボットの前月からの変化と、UAに書かれたボットが本物だった割合をまとめます。
date: 2026-12-03
lang: ja
path: /ja/blog/ai-bot-report-2026-11
altPath: /blog/ai-bot-report-2026-11
---

2026年11月のAIボットの動きを、ボットごとにまとめます。今月目立ったのは、OAI-SearchBotの取り直し方です。ChatGPTの中でよく使われるページほど、OAI-SearchBotが取りに来る回数が多く、間隔も短くなっていました。

## 1. 対象と条件

- **対象**：大規模サイト、中規模サイト、自社サイトの3つ
- **期間**：2026年11月
- **数え方**：公開されたIPレンジで本物と確認できたAIボットの、公開ページへの取得（ステータス200）を数えています。
- **用途の区分**：検索・RAG、ユーザートリガーなどの区分は、各社の公式の説明に基づくEdgeShapingの辞書の分類です。

## 2. 今月の観測：OAI-SearchBotは、よく聞かれるページほど頻繁に取り直す

ページごとに、ChatGPT-User（ChatGPTの利用者の質問に応じて取りに来るボット）に取られた回数と、OAI-SearchBot（検索のために先回りして取りに来るボット）が取りに来た回数を並べました。

**大規模サイト**

| ChatGPT-Userに取られた回数 | ページ数 | OAI-SearchBotの取得（1ページあたり） | 6時間前後の間隔 | 間隔の中央値 |
| --- | --- | --- | --- | --- |
| 0回 | 2,733 | 7.8回 | 7% | 24時間 |
| 1〜2回 | 665 | 10.0回 | 12% | 24時間 |
| 3〜10回 | 331 | 12.6回 | 29% | 24時間 |
| 11〜50回 | 75 | 16.7回 | 34% | 24時間 |
| 51回以上 | 7 | 25.1回 | 44% | 6時間 |

**中規模サイト**

| ChatGPT-Userに取られた回数 | ページ数 | OAI-SearchBotの取得（1ページあたり） | 6時間前後の間隔 | 間隔の中央値 |
| --- | --- | --- | --- | --- |
| 0回 | 357 | 1.6回 | 0% | 24時間 |
| 1〜2回 | 78 | 4.5回 | 0% | 24時間 |
| 3〜10回 | 48 | 10.6回 | 0.4% | 24時間 |
| 11回以上 | 25 | 15.0回 | 5.7% | 24時間 |

どちらのサイトでも、ChatGPTの中でよく使われるページほど、OAI-SearchBotが取りに来る回数が増えています。大規模サイトでは、いちばんよく使われるページになると、24時間おきではなく6時間おきに取りに来ています。中規模サイトでは、6時間おきの取得はまだほとんど見えません。

取り直す頻度をどう決めているかは、OpenAIが公開していないので分かりません。11月の2つのサイトでは、そのページがChatGPTの中でどれだけ使われているかと、取り直す頻度がそろって動いていました。

## 3. ボット別の定点観測

毎月同じ物差しで見ている項目です。

| ボット | 用途の区分 | 11月の観測 |
| --- | --- | --- |
| OAI-SearchBot | 検索・RAG | 同じページを取りに来る間隔は、24時間前後が大規模サイトで50%、中規模サイトで64%。中央値はどちらも24時間 |
| PerplexityBot | 検索・RAG | 24時間前後は大規模サイトで7%、中規模サイトで5%。決まった周期は今月も見えない |
| ChatGPT-User | ユーザートリガー | 大規模サイトで、1分以上30分未満の間隔は0.1%、30〜40分は3.8%。同じページは約30分に1回までの形が続いている |
| Claude-User | ユーザートリガー | 大規模サイトで、1分以上30分未満の間隔は0.4%。30分の頭打ちは見えない |

## 4. 先月（10月）からの変化

大規模サイトの10月と11月を、同じ長さの期間・同じ数え方で比べました。

| ボット | 取得数の変化 |
| --- | --- |
| Meta-WebIndexer | 約3.1倍 |
| OAI-SearchBot | 約1.5倍 |
| PerplexityBot | 約2割減 |
| Claude-User | 約3割減 |
| ChatGPT-User | 約5割減 |

## 5. UAに書かれたボットが、本物だった割合

自社サイトに11月に来たアクセスのうち、UA（ユーザーエージェント：アクセスのときに、自分が何者かを伝える文字列）にボットの名前が入っていたものが、公式のIPから来ていた割合です。

| ボット | 公式のIPから来ていた割合 |
| --- | --- |
| Claude-User | 97% |
| Meta-WebIndexer | 97% |
| OAI-SearchBot | 79% |
| PerplexityBot | 45% |
| ChatGPT-User | 16% |
| Claude-SearchBot、DuckAssistBot、Perplexity-User、meta-externalfetcher | 0% |

最後の4つは、11月にそのUAで来たアクセスが、すべて公式のIPの外から来ていました。UAだけで数えると、来ていないボットが「来た」ことになります。

## 6. まとめ：自分のサイトで、ボット単位で見る

OAI-SearchBotの取り直し方は、そのページがChatGPTの中でどれだけ使われているかと一緒に動いていました。大規模サイトと中規模サイトで違って見えたのも、業種ではなく、聞かれる量の違いによるものに見えます。

自分のサイトのどのページが、どのAIボットに、どれくらいの頻度で取りに来られているかは、自分のサイトのログでしか分かりません。

- **WordPressのサイト**：[EdgeShaping Lite](https://wordpress.org/plugins/edgeshaping-lite/)（無料）を入れると、どのAIボットがどのページを取りに来ているかを確認できます。
- **CDNやサーバーのログで継続して見たい、分析を任せたい**：EdgeShaping PROの導入や月次の分析を承っています。[mare interno](https://mareinterno.com/)からご相談ください。

このレポートは毎月更新します。

## 出典

- [Overview of OpenAI Crawlers](https://developers.openai.com/docs/gptbot)（OpenAI）
- [Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518)（Anthropic）
- [Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)（Perplexity）
- [Meta Web Crawlers](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers)（Meta）
