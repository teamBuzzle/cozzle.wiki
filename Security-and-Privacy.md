# 보안과 개인정보

Cozzle은 로컬에서 돕니다. 계정, 서버, 텔레메트리(사용 통계 수집)가 없습니다. 아래 목록은 코드(`main` 기준)에서 확인한 것입니다.

## 밖으로 나가는 네트워크 요청

Cozzle이 스스로 보내는 요청은 두 가지뿐입니다. 둘 다 `curl`로 보냅니다.

| 언제 | 어디로 | 무엇을 보내나 |
|---|---|---|
| Git 그래프 탭에서 커밋 작성자 이미지를 처음 받을 때 | `www.gravatar.com` | 작성자 이메일의 MD5 해시 |
| 〃 (작성자가 GitHub noreply 주소일 때) | `avatars.githubusercontent.com`, `github.com` | 주소에 이미 들어 있는 GitHub 사용자 번호나 로그인 |
| Cozzle 터미널에서 Claude Code가 돌 때, 5분에 한 번 이하 | `api.anthropic.com/api/oauth/usage` | Claude Code가 저장해 둔 로그인 토큰. 5시간·주간 남은 한도를 묻습니다 |

그 밖의 네트워크 사용은 사용자나 에이전트가 시킨 일입니다.

- 브라우저 탭이 여는 페이지. 주소 칸에 주소가 아닌 글을 적으면 Google 검색으로 엽니다.
- 소스 제어의 **올리기**(`git push`), 터미널에서 실행한 명령, Claude Code·Codex 자신의 통신.

## Claude 로그인 토큰

사용량 표시를 위해 Claude Code가 저장한 OAuth 토큰을 **읽기만** 합니다. Cozzle은 토큰을 따로 저장하지 않습니다.

| 운영체제 | 읽는 곳 |
|---|---|
| macOS | 키체인 항목 `Claude Code-credentials` (`security find-generic-password`) |
| 그 밖 | `~/.claude/.credentials.json` |

- 키체인은 이 항목 하나를 읽는 데만 씁니다. 키체인에 무엇을 쓰지 않습니다.
- 토큰은 `curl`의 표준 입력으로만 넘겨 프로세스 목록(`ps`)에 보이지 않게 합니다.
- Cozzle 터미널에서 Claude Code를 돌리지 않으면 토큰을 읽지 않습니다.

## Cozzle CLI 통로

- 앱은 `127.0.0.1`(이 컴퓨터 안)의 빈 포트만 엽니다. 다른 컴퓨터에서는 닿지 않습니다.
- 요청마다 48자리 무작위 토큰이 맞아야 합니다. 토큰은 운영체제 난수로 만들고, 파일에 쓰지 않으며, Cozzle이 연 터미널의 환경 변수로만 넘깁니다.
- 요청 한 줄은 4MB까지만 받습니다.
- `cozzle` 명령 링크는 홈 아래 사용자 전용 폴더(`~/.cache/cozzle/bin-<번호>`, 권한 700)에 둡니다. 다른 사용자가 미리 만들어 둘 수 있는 공용 임시 폴더는 쓰지 않습니다.

> **알아 둘 것**: Cozzle 터미널 안에서 도는 프로그램은 모두 이 토큰을 물려받습니다. 그 터미널에서 실행한 스크립트는 `cozzle browser cookies`(HttpOnly 쿠키 포함)나 `cozzle browser eval`로 브라우저 탭을 다룰 수 있습니다. 믿지 못하는 코드는 Cozzle 밖 터미널에서 돌리세요.

## 브라우저 탭의 페이지

- 페이지마다 무작위 비밀값을 하나 정해, 이 값이 맞는 소식만 받습니다. 페이지의 다른 스크립트가 Cozzle 단축키를 흉내 내지 못합니다.
- 페이지가 보낸 파비콘은 크기(64KB, 256×256)와 PNG 형식을 확인한 뒤에만 씁니다.
- `http`·`https`·`about:blank` 외의 주소로는 이동하지 않습니다.

## Git 그래프

체크아웃·브랜치 만들기만 있고, reset·강제 푸시·브랜치 지우기처럼 되돌릴 수 없는 동작은 두지 않았습니다. `-`로 시작하는 이름은 git 옵션으로 읽히지 않게 막습니다.

## 디스크에 남는 것

비밀값(토큰·비밀번호)은 Cozzle이 평문으로 저장하지 않습니다.

| 파일 | 내용 |
|---|---|
| `~/.config/cozzle/settings.json` | 글자 크기, 두 스위치 값 |
| `~/.config/cozzle/session.json` | 워크스페이스 경로, 탭 이름·작업 폴더, 브라우저 주소, 편집 파일 경로, 에이전트 세션 번호 |
| `~/.cache/cozzle/avatars/` | 프로필 이미지. 파일 이름은 이메일의 MD5 해시 |

브라우저 주소는 그대로 저장되므로, 주소 자체에 토큰이 들어 있는 페이지(`?token=…`)를 열어 두었다면 그 주소도 `session.json`에 남습니다.

## 보안 문제 제보

공개 이슈로 올리지 말고 [비공개 보안 권고](https://github.com/teamBuzzle/cozzle/security/advisories/new)로 알려 주세요. [제보와 이슈](Feedback-and-Issues#보안-문제)

## 라이선스

Cozzle은 [MIT 라이선스](https://github.com/teamBuzzle/cozzle/blob/main/LICENSE)로 공개합니다.

- 사내용·상업용으로 쓰고, 고치고, 다시 배포해도 비용·가입·사용자 수 제한이 없습니다.
- 카피레프트가 없어서 Cozzle을 쓰거나 고쳐도 회사 코드를 공개할 의무가 없습니다.
- 지킬 조건은 Cozzle 사본에 저작권·라이선스 고지를 남기는 것 하나입니다.
- 보증 없이 있는 그대로 제공합니다.
- Rust 의존성도 MIT, Apache-2.0, BSD, ISC, Zlib 같은 허용형입니다. 몇 개는 MPL-2.0(그 파일을 고쳤을 때만 적용)이고, GPL 전용 의존성은 없습니다. `cargo metadata`로 확인할 수 있습니다.
