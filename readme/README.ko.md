<h1>
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="../../../raw/pictures/banner-still.webp">
<img src="../../../raw/pictures/banner.webp" width="100%" alt="노른이. 갈 페이지를 찾고, 할 일을 짚어 주고, 양식을 채워요.">
</picture>
</h1>

[English](../README.md) | 한국어 | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Deutsch](README.de.md)

복잡한 사이트(예를 들면.. 정부 사이트?)에서는 가끔 원하는 페이지도 못 찾을 때도 있고, 찾아도 뭘 적어야 할지 막막할 때가 많았어요. 그래서 노른이(Noreuni)를 만들었어요.

무슨 일로 왔는지, 뭐가 필요한지 말하면 그 페이지를 찾고, 거기서 뭘 해야 하는지 알려주고, 양식도 알아서 채워줘요!

https://github.com/user-attachments/assets/75bbe97e-1dba-4f5e-923d-c2e358a15e0e

노른이는 평소에 껍질 안에 있다가 사용자가 필요할 때나 할 일이 생기면 도와줘요!

## 써 보기

1. 아래 페이지 중 하나를 열어요.
2. 달걀 말풍선에 [API 키](#쓸-수-있는-키)를 붙여 넣어요. 키는 브라우저에만 저장돼요.
3. **Ask Noreuni**를 누르고 필요한 걸 말해요. 표에 있는 문장은 복사해서 써도 돼요.

<table>
<tr><th width="45%">할 말</th><th width="55%">일어나는 일</th></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/portal">미국 주 포털 첫 화면</a></th></tr>
<tr><td>i lost my job and need unemployment money</td><td>실업급여 신청 양식으로 들어가서 첫 질문부터 시작해요.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/refund">세금 환급</a></th></tr>
<tr><td>I don't know what to do here<br>그다음: Just do it all for me</td><td>할 일을 순서대로 보여 줘요. 이어서 "Just do it all for me"를 보내면 필요한 걸 물어서 채우고, 직접 해야 하는 곳에서는 멈춰서 기다려요.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/health">건강보험 신청</a></th></tr>
<tr><td>"tax dependents"에 동그라미를 치고: What does this mean?</td><td>무슨 뜻인지 풀어 주고, 답 적을 칸을 가리켜요.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/jobless?screen=2">실업급여 신청</a></th></tr>
<tr><td>I worked there from April to January, and then they had no more work for me. Fill that in.</td><td>빠진 것만 물어보고, 뭘 넣을지 목록으로 먼저 보여 준 뒤 채워요.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/visa">미국 비자 신청</a></th></tr>
<tr><td>I got into an English course in Boston, 20 hours a week for 8 weeks. Which purpose of trip do I pick?</td><td>다른 사이트 에이전트한테 대신 물어봐 주겠다고 해요. 답에는 출처도 붙어요.</td></tr>
<tr><th colspan="2" align="left"><a href="https://buddy.vibegate.cloud/checks">캡차와 인증 코드 페이지</a></th></tr>
<tr><td>Renew it for 3 years. I am Mina Park, mina@example.com, and the dog is Biscuit. Submit it too.</td><td>캡차 빼고 다 한 뒤 거기서 기다렸다가, 끝나면 마저 제출해요.</td></tr>
</table>

연습용 페이지들로 구성되어 있어요. 쓰기 불편하다는 사이트를 조사해서 실제 서비스 화면만 따 왔어요.

## 노른이가 할 수 있는 일

<table>
<tr><th colspan="2" align="left">길 찾기</th></tr>
<tr><td width="28%">원하는 페이지까지</td><td>하려는 일을 말하면 링크를 눌러 가면서 필요한 페이지까지 가요. 접힌 메뉴도 열어요.</td></tr>
<tr><td>애매할 때</td><td>뜻이 두 가지로 읽히면 먼저 되물어요. 이 사이트에서 못 하는 일이면 못 한다고 하고요.</td></tr>
<tr><td>직접 누르는 버튼</td><td>결제, 삭제, 제출, 로그아웃 버튼은 직접 눌러야 해요. 노른이가 그 버튼을 가리키고 있다가, 누르면 마저 가요.</td></tr>
<tr><td>작성 중인 양식</td><td>답을 적어 놓고 아직 제출 안 했으면 다른 페이지로 안 넘어가요.</td></tr>
<tr><th colspan="2" align="left">할 일 알려 주기</th></tr>
<tr><td>할 일 순서</td><td>이 페이지에서 할 일을 단계별로 나눠 화살표로 이어 보여 줘요. 직접 해야 하는 건 따로 표시하고, 끝난 건 체크가 붙어요. 단계를 누르면 노른자가 그 자리로 가요.</td></tr>
<tr><td>덜 가리는 자리</td><td>지금 얘기하는 칸이나 버튼 옆에서 화면을 제일 덜 가리는 쪽에 붙어 있어요.</td></tr>
<tr><td>동그라미 치고 묻기</td><td>궁금한 단어나 칸, 버튼에 동그라미를 치고 물어봐요.</td></tr>
<tr><td>미리 챙길 것</td><td>양식이 얼마나 긴지, 뭘 준비해 둬야 하는지 물어도 돼요. 그 사이트가 공개해 둔 안내 에이전트가 답해요.</td></tr>
<tr><td>답변 방식</td><td>첫 줄에 답부터 적어요. 페이지에 안 나오는 건 안 나온다고 하고요.</td></tr>
<tr><td>멈춰 있으면</td><td>잠깐 손 놓고 있으면 껍질에서 고개를 빼꼼 내밀고 도울 일 없냐고 물어요.</td></tr>
<tr><th colspan="2" align="left">양식 채우기</th></tr>
<tr><td>평소 말투 그대로</td><td>그냥 말하듯 적으면 돼요. 한 문장으로 칸 여러 개를 한꺼번에 채우고, 중간에 말을 고쳐도 알아들어요.</td></tr>
<tr><td>빠진 게 있을 때</td><td>한 번에 하나씩만 물어요. 눌러서 고르는 보기도 나오고, 뒤로 가거나 건너뛰어도 돼요.</td></tr>
<tr><td>채우기 전 확인</td><td>각 칸에 뭘 넣을지 전부 먼저 보여 줘요. 확인받기 전엔 아무것도 안 바꿔요.</td></tr>
<tr><td>형식 맞추기</td><td>날짜, 전화번호, 미국 주 이름, 금액은 그 양식에 맞게 바꿔서 넣어요.</td></tr>
<tr><td>까다로운 칸들</td><td>세 칸으로 나뉜 날짜, 자체 구현한 드롭다운, 달력, 주소 자동완성, 더하기·빼기 버튼, 팝업 창, 나중에 뜨는 입력란까지 다 다뤄요.</td></tr>
<tr><td>입력 오류</td><td>넣은 값이 통과 안 되면 어느 칸이 문제인지 짚어 주거나 다른 값을 제안해요.</td></tr>
<tr><td>다음 페이지에서도</td><td>새 페이지가 열려도 시킨 일을 마저 해요.</td></tr>
<tr><td>채우기만 시킬 때</td><td>"채워 줘"라고만 하면 마지막 버튼 앞에서 멈춰요. 제출은 직접 해요.</td></tr>
<tr><td>끝까지 다 맡길 때</td><td>"다 해 줘"라고 하면 처음에 한 번만 확인받고, 페이지를 넘겨 가며 제출까지 해요. 다른 탭을 보고 있어도 돼요. 결제나 서약, 처음에 보여 준 목록에 없던 게 나오면 그 앞에서 한 번 더 물어요.</td></tr>
<tr><td>제출 기록</td><td>완료 화면이 뜨면 언제 어떤 버튼을 눌렀고 양식이 어느 주소로 갔는지 메모를 남겨요.</td></tr>
<tr><td>중간에 멈추기</td><td>"그만"이라고 하거나 Esc, ✕를 누르면 돼요.</td></tr>
<tr><th colspan="2" align="left">기다리기</th></tr>
<tr><td>직접 할 차례</td><td>캡차, 인증 코드, 패스키, 파일 첨부처럼 사람이 해야 하는 단계가 나오면 "Your turn"을 띄우고 그 자리 옆에서 기다려요. 미리 안 알려 준 비밀번호와 신분증 번호도 마찬가지고요. 끝나면 이어서 해요. 캡차는 대신 안 풀어요. <a href="https://buddy.vibegate.cloud/checks">열여섯 가지</a>를 직접 해 볼 페이지도 있어요.</td></tr>
<tr><th colspan="2" align="left">다른 사이트에 묻기</th></tr>
<tr><td>외부 에이전트에 질문</td><td>이 페이지에 답이 없으면 다른 사이트 에이전트에 물어보기도 해요. 보낼 내용을 먼저 보여 주고, 괜찮은지 물어요. 답이 오면 출처도 같이 붙어요.</td></tr>
<tr><td>다른 사이트 질문 받기</td><td>반대로 사이트에서 자체 에이전트를 공개해 두면 다른 사이트 에이전트가 와서 물어볼 수 있어요.</td></tr>
<tr><th colspan="2" align="left">개인정보는 브라우저 안에</th></tr>
<tr><td>가려서 보내기</td><td>이름, 생년월일, 주소, 전화번호, 이메일 주소인 게 확실하면 <code>[NAME_1]</code> 같은 라벨로 바꿔서 AI에 보내요. <a href="#개인정보는-브라우저-안에">안 가려지는 것들도 있어요</a>.</td></tr>
<tr><td>대화랑 키 삭제</td><td>말해 준 내용을 지우는 버튼과 키를 지우는 버튼이 따로 있어요.</td></tr>
<tr><th colspan="2" align="left">작은 것들</th></tr>
<tr><td>음성 입력</td><td>마이크를 누르고 말하면 입력란에 받아 적어요. 바로 전송되지는 않아요.</td></tr>
<tr><td>답변 언어</td><td>어느 언어로 적든 그 언어로 답해요. 영어랑 한국어가 제일 잘 돼요.</td></tr>
<tr><td>이전 대화</td><td>시계 버튼을 누르면 여태 나눈 대화가 열려요.</td></tr>
<tr><td>화면 안 가리게</td><td>할 일이 뜨는 창은 옆으로 끌어 옮기거나 한 줄로 접어 두면 돼요. 채팅창이 페이지 마지막 버튼을 가려도 조금 더 스크롤해서 누를 수 있어요.</td></tr>
<tr><td>마우스 없어도</td><td>좁은 화면에서 터치만 해도 되고, 키보드만 써도 돼요. 동작 줄이기 설정도 따르고요.</td></tr>
<tr><td>모델 고르기</td><td><a href="#쓸-수-있는-키">다섯 가지 키</a> 중 하나를 넣거나, 내 컴퓨터에 띄운 모델로 돌릴 수 있어요.</td></tr>
<tr><td>사이트에 붙일 때</td><td>코드 한 줄만 넣으면 돼요. 사이트마다 따로 손볼 설정도 없고요.</td></tr>
</table>

### 길 찾기

![주 포털 첫 화면. 작고 동그란 노른자가 "Unemployment benefits for workers" 링크를 누르고 있고, 아래 채팅창에 "This way: Unemployment benefits for workers"라고 떠 있다.](../../../raw/pictures/find.webp)

*첫 화면에 적은 건 "i lost my job and need unemployment money"뿐이에요. 링크 두 개 지나니 신청 양식이 열렸어요.*

### 할 일 알려 주기

| ![양식 옆에 다섯 단계 목록이 붙어 있고, 첫 단계와 마지막 단계에 "Only you"라고 적혀 있다.](../../../raw/pictures/steps.webp) | !["tax dependents" 글자에 손으로 그린 동그라미가 쳐져 있고, 채팅창에 두 줄로 설명이 나와 있다.](../../../raw/pictures/circle.webp) |
|---|---|
| "What do I do here?"라고 물으면 할 일 순서가 나와요. 끝난 단계엔 체크가 붙고요. | 단어나 칸, 버튼에 동그라미를 치고 물어보면 돼요. 폰에서는 동그라미 버튼부터 누르고요. |

### 양식 채우기

| ![제목이 "Shall I do this for you?"인 창. 답 다섯 개 중 둘에 자물쇠가 붙어 있고, "Cancel"과 "Go ahead" 버튼이 있다.](../../../raw/pictures/list.webp) | ![빈 주민번호 칸 옆에 노른자가 서 있고, 채팅에는 "Your turn: fill in Social Security Number. I'll go on right after."라고 적혀 있다.](../../../raw/pictures/your-turn.webp) |
|---|---|
| 평소 말하듯 적으면 빠진 것만 물어요. 양식을 채우기 전에 전체 목록부터 보여 줘요. | "Do it all for me"라고 하면 페이지를 넘기면서 마지막 버튼까지 쭉 가요. 여기서는 사람이 직접 쳐야 해서 기다리고 있어요. |

### 다른 사이트에 묻기

<img src="../../../raw/pictures/source.webp" width="560" alt="노른자가 &quot;Purpose of Trip to the U.S.&quot; 칸을 가리키고 있다. 채팅창에 어떤 비자 종류를 고를지 나와 있고, &quot;Source: Mossgate Visa Help, Practice rule 3&quot;이라는 줄도 같이 떠 있다.">

*어학 과정이면 방문 목적을 뭘로 골라야 하는지 이 양식에는 설명이 없어요. Mossgate Visa Help에는 나와 있고요(테스트 사이트). 마지막 줄에는 어느 규칙을 보고 답했는지도 적혀 있어요.*

### 개인정보는 브라우저 안에

이름, 생년월일, 주소, 전화번호, 이메일 주소인 게 확실하면 `[NAME_1]` 같은 라벨로 바꿔서 AI에 보내요. 실제 값은 브라우저가 양식에 직접 써 넣고요. 가려진 값에는 자물쇠가 붙어요.

주민번호, 카드번호, 여권번호, 계좌번호, 비밀번호도 가려요. 다만 글자로 풀어 쓰면 안 돼요. "내 핀 번호는 사 팔 이 일"처럼 적으면 그대로 나가거든요.

## 쓸 수 있는 키

- [x] Claude (Anthropic) official key
- [x] OpenAI official key
- [x] Gemini (Google) official key
- [x] OpenRouter official key
- [x] Otari official key (미국 지역)

위에 적은 건 전부 진짜 키로 하나씩 해 봤어요. 인터넷에 올려 둔 사이트에서 연결부터 질문, 양식 채우기, 제출까지 다 돌려 봤어요. 다른 키는 안 써 봤고요. 키는 발급한 회사로만 가고, **Forget my key**를 누르면 지워져요.

### 내 컴퓨터에서 돌리기

키 넣는 칸에 `localhost:8000` 같은 서버 주소를 적으면 돼요. 다른 모델보다 실수가 더 많아요(결과 표 맨 아래 줄).

- 크롬이 사이트에서 내 컴퓨터에 연결해도 되냐고 물으면 **Allow**를 눌러요.
- 서버가 이 사이트 요청을 받아 줘야 해요. Ollama라면 `OLLAMA_ORIGINS=https://buddy.vibegate.cloud`.
- 한 번에 16k 토큰은 읽을 수 있어야 해요. Ollama는 `OLLAMA_CONTEXT_LENGTH=16384`로 설정해요.

## 테스트 결과

2026년 12월에 실제 모델로 연습용 페이지에서 테스트했어요.

| 모델 | 키 | 생각<br>깊이 | 양식<br>성공률 | 맞는 페이지<br>찾기 | 첫 응답<br>(초) | 대화 1,000번<br>비용 |
|---|---|---|---|---|---|---|
| **Claude Sonnet 5.6** | Claude | low | 99% | 60번 중 60 | 1.8 | $8.94 |
| **Claude Sonnet 5.6** | OpenRouter | low | 99% | 10번 중 10 | 2.3 | $9.37 |
| **Gemini Helium** | Gemini | low | 95% | 10번 중 10 | 2.6 | $12.84 |
| **GPT-6.1 Terra** | OpenAI | low | 93% | 60번 중 59 | 2.3 | $2.47 |
| GPT-6.2 Sol | | medium | 92% | | 1.8 | $9.50 |
| Gemini 3.8 Flash | | low | 91% | | 2.2 | $4.50 |
| DeepSeek V4.1 Flash ultra-fast | | high | 91% | | 1.2 | $2.08 |
| **DeepSeek V4.1 Flash** | Otari | high | 90% | 60번 중 57 | 2.8 | $0.36 |
| GPT-6 Luna | | medium | 89% | | 1.7 | $0.42 |
| Qwen 3.8 Flash | | 기본 | 87% | | 5.4 | $1.02 |
| hy4-flash | | 끔 | 79% | | 1.3 | $0.18 |
| Claude Haiku 5.5 | | medium | 79% | | 3.5 | $1.20 |
| Qwen4 35B | | 끔 | 79% | | 1.3 | $0.18 |
| **Qwen4 35B** | 내 컴퓨터 ¹ | low | 75% | 60번 중 51 | 1.5 | $0 |

¹ Apple M5 Max에서 쟀어요.

양식 성공률은 양식 페이지에서 나눈 대화 234건으로 계산했어요. 알맞은 칸에 맞는 값을 넣고, 다른 데는 안 건드리고, 답변도 어긋나지 않아야 성공으로 쳐요. 첫 응답 시간과 대화 1,000번 비용도 같은 대화 기준이에요.

실제 포털 15곳에서 페이지를 찾아보게 테스트해 봤어요. 읽기만 하고 입력이나 제출은 안 시켰고요. 10곳에서는 맞는 페이지나 링크까지 찾아갔어요. 나머지 5곳은 테스트를 못 했어요. 그중 3곳은 자동화 브라우저를 막아 둔 곳이에요.
