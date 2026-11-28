# Cozzle CLI

`cozzle`은 Cozzle 터미널 안에서 Cozzle 앱을 다루는 명령입니다. 주로 에이전트가 쓰지만 사람이 쳐도 됩니다.

```sh
cozzle guide      # 에이전트용 설명서 전체
cozzle status     # 워크스페이스와 탭 전체
```

## Cozzle 터미널 안에서만 동작하는 이유

앱이 켜질 때 `127.0.0.1`의 빈 포트와 무작위 토큰(48자리 16진수)을 정하고, 그 둘을 **Cozzle이 연 터미널의 환경 변수로만** 넘깁니다(`COZZLE_ADDR`, `COZZLE_TOKEN`). 토큰은 파일에 쓰지 않습니다. 그래서 다른 터미널 앱이나 다른 사용자는 Cozzle을 조작할 수 없습니다.

`cozzle` 명령도 Cozzle 터미널의 `PATH`에만 들어갑니다(`~/.cache/cozzle/bin-<프로세스 번호>/`, 권한 700). Cozzle 밖에서 실행하면 이렇게 나옵니다.

```
cozzle: Cozzle 앱에서 연 터미널 안에서만 쓸 수 있습니다
```

## 출력과 종료 코드

| 결과 | 출력 |
|---|---|
| 글 한 덩어리(`tab read`, `browser text` 등) | 그대로 찍습니다 |
| 목록·객체 | TOON(Token-Oriented Object Notation)으로 찍습니다. JSON과 같은 내용을 토큰을 덜 쓰는 표 모양으로 적은 것입니다 |
| 돌려줄 값이 없음 | 아무것도 찍지 않습니다 |

| 종료 코드 | 뜻 |
|---|---|
| 0 | 성공 |
| 1 | 실패. 이유는 stderr에 `cozzle: …`로 나옵니다 |
| 2 | Cozzle 터미널 밖에서 실행함 |

## 공통 규칙

- `self`는 명령을 부른 터미널 탭입니다. 탭 id는 `cozzle tab list`로 봅니다.
- 따옴표 없이 쓴 낱말들은 이어 붙여 한 문장으로 받습니다(`cozzle notify 빌드 끝 모두 통과` → 제목 `빌드`, 내용 `끝 모두 통과`).
- 값을 받는 옵션: `--tab --cwd --name --run --timeout --lines --max --limit --color --label --line`. 그 밖의 `--무엇`은 켜고 끄는 옵션입니다.
- 워크스페이스를 정하지 않는 명령은 명령을 부른 터미널의 워크스페이스를 씁니다.

## 탭

```
cozzle tab list
cozzle tab new [terminal|browser|graph] [--cwd 경로] [--name 이름] [--run 명령] [--focus]
cozzle tab run <id|self> <명령>         # 입력 후 Enter
cozzle tab send <id|self> <글자> [--enter]  # Enter 없이 입력(--enter면 Enter도)
cozzle tab read <id|self> [--lines 40]  # 터미널 화면 글자, 끝에서 N줄
cozzle tab select <id>
cozzle tab close <id>
cozzle tab rename <id> <이름>           # 이름을 비우면 원래 이름으로
```

- `tab new`의 종류를 빼면 터미널입니다. `shell`, `git`, `터미널`, `브라우저`, `그래프`도 받습니다.
- `--cwd`를 빼면 워크스페이스 폴더에서 엽니다.
- 보지 않는 탭으로 열어도 바로 돌기 시작합니다. `--focus`를 주면 그 탭으로 옮겨 갑니다.
- 결과: `{ id, kind }`

```sh
cozzle tab new terminal --name dev --run "pnpm dev"
cozzle tab read 7 --lines 80
```

`tab list`·`status`의 탭 항목: `id`, `workspace`(1부터), `kind`(terminal·browser·graph·editor), `title`, `cwd`, `active`.

## 워크스페이스

```
cozzle workspace list
cozzle workspace open <경로>
cozzle workspace select <번호>   # 1부터
cozzle workspace close <번호>    # 마지막 하나는 닫지 않습니다
```

