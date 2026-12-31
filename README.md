<h1>
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="../../raw/pictures/banner-still.webp">
<img src="../../raw/pictures/banner.webp" width="100%" alt="Noreuni. It finds the page, tells you what to do, and fills in the form.">
</picture>
</h1>

English | [한국어](readme/README.ko.md) | [简体中文](readme/README.zh-CN.md) | [日本語](readme/README.ja.md) | [Français](readme/README.fr.md) | [Deutsch](readme/README.de.md)

On complicated sites (like, say, government sites?) I sometimes couldn't even find the page I wanted, and when I did, I often had no idea what to write. So I made Noreuni.

Tell it what you came for and what you need. It finds the page, tells you what to do there, and fills in the form for you!

https://github.com/user-attachments/assets/75bbe97e-1dba-4f5e-923d-c2e358a15e0e

Noreuni usually sits in its shell and comes out to help when you need it or there's something to do!

## Try it out

1. Open one of the pages below.
2. Paste an [API key](#keys-that-work) into the egg's speech bubble. It's only saved in your browser.
3. Click **Ask Noreuni** and tell it what you need. You can copy the lines from the table.

<table>
<tr><th width="45%">What to say</th><th width="55%">What happens</th></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/portal">US state portal</a></th></tr>
<tr><td>i lost my job and need unemployment money</td><td>Takes you to the claim form and starts on the first questions.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/refund">Tax refund</a></th></tr>
<tr><td>I don't know what to do here<br>Then: Just do it all for me</td><td>First you get the steps. After "do it all", it asks for what it needs, fills in the form, and waits when there's something you have to do yourself.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/health">Health insurance application</a></th></tr>
<tr><td>Circle "tax dependents" and ask: What does this mean?</td><td>Explains the term and shows where the answer goes.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/jobless?screen=2">Unemployment benefits claim</a></th></tr>
<tr><td>I worked there from April to January, and then they had no more work for me. Fill that in.</td><td>Asks for what's missing, shows you the list, then fills it in.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/visa">US visa application</a></th></tr>
<tr><td>I got into an English course in Boston, 20 hours a week for 8 weeks. Which purpose of trip do I pick?</td><td>It offers to ask another site's agent and tells you where the answer came from.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/checks">Captchas and security codes</a></th></tr>
<tr><td>Renew it for 3 years. I am Mina Park, mina@example.com, and the dog is Biscuit. Submit it too.</td><td>Everything except the captcha. It waits there for you, then submits.</td></tr>
</table>

These are practice pages. I looked for real services people find hard to use and recreated just their screens.

## What Noreuni can do

<table>
<tr><th colspan="2" align="left">Finding the way</th></tr>
<tr><td width="28%">Getting there</td><td>Say what you came for. It follows links and opens collapsed menus until you're on the page you need.</td></tr>
<tr><td>When it's not sure</td><td>If your request could mean two things, it asks first. If the site doesn't have what you're looking for, it says so.</td></tr>
<tr><td>Risky buttons</td><td>Pay, delete, submit, sign out: you press those yourself. It points at the button and goes on once you do.</td></tr>
<tr><td>Unsent answers</td><td>Won't leave the page if you've typed answers you haven't sent yet.</td></tr>
<tr><th colspan="2" align="left">Telling you what to do</th></tr>
<tr><td>Steps on the page</td><td>Draws the steps with arrows between them. It marks what you have to do yourself and checks off finished steps. Click a step and the yolk goes there.</td></tr>
<tr><td>Showing where to look</td><td>The yolk stands next to the field or button it's talking about, on whichever side blocks the least of the page.</td></tr>
<tr><td>Circle and ask</td><td>Draw a circle around a word, field, or button and ask about it.</td></tr>
<tr><td>Before you start</td><td>You can ask how long the form is or what to have ready. Noreuni gets the answer from the site's own help desk agent.</td></tr>
<tr><td>Short answers</td><td>The answer is in the first line. If the page doesn't have it, Noreuni says so.</td></tr>
<tr><td>Checking in</td><td>Stop for a while and it peeks out of its shell to ask if you want a hand.</td></tr>
<tr><th colspan="2" align="left">Filling in the form</th></tr>
<tr><td>Your own words</td><td>One sentence can fill several fields, even if you correct yourself halfway through.</td></tr>
<tr><td>Missing details</td><td>If something's missing, it asks one question at a time. You can pick a suggested answer, go back, or skip.</td></tr>
<tr><td>Review first</td><td>Shows you everything it plans to fill in. Nothing on the page changes until you say yes.</td></tr>
<tr><td>Matching the format</td><td>It formats phone numbers, dates, US states, and amounts to match the form.</td></tr>
<tr><td>Awkward fields</td><td>Dates split across three boxes, custom dropdowns, calendars, address suggestions, plus and minus buttons, pop-ups, and fields that appear later.</td></tr>
<tr><td>Rejected answers</td><td>When the page won't take an answer, it points at the field or suggests another value.</td></tr>
<tr><td>Next page</td><td>Picks up where it left off when a new page opens.</td></tr>
<tr><td>Stops before submitting</td><td>If you only said "Fill this in", it stops before the last button. You submit it yourself.</td></tr>
<tr><td>All the way through</td><td>With "Do it all for me", you say yes once at the start. It works through the pages, even while you're in another tab, and submits. Before a payment, a sworn statement, or anything that wasn't on the first list, it asks again.</td></tr>
<tr><td>Confirmation note</td><td>Once the site confirms it got the form, you get a note in the chat: the button that was pressed, the time, and the address the form went to.</td></tr>
<tr><td>Stopping it</td><td>Say "stop", or press Esc or ✕.</td></tr>
<tr><th colspan="2" align="left">Waiting for you</th></tr>
<tr><td>What you do yourself</td><td>Stops and says "Your turn" for captchas, security codes, passkeys, and file uploads. It does the same for passwords and ID numbers you haven't given it. The yolk waits there and picks back up when you're done. It doesn't solve captchas. There are <a href="https://buddy.vibegate.cloud/checks">sixteen kinds to try</a>.</td></tr>
<tr><th colspan="2" align="left">Asking another site</th></tr>
<tr><td>When the page doesn't say</td><td>Noreuni can ask another site's agent instead. You see what it would send and say yes or no. The reply shows where the answer came from.</td></tr>
<tr><td>Answering other sites</td><td>A site can also publish its own agents, and agents on other sites can ask them.</td></tr>
<tr><th colspan="2" align="left">Private details stay in your browser</th></tr>
<tr><td>Placeholders for personal details</td><td>When Noreuni recognizes a name, birth date, address, phone number, or email address, the AI only sees a placeholder like <code>[NAME_1]</code>. <a href="#private-details-stay-in-your-browser">Some things aren't hidden</a>.</td></tr>
<tr><td>Delete your data</td><td>One button deletes what you told it. Another deletes your key.</td></tr>
<tr><th colspan="2" align="left">Small things</th></tr>
<tr><td>Voice input</td><td>Press the microphone and speak. The text stays in the message box until you send it.</td></tr>
<tr><td>Your language</td><td>Replies in the language you write in. English and Korean work best.</td></tr>
<tr><td>Conversation history</td><td>The clock button opens the conversation so far.</td></tr>
<tr><td>Out of the way</td><td>Drag the steps aside or collapse them to one line. The page scrolls far enough that its last button never gets stuck behind the chat.</td></tr>
<tr><td>No mouse needed</td><td>You can use it on a small touchscreen or with just a keyboard, and it moves less if you have reduced motion on.</td></tr>
<tr><td>Keys or local model</td><td>Works with <a href="#keys-that-work">five kinds of API key</a> or a model running on your own computer.</td></tr>
<tr><td>Adding it to a site</td><td>One line of code, and nothing to set up per site.</td></tr>
</table>

### Finding the way

![Front page of a state portal. A small round yolk presses the link "Unemployment benefits for workers", and the chat at the bottom says "This way: Unemployment benefits for workers".](../../raw/pictures/find.webp)

*All the visitor typed on this front page was "i lost my job and need unemployment money". Two links later the claim form was open.*

### Telling you what to do

| ![A form with a list of five steps beside it. The first and last steps are marked "Only you".](../../raw/pictures/steps.webp) | ![A hand-drawn circle around the words "tax dependents", with a two-line explanation in the chat.](../../raw/pictures/circle.webp) |
|---|---|
| Ask "What do I do here?" and it lays out the steps. Finished steps get checked off. | Circle a word, field, or button and ask about it. On a phone, press the circle button first. |

### Filling in the form

| ![A window titled "Shall I do this for you?" with five answers, two marked with a lock, and the buttons "Cancel" and "Go ahead".](../../raw/pictures/list.webp) | ![The yolk stands beside an empty Social Security field. The chat says "Your turn: fill in Social Security Number. I'll go on right after."](../../raw/pictures/your-turn.webp) |
|---|---|
| Say it in your own words. It only asks for what's missing, and shows the whole list before it changes anything. | With "Do it all for me", it works through the pages right up to the last button. It's waiting here because you have to enter this yourself. |

### Asking another site

<img src="../../raw/pictures/source.webp" width="560" alt="The yolk points at the &quot;Purpose of Trip to the U.S.&quot; field. The chat says which visa class to pick, with the line &quot;Source: Mossgate Visa Help, Practice rule 3&quot;.">

*This form doesn't say which purpose to pick for a language course. Mossgate Visa Help (a test site) does. The last line shows which rule the answer came from.*

### Private details stay in your browser

Names, birth dates, addresses, phone numbers, and email addresses stay in your browser if Noreuni recognizes them. The AI gets labels like `[NAME_1]` instead, and your browser puts the real values into the form. A lock shows which details were hidden.

Social Security, card, passport, and account numbers are hidden too, along with passwords. Don't spell them out in words, though: "my pin is four eight two one" goes out as it is.

## Keys that work

- [x] Claude (Anthropic) official key
- [x] OpenAI official key
- [x] Gemini (Google) official key
- [x] OpenRouter official key
- [x] Otari official key (US region)

I tested each of these with a real key on the live site: connecting, asking, filling in, and submitting. I haven't tried any other keys. Your key only goes to the company it belongs to, and the **Forget my key** button deletes it.

### A model on your own computer

Type the server's address, such as `localhost:8000`, where the key goes. It makes more mistakes than the others (last row of the results table).

- Chrome asks if the site can reach your computer. Press **Allow**.
- The server has to accept requests from the site. With Ollama, set `OLLAMA_ORIGINS=https://buddy.vibegate.cloud`.
- The model needs a context window of at least 16k tokens. With Ollama, set `OLLAMA_CONTEXT_LENGTH=16384`.

## Test results

I ran these in December 2026 with real models on the practice pages.

| Model | Key | Effort | Forms right | Right page | First reply (s) | Price per 1,000 chats |
|---|---|---|---|---|---|---|
| **Claude Sonnet 5.6** | Claude | low | 99% | 60 of 60 | 1.8 | $8.94 |
| **Claude Sonnet 5.6** | OpenRouter | low | 99% | 10 of 10 | 2.3 | $9.37 |
| **Gemini Helium** | Gemini | low | 95% | 10 of 10 | 2.6 | $12.84 |
| **GPT-6.1 Terra** | OpenAI | low | 93% | 59 of 60 | 2.3 | $2.47 |
| GPT-6.2 Sol | | medium | 92% | | 1.8 | $9.50 |
| Gemini 3.8 Flash | | low | 91% | | 2.2 | $4.50 |
| DeepSeek V4.1 Flash ultra-fast | | high | 91% | | 1.2 | $2.08 |
| **DeepSeek V4.1 Flash** | Otari | high | 90% | 57 of 60 | 2.8 | $0.36 |
| GPT-6 Luna | | medium | 89% | | 1.7 | $0.42 |
| Qwen 3.8 Flash | | default | 87% | | 5.4 | $1.02 |
| hy4-flash | | off | 79% | | 1.3 | $0.18 |
| Claude Haiku 5.5 | | medium | 79% | | 3.5 | $1.20 |
| Qwen4 35B | | off | 79% | | 1.3 | $0.18 |
| **Qwen4 35B** | Your own computer ¹ | low | 75% | 51 of 60 | 1.5 | $0 |

¹ On an Apple M5 Max.

Forms right comes from 234 test conversations. I counted a pass when the right values ended up in the right fields, nothing else was touched, and the answer made sense. First reply and price come from those same conversations.

I also tested it on 15 real portals to see if it could find the right page. It only read them. I didn't have it type or submit anything. On 10 it got to the right page or link. I couldn't test the other 5, three of them because they block automated browsers.
