<h1>
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="../../../raw/pictures/banner-still.webp">
<img src="../../../raw/pictures/banner.webp" width="100%" alt="Noreuni，找到你要的页面，告诉你怎么做，再把表单填了。">
</picture>
</h1>

[English](../README.md) | [한국어](README.ko.md) | 简体中文 | [日本語](README.ja.md) | [Français](README.fr.md) | [Deutsch](README.de.md)

遇到复杂的网站（比如……政府网站？），我有时候连想找的页面都找不到，找到了也常常不知道该填什么。所以我做了 Noreuni。

告诉它你来办什么、需要什么，它就会找到那个页面，告诉你在那儿该做什么，连表单也帮你填好！

https://github.com/user-attachments/assets/75bbe97e-1dba-4f5e-923d-c2e358a15e0e

Noreuni 平时待在蛋壳里，你需要它，或者有事要做的时候，它就出来帮忙！

## 试一下

1. 打开下面任意一个页面。
2. 把 [API 密钥](#能用的密钥)粘贴到蛋的对话气泡里，密钥只保存在你的浏览器里。
3. 点 **Ask Noreuni**，说你要办什么。表里的句子可以直接复制来用；页面是英文的，所以句子也是英文的。

<table>
<tr><th width="45%">跟它说什么</th><th width="55%">会发生什么</th></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/portal">美国州政府门户首页</a></th></tr>
<tr><td>i lost my job and need unemployment money</td><td>打开失业金申请表，先问前几个问题。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/refund">退税</a></th></tr>
<tr><td>I don't know what to do here<br>然后：Just do it all for me</td><td>先列出步骤。发完第二句，缺什么先问你，再把表填了，碰到只能你自己来的地方就停下等你。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/health">医保申请</a></th></tr>
<tr><td>把“tax dependents”圈起来，问：What does this mean?</td><td>解释这个词，指给你看答案填在哪一栏。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/jobless?screen=2">失业金申请</a></th></tr>
<tr><td>I worked there from April to January, and then they had no more work for me. Fill that in.</td><td>还差什么信息它会接着问，问完列张清单给你看，再填进表单。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/visa">美国签证申请</a></th></tr>
<tr><td>I got into an English course in Boston, 20 hours a week for 8 weeks. Which purpose of trip do I pick?</td><td>会问你要不要找另一个网站的智能体问一下，回答里会注明来源。</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/checks">人机验证和短信验证码页</a></th></tr>
<tr><td>Renew it for 3 years. I am Mina Park, mina@example.com, and the dog is Biscuit. Submit it too.</td><td>除了人机验证全替你做好，到那儿停下来等你，你弄完它接着提交。</td></tr>
</table>

这些都是练习页。我查了大家觉得不好用的网站，只把真实服务的界面照着做了出来。

## Noreuni 能做什么

<table>
<tr><th colspan="2" align="left">找路</th></tr>
<tr><td width="28%">一路找过去</td><td>说一声你来办什么，它就顺着链接一页页往下点，最后停在你要的那页。折叠菜单它也会打开。</td></tr>
<tr><td>拿不准先问</td><td>你说的话要是有两种意思，它会先问清楚。网站上没有你要找的东西，也会直接告诉你。</td></tr>
<tr><td>危险按钮你来按</td><td>付款、删除、提交、退出登录这几种按钮，它指给你看在哪，等你自己按完再继续。</td></tr>
<tr><td>没提交就不跳页</td><td>你在这页填了内容还没交，它不会离开。</td></tr>
<tr><th colspan="2" align="left">告诉你怎么做</th></tr>
<tr><td>步骤图</td><td>把这页要做的步骤用箭头串成一张图，哪些得你亲自操作都会标出来，做完一步打个勾。点图上的任意一步，蛋黄就跑过去。</td></tr>
<tr><td>蛋黄指给你看</td><td>说到哪个输入框或按钮，它就停在旁边，挑最不挡页面的地方。</td></tr>
<tr><td>圈出来问</td><td>词、输入框、按钮，画个圈就能问。</td></tr>
<tr><td>填表前先问问</td><td>这张表有多长、要提前准备什么，都可以问。回答来自网站自己公开的智能体。</td></tr>
<tr><td>不绕弯</td><td>第一行就是答案。页面上没写，它也会直说。</td></tr>
<tr><td>停久了探头问</td><td>你停下来一会儿没动静，它会从蛋壳里探出头，问要不要帮忙。</td></tr>
<tr><th colspan="2" align="left">填表单</th></tr>
<tr><td>照平常说就行</td><td>平时怎么说话就怎么打。一句话能填好几栏，说到一半改口也认。</td></tr>
<tr><td>缺什么问什么</td><td>一次只问一个，有选项可以直接点，想退回去或者跳过也行。</td></tr>
<tr><td>确认了再填</td><td>要写进去的东西先全列给你看，你点头之前，页面一处都不会动。</td></tr>
<tr><td>按格式写</td><td>日期、电话、美国州名、金额，表单要哪种写法，它就写成哪种。</td></tr>
<tr><td>别扭的控件</td><td>拆成三个框的日期、网页自己画的下拉列表、日历、地址补全建议、加减号按钮、弹窗，还有后面才冒出来的输入框，都能填。</td></tr>
<tr><td>表单报错</td><td>哪一栏没通过网页校验，它会指给你看，或者建议换一个值。</td></tr>
<tr><td>翻页接着办</td><td>打开新页面后，它会顺着你前面交代的事接着往下办。</td></tr>
<tr><td>只填不交</td><td>只说“Fill this in”（把这页填了），它就在最后一个按钮前停住，得你自己点提交。</td></tr>
<tr><td>一路办完</td><td>说“Do it all for me”（全帮我办完），开头同意一次，它就一页接一页往下填，你去看别的标签页也照跑，最后替你提交。碰到付款、宣誓声明，或者最初清单里没有的东西，会再问你一次。</td></tr>
<tr><td>提交记录</td><td>网站确认提交后，对话里会留一行记录：什么时候点了哪个按钮、表单发到了哪个地址。</td></tr>
<tr><td>随时叫停</td><td>说“stop”（停），或者按 Esc 或 ✕。</td></tr>
<tr><th colspan="2" align="left">等你来做</th></tr>
<tr><td>轮到你</td><td>要过人机验证、输短信验证码、用通行密钥、选文件，或者填你没告诉过它的密码和证件号，它都会说一句“Your turn”，停在旁边等你，你弄完它再接着做。人机验证它不替你过，有 <a href="https://buddy.vibegate.cloud/checks">16 种可以试</a>。</td></tr>
<tr><th colspan="2" align="left">去问别的网站</th></tr>
<tr><td>跨站问</td><td>这页找不到答案，它可以去问另一个网站的智能体。要发什么先给你看，发不发由你定，拿回来的答案会写明来源。</td></tr>
<tr><td>反过来也行</td><td>网站也能公开自己的智能体，让别的网站的智能体来问。</td></tr>
<tr><th colspan="2" align="left">私人信息留在浏览器里</th></tr>
<tr><td>先换标签</td><td>住址、电话、邮箱，只要能认准，发给 AI 的就只是 <code>[EMAIL_1]</code> 这样的标签。<a href="#私人信息留在浏览器里">有些内容不会隐藏</a>。</td></tr>
<tr><td>删记录、删密钥</td><td>一个按钮删掉你说过的话，另一个删掉你的密钥。</td></tr>
<tr><th colspan="2" align="left">小细节</th></tr>
<tr><td>语音输入</td><td>按麦克风说话，字先留在输入框里，等你自己发出去。</td></tr>
<tr><td>多种语言</td><td>你用什么语言写，它就用什么语言回。英文和韩文效果最好。</td></tr>
<tr><td>对话历史</td><td>点时钟按钮，能看到前面聊过的内容。</td></tr>
<tr><td>不挡页面</td><td>步骤图可以拖到一边，也能收成一行。页面能往下多滚一段，对话框不会挡住最底下的按钮。</td></tr>
<tr><td>不用鼠标也行</td><td>小屏幕上直接用手指就能操作，也可以只用键盘。系统里开了“减少动态效果”，这里的动画也会跟着减少。</td></tr>
<tr><td>密钥和本地模型</td><td>能用 <a href="#能用的密钥">5 种密钥</a>，也能接你自己电脑上的模型。</td></tr>
<tr><td>装到网站上</td><td>往网站里加一行代码就能用，不用给每个网站单独配置。</td></tr>
</table>

### 找路

![一个州政府门户首页，一颗圆圆的小蛋黄正点着“Unemployment benefits for workers”这个链接，底部对话框里写着“This way: Unemployment benefits for workers”。](../../../raw/pictures/find.webp)

*在首页只输入了“i lost my job and need unemployment money”，Noreuni 自己点了两个链接，就打开了申请表单。*

### 告诉你怎么做

| ![一张表单，旁边列着五个步骤，第一步和最后一步标着“Only you”。](../../../raw/pictures/steps.webp) | ![“tax dependents”这几个词外面手画了一个圈，对话框里用两行字做了解释。](../../../raw/pictures/circle.webp) |
|---|---|
| 问一句“What do I do here?”，步骤就出来了，做完的会打勾。 | 把词、输入框或者按钮圈起来就能问。手机上得先点一下画圈按钮。 |

### 填表单

| ![一个标题是“Shall I do this for you?”的窗口，里头有五条答案，其中两条带锁，底部是“Cancel”和“Go ahead”两个按钮。](../../../raw/pictures/list.webp) | ![蛋黄站在空的社会安全号码（SSN）输入框旁边，对话框写着“Your turn: fill in Social Security Number. I'll go on right after.”。](../../../raw/pictures/your-turn.webp) |
|---|---|
| 平时怎么说就怎么写。它只问还缺的，填表前会先把整张清单给你看。 | 说“Do it all for me”，它就一页页填下去，一直到最后一个按钮。不过这一栏只能本人填，所以它停在这儿等。 |

### 去问别的网站

<img src="../../../raw/pictures/source.webp" width="560" alt="蛋黄指着“Purpose of Trip to the U.S.”这一栏，对话框告诉你要选哪种签证类型，下面附着一行“Source: Mossgate Visa Help, Practice rule 3”。">

*去上语言课该选哪种出行目的，这张表上没说，Mossgate Visa Help（测试网站）上有说明。最后一行还写着答复依据的是哪条规则。*

### 私人信息留在浏览器里

住址、电话和邮箱，只有它能认准的，才会换成 `[EMAIL_1]` 这样的标签发给 AI。你的浏览器会把真正的内容填进表单，藏起来的那几项旁边有个小锁。

社会安全号码（SSN）、卡号、护照号、银行账号和密码也会隐藏。不过数字别写成文字，像“my pin is four eight two one”这样会原样发出去。

## 能用的密钥

- [x] Claude (Anthropic) official key
- [x] OpenAI official key
- [x] Gemini (Google) official key
- [x] OpenRouter official key
- [x] Otari official key （美国区）

上面这 5 种我都拿真密钥在线上试过，连接、提问、填表、提交都跑了一遍。别的密钥我没试过。哪家的密钥就只发给哪家公司，点 **Forget my key** 就能删掉。

### 自己电脑上的模型

在填密钥的地方输入本地服务的地址，比如 `localhost:8000`。本地模型比其他几种更容易出错（见结果表最后一行）。

- Chrome 会问要不要让网站访问你的电脑，点 **Allow**。
- 服务端得允许这个网站发来的请求。Ollama 设 `OLLAMA_ORIGINS=https://buddy.vibegate.cloud`。
- 上下文窗口至少要有 16k token。Ollama 设 `OLLAMA_CONTEXT_LENGTH=16384`。

## 测试结果

这些测试是我 2026 年 12 月在练习页上跑的，调的都是真实模型。

| 模型 | 密钥 | 思考<br>强度 | 表单<br>正确率 | 找对<br>页面 | 首次响应<br>（秒） | 1,000 次对话<br>费用 |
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
| Qwen 3.8 Flash | | 默认 | 87% | | 5.4 | $1.02 |
| hy4-flash | | 关 | 79% | | 1.3 | $0.18 |
| Claude Haiku 5.5 | | medium | 79% | | 3.5 | $1.20 |
| Qwen4 35B | | 关 | 79% | | 1.3 | $0.18 |
| **Qwen4 35B** | 自己的电脑 ¹ | low | 75% | 51/60 | 1.5 | $0 |

¹ 在 Apple M5 Max 上跑的。

“表单正确率”一共测了 234 次表单对话。每一栏都填对、其他地方一点没动、回答也对得上，才算通过。“首次响应（秒）”和“1,000 次对话费用”也是从这批对话里算出来的。

我还拿 15 个真实的门户网站试过，看它能不能找到页面。只让它看，没让它填，也没让它提交。10 个找到了对的页面或链接。另外 5 个没测成，其中 3 个是因为会拦自动化浏览器。
