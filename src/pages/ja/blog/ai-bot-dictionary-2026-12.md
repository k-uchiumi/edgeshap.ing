---
layout: ../../../layouts/Article.astro
title: AIボット辞書 2026年12月版：RiverBotを追加、Bytespiderは判断を訂正して再収録
description: EdgeShapingのAIボット辞書、2026年12月版の更新内容です。RiverBotを追加し、10月に外したBytespiderを判断を訂正して再収録しました。収録数は60件から63件になりました。あわせて、11月のログで見えたUAと本物のずれをまとめます。
date: 2026-12-04
lang: ja
path: /ja/blog/ai-bot-dictionary-2026-12
---

EdgeShapingは、サイトに来たAIボットを見分けるための辞書を毎月更新しています。2026年12月版の変更点と、その判断の理由をまとめます。

## 1. 今月の変更

| 変更 | ボット | 運営会社 | 用途の区分 |
| --- | --- | --- | --- |
| 追加 | RiverBot | River AI | 学習専用 |
| 追加（10月の判断を訂正） | Bytespider | ByteDance | 汎用クロール |
| 追加 | Sogou web spider | 搜狗（Sogou） | 汎用クロール |
| 変更 | Perplexityの公式IPリストの参照先を www.perplexity.ai に変更 | Perplexity | — |

収録数は60件から63件になりました。

## 2. 判断の理由

### RiverBot：追加

運営会社が公式ページで、用途（AIモデルの学習と評価）、IPのリスト、本物の確かめ方をすべて公開しています。11月には、自社サイトに157件来ていました。10月は0件です。

### Bytespider：10月の判断を訂正して再収録

10月版では「運営会社の公式の表明がない」として辞書から外しましたが、これは誤りでした。头条搜索（Toutiao Search）の公式ページに、UA、IP帯10個、逆引きのホスト名が載っています。

公式の用途は検索で、AIへの言及はありません。それでもアクセスは多く、存在は把握しておくべきだと判断し、「汎用クロール」として収録しました。公式のIP帯から来たものだけを本物として扱います。

### Sogou web spider：追加（本物の判定はできない）

搜狗の公式ページで、検索エンジンのクローラーとして存在が表明されています。ただし、本物かどうかを確かめる方法（IPのリストや逆引き）は書かれていません。Baiduspider、PetalBotと同じく、辞書には載せますが、本物かどうかの判定はできないボットとして扱います。

### Storebot-Google：入れなかった

Googleの公式のボットですが、用途はGoogleショッピングで、AIではありません。この辞書は「AIがサイトに来たか」を見るためのものなので、収録していません。

## 3. UAと本物のずれ

UA（ユーザーエージェント：アクセスのときに、自分が何者かを伝える文字列）にボットの名前が入っていても、本物とは限りません。11月の自社サイトのログでは、次のようなものが見えました。

- **AI系のUAをまとめて使うアクセス**：11月1日〜20日に、AI系のUA 28種が、合わせて1,592件来ていました。どのUAも10個前後のIPから来ていて、DeepSeekBot、GrokBot、Qwenbotなどを名乗っていました。
- **公式のIPから1件も来ていなかったボット**：Claude-SearchBot、DuckAssistBot、Perplexity-User、meta-externalfetcherの4種は、11月の記録がすべて公式のIPの外からでした。
- **Bytespider**：1,830件のうち、公式のIP帯から来ていたのは528件（28.9%）でした。毎回robots.txtを確認する行儀のよいアクセスも、公式のIP帯の外から来ていました。

robots.txtを守るといった振る舞いは、誰でも真似できます。本物かどうかの根拠にできるのは、運営会社が公開している確かめ方（IPのリストや逆引き）だけです。

こうしたアクセスは、[AIボット観測レポート 2026年11月](/ja/blog/ai-bot-report-2026-11)の数字には入っていません。

## 4. 公式の情報の変化

PerplexityのIPリストは、www.perplexity.com から www.perplexity.ai へ転送されるようになっていました。公式ページの記載も .ai に変わっています。辞書の参照先を .ai に変えました。

本物かどうかを確かめるための公式の情報も、こうして少しずつ変わります。辞書を毎月見直しているのはこのためです。

## 5. 収録の基準

- 運営会社が自社のページで存在を表明しているボットだけを収録します。
- 用途の区分は、運営会社の公式の説明に従います。
- 本物かどうかは、運営会社が公開しているIPのリストなどで確かめます。

## AIボットの確認を、無料で始める

- **WordPressのサイト**：[EdgeShaping Lite](https://ja.wordpress.org/plugins/edgeshaping-lite/)（無料）を入れると、この辞書をもとに、どのAIボットがどのページを取りに来ているかを確認できます。
- **CDNやサーバーのログで継続して見たい、分析を任せたい**：EdgeShaping PROの導入や月次の分析を承っています。[mare interno](https://mareinterno.com/)からご相談ください。

辞書は毎月更新します。

## 出典

- [RiverBot](https://river.ai/bot)（River AI）
- [关于Bytespider](https://zhanzhang.toutiao.com/docs/intro/26899)（头条搜索 站长平台）
- [搜狗spider的FAQ](https://www.sogou.com/docs/help/webmasters.htm)（搜狗）
- [Perplexity Crawlers](https://docs.perplexity.ai/guides/bots)（Perplexity）
