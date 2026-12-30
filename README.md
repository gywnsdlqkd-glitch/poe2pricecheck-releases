# Poe2PriceCheck · 패오엑2 시세 검색기

패스 오브 엑자일 2에서 아이템 위에 마우스를 올리고 **Ctrl+E**를 누르세요. 게임 화면에서 내 장비의 예상 시세와 거래소 매물을 비교하는 Windows용 무료 오버레이입니다.

**[공식 다운로드 페이지](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/)** · [업데이트 내역](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/releases/latest) · [사용법](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/blob/main/사용법.txt) · [오류 제보](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/issues) · [English](#english)

![POE2 거래소 오버레이에서 아이템 시세와 매물을 비교하는 예시](images/overlay-ko.png)

## 처음 사용하는 방법

1. Windows 10/11에서 [최신 공개판](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/releases/latest)의 `Poe2PriceCheck.exe`를 받습니다. 설치할 필요가 없습니다.
2. [파일 확인 방법](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/#verify)에 따라 SHA-256(파일 대조값)을 확인하세요. 실행 파일에는 디지털 서명이 없어 Windows 보안 경고가 뜰 수 있습니다. 출처가 불분명하거나 값이 다르면 실행하지 마세요.
3. 게임을 창 모드 전체 화면으로 설정하고 앱에서 리그를 확인하세요. 아이템 위에서 **Ctrl+E**로 시세를 보고, 장비 시세 창에서 **Esc**로 접습니다.
4. 거래소 단추와 매물 바로가기는 설정에서 자동(아이템 언어), 카카오, 글로벌 중 하나로 지정하세요. 앱 내부의 시세 조회 주소는 자동으로 정해집니다.

## 화면에 보이는 가격은 무엇인가요?

| 화면 | 읽는 법 |
|---|---|
| 내 장비 시세 | 같은 리그의 판매 호가를 토대로 계산한 추정치입니다. 실제 판매가와 다를 수 있습니다. |
| 매물 목록 | 현재 검색 조건에 맞는 매물입니다. 조건을 바꿔도 내 장비의 원래 추정치와 신뢰도는 유지됩니다. |
| 매물 0건 | 마법·희귀 장비는 별도로 비교 범위를 넓힙니다. 비교할 매물도 없으면 장비 점수와 참고 자료로 낮은 신뢰도의 범위를 표시할 수 있습니다. |
| 화폐·재료 | 게임 내 화폐 거래소의 가격과 거래량을 날짜별로 봅니다. |

## 실행 전 확인할 점

- **비공식 도구**입니다. GGG와 카카오게임즈의 승인을 받지 않았으며 계정 안전을 보장할 수 없습니다. 거래소 사이트의 변경이나 요청 제한으로 검색이 지연되거나 중단될 수 있습니다.
- **시세와 화면 인식**에 아이템 복사 내용과 게임 화면을 사용합니다. 게임 메모리를 읽거나 구매를 자동 실행하지 않습니다. 게임이 관리자 권한으로 실행되면 같은 권한이 필요할 수 있습니다.
- **자동 집계**로 마법·희귀 장비의 공개 매물에서 계산한 통계를 시세 서버에 보냅니다. AI에 질문하면 선택한 서비스에 질문과 관련 정보가 전달됩니다. [전송 항목과 보관 안내](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/#data)와 설정의 이용 조건을 확인하세요.
- 설정과 조회 기록은 `%APPDATA%\Poe2PriceCheck`에 있습니다. 자동 업데이트와 삭제 방법은 [사용법](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/blob/main/사용법.txt)을 참고하세요.

## 후원

프로그램이 도움이 됐다면 창 왼쪽 아래의 “개발자에게 커피 한잔”으로 응원해 주세요.

---

<a name="english"></a>

## PoE2 Price Check · Path of Exile 2 trade overlay

**[Website and download](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/en/)** · [Release notes](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/releases/latest) · [User guide](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/blob/main/사용법.txt) · [Report an issue](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/issues)

Hover over an item and press **Ctrl+E** to compare its estimated value with asking prices in your league. The overlay runs on Windows 10/11, supports English and Korean and needs no installer.

![PoE2 price check with trade listings and filters](images/overlay-en.png)

1. Get `Poe2PriceCheck.exe` from the [latest release](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/releases/latest). The executable is unsigned and may trigger Windows SmartScreen. [Check the file hash](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/en/#verify) before running it.
2. Use Windowed Fullscreen and check your league. Press **Ctrl+E** over gear and **Esc** to fold the panel. Choose Auto (item language), Global or Kakao for trade links. Internal queries select the endpoint automatically.
3. Changing filters updates the listings while keeping the initial estimate. If no listings match, magic and rare gear can use broader comparisons or a low-confidence score range. Asking prices can differ from completed sales.

Price checks use copied item information and some features read the game screen. The app sends aggregate market data for magic and rare gear automatically. AI questions use the selected service. [Data handling](https://gywnsdlqkd-glitch.github.io/poe2pricecheck-releases/en/#data) · [User guide](https://github.com/gywnsdlqkd-glitch/poe2pricecheck-releases/blob/main/사용법.txt)

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Account safety cannot be guaranteed. Trade site changes or request limits can affect availability.

## Support

If the tool helps you, you can use “Buy me a coffee” in the app.
