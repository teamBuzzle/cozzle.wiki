---
type: Reference
title: "설정"
description: "Cozzle 설정 항목과 기본값, 설정 파일, Cozzle이 쓰는 그 밖의 파일을 정리합니다."
tags: [settings]
generated: { by: "claude-code/claude-opus-5-5", at: "2026-11-28T07:30:00Z" }
sources:
  - id: app
    resource: https://github.com/teamBuzzle/cozzle/blob/main/src/app.rs
    title: "src/app.rs"
  - id: settings
    resource: https://github.com/teamBuzzle/cozzle/blob/main/src/settings.rs
    title: "src/settings.rs"
  - id: extensions
    resource: https://github.com/teamBuzzle/cozzle/blob/main/src/extensions.rs
    title: "src/extensions.rs"
---

[English](Settings) | 한국어

# 설정

Cozzle 설정 항목과 기본값, 설정 파일을 정리한 레퍼런스입니다.

오른쪽 패널 위의 톱니 버튼이나 `⌘,`(macOS 밖 `Ctrl+Shift+,`)로 엽니다. 설정은 **에이전트**, **터미널**, **브라우저**, **단축키**, **확장** 탭으로 나뉘고, 바꾸는 즉시 저장됩니다.[^app]

## 에이전트

| 항목 | 기본값 | 설명 |
|---|---|---|
| 권한 확인 없이 실행 | 켜짐 | Cozzle 터미널에서 연 Claude Code·Codex를 권한 확인 없이 돌립니다. 새로 여는 세션부터 적용. [AI 에이전트](AI-Agents-ko#권한-확인-없이-실행) |
| 작업 중 잠자기 막기 | 켜짐 | Claude Code·Codex가 도는 동안 화면이 꺼지거나 잠들지 않게 합니다. macOS·Linux만. [AI 에이전트](AI-Agents-ko#작업-중-잠자기-막기) |
| 시스템 알림 | 켜짐 | 알림을 운영체제 알림 센터에도 띄웁니다. 아래 **알림 테스트** 버튼으로 확인합니다. [알림](Side-Panels-ko#알림) |

## 터미널

글꼴·모양·동작 묶음은 열린 터미널에 바로 들어갑니다. 셸과 스크롤백은 새 탭부터 적용됩니다.[^settings]

| 묶음 | 항목 | 기본값 | 고를 수 있는 값 |
|---|---|---|---|
| 글꼴 | 글꼴 | 기본 | 설치된 고정폭 글꼴 |
| 글꼴 | 글자 크기 | 13 | 9~24, `−`·`+`로 1씩 |
| 글꼴 | 굵기 | 보통 | 보통, 가늘게, 중간, 굵게 |
| 글꼴 | 줄 간격 | 1.0 | 1.0~2.0, 0.1씩 |
| 모양 | 색 테마 | 어둡게 | 어둡게, 밝게, 검정 |
| 모양 | 커서 모양 | 프로그램 설정 | 프로그램 설정, 블록, 세로줄, 밑줄 |
| 모양 | 커서 깜빡임 | 켜짐 | |
| 동작 | 선택하면 복사 | 꺼짐 | |
| 동작 | 여러 줄 붙여넣기 확인 | 켜짐 | 줄마다 바로 실행될 수 있는 붙여넣기를 묻습니다 |
| 동작 | 실행 중이면 닫기 확인 | 켜짐 | 프로그램이 도는 탭은 한 번 더 닫아야 닫힙니다 |
| 동작 | 벨 | 끔 | 끔, 소리, 화면 깜빡임 |
| 동작 | ⌘클릭한 링크 | 기본 브라우저 | 기본 브라우저, Cozzle 브라우저 탭 |
| 셸 | 셸 | 로그인 셸 | 로그인 셸, `/etc/shells`의 셸. 고르면 **셸 인자** 칸이 생깁니다 |
| 셸 | 새 탭 폴더 | 워크스페이스 루트 | 워크스페이스 루트, 지금 탭 폴더, 홈 |
| 셸 | 스크롤백 | 기본 (10MB) | 기본 (10MB), 1천 줄, 1만 줄, 10만 줄 |

## 브라우저

| 항목 | 기본값 | 설명 |
|---|---|---|
| 검색 엔진 | Google | Google, Bing, DuckDuckGo, 네이버. 주소 칸에 주소가 아닌 글을 넣으면 여기서 찾습니다 |
| 새 탭 시작 페이지 | 빈 페이지 | 빈 페이지, 또는 **지금 보는 주소로**. `http`·`https` 주소만 받습니다 |
| 새 탭 화면 크기 | 맞춤 | 맞춤, 모바일, 태블릿, PC, TV |
| 확대 비율 | 100% | 75%, 90%, 100%, 110%, 125%, 150%, 175% |
| 새 창 링크를 기본 브라우저로 열기 | 꺼짐 | 끄면 새 창 링크를 같은 탭에서 엽니다 |
| 사이트 데이터 | | **쿠키·사이트 데이터 지우기** → **모두 지우기**. 모든 사이트의 로그인이 풀립니다 |

로그인이 남는 방식은 [브라우저](Browser-ko#로그인-유지)에 있습니다.

## 단축키

전체 단축키 목록을 이 운영체제의 키로 보입니다. 여기서 키를 바꾸지는 못합니다. [단축키](Keyboard-Shortcuts-ko)

## 확장

브라우저 확장(폴더, `.zip`, `.crx`)과 사용자 스크립트(`.user.js`)를 설치하고, 켜고 끄고, 지웁니다. 지우기는 **삭제**를 누른 뒤 **정말 삭제**로 한 번 더 확인합니다. 확장은 macOS 15.4 이상에서만 돕니다. [브라우저](Browser-ko#확장과-사용자-스크립트)[^extensions]

## 설정 파일

`~/.config/cozzle/settings.json` (Windows는 `%USERPROFILE%\.config\cozzle\settings.json`)

```json
{
  "terminalFontSize": 13.0,
  "terminalTheme": "dark",
  "terminalShell": null,
  "bypassPermissions": true,
  "keepAwake": true,
  "systemNotifications": true,
  "browser": {
    "searchEngine": "google",
    "startPage": null,
    "device": "fit",
    "zoom": 1.0,
    "externalLinks": false
  }
}
```

위는 일부입니다. 파일에는 터미널 항목(`terminalFont`, `terminalFontWeight`, `terminalLineHeight`, `terminalCursor`, `terminalCursorBlink`, `terminalCopyOnSelect`, `terminalPasteWarning`, `terminalConfirmClose`, `terminalBell`, `terminalLinks`, `terminalShellArgs`, `terminalStartDir`, `terminalScrollback`)이 모두 적힙니다.

- 파일이 없거나 깨졌으면 기본값을 씁니다.
- 모르는 값이나 범위를 벗어난 값은 기본값이나 가장 가까운 끝값으로 맞춥니다.
- 저장에 실패하면 설정 패널에 "설정을 저장하지 못했습니다"와 이유가 나옵니다.

## Cozzle이 쓰는 그 밖의 파일

| 경로 | 내용 |
|---|---|
| `~/.config/cozzle/session.json` | 다시 켤 때 복원할 워크스페이스·탭·화면 나누기·사이드바. [세션 복원](Getting-Started-ko#세션-복원) |
| `~/.config/cozzle/browser-session-cookies.plist` | 브라우저 세션 쿠키(macOS, 권한 600) |
| `~/.config/cozzle/extensions/`, `userscripts/`, `extensions.json` | 설치한 확장·사용자 스크립트, 꺼 둔 목록 |
| `~/.cache/cozzle/avatars/` | 커밋 작성자 프로필 이미지 캐시 |
| `~/.cache/cozzle/bin-<번호>/` | Cozzle 터미널용 `cozzle` 명령 링크 |

[^app]: src/app.rs
[^settings]: src/settings.rs
[^extensions]: src/extensions.rs
