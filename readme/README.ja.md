<h1>
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="../../../raw/pictures/banner-still.webp">
<img src="../../../raw/pictures/banner.webp" width="100%" alt="Noreuni。目的のページを探し、やることを教えて、フォームを埋める。">
</picture>
</h1>

[English](../README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | 日本語 | [Français](README.fr.md) | [Deutsch](README.de.md)

ややこしいサイト（たとえば…役所のサイトとか？）だと、探しているページすら見つからないことがあって、見つかっても何を書けばいいのか分からないことがよくありました。それで Noreuni（ノルニ）を作りました。

何をしに来たのか、何が必要なのかを伝えると、そのページを見つけて、そこで何をすればいいかを教えてくれて、フォームの入力までしてくれます！

https://github.com/user-attachments/assets/75bbe97e-1dba-4f5e-923d-c2e358a15e0e

Noreuni は普段は殻の中にいて、助けが必要なときや、やることが出てきたときに手伝ってくれます！

## 試してみる

1. 下のページをどれか開きます。
2. 卵の吹き出しに [APIキー](#使えるキー) を貼ります。キーはブラウザにだけ保存されます。
3. **Ask Noreuni** を押して用件を伝えます。表の文はコピーしてそのまま使えます。ページが英語なので、文も英語です。

<table>
<tr><th width="45%">伝えること</th><th width="55%">起きること</th></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/portal">米国の州ポータル（トップページ）</a></th></tr>
<tr><td>i lost my job and need unemployment money</td><td>失業給付の申請フォームまで移動して、最初の質問から始める。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/refund">税金の還付</a></th></tr>
<tr><td>I don't know what to do here<br>次に: Just do it all for me</td><td>まず手順の一覧が出る。「Just do it all for me」と続けると、必要なことを聞いてフォームを埋めていく。本人しかできないところで待つ。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/health">健康保険の申請</a></th></tr>
<tr><td>「tax dependents」を丸で囲んで聞く: What does this mean?</td><td>言葉の意味を説明して、どこに答えを入れるかも教える。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/jobless?screen=2">失業給付の申請</a></th></tr>
<tr><td>I worked there from April to January, and then they had no more work for me. Fill that in.</td><td>足りない分だけ聞き返して、一覧を出してから埋める。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/visa">米国ビザの申請</a></th></tr>
<tr><td>I got into an English course in Boston, 20 hours a week for 8 weeks. Which purpose of trip do I pick?</td><td>別サイトのエージェントに聞いてみようかと提案してくる。返答には出典が付く。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/checks">CAPTCHAと認証コードのページ</a></th></tr>
<tr><td>Renew it for 3 years. I am Mina Park, mina@example.com, and the dog is Biscuit. Submit it too.</td><td>CAPTCHA以外は全部済ませて、CAPTCHAのところで待つ。こちらが解くと送信する。</td></tr>
</table>

どれも練習用のページです。使いにくいと言われているサイトを調べて、実際のサービスの画面だけをまねて作りました。

## Noreuniにできること

<table>
<tr><th colspan="2" align="left">ページを探す</th></tr>
<tr><td width="28%">リンクをたどる</td><td>用件を伝えると、目的のページに着くまでリンクを次々に押していく。閉じているメニューも開く。</td></tr>
<tr><td>迷ったら聞く</td><td>用件が2通りに取れるときは先に聞く。サイトに無いなら無いと言う。</td></tr>
<tr><td>大事なボタンは自分で</td><td>支払い、削除、送信、サインアウトのボタンは自分で押す。黄身はそのボタンを指して待っていて、こちらが押すと続きに進む。</td></tr>
<tr><td>入力中は離れない</td><td>入力した内容をまだ送信していないときは、別のページへ移動しない。</td></tr>
<tr><th colspan="2" align="left">やることを教える</th></tr>
<tr><td>手順図を出す</td><td>そのページでやることを順番に矢印でつないで表示する。本人しかできない箇所には印が付き、終わったところにはチェックが入る。各項目を押すと、黄身がそこまで移動する。</td></tr>
<tr><td>欄の隣に立つ</td><td>説明している入力欄やボタンの横に黄身が立つ。なるべくページの中身が隠れない場所を選ぶ。</td></tr>
<tr><td>丸で囲んで聞く</td><td>言葉でも欄でもボタンでも、丸で囲んでそのまま聞ける。</td></tr>
<tr><td>入力を始める前に</td><td>フォームがどれくらい長いか、先に何を用意しておけばいいかも聞ける。答えるのは、サイト側が公開している案内用のエージェント。</td></tr>
<tr><td>結論から答える</td><td>答えは1行目に出す。ページに書いてなければ、書いてないと言う。</td></tr>
<tr><td>止まると顔を出す</td><td>しばらく手が止まると、殻からのぞいて手伝おうかと聞いてくる。</td></tr>
<tr><th colspan="2" align="left">フォームを埋める</th></tr>
<tr><td>いつもの言葉でいい</td><td>普段の話し方のままで大丈夫。一文で複数の欄が埋まるし、途中で言い直しても拾う。</td></tr>
<tr><td>足りない分だけ聞く</td><td>抜けている項目は1つずつ聞く。押して選べる候補も出る。前に戻ったり、飛ばしたりもできる。</td></tr>
<tr><td>入力前に確認</td><td>これから入れる内容を全部まとめて見せる。OKを出すまでフォームは書き換わらない。</td></tr>
<tr><td>書式を合わせる</td><td>日付、電話番号、米国の州名、金額はそのフォームの書式に合わせて入れる。</td></tr>
<tr><td>くせのある入力欄</td><td>3つの枠に分かれた日付欄や、あとから出てくる欄も埋める。サイト独自のドロップダウンやカレンダー、住所の候補、ポップアップ、＋と−のボタンも操作できる。</td></tr>
<tr><td>はじかれたとき</td><td>ページ側が値を受け付けないときは、その欄を指すか、別の値を提案する。</td></tr>
<tr><td>ページが切り替わっても</td><td>新しいページが開いたら、頼んでおいた作業をそのまま続ける。</td></tr>
<tr><td>送信は自分で</td><td>「Fill this in」（これを埋めて）と頼んだだけなら、最後のボタンの手前で止まる。送信ボタンは自分で押す。</td></tr>
<tr><td>最後まで任せる</td><td>「Do it all for me」（全部やって）なら、最初に1回OKを出すだけ。別のタブを見ていても、ページを順に進めて入力から送信まで済ませる。支払いや宣誓の前と、最初の一覧になかった項目が出てきたときは、もう一度確認する。</td></tr>
<tr><td>送信の記録</td><td>サイトに送信完了と出たら、いつどのボタンを押して、どのアドレスに送ったかをチャットに残す。</td></tr>
<tr><td>途中で止める</td><td>「stop」（止めて）と言うか、Esc か ✕ を押す。</td></tr>
<tr><th colspan="2" align="left">本人の番を待つ</th></tr>
<tr><td>自分でやる場面</td><td>CAPTCHAや認証コード、パスキー、ファイル選択のところでは「Your turn」と出るので、自分で済ませる。伝えていないパスワードやID番号も同じ。黄身はすぐ横で待っていて、終わったら続きをやる。CAPTCHAは解かない。<a href="https://buddy.vibegate.cloud/checks">16種類を試せるページ</a>がある。</td></tr>
<tr><th colspan="2" align="left">別のサイトに聞く</th></tr>
<tr><td>よそのエージェントに聞く</td><td>見ているページに答えが無いときは、別サイトのエージェントに聞ける。送る内容を先に見せて、送っていいか確認する。返ってきた答えには出典が付く。</td></tr>
<tr><td>よそからの質問も受ける</td><td>サイト側でも自前のエージェントを公開していて、別サイトのエージェントから聞かれたら答えられる。</td></tr>
<tr><th colspan="2" align="left">個人情報はなるべく外に出さない</th></tr>
<tr><td>ラベルに置き換える</td><td>住所、電話番号、メールアドレスだと確実に判別できた部分は、<code>[EMAIL_1]</code> などのラベルに置き換えてからAIに送る。<a href="#個人情報はなるべく外に出さない">隠れないものもある</a>。</td></tr>
<tr><td>会話とキーを消す</td><td>伝えた内容を消すボタンと、キーを消すボタンが別々にある。</td></tr>
<tr><th colspan="2" align="left">細かいところ</th></tr>
<tr><td>声で入力</td><td>マイクを押して話すと入力欄に文字が入る。送信するまではそのまま残る。</td></tr>
<tr><td>言語を合わせる</td><td>こちらが入力した言語で返事をする。一番うまく動くのは英語と韓国語。</td></tr>
<tr><td>これまでの会話</td><td>時計のボタンで、ここまでのやり取りが開く。</td></tr>
<tr><td>手順図をよける</td><td>手順図は端へドラッグしたり、1行にたたんだりできる。ページの一番下にあるボタンがチャットに隠れても、スクロールすれば押せる。</td></tr>
<tr><td>マウスなしでも</td><td>画面が狭くてもタッチだけで使えるし、キーボードだけでも操作できる。アニメーションを減らす設定にも対応している。</td></tr>
<tr><td>キーか手元のモデル</td><td><a href="#使えるキー">5種類のキー</a>か、自分のパソコン上のモデルで動く。</td></tr>
<tr><td>入れるのは1行だけ</td><td>コード1行でサイトに載る。サイトごとの設定はいらない。</td></tr>
</table>

### ページを探す

![州ポータルのトップページ。丸くて小さい黄身が「Unemployment benefits for workers」のリンクを押しており、下部のチャットに「This way: Unemployment benefits for workers」と出ている。](../../../raw/pictures/find.webp)

*トップページで打ったのは「i lost my job and need unemployment money」だけ。リンクを2つたどって申請フォームが開いた。*

### やることを教える

| ![フォームの横に5つの手順が並んでいて、最初と最後に「Only you」の印が付いている。](../../../raw/pictures/steps.webp) | ![「tax dependents」の周りに手書きの丸があり、チャットが2行で説明している。](../../../raw/pictures/circle.webp) |
|---|---|
| 「What do I do here?」（ここで何をすればいい？）と聞くと手順が出る。終わった項目にはチェックが付く。 | 言葉や欄、ボタンを丸で囲んで質問できる。スマホなら先に丸ボタンを押す。 |

### フォームを埋める

| ![見出しが「Shall I do this for you?」の小窓。5つの答えのうち2つに鍵マークが付いていて、「Cancel」と「Go ahead」のボタンがある。](../../../raw/pictures/list.webp) | ![空の社会保障番号（SSN）の欄の隣に黄身が立っている。チャットには「Your turn: fill in Social Security Number. I'll go on right after.」と出ている。](../../../raw/pictures/your-turn.webp) |
|---|---|
| 自分の言葉で話せば、足りない分だけ聞き返してくる。フォームを書き換える前に一覧を全部見せる。 | 「Do it all for me」と頼むと、次のページもその次のページも埋めて、最後のボタンまで進む。ここは本人しか入力できないので、黄身は待っている。 |

### 別のサイトに聞く

<img src="../../../raw/pictures/source.webp" width="560" alt="「Purpose of Trip to the U.S.」の欄を黄身が指している。チャットは選ぶべきビザの種類を答え、「Source: Mossgate Visa Help, Practice rule 3」の1行を添えている。">

*語学コースでどの渡航目的を選べばいいかは、このフォームには書いてない。Mossgate Visa Help（テスト用サイト）には載っている。最後の行に、どのルールをもとに答えたかも出る。*

### 個人情報はなるべく外に出さない

住所、電話番号、メールアドレスだと確実に判別できた部分は、`[EMAIL_1]` のようなラベルに置き換えてからAIに送ります。元の内容をフォームに入力するのはブラウザ側です。隠した項目には鍵マークが付きます。

社会保障番号（SSN）、カード番号、パスポート番号、口座番号、パスワードも隠します。ただし、番号は数字で書いてください。「my pin is four eight two one」のように単語で書くと、隠れずにそのままAIに届いてしまいます。

## 使えるキー

- [x] Claude (Anthropic) official key
- [x] OpenAI official key
- [x] Gemini (Google) official key
- [x] OpenRouter official key
- [x] Otari official key （米国リージョン）

ここに並べた5種類はすべて、公開しているサイトで実際のAPIキーを使って、接続、質問、フォーム入力、送信まで試しました。ほかは試していません。キーは発行元の会社にしか送りませんし、**Forget my key** を押せば消せます。

### 自分のパソコンのモデル

キーを入れる欄に `localhost:8000` のようなサーバーのアドレスを打ちます。ほかより間違いが多いです（結果の表の一番下の行）。

- サイトから自分のパソコンへつないでいいか Chrome が聞いてくるので、**Allow** を押します。
- サーバーがサイトからの接続を受け入れるようにします。Ollama なら `OLLAMA_ORIGINS=https://buddy.vibegate.cloud`。
- コンテキスト長は16kトークン以上必要です。Ollama なら `OLLAMA_CONTEXT_LENGTH=16384`。

## テスト結果

2026年12月に、練習用のページで各モデルを実際に動かして計測しました。

| モデル | キー | 思考の<br>強さ | フォーム<br>成功率 | 目的ページ<br>到達 | 最初の返答<br>（秒） | 1,000会話の<br>料金 |
|---|---|---|---|---|---|---|
| **Claude Sonnet 5.6** | Claude | low | 99% | 60/60 | 1.8 | $8.94 |
| **Claude Sonnet 5.6** | OpenRouter | low | 99% | 10/10 | 2.3 | $9.37 |
| **Gemini Helium** | Gemini | low | 95% | 10/10 | 2.6 | $12.84 |
| **GPT-6.1 Terra** | OpenAI | low | 93% | 59/60 | 2.3 | $2.47 |
| GPT-6.2 Sol | | medium | 92% | | 1.8 | $9.50 |
| Gemini 3.8 Flash | | low | 91% | | 2.2 | $4.50 |
| DeepSeek V4.1 Flash ultra-fast | | high | 91% | | 1.2 | $2.08 |
| **DeepSeek V4.1 Flash** | Otari | high | 90% | 57/60 | 2.8 | $0.36 |
| GPT-6 Luna | | medium | 89% | | 1.7 | $0.42 |
| Qwen 3.8 Flash | | 既定 | 87% | | 5.4 | $1.02 |
| hy4-flash | | オフ | 79% | | 1.3 | $0.18 |
| Claude Haiku 5.5 | | medium | 79% | | 3.5 | $1.20 |
| Qwen4 35B | | オフ | 79% | | 1.3 | $0.18 |
| **Qwen4 35B** | 自分のパソコン ¹ | low | 75% | 51/60 | 1.5 | $0 |

¹ Apple M5 Max で計測。

「フォーム成功率」は、フォームに関するやり取り234件で測りました。正しい欄に正しい値が入り、ほかに何も触らず、返答も合っていたものの割合です。「最初の返答（秒）」と「1,000会話の料金」も、この234件から出しています。

実際のポータル15サイトでも、ページを探せるか試しました。読むだけで、入力や送信はさせていません。10サイトでは目的のページか、そこへのリンクまでたどり着きました。残り5サイトは試せませんでした。うち3サイトは、自動操作のブラウザをブロックしているためです。
