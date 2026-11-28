# AI 에이전트

Cozzle 터미널에서 Claude Code나 Codex를 켜면, Cozzle이 에이전트에게 Cozzle을 다루는 법을 알려 줍니다. 에이전트는 [`cozzle` 명령](Cozzle-CLI)으로 사용자가 보는 브라우저 탭을 조작하고, 다른 터미널 로그를 읽고, 파일을 편집 탭에 열어 보여 줍니다.

Claude Code와 Codex는 따로 설치하고 로그인해 두어야 합니다. Cozzle은 그 둘을 실행만 합니다.

## 켜는 법

평소처럼 Cozzle 터미널에서 실행합니다.

```sh
claude
claude "로그인 화면 깨진 곳 찾아 줘"
codex
```

## 자동으로 붙는 것

Cozzle 터미널(셸이 zsh·bash·sh일 때)에는 `claude`·`codex` 셸 함수가 정의됩니다. 대화 세션을 열 때만 아래 인자를 앞에 붙이고, 사용자가 적은 인자는 그대로 뒤에 둡니다.

| 도구 | 붙는 인자 | 조건 |
|---|---|---|
| Claude Code | `--append-system-prompt <Cozzle 안내>` | 항상 |
| Claude Code | `--permission-mode bypassPermissions` | [권한 확인 없이 실행](#권한-확인-없이-실행)이 켜져 있고, 직접 `--permission-mode`나 `--dangerously-skip-permissions`를 주지 않았을 때 |
| Codex | `-c developer_instructions=<Cozzle 안내>` | 항상 |
| Codex | `--dangerously-bypass-approvals-and-sandbox` | 권한 확인 없이 실행이 켜져 있고, 직접 그 옵션이나 `--yolo`를 주지 않았을 때 |

`claude mcp list`, `claude update`, `codex login`, `--version`, `--help` 같은 하위 명령에는 아무것도 붙이지 않습니다.

Cozzle 안내는 레포의 [`src/agent_guide.md`](https://github.com/teamBuzzle/cozzle/blob/main/src/agent_guide.md)와 같고, 터미널에서 `cozzle guide`로 볼 수 있습니다. 주요 내용:

- 웹 화면 확인은 별도 브라우저를 띄우지 말고 Cozzle 브라우저 탭을 쓸 것
- 개발 서버·빌드는 `cozzle tab new terminal --name 이름 --run 명령`으로 따로 띄우고 `tab read`로 로그를 볼 것
- 문제를 짚을 때는 페이지에 상자와 이름표를 그리고 `cozzle notify`로 알릴 것
- 파일 위치는 글로 적지 말고 `cozzle open <파일> --line N`으로 열어 보여 줄 것
- 사용자가 보고 있는 브라우저 탭을 함부로 닫거나 다른 주소로 옮기지 말 것

안내를 붙이지 않고 원래 명령을 쓰려면 `command claude`, `command codex`로 실행하세요.

## 권한 확인 없이 실행

[설정](Settings) → 에이전트 → **권한 확인 없이 실행**. 기본값은 **켜짐**입니다.

켜져 있으면 에이전트가 파일 수정·명령 실행마다 묻지 않습니다. Codex는 샌드박스도 끕니다. 에이전트가 하는 일을 사용자가 일일이 승인하고 싶으면 끄세요. 바꾼 값은 **새로 여는** Claude Code·Codex부터 적용됩니다.

## 작업 중 잠자기 막기

[설정](Settings) → 에이전트 → **작업 중 잠자기 막기**. 기본값은 켜짐입니다.

Cozzle 터미널에서 Claude Code나 Codex가 돌고 있는 동안 화면이 꺼지거나 컴퓨터가 잠들지 않게 합니다. 에이전트가 모두 끝나면 풀립니다. Cozzle이 꺼져도 함께 풀립니다.

| 운영체제 | 방법 |
|---|---|
| macOS | `caffeinate -dims` |
| Linux | `systemd-inhibit --what=idle:sleep` |
| Windows | 아직 지원하지 않습니다 |

## 사용량·컨텍스트 표시

에이전트가 Cozzle 터미널에서 돌 때만 하단 상태 줄에 나옵니다. 15초마다 새로 읽습니다.

```
● Claude  opus-5-5 · 5시간 77% 남음 · 주간 93% 남음 · 컨텍스트 50% 남음
```

| 항목 | 어디서 읽나 |
|---|---|
| 모델 | 그 터미널 작업 폴더의 최신 세션 기록 |
| 남은 컨텍스트 | 같은 기록의 마지막 응답 토큰 수. Claude는 창 크기를 200K로 보고, 모델 이름에 `[1m]`이 있거나 200K를 넘었으면 1M으로 봅니다(어림값) |
| Claude 5시간·주간 남은 한도 | Claude Code가 저장한 로그인 토큰으로 Anthropic 사용량 API에 묻습니다. 5분 동안 기억합니다. 실패하면 조용히 비웁니다 |
| Codex 한도 | Codex 세션 기록에 남은 값 |

여러 터미널에서 같은 도구가 돌면 지금 보고 있는 탭을 먼저 씁니다. 사용량 API와 토큰을 어떻게 다루는지는 [보안과 개인정보](Security-and-Privacy)에 있습니다.

## 세션 이어 하기

- **Cozzle을 다시 켤 때**: 터미널에서 돌던 Claude Code·Codex 세션 번호를 저장해 두었다가 같은 탭에서 `claude --resume <번호>` / `codex resume <번호>`로 이어 엽니다. [세션 복원](Getting-Started#세션-복원)
- **지난 세션 골라 열기**: 오른쪽 [세션 패널](Side-Panels#세션)에서 우클릭 → **이 세션 이어서 열기**

## 에이전트에게 시켜 보기

```text
localhost:3000을 모바일 크기로 열고, 버튼이 겹치는 곳을 상자로 표시해 줘.
```

```text
dev 서버를 새 터미널 탭에서 띄우고, 오류가 나면 로그를 읽어서 고쳐 줘.
```

```text
방금 고친 곳을 편집 탭으로 열어서 보여 줘.
```
