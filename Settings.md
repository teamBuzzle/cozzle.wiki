# 설정

오른쪽 패널 위의 톱니 버튼이나 `⌘,`(macOS 외 `Ctrl+Shift+,`)로 엽니다. 바꾸는 즉시 저장됩니다.

## 에이전트

| 항목 | 기본값 | 설명 |
|---|---|---|
| 권한 확인 없이 실행 | 켜짐 | Cozzle 터미널에서 연 Claude Code·Codex를 권한 확인 없이 돌립니다. 새로 여는 세션부터 적용. [AI 에이전트](AI-Agents#권한-확인-없이-실행) |
| 작업 중 잠자기 막기 | 켜짐 | Claude Code·Codex가 도는 동안 화면이 꺼지거나 잠들지 않게 합니다. macOS·Linux만. [AI 에이전트](AI-Agents#작업-중-잠자기-막기) |

## 터미널

| 항목 | 기본값 | 범위 |
|---|---|---|
| 글자 크기 | 13 | 9 ~ 24. `−`·`+` 버튼으로 1씩. 열려 있는 모든 터미널에 바로 적용 |

## 단축키

전체 단축키 목록을 이 운영체제의 키로 보입니다. 여기서 키를 바꾸지는 못합니다. [단축키](Keyboard-Shortcuts)

## 설정 파일

`~/.config/cozzle/settings.json` (Windows는 `%USERPROFILE%\.config\cozzle\settings.json`)

```json
{
  "terminalFontSize": 13.0,
  "bypassPermissions": true,
  "keepAwake": true
}
```

- 파일이 없거나 깨졌으면 기본값을 씁니다.
- 글자 크기가 범위를 벗어나면 가장 가까운 끝값으로 맞춥니다.
- 저장에 실패하면 설정 패널에 "설정을 저장하지 못했습니다"와 이유가 나옵니다.

## Cozzle이 쓰는 그 밖의 파일

| 경로 | 내용 |
|---|---|
| `~/.config/cozzle/session.json` | 다시 켤 때 복원할 워크스페이스·탭. [세션 복원](Getting-Started#세션-복원) |
| `~/.cache/cozzle/avatars/` | 커밋 작성자 프로필 이미지 캐시 |
| `~/.cache/cozzle/bin-<번호>/` | Cozzle 터미널용 `cozzle` 명령 링크 |
