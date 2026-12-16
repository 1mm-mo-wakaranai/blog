---
title: "【Chrome 159】2週で500件超の脆弱性を修正 159.0.8154.107以上か確かめよう（手元はまだ158のままだった）"
date: 2026-12-16
tags: ["Chrome", "Edge", "セキュリティ", "初心者向け"]
description: "Googleは12月8日にChrome 159（273件修正）を、12月15日にはさらに236件を直す更新（159.0.8154.107／.108）を出しました。深刻度「緊急」は合わせて28件です。攻撃に使われたという報告はありません。手元のChromeがまだ158のままだった結果と、Edgeの状況、確かめ方・更新のしかたをまとめました。"
answer: "Googleは2026年12月8日（米国時間）に**Chrome 159**を公開して273件の脆弱性を直し、1週間後の**12月15日**には、さらに**236件**を直す更新 **159.0.8154.107／.108**（Windows・Mac）を出しました。深刻度が最も高い「**緊急**」は、それぞれ**6件と22件**です。どちらも**攻撃に使われたという報告はありません**。12月16日に手元のWindows 11で確かめると、Chromeは**158.0.8127.109のまま**で、159にもなっていませんでした。Edgeは12月10日の**159.0.4402.55**でしたが、Microsoftは12月15日の修正を取りこんだ版を**準備中**としています。`chrome://settings/help` を開いて更新し、［**再起動**］を押しましょう。"
checked: "2026-12-16"
faq:
  - q: "どれくらい危ないですか？"
    a: "2回の更新で「緊急」が合わせて28件あります。ただ、Googleの発表にはどちらも、攻撃に使われているという記載はありません。数がとても多いので、早めに更新しておくと安心です。"
  - q: "12月5日の記事で158.0.8127.107に更新しました。それでも必要ですか？"
    a: "必要です。Chrome 159と12月15日の更新は、それとは別の不具合を直しています。159.0.8154.107以上にしてください。"
  - q: "Chrome 159で何か新しくなりましたか？"
    a: "セーフ ブラウジングを「保護強化」にしている人は、AIが表示中のページの画面も見て、詐欺サイトかどうかを判断するようになりました。"
  - q: "Edgeは大丈夫ですか？"
    a: "Edgeは12月10日に159.0.4402.55が出ています。12月15日のChromeの修正については、Microsoftが「修正を準備中」としています。出たら［設定］→［Microsoft Edge について］で更新してください。"
  - q: "スマホのChromeは？"
    a: "Android版の159.0.8154.107も12月15日から順番に配られています。Google Playストアで［Chrome］を開き、［更新］があれば押しましょう。"
draft: false
cover:
  image: "images/cover.png"
  alt: "Chrome 159 159.0.8154.107以上か確かめよう"
  relative: true
  hidden: false
