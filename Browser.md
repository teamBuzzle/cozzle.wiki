# 브라우저

브라우저 탭은 운영체제 웹뷰 한 장입니다(macOS WKWebView, Windows WebView2, Linux WebKitGTK). 탭 하나가 페이지 하나이고, 여러 페이지는 Cozzle 탭으로 나눠 엽니다. 사용자와 에이전트가 같은 화면을 봅니다.

## 주소 칸

`⌘L`로 주소 칸에 갑니다. 적은 글은 이렇게 바뀝니다.

| 적은 것 | 여는 주소 |
|---|---|
| `http://…`, `https://…` | 그대로 |
| `localhost:3000`, `127.0.0.1:8080/a` | `http://` 를 붙입니다 |
| `buzzle.tools` 처럼 점이 든 낱말 | `https://` 를 붙입니다 |
| 그 밖(띄어쓰기가 있는 글 등) | Google 검색 |

Enter를 누르면 페이지로 포커스가 옮겨 갑니다.

- `http`·`https`·`about:blank` 외의 주소(`file:`, 앱 링크 등)로는 이동하지 않습니다.
- 새 창으로 여는 링크는 같은 탭에서 열립니다.

## 버튼과 키

| 동작 | 버튼 | 키 |
|---|---|---|
| 뒤로 · 앞으로 | ← · → | `⌘[` · `⌘]` |
| 새로 고침 | ⟳ | `⌘R` |
| 화면 크기 바꾸기 | 주소 칸 오른쪽 | `⇧⌘M`(다음 크기로) |

페이지가 키보드를 쥐고 있어도 Cozzle 단축키는 동작합니다.

## 화면 크기 모드

화면 크기 버튼을 누르면 주소 줄 자리에 크기 목록이 펼쳐집니다.

| 모드 | CSS 크기 |
|---|---|
| 맞춤 | 탭을 꽉 채움 |
| 모바일 | 390×844 |
| 태블릿 | 820×1180 |
| PC | 1440×900 |
| TV | 1920×1080 |

탭보다 큰 크기는 비율을 지키며 줄여 가운데 보입니다. 키우지는 않습니다. 에이전트는 `cozzle browser device mobile`처럼 바꿉니다.

## 개발자 도구

- 웹 검사기: `cozzle browser devtools`로 엽니다.
- 에이전트는 `cozzle browser console`(console 출력과 JS 오류, 최근 500건), `network`(fetch·XHR, 최근 300건), `storage`, `cookies`, `perf`, `eval`로 페이지를 살핍니다. [Cozzle CLI](Cozzle-CLI#개발자-도구)

## 페이지 위에 그리기

에이전트가 "여기가 문제"를 화면에 직접 표시하는 기능입니다. 그림은 클릭을 막지 않고 스크롤을 따라갑니다.

```sh
cozzle browser snapshot                       # 요소 목록과 ref(e1, e2 …)
cozzle browser draw box e12 --label "여백이 겹침"
cozzle browser draw highlight ".price" --color '#FF2D55'
cozzle browser draw arrow 100 100 300 220 --label "여기"
cozzle browser draw clear
```

모양: `box`, `highlight`, `rect`, `ellipse`, `arrow`, `line`, `text`, `clear`. 좌표는 문서 기준 CSS 픽셀입니다. 자세한 형식은 [Cozzle CLI](Cozzle-CLI#페이지-위에-그리기)에 있습니다.

## JavaScript 대화상자

페이지의 `alert`·`confirm`·`prompt`는 macOS에서 시스템 대화상자로 뜹니다. Windows·Linux에서는 웹뷰 엔진이 기본 대화상자를 띄웁니다.

## 알아 둘 것

- 다른 탭을 보는 동안 브라우저 웹뷰는 숨겨집니다. 페이지는 닫히지 않습니다.
- 다시 켜면 브라우저 탭이 보던 `http`·`https` 주소가 복원됩니다.
- 웹뷰를 만들지 못하면 그 탭은 터미널 탭으로 바뀌고 알림에 이유가 남습니다.
