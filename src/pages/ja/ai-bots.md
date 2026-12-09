---
layout: ../../layouts/Page.astro
title: AIボットの用途ガイド ―― 5つの用途と、それぞれのボットが何をしに来るのか
description: AIボットは「学習のために来るもの」だけではありません。人の質問に答えるための索引作り、人に頼まれたページの取得、広告の確認など、用途によって来る理由も、止めたときに起きることも違います。運営会社が公式に公表している63種のボットを例に、5つの用途を解説します。
date: 2026-12-09
updated: 2026-12-09
eyebrow: Guide
lang: ja
path: /ja/ai-bots
altPath: /ai-bots
---

## このページについて

サイトに来るAIボットは、名前を見ただけでは何をしに来たのか分かりません。GPTBotとChatGPT-Userは同じOpenAIのボットですが、片方はAIの学習用、もう片方は人がChatGPTに頼んだページを取りに来たものです。来る理由が違えば、robots.txtで止めたときに起きることも違います。

このページでは、AIボットを**用途**で5つに分け、それぞれが何をしに来るのか、どこが誤解されやすいのか、止めると何が起きるのかを解説します。各用途の最後に、EdgeShapingの辞書に入っているボットを例として挙げています。

辞書に入れているのは、運営会社が自分のページで存在を公表しているボットだけです。用途も、運営会社の説明に沿って分けています。現在は33社・63種です。

## EdgeShapingで見えるもの

EdgeShapingは、サイトへのアクセスのうちAIボットによるものを記録します。

- どのボットが
- いつ
- どのページに
- どの用途で

来たのかが分かります。AI Readyの画面では、実際にサイトに届いているボットを一覧で確認できます。

アクセス解析ツール（GA4など）は、ブラウザでJavaScriptが動いた訪問を数える仕組みです。AIボットの多くはJavaScriptを動かさないため、アクセス解析には現れません。このページで解説する用途の違いは、アクセス解析では見えない層の話です。

## 用途は5つ

| 用途 | ひとことで言うと | 辞書の収録数 |
| --- | --- | --- |
| 学習専用 | AIモデルを作るための材料集め | 10 |
| 検索/RAG | AIが答えるときに引く索引を作る | 14 |
| ユーザートリガー | 人に頼まれたページを、その場で取りに来る | 13 |
| 汎用クロール | 検索エンジンなどの索引づくり（AIの前提になる層） | 23 |
| 広告 | 広告として出稿されたページの確認 | 3 |

最初に押さえておきたいのは、**AIボットの大半は学習のために来ているわけではない**ということです。学習専用は63種のうち10種です。残りは、人の質問に答えるため、人に頼まれたため、検索結果に出すため、広告を確認するために来ています。

以下、用途ごとに解説します。

## 学習専用 ―― AIモデルを作るための材料集め

**何をしに来るか**

AIの基盤モデルを学習させるための文章を集めに来ます。集めた内容は、将来のモデルの知識になります。来たからといって、すぐに誰かの質問への回答に使われるわけではありません。

**誤解されやすい点**

「AIボット＝学習」というイメージが強いため、AIボットをまとめて止めたくなりがちです。しかし学習専用は全体の一部です。大手の多くは、学習用と検索用・ユーザー対応用のボットを分けています。たとえばOpenAIは、GPTBotを止めることは「学習に使わないでほしい」という意思表示であり、ChatGPTの検索に出すかどうかは別のボット（OAI-SearchBot）で決まる、と説明しています。

**止めると何が起きるか**

そのサイトの内容が、今後の学習に使われなくなります。ボットを分けている会社であれば、学習専用だけを止めても、その会社のAI検索や、人が頼んだページの取得には影響しません。

**辞書に入っている例（10種）**

GPTBot（OpenAI）／ClaudeBot（Anthropic）／meta-externalagent（Meta）／Amazonbot（Amazon）／AI2Bot（Allen Institute）／MistralAI-Training（Mistral AI）／KimiBot（Moonshot AI）／Reflectionbot（Reflection AI）／ElevenlabsCrawler（ElevenLabs）／RiverBot（River AI）

## 検索/RAG ―― AIが答えるときに引く索引を作る

**何をしに来るか**

AIが質問に答えるときに参照する「索引」を作るために来ます。AIの検索機能で、出典としてサイトが表示されるかどうかは、主にこの用途のボットが集めた内容で決まります。

**誤解されやすい点**

同じ「検索/RAG」でも、来るタイミングは会社によって違います。人の質問とは関係なく、先回りしてページを集めて索引にしておく動き方もあれば、人の質問に合わせて、ユーザートリガーのボットと一緒に来て周辺のページを拾っていく動き方もあります。各社の公式の説明は「検索のため」という目的までで、いつ来るかまでは書かれていません。用途の名前だけで動き方を決めつけず、実際のアクセスで確かめる必要があります。

