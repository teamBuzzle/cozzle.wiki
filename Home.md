# Cozzle

Cozzle은 버즐 팀이 쓰는 에이전트 개발 환경(ADE)입니다. 터미널, 브라우저, Git 그래프, 파일 편집기를 창 하나에 모았고, 그 안에서 Claude Code·Codex를 돌리면 에이전트가 `cozzle` 명령으로 같은 화면을 함께 다룹니다. 이름은 code와 puzzle을 합친 말입니다.

> **English summary.** Cozzle is the Buzzle team's agent development environment (ADE), written in Rust with [gpui](https://www.gpui.rs/). One window holds workspaces with terminal (Ghostty engine), browser, Git graph and file editor tabs. When you start Claude Code or Codex inside a Cozzle terminal, Cozzle adds a short guide to the agent so it can drive the same tabs through the `cozzle` CLI: open pages, click, read terminal output, draw on the page, open files at a line. Everything runs locally. This wiki is written in Korean; see the [README](https://github.com/teamBuzzle/cozzle#readme) for an overview in English (also in [한국어](https://github.com/teamBuzzle/cozzle/blob/main/README.ko.md), [日本語](https://github.com/teamBuzzle/cozzle/blob/main/README.ja.md), [简体中文](https://github.com/teamBuzzle/cozzle/blob/main/README.zh-CN.md), [Español](https://github.com/teamBuzzle/cozzle/blob/main/README.es.md), [Français](https://github.com/teamBuzzle/cozzle/blob/main/README.fr.md), [Deutsch](https://github.com/teamBuzzle/cozzle/blob/main/README.de.md) and [Português (Brasil)](https://github.com/teamBuzzle/cozzle/blob/main/README.pt-BR.md)). macOS builds are on [Releases](https://github.com/teamBuzzle/cozzle/releases/latest), and feel free to ask questions in any language through [issues](https://github.com/teamBuzzle/cozzle/issues/new/choose).

## 화면 구성

| 자리 | 무엇이 있나 |
|---|---|
| 왼쪽 사이드바 | 워크스페이스(폴더) 목록과 그 아래 탭 목록. **새 탭**, **새 워크스페이스** 버튼 |
| 가운데 | 탭 줄과 지금 보는 탭: 터미널, 브라우저, Git 그래프, 편집기 |
| 오른쪽 패널 | 파일 · 소스 제어 · 검색 · 세션. 위쪽 종 버튼은 알림, 톱니 버튼은 설정 |
| 하단 상태 줄 | Cozzle 터미널에서 도는 Claude·Codex의 모델, 남은 한도, 남은 컨텍스트. 오른쪽은 지금 탭의 작업 폴더 |

## 바로 시작하기

macOS는 [Releases](https://github.com/teamBuzzle/cozzle/releases/latest)에서 dmg를 받아 설치합니다. 직접 빌드하려면:

```sh
git clone https://github.com/teamBuzzle/cozzle.git
cd cozzle
cargo build --release
./target/release/cozzle ~/dev/내-프로젝트
```

자세한 내용은 [시작하기](Getting-Started)를 보세요.

## 목차

**시작**
- [시작하기](Getting-Started): 설치, 빌드, 실행, 첫 워크스페이스, 세션 복원

**화면**
- [워크스페이스와 탭](Workspaces-and-Tabs): 탭 종류, 이름 바꾸기, 끌어 옮기기, 우클릭 메뉴
- [오른쪽 패널](Side-Panels): 파일, 소스 제어(커밋·푸시), 검색, 세션, 알림
- [터미널](Terminal)
- [브라우저](Browser)
- [Git 그래프](Git-Graph)
- [파일 편집기](File-Editor)

**에이전트**
- [AI 에이전트](AI-Agents): Claude Code·Codex 연동, 권한, 잠자기 막기, 사용량 표시
- [Cozzle CLI](Cozzle-CLI): `cozzle` 명령 전체 레퍼런스

**참고**
- [단축키](Keyboard-Shortcuts)
- [설정](Settings)
- [보안과 개인정보](Security-and-Privacy)
- [자주 묻는 질문·문제 해결](FAQ)
- [제보와 이슈](Feedback-and-Issues): 버그·기능 요청·문의 올리는 법
- [릴리스와 버전](Releases-and-Versioning): 자동 릴리스, 버전 규칙, 커밋 메시지 형식(팀원용)