---
## この記事で分かること
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
またChromeの更新！？この前やったばっかりな気がする…。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
今回は2週続けて大きな更新が出たんだ。合わせて500件以上直してる。このパソコンを見たら、まだ1つ前のChrome 158のままだったよ。確かめ方を説明するね。
{{< /chat >}}
![今回の更新のポイント](images/point-overview.png)
こんなことが気になっていませんか？
- どんな更新が出たの？
- 自分のChromeは直っている？
- 何をすればいいの？
この記事は、[窓の杜の記事](https://forest.watch.impress.co.jp/docs/news/2163049.html)、[Chrome Geekの記事](https://www.chromegeek.com/chrome-159-security-update-236-fixes/)、[Microsoft Edgeのセキュリティ更新情報](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security)をもとにまとめています（2026年12月16日に確認）。
## 何が出たの？
| 項目 | 12月8日 | 12月15日 |
|------|------|------|
| 版（Windows・Mac） | 159.0.8154.58／.59 | **159.0.8154.107／.108** |
| 直した数 | 273件 | **236件** |
| 深刻度「緊急」 | 6件 | **22件** |
| 実際の攻撃 | 記載なし | 記載なし |
| Android | － | 159.0.8154.107 |
{{< ad >}}
### 12月15日の更新は、AIが見つけた不具合が半分以上
12月15日の236件のうち、**132件**はAnthropicの研究者が見つけたもので、一部はClaudeの助けを借りています。OpenAIのCodex Securityが見つけたものも12件あります。

AIで見つかる脆弱性が急に増えていて、Chromeの更新も**1回あたりの数が大きく**なっています。前回の[Chrome 158の229件の記事](/posts/chrome-158-229-fixes-2026-12/)から、2週間で新しい修正がこれだけ出ました。
### Chrome 159の新しい機能
セーフ ブラウジングを「**保護強化**」にしていると、AIが**表示中のページの画面も見て**、詐欺サイトかどうかを判断するようになりました。セーフ ブラウジングの設定は、[ブラックフライデーの偽サイトの記事](/posts/black-friday-phishing-2026/)で確かめ方を紹介しています。
## 手元のChromeとEdgeを確かめてみた
2026年12月16日に、このWindows 11のパソコンで、ChromeとEdgeのファイルの版と、Chromeのフォルダの中を確かめました。
```powershell
(Get-Item "$env:ProgramFiles\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
(Get-ChildItem "$env:ProgramFiles\Google\Chrome\Application" -Directory).Name
(Get-Item "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe").VersionInfo.ProductVersion
```
結果は次の通りです。
```text
158.0.8127.109
158.0.8127.109
SetupMetrics
159.0.4402.55
```
- Chromeは **158.0.8127.109**。12月8日に出た**159にもなっていなかった**
- フォルダに新しい版は**届いていなかった**
- Edgeは **159.0.4402.55**（12月10日版）。12月15日の修正を取りこんだ版は、Microsoftが**準備中**
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
1週間以上たってるのに、まだ158なんだ…。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
新しいメジャー版は、とくにゆっくり配られることがあるんだ。自分で「Chromeについて」を開くと、その場で取りに行ってくれるよ。
{{< /chat >}}
## 更新のしかた
![Chromeを更新する流れ](images/step-update.png)
### ステップ1: 「Chromeについて」を開く
アドレスバーに次のように入れて開きます。
```text
chrome://settings/help
```
右上の［︙］→［ヘルプ］→［Google Chrome について］でも開けます。
### ステップ2: 更新を待つ
開くと、その場で新しい版を確かめてダウンロードします。
### ステップ3: 再起動する
［**再起動**］ボタンを押します。開いていたタブは、ふつう元に戻ります。
### ステップ4: バージョンを確かめる
もう一度 `chrome://settings/help` を開いて、**159.0.8154.107 以上**になっていれば完了です。
## EdgeやスマホのChromeは？
| ブラウザ | 修正版 |
|------|------|
| Chrome（Windows・Mac） | 159.0.8154.107／.108 |
| Chrome（Android） | 159.0.8154.107 |
| Chrome 長期サポート版（会社向け） | 156.0.8078.157 |
| Edge | 159.0.4402.55（12月10日）。12月15日分は準備中 |

- **Edge**：［設定］→［Microsoft Edge について］で確かめる。新しい版が出たら更新する
- **Android版Chrome**：Google Playストアで［Chrome］→［更新］。数日かけて配られます
- **Chromebook**：まだChrome 158のままで、あとのChromeOSの更新で届く予定です
{{< faq >}}
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
chrome://settings/help を開いて、再起動。159.0.8154.107以上ならOK、だね！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
その通り。最近は毎週のように出てるから、週に1回は開いてみるくせをつけようね。
{{< /chat >}}
## まとめ
- Googleは12月8日にChrome 159（273件修正）、12月15日に159.0.8154.107／.108（236件修正）を公開
- 「緊急」は6件と22件。どちらも攻撃に使われた記載はない
- 12月15日の修正の半分以上は、Anthropicの研究者が見つけたもの
- 手元のChromeは158.0.8127.109のままで、159にもなっていなかった
- Edgeは159.0.4402.55。12月15日分の修正はMicrosoftが準備中
---
### あわせて読みたい
- [【Chrome】229件の脆弱性を修正 158.0.8127.107以上か確かめよう（手元のChromeはまた古いままだった）](/posts/chrome-158-229-fixes-2026-12/)
- [【12月のWindows更新】過去最多の1,300件超を修正 KB5135566はBluetoothの通話に不具合も（手元は1回失敗して再起動待ちだった）](/posts/patch-tuesday-2026-12/)