**止めると何が起きるか**

そのAIの検索結果や回答に、出典として出にくくなります。OpenAIは、OAI-SearchBotを止めたサイトはChatGPTの検索の回答に表示されなくなると説明しています。Anthropicも、Claude-SearchBotを止めると検索用の索引に入らなくなると説明しています。

**辞書に入っている例（14種）**

OAI-SearchBot（OpenAI）／Claude-SearchBot（Anthropic）／Google-CloudVertexBot（Google）／meta-webindexer（Meta）／PerplexityBot（Perplexity）／Amzn-SearchBot（Amazon）／DuckAssistBot（DuckDuckGo）／MistralAI-Index（Mistral AI）／IbouBot（Ibou）／Kimi-SearchBot（Moonshot AI）／PetalBot（Huawei）／IsonSearchBot（Ison Search）／SofyaBot（Sofya）／KeenableBot（Keenable）

## ユーザートリガー ―― 人に頼まれたページを、その場で取りに来る

**何をしに来るか**

人がAIに「このページを読んで」と頼んだとき、または質問に答えるためにAIがその場でページを見る必要があるときに来ます。来るきっかけは人の行動です。AIが人の代わりにサイトを見に来ている、と考えると分かりやすい用途です。

**誤解されやすい点**

ボットという名前から、自動で巡回しているように思われがちですが、ユーザートリガーは巡回しません。OpenAI、Perplexity、Mistral AI、Exa、Moonshot AI（Kimi）は、自動での巡回には使わないと明記しています。ほとんどは人の依頼で来るので、この用途のアクセスは、**そのページに人の関心が向いた跡**として読めます。

ただし、きっかけがその場の人の依頼とは限らないものもあります。

- ElevenlabsBot（ElevenLabs）：顧客が自社のAIエージェントの知識としてページを登録したときと、その内容を更新するときに取りに来る
- ExaUser（Exa）：利用者のほか、ExaのAPIを使うアプリケーションの求めでも取りに来る
- meta-externalfetcher（Meta）：利用者の依頼のほか、AIエージェントの評価・改善にも使う

もう1つ知られていないのが、robots.txtの扱いです。この用途では、robots.txtに従わない場合があると明記している会社のほうが多数です。

| robots.txtの扱い（公式の説明） | 会社（ボット） |
| --- | --- |
| 従わない場合がある・基本的に無視する | OpenAI（ChatGPT-User）、Perplexity（Perplexity-User）、Google（Google-Agent、Google-GeminiNotebookなど）、Meta（meta-externalfetcher）、Amazon（Amzn-User）、Exa（ExaUser）、Moonshot AI（Kimi-User） |
| 従う | Anthropic（Claude-User）、ElevenLabs（ElevenlabsBot） |
| 記載なし | Diffbot（Diffbot-User）、Mistral AI（MistralAI-User） |

従わない側は、どの会社も「人が始めた取得だから」と理由を説明しています。

**止めると何が起きるか**

止めるということは、AIを通してそのページを見ようとした**人の依頼を断る**ことになります。Anthropicは、Claude-Userを止めると、利用者が指示した検索で見つけてもらいにくくなると説明しています。

また、上の表のとおり、多くの会社ではrobots.txtに書いただけでは止まりません。

**辞書に入っている例（13種）**

ChatGPT-User（OpenAI）／Claude-User（Anthropic）／Google-Agent（Google）／Google-GeminiNotebook（Google）／Google-NotebookLM（Google・旧名）／meta-externalfetcher（Meta）／Perplexity-User（Perplexity）／Amzn-User（Amazon）／Diffbot-User（Diffbot）／MistralAI-User（Mistral AI）／ExaUser（Exa）／Kimi-User（Moonshot AI）／ElevenlabsBot（ElevenLabs）

## 汎用クロール ―― 検索エンジンなどの索引づくり

**何をしに来るか**

検索エンジンや、公開されたデータ集のために、ウェブを広く集めて回るボットです。Googlebotやbingbotのような、昔からある検索エンジンのクローラーもここに入ります。

**誤解されやすい点**

「AIではないから関係ない」と思われがちですが、汎用クロールはAIの前提になる層です。たとえばGoogle検索のAIによる概要は、Googlebotが集めた検索の索引をもとにしています。Googlebotが来ていなければ、AIによる概要にも出ません。

**止めると何が起きるか**

その検索エンジンの検索結果に出なくなります。Googlebotを止めれば、Google検索とSearch Consoleの両方から見えなくなります。

