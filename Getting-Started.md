# 시작하기

## 설치 (Releases에서 받기)

macOS는 미리 만든 앱을 받아 쓰면 됩니다. Apple 실리콘과 Intel에서 모두 도는 유니버설 앱이고, macOS 12 이상에서 돕니다.

1. [Releases](https://github.com/teamBuzzle/cozzle/releases/latest)에서 `Cozzle-<버전>-macos-universal.dmg`(또는 `.zip`)를 받습니다.
2. dmg를 열고 Cozzle을 응용 프로그램 폴더로 끌어 놓습니다.
3. 아직 공증을 받지 않은 앱이라 처음 열 때 경고가 뜹니다. Finder에서 Cozzle을 **우클릭 → 열기**로 한 번 여세요. 또는 아래 명령을 실행합니다.

```sh
xattr -dr com.apple.quarantine /Applications/Cozzle.app
```

받은 파일이 맞는지는 같은 릴리스의 `SHA256SUMS.txt`와 비교합니다.

```sh
shasum -a 256 Cozzle-*-macos-universal.dmg
```

릴리스 앱에는 `cozzle` 명령(`cozzle-cli`)이 함께 들어 있습니다. Windows·Linux용 릴리스는 아직 없으니 아래처럼 직접 빌드하세요. 릴리스가 나오는 방식은 [릴리스와 버전](Releases-and-Versioning)에 있습니다.

## 직접 빌드하기

### 준비물

- Rust 툴체인(에디션 2024를 쓰므로 Rust 1.85 이상)
- `git`: Git 그래프, 소스 제어, 검색이 모두 `git`을 부릅니다.
- `curl`: 커밋 작성자 프로필 이미지와 Claude 사용량을 받을 때 씁니다. 없어도 앱은 돕니다.
- 브라우저 탭은 운영체제 웹뷰를 씁니다. macOS는 WKWebView, Windows는 WebView2, Linux는 WebKitGTK입니다.

지원 목표는 macOS·Windows·Linux이고, 지금은 macOS에서 가장 많이 씁니다. 운영체제별 차이는 [FAQ](FAQ#알려진-한계)에 있습니다.

### 빌드

```sh
git clone https://github.com/teamBuzzle/cozzle.git
cd cozzle
cargo build --release
```

`target/release/`에 실행 파일 두 개가 생깁니다.

| 파일 | 하는 일 |
|---|---|
| `cozzle` | 앱 |
| `cozzle-cli` | Cozzle 터미널 안에서 쓰는 `cozzle` 명령. 앱 실행 파일과 **같은 폴더**에 있어야 합니다 |

개발 중에는 `cargo run -- <폴더>`로 앱을 바로 실행할 수 있습니다. 다만 `cargo run`은 앱만 다시 빌드하므로, `cozzle` 명령을 고쳤다면 `cargo build`를 한 번 더 하세요.

### macOS 앱 직접 만들기

```sh
cargo install cargo-bundle
cargo bundle --release
```

`target/release/bundle/osx/Cozzle.app`이 생깁니다. 앱 안에 `cozzle-cli`가 없으면 터미널에서 `cozzle` 명령이 안 됩니다. 그럴 때는 직접 넣으세요.

```sh
cp target/release/cozzle-cli target/release/bundle/osx/Cozzle.app/Contents/MacOS/
```

## 실행

```sh
# 폴더 하나
./target/release/cozzle ~/dev/buzzle-editor

# 폴더 여러 개: 각각 워크스페이스가 됩니다
./target/release/cozzle ~/dev/buzzle-editor ~/dev/buzzle-system
```

- 폴더를 주면 그 폴더들을 워크스페이스로 엽니다. 없는 경로나 폴더가 아닌 것은 건너뜁니다.
- 폴더 없이 켜면 [지난 세션](#세션-복원)을 되살립니다. 지난 세션도 없으면 지금 폴더 하나를 엽니다.

## 첫 워크스페이스 열기

1. 왼쪽 사이드바의 **새 워크스페이스**를 누르거나 `⌘N`(macOS 외 `Ctrl+Shift+N`)을 누릅니다.
2. 폴더를 고릅니다. 워크스페이스가 생기고 그 폴더에서 터미널 탭 하나가 열립니다.
3. 터미널에서 `claude`나 `codex`를 실행하면 에이전트가 Cozzle을 다룰 수 있게 됩니다. [AI 에이전트](AI-Agents)를 보세요.

## 세션 복원

Cozzle은 10초마다, 그리고 끌 때 지금 상태를 `~/.config/cozzle/session.json`에 저장합니다. 폴더 없이 다시 켜면 아래를 되살립니다.

- 워크스페이스와 접힘 상태, 마지막으로 보던 워크스페이스와 탭
- 탭 종류, 붙인 이름, 순서
- 터미널의 작업 폴더
- 브라우저 탭이 보던 주소(`http`·`https`만)
- 편집 탭이 열던 파일
- 터미널에서 돌던 Claude Code·Codex 세션. 다시 켜면 그 탭에서 `claude --resume <번호>` 또는 `codex resume <번호>`가 자동으로 실행됩니다.

그새 지워진 폴더의 워크스페이스와 지워진 파일의 편집 탭은 되살리지 않습니다. 터미널에 떠 있던 화면 글자와 셸 기록은 복원 대상이 아닙니다.

다음: [워크스페이스와 탭](Workspaces-and-Tabs)