## 브라우저

대상 탭: `--tab <id>`를 주면 그 탭, 아니면 이 워크스페이스에서 보고 있는 브라우저 탭, 그것도 아니면 이 워크스페이스의 마지막 브라우저 탭입니다. 브라우저 탭이 없으면 `open`만 새 탭을 만들고, 나머지는 오류를 냅니다.

```
cozzle browser open <url> [--focus]     # goto도 같음. 로드 완료까지 기다림
cozzle browser info                     # tab, url, title, device
cozzle browser snapshot [--limit 300]   # 클릭·입력 가능한 요소와 ref(e1, e2…)
cozzle browser click <ref|css>
cozzle browser fill <ref|css> <text>    # input·textarea·select·contenteditable
cozzle browser press [key]              # 기본 Enter. Tab, Escape …
cozzle browser scroll [up|down|top|bottom|ref]  # 기본 down
cozzle browser wait <css|text:글자>
cozzle browser text [--max 8000]
cozzle browser html [css] [--max 20000]
cozzle browser back | forward | reload
cozzle browser device <fit|mobile|tablet|pc|tv>
```

- 페이지를 기다리는 명령은 `--timeout <ms>`(기본 15000)를 받습니다.
- 작업 순서: `open` → `snapshot` → ref로 `click`·`fill` → 다시 `snapshot`이나 `text`로 확인.
- ref는 페이지가 바뀌면 다시 `snapshot`으로 받습니다.
- `about:` 페이지처럼 Cozzle 런타임이 없는 페이지에서는 페이지 명령이 실패합니다.

### 페이지 위에 그리기

```
cozzle browser draw box <ref|css> [--label 글자]
cozzle browser draw highlight <ref|css> [--label 글자]
cozzle browser draw rect|ellipse|highlight|box <x> <y> <w> <h> [--label 글자]
cozzle browser draw arrow|line <x1> <y1> <x2> <y2> [--label 글자]
cozzle browser draw text <x> <y> <글자>
cozzle browser draw clear
  공통: --color '#FF2D55'   좌표는 문서 기준 CSS 픽셀
```

그림은 클릭을 막지 않고 스크롤을 따라갑니다. 좌표를 짐작하기보다 `snapshot`의 ref로 `box`·`highlight`를 쓰는 편이 정확합니다.

### 개발자 도구

```
cozzle browser console [--clear]   # console.* 출력과 JS 오류(최근 500건)
cozzle browser network [--clear]   # fetch·XHR: method, url, status, ms (최근 300건)
cozzle browser eval <js>           # 식의 값(JSON)
cozzle browser storage             # localStorage·sessionStorage
cozzle browser cookies             # 지금 주소의 쿠키(HttpOnly 포함)
cozzle browser perf                # 로드 시간·리소스 수
cozzle browser devtools            # 사용자에게 웹 검사기를 엽니다
```

## 파일 열기

```
cozzle open <파일> [--line N]
```

상대 경로는 명령을 친 셸의 작업 폴더 기준입니다. 결과: `{ id, kind: editor }`. 자세한 동작은 [파일 편집기](File-Editor).

## 그 밖

```
cozzle search <검색어>                 # 이 워크스페이스에서 git grep (path, line, text)
cozzle git status                      # 바뀐 파일 (path, change)
cozzle git log [--limit 20]            # hash, subject, author, when, refs
cozzle panel <files|scm|search|sessions|notifications|settings>
cozzle notify <제목> [내용]            # Cozzle 알림 패널에 남깁니다
cozzle guide                           # help, --help, -h도 같음
```

`panel`은 `파일`, `소스`, `git`, `source-control`, `검색`, `세션`, `알림`, `설정`도 받습니다.

## 예시: 화면 확인 한 바퀴

```sh
cozzle browser open localhost:3000 --focus
cozzle browser device mobile
cozzle browser snapshot
cozzle browser click e4
cozzle browser text --max 2000
cozzle browser draw box e9 --label "버튼이 잘림"
cozzle notify "확인 부탁" "모바일 화면에서 결제 버튼이 잘립니다"
```