特定の地域で主に使われている検索エンジンのボットもあります。たとえばBytespider（ByteDance）は头条搜索、Sogou web spider（Sogou）は搜狗という、中国で使われている検索エンジンのためのクローラーです。その地域を対象にしていないサイトであれば、止めても大きな問題はないと考えられます。反対に、その地域の利用者を想定顧客に含むサイトでは、止めるとその地域の検索結果に出なくなるため注意が必要です。

**辞書に入っている例（23種）**

Googlebot・GoogleOther・Google-BusinessLinkVerification（Google）／bingbot（Microsoft）／facebookexternalhit（Meta）／Applebot（Apple）／CCBot（Common Crawl）／Diffbot（Diffbot）／ExaSearchBot（Exa）／ibou-search・ibou-discovery・ibou-news・ibou-images（Ibou）／YouBot（You.com）／LinerBot（Liner）／Baiduspider（Baidu）／Bytespider（ByteDance）／Sogou web spider（Sogou）／Cotoyogi（情報・システム研究機構）／ShapBot（Parallel Web Systems）／Luxxlebot（Luxxle）／AIWebIndex（Lyrenth）／LohiSoftBot（LohiSoft）

## 広告 ―― 広告として出稿されたページの確認

**何をしに来るか**

広告として出稿されたページ（ランディングページ）を確認しに来ます。OpenAIは、OAI-AdsBotはChatGPTの広告として出稿されたページだけを訪れ、そのデータを学習には使わないと説明しています。

**誤解されやすい点**

ウェブを広く巡回するボットではありません。来るのは出稿したページだけなので、ログに出たページは、そのまま自社が出稿したページと対応します。

**止めると何が起きるか**

広告の審査や品質確認がページに届かなくなります。広告を出しているのに、セキュリティ設定などで意図せず止めてしまっている場合は、この用途のアクセスが記録されているかで確認できます。

**辞書に入っている例（3種）**

OAI-AdsBot（OpenAI）／AdsBot-Google（Google）／meta-externalads（Meta）

## 補足1：1つのボットが2つの用途を持つ場合

運営会社の説明が2つの用途にまたがっているボットがあります。

| ボット | 運営会社の説明 | 辞書での用途 |
| --- | --- | --- |
| Applebot（Apple） | Spotlight・Siri・Safariなどの検索に使う。Appleの基盤モデルの学習にも使われる場合がある | 汎用クロール |
| Amazonbot（Amazon） | 製品・サービスの改善に使う。AmazonのAIモデルの学習にも使われる場合がある | 学習専用 |
| meta-externalagent（Meta） | 基盤AIモデルの学習、またはコンテンツの索引化による製品の改善 | 学習専用 |
| PetalBot（Huawei） | Petal検索の索引。Huaweiのアシスタント・AI検索でのおすすめにも使う | 検索/RAG |

これらを止めると、両方の用途がまとめて止まります。Applebotを止めればAppleの検索にも出なくなります。

## 補足2：名前はあるが、アクセスとしては来ないもの

robots.txtに書くための名前で、実際のアクセスとしては来ないものがあります。

- **Google-Extended**：Googleの生成AIの学習に使ってよいかを指定するための名前。Googleは、専用のアクセス用の名前を持たず、クロールは既存のGoogleのボットが行うと説明しています
- **Applebot-Extended**：Applebotが集めた内容を、Appleの基盤モデルの学習に使ってよいかを指定するための名前。Appleは、Applebot-Extendedはページをクロールしないと説明しています

学習には使わせたくないが検索には出たい、という場合は、これらの名前をrobots.txtに書きます。アクセスログにこの名前が出てくることはありません。

## 補足3：ボットの名前は変わることがある

ボットの名前は、運営会社の都合で変わることがあります。たとえばGoogleのNotebookLMの取得用ボットは、**Google-NotebookLM**から**Google-GeminiNotebook**に名前が変わりました。Googleは旧名を2026年8月までのサポートとしています。

名前が変わる前後は、アクセスログに旧名と新名の両方が出てきます。サーバーやWAFの設定で、ボットの名前を指定してアクセスを止めたり通したりしている場合は、新しい名前も追加する必要があります。

## 自分のサイトで見てみる

ここまでの説明は、各社が公表している用途です。実際にどのボットがどれくらい、どのページに来ているかは、サイトによって違います。同じ用途のボットでも、来る頻度や取りに来るページの傾向は会社ごとに違います。

だからこそ、自分のサイトに何が届いているかを見ることが出発点になります。EdgeShaping Liteを入れると、AI Readyの画面で、実際にサイトに届いているAIボットを確認できます。各ボットの実際の動き方は、月次の[AIボット観測レポート](/ja/blog)で取り上げています。
