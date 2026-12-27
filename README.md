# PoE2 시세 확인 (Poe2PriceCheck)

**[소개 페이지](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/)** · [English](#english)

Path of Exile 2 에서 아이템에 마우스를 올리고 **Ctrl+E** 를 누르면, 거래소의 비슷한 매물을 찾아 시세를 작은 창으로 보여 주는 무료 프로그램입니다.

![시세 창](images/overlay-ko.png)

## 기능
- 대표 가격 · 가격 범위 · 신뢰도 — 바로 살 수 있는 즉시 구입 매물 기준 (직접 거래까지 찾으면 유독 낮은 의심 매물은 뺌)
- 매물 목록 — 판매자가 올린 값 그대로, 줄에 마우스를 올리면 매물 상세
- 검색 조건 — 체크와 최소·최대값을 바꾸면 자동 재검색, 아이템을 새로 조회하면 다시 기본 조건
- 화폐류 7일 가격 그래프와 날짜별 거래량
- 내 매물 시세표 — 보관함 탭을 고르면 거기에 올려 둔 내 아이템을 시세와 비교
- 카카오 서버 · 글로벌 서버, 한국어 · 영어 화면 (윈도우 언어에 따라 자동)
- 프로그램 안에서 업데이트

## 받기
1. [최신 릴리스](../../releases/latest)에서 `Poe2PriceCheck.exe` 를 받습니다. (설치 없음 · Windows 10/11)
2. 원하는 폴더에 두고 실행합니다. 업데이트하면 이전 버전 파일이 옆에 남으므로 전용 폴더를 하나 만들어 두는 것이 좋습니다.
3. 처음 실행할 때 "Windows의 PC 보호" 화면이 뜨면 "추가 정보" → "실행". 서명이 없는 프로그램이라 뜨는 화면입니다.
4. 안내 창이 뜨고, 작업 표시줄 오른쪽 알림 영역에 돋보기 아이콘이 생깁니다.

이미 쓰고 있다면 0.9.29부터는 새 버전이 자동으로 설치됩니다. 그 전 버전은 설정(창 오른쪽 위, 0.9.24까지는 톱니 · 이후 조절 막대 아이콘) 오른쪽 아래의 **업데이트** 단추로 받습니다.

## 쓰는 법
1. 게임을 "창 모드 전체 화면"으로 둡니다.
2. 아이템에 마우스를 올리고 **Ctrl+E**. (설정에서 다른 키로 변경)
3. 큰 숫자가 보통 가격, 그 아래가 매물 목록, 그 아래가 검색 조건입니다. 체크나 수치를 바꾸면 다시 검색합니다.
4. 닫기 = Esc 또는 ✕. 게임 화면을 눌러도 닫히지 않습니다.
5. 설정(조절 막대 아이콘) = 서버 · 리그 · 단축키 · 게임 실행 시 자동 실행.
6. 시장 · 내 매물 시세표 · 빌드 · 사냥 비교 = 알림 영역 아이콘 우클릭 → 도구.
7. 완전히 끄기 = 알림 영역 아이콘 우클릭 → 종료.

전체 설명은 [사용법.txt](사용법.txt)에 있습니다.

## 이 프로그램이 하는 일
- **읽는 것**: 클립보드에 글이 복사될 때마다 읽어서 게임의 아이템 글인지 확인합니다. 아이템 글이 아니면 쓰지 않고, 파일에 저장하거나 밖으로 보내지도 않습니다. (단축키로 조회한 뒤 클립보드를 되돌리려고, 마지막으로 복사한 글 하나를 켜져 있는 동안 메모리에만 둡니다.) 게임 화면은 단축키를 한 번 누를 때, 그리고 캐릭터 창(C)이나 소지품 창(I)을 여는 키를 누를 때 최대 한 번 읽고, 저장하거나 보내지 않습니다. 게임의 설정 파일과 아이템 필터 파일도 읽습니다. 게임 기록 파일은 사냥 비교를 시작한 뒤, 캐릭터 창이나 소지품 창을 열 때, AI 질문을 보낼 때만 지역 줄을 읽고(현재 지역과 캐릭터 변경 확인), 대화 줄은 쓰지 않습니다. 캐릭터 이름은 저장하지도 보내지도 않습니다. 게임 메모리와 통신은 읽지 않습니다.
- **보내는 곳**: 거래소(poe.kakaogames.com 또는 pathofexile.com) — 검색 조건, GGG 공개 자료 서버(web.poecdn.com 등) — 화폐·재료 거래 기록과 아이템 그림 받기, GitHub — 새 버전 확인과 새로 생긴 화폐의 이름, 제작자의 AI 서버(Cloudflare) — **AI 질문을 보낼 때만** 질문 · 바로 앞의 문답 · 아이템 옵션 · 시세 창의 값 · 내 캐릭터(직업 · 레벨 · 능력치 · 저항 · 생명력 · 정신력 · 장비)와 현재 지역 · 첨부한 이미지(보이는 그대로) · 무작위 설치 번호. 판매자와 계정 이름은 보내지 않습니다. 답변은 Cloudflare · Anthropic · OpenAI의 AI 가운데 하나 이상이 만들며, 설치 번호 대신 날마다 바뀌는 값을 보냅니다. 보낸 내용은 AI 학습에 쓰지 않습니다. 제작자의 서버는 질문과 답변을 저장하지 않고, Anthropic과 OpenAI는 보통 30일 안에 삭제합니다(규정 위반이 의심되는 내용은 더 오래 보관할 수 있음). 하루 횟수를 세는 데 설치 번호와 접속 주소를 되돌릴 수 없게 바꾼 값만 이틀 동안 둡니다(서버의 복구 기록에는 최대 30일). 그 밖의 곳으로는 아무것도 보내지 않습니다. 거래소로 가는 요청에는 프로그램 이름 · 버전과 문의 주소(이 저장소)가 함께 갑니다.
- **로그인 없음**: 계정 비밀번호 · 세션 쿠키를 묻지도 쓰지도 않습니다. "내 매물 시세표"는 입력한 계정 이름으로 공개된 매물만 검색합니다.
- **게임 입력**: 게임에 보내는 입력은 복사 키(Ctrl+C) 한 번뿐입니다. 옵션 등급이 함께 오지 않으면 다음부터 고급 복사 키(Ctrl+Alt+C)로 보냅니다. Ctrl+E(또는 설정에서 정한 단축키)를 한 번 누를 때 한 번만 보내고, 그 밖의 키·마우스 입력은 보내지 않습니다.
- **관리자 권한**: 게임이 관리자 권한으로 도는 경우(카카오판)에만 윈도우 허용 창을 띄워 관리자 권한으로 다시 켜집니다. 그래야 복사가 게임에 닿습니다. 처음 한 번 허용하면 다음부터는 허용 창 없이 켜집니다.
- **저장하는 곳**: `%APPDATA%\Poe2PriceCheck` (설정 · 거래소 데이터). 지울 때는 설정에서 자동 실행을 끄고 프로그램을 종료한 뒤, 실행 파일(옆에 남은 이전 버전 포함)과 이 폴더를 지웁니다. 관리자 권한을 허용한 적이 있으면 작업 스케줄러의 `Poe2PriceCheck Elevated` 작업도 지웁니다.
- 거래소 요청 한도를 지킵니다. 한도에 가까워지면 검색을 잠시 늦춥니다.

## 밴될 수 있나요?
안전을 보장할 수 없습니다. GGG는 외부 도구를 승인하거나 허용된다고 확인해 주지 않으며, 이 프로그램도 승인받지 않았습니다. 매물 검색에 쓰는 거래소 API는 GGG 개발자 문서에 실린 공식 API가 아닙니다.

위험을 줄이려고 지키는 것: 키 한 번에 복사 한 번만 보냄 · 자동 조작 없음 · 화면은 키 한 번에 최대 한 번만 읽음 · 게임 메모리와 통신을 읽지 않음 · 거래소 요청 한도를 지킴. 그래도 걱정된다면 쓰지 않는 것이 가장 안전합니다.

## 알아 둘 점
- 팬이 만든 프로그램입니다. Grinding Gear Games · 카카오게임즈와 관계가 없고, 승인받은 프로그램이 아닙니다. 사용에 따른 책임은 사용자에게 있습니다.
- This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
- 거래소 사이트가 바뀌면 한동안 동작하지 않을 수 있습니다.
- 문의 · 오류 제보: [Issues](../../issues)

## 후원
프로그램이 도움이 됐다면 창 왼쪽 아래의 "☕ 개발자에게 커피 한잔"으로 응원해 주세요.

---

<a name="english"></a>
# PoE2 Price Check (Poe2PriceCheck)

**[Website](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/en/)**

A free price-check tool for Path of Exile 2. Hover an item in game, press **Ctrl+E**, and a small window shows what similar items are listed for on the trade site.

![Price window](images/overlay-en.png)

## Features
- Typical price, price range and a confidence rating — based on instant buyout listings (if you include in-person trades, suspiciously cheap ones are left out)
- Listings shown at the price the seller set; hover a row for item details
- Search filters — toggle a stat or edit min/max and it searches again; the next lookup starts from the default filters
- 7-day price chart and daily trade volume for currency items
- My listings — pick a stash tab and price-check the items you listed in it
- Global and Kakao (Korea) realms; English and Korean UI, chosen from your Windows language
- Updates from inside the app

## Download
1. Get `Poe2PriceCheck.exe` from the [latest release](../../releases/latest). (No installer · Windows 10/11)
2. Put it in a folder of its own and run it. Updates keep the previous version next to it.
3. If "Windows protected your PC" appears, choose "More info" → "Run anyway". The app is not code-signed.
4. A small window appears and a magnifier icon is added to the notification area.

Already using it? From 0.9.29 on, new versions install themselves. On older versions, use the **Update** button at the bottom right of Settings (top right of the window: a gear up to 0.9.24, sliders after that).

## How to use
1. Run the game in "Windowed Fullscreen".
2. Hover an item and press **Ctrl+E**. (You can change the key in Settings)
3. The big number is the typical price; below it are the listings, then the search filters. Change a filter and it searches again.
4. Close with Esc or ✕. Clicking the game does not close it.
5. Settings (sliders icon): realm, league, hotkey, start with the game.
6. Market, My listings, Build and Hunt comparison: right-click the notification area icon → Tools.
7. Quit: right-click the notification area icon → Exit.

## What it does and does not do
- **Reads**: each text copied to the clipboard, to check whether it is item text from the game. Anything else is ignored, never saved to disk and never sent. (The last copied text is kept in memory while the app runs, so the clipboard can be put back after a hotkey lookup.) The game screen is read at most once each time you press the hotkey or the keys that open the character panel (C) or inventory (I), and is never saved or sent. It also reads the game's config and item filter files, and the area lines of the game's log file only after you start Farming comparison, when you open those panels or when you submit an Ask AI question (to tell the current area and a change of character; chat lines are not used). Your character's name is neither stored nor sent. It does not read game memory or network traffic.
- **Sends**: search filters to the trade site (pathofexile.com or poe.kakaogames.com), requests for currency exchange records and item pictures to GGG's public data servers (web.poecdn.com and others), and update checks and names of newly added currency to GitHub. **Only when you use Ask AI**, your question, the previous question and answer, the item's modifiers, the values in the window, your character (class, level, attributes, resistances, life, spirit and gear) and current area, the attached picture (as is) and a random installation ID go to the author's AI server (Cloudflare). Seller and account names are not sent. Answers are made by one or more AI services from Cloudflare, Anthropic and OpenAI, which get a value that changes every day instead of the installation ID and do not use it for training. The author's server does not store questions or answers. Anthropic and OpenAI normally delete them within 30 days (content suspected of breaking their rules may be kept longer). To count daily questions, irreversible hashes of the install ID and network address are kept for two days (up to 30 days in recovery logs). Nothing else. Requests to the trade site carry the app name, version and a contact address (this repository).
- **No login**: it never asks for or uses your password or session cookie. "My listings" searches public listings by the account name you type.
- **Game input**: the only input it sends to the game is one copy keystroke (Ctrl+C). If mod tiers are missing from the copied text, it uses the advanced copy (Ctrl+Alt+C) from the next press on. It sends one per press of Ctrl+E (or of the hotkey you set), and no other key or mouse input.
- **Administrator rights**: requested only when the game itself runs as administrator, so the copy reaches the game. After you allow it once, it starts without asking.
- **Stores**: settings and trade data in `%APPDATA%\Poe2PriceCheck`. To remove the app, turn off auto-start in Settings and exit it, then delete the exe (and any older versions next to it) and this folder. If you ever allowed administrator rights, also delete the `Poe2PriceCheck Elevated` task in Task Scheduler.
- It respects the trade site's rate limits and slows down when close to them.

## Can I get banned for using it?
Nobody can promise you won't. GGG does not approve third-party tools or confirm that any of them is allowed, and this one is not approved either. The trade search it uses is not one of the APIs in GGG's developer docs.

What it does to keep the risk low: one copy keystroke per key you press, no automation, at most one look at the screen per key you press, no reading of game memory or network traffic, and it stays within the trade site's rate limits. If that still worries you, the safest choice is not to use it.

## Notes
- This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Fan-made; use at your own risk.
- It may stop working for a while when the trade site changes.
- Questions and bug reports: [Issues](../../issues)

## Support
If the tool helps you, "☕ Buy me a coffee" at the bottom left of the window is appreciated.
