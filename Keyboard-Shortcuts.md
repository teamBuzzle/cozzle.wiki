# 단축키

모든 버튼과 동작의 키는 레포의 표 하나(`src/shortcuts.rs`)에 있습니다. 설정 패널, 명령 팔레트, 버튼 위 이름표가 모두 이 표를 읽습니다.

- **키 이름표**: `⌘`(macOS 외 `Ctrl`)나 `⌥`(`Alt`)만 **3초** 누르고 있으면 그 키를 쓰는 버튼과 탭 위에 단축키가 뜹니다. 떼면 사라집니다.
- **명령 팔레트**: `⇧⌘P`. 아래 표의 모든 동작을 이름으로 찾아 실행합니다.
- **목록 보기**: [설정](Settings) → 단축키.

macOS 외 운영체제는 `⌘`를 `Ctrl`로 바꿉니다. 글자·기호 키의 `Ctrl` 조합은 셸이 쓰므로(`Ctrl+W` 낱말 지우기, `Ctrl+L` 화면 지우기 등) 아래처럼 나눠 서로 겹치지 않게 합니다.

| macOS | Windows·Linux |
|---|---|
| `⌘X` | `Ctrl+Shift+X` |
| `⇧⌘X` | `Ctrl+Alt+Shift+X` |
| `⌥⌘X` | `Ctrl+Alt+X` |

숫자 키(`⌘1`→`Ctrl+1`)와 `⌘↩`(`Ctrl+Enter`)는 `Ctrl`로만 바꿉니다.

## 전체 표

| 동작 | macOS | Windows·Linux |
|---|---|---|
| 명령 팔레트 | `⇧⌘P` | `Ctrl+Alt+Shift+P` |
| 새 탭 (터미널) | `⌘T` | `Ctrl+Shift+T` |
| 새 브라우저 탭 | `⇧⌘B` | `Ctrl+Alt+Shift+B` |
| 새 Git 그래프 탭 | `⇧⌘H` | `Ctrl+Alt+Shift+H` |
| 탭 닫기 | `⌘W` | `Ctrl+Shift+W` |
| 탭 복제 | `⇧⌘D` | `Ctrl+Alt+Shift+D` |
| 탭 이름 바꾸기 | `F2` | `F2` |
| 다음 탭 | `⇧⌘]` (또는 `⌃Tab`) | `Ctrl+Alt+Shift+]` (또는 `Ctrl+Tab`) |
| 이전 탭 | `⇧⌘[` (또는 `⌃⇧Tab`) | `Ctrl+Alt+Shift+[` (또는 `Ctrl+Shift+Tab`) |
| 1~10번째 탭 | `⌘1` … `⌘9`, `⌘0` | `Ctrl+1` … `Ctrl+9`, `Ctrl+0` |
| 새 워크스페이스 | `⌘N` | `Ctrl+Shift+N` |
| 워크스페이스 닫기 | `⇧⌘W` | `Ctrl+Alt+Shift+W` |
| 워크스페이스 접기·펴기 | `⌥⌘[` | `Ctrl+Alt+[` |
| 1~10번째 워크스페이스 | `⌥1` … `⌥9`, `⌥0` | `Alt+1` … `Alt+9`, `Alt+0` |
| 왼쪽 사이드바 접기·펴기 | `⌘B` | `Ctrl+Shift+B` |
| 오른쪽 패널 접기·펴기 | `⌥⌘B` | `Ctrl+Alt+B` |
| 파일 | `⇧⌘E` | `Ctrl+Alt+Shift+E` |
| 소스 제어 | `⇧⌘G` | `Ctrl+Alt+Shift+G` |
| 검색 | `⇧⌘F` | `Ctrl+Alt+Shift+F` |
| 세션 | `⇧⌘S` | `Ctrl+Alt+Shift+S` |
| 알림 | `⇧⌘N` | `Ctrl+Alt+Shift+N` |
| 알림 모두 지우기 | `⌥⌘K` | `Ctrl+Alt+K` |
| 설정 | `⌘,` | `Ctrl+Shift+,` |
| 커밋 | `⌘↩` | `Ctrl+Enter` |
| 올리기 (push) | `⌥⌘P` | `Ctrl+Alt+P` |
| 브라우저 주소 칸 | `⌘L` | `Ctrl+Shift+L` |
| 브라우저 새로 고침 | `⌘R` | `Ctrl+Shift+R` |
| 브라우저 뒤로 | `⌘[` | `Ctrl+Shift+[` |
| 브라우저 앞으로 | `⌘]` | `Ctrl+Shift+]` |
| 브라우저 화면 크기 바꾸기 | `⇧⌘M` | `Ctrl+Alt+Shift+M` |
| 파일 저장 | `⌘S` | `Ctrl+Shift+S` |

## 터미널에서만 쓰는 키

[터미널](Terminal#줄-편집-키-macos) 페이지에 있습니다: 줄 편집(`⌘←`, `⌘→`, `⌘⌫`, `⌥←`, `⌥→`, `⌥⌫`), 복사·붙여넣기, 화면 지우기(`⌘K`), 글자 크기(`⌘=`·`⌘-`), 스크롤(`Shift+PageUp` 등).

## 브라우저에서

페이지가 키보드를 쥐고 있을 때도 위 표의 단축키가 동작합니다. 페이지 안 복사·붙여넣기·잘라내기·모두 선택·되돌리기(`⌘C`·`⌘V`·`⌘X`·`⌘A`·`⌘Z`)는 페이지가 그대로 받습니다.
