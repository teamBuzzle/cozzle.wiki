# 자주 묻는 질문·문제 해결

여기에 없는 문제는 [이슈](https://github.com/teamBuzzle/cozzle/issues/new/choose)로 알려 주세요. 문의는 어느 나라 말로 써도 됩니다. [제보와 이슈](Feedback-and-Issues)

## 문제 해결

### 터미널에서 `cozzle: command not found`

`cozzle` 명령은 앱 실행 파일과 같은 폴더에 `cozzle-cli`가 있을 때만 준비됩니다.

```sh
cargo build --release          # cozzle-cli도 함께 만듭니다
ls target/release/cozzle-cli
```

[Releases](https://github.com/teamBuzzle/cozzle/releases)에서 받은 `Cozzle.app`에는 `cozzle-cli`가 들어 있습니다. 직접 `cargo bundle`로 만든 앱이라면 `Cozzle.app/Contents/MacOS/`에 `cozzle-cli`를 넣으세요. 그 뒤 **새로 연** 터미널 탭부터 됩니다.

### macOS에서 "확인되지 않은 개발자" 경고로 앱이 안 열린다

릴리스 앱은 아직 공증(notarization)을 받지 않았습니다. 처음 한 번만 Finder에서 Cozzle을 **우클릭 → 열기**로 여세요. 또는 아래 명령을 실행합니다.

```sh
xattr -dr com.apple.quarantine /Applications/Cozzle.app
```

### "Cozzle 앱에서 연 터미널 안에서만 쓸 수 있습니다"

Cozzle 밖 터미널이거나, 환경 변수 `COZZLE_ADDR`·`COZZLE_TOKEN`이 사라진 셸입니다(`sudo -i`, `env -i`, 원격 접속 등). Cozzle 터미널 탭에서 다시 실행하세요.

### `claude`를 켰는데 에이전트가 `cozzle` 명령을 모른다

- 셸이 zsh·bash·sh가 아니면(fish, nu 등) 안내를 붙이는 셸 함수가 정의되지 않습니다. 셸을 바꾸거나 `cozzle guide` 내용을 직접 알려 주세요.
- `command claude`로 실행하면 안내 없이 원래 명령이 돕니다.
- 하위 명령(`claude mcp …`, `codex login` 등)에는 안내를 붙이지 않습니다.

### 하단에 Claude 한도(5시간·주간)가 안 나온다

Claude Code에 로그인되어 있어야 하고, `curl`이 있어야 합니다. 사용량 API가 실패하면 5분 동안 비워 두고 다시 묻지 않습니다. 모델과 컨텍스트는 세션 기록에서 읽으므로 따로 나옵니다.

### 프로필 이미지가 안 바뀐다

이미지가 없다는 응답도 기억해 두기 때문에, 나중에 사진을 올린 사람은 그대로 이니셜로 보입니다. 캐시를 지우고 Git 그래프 탭을 새로 여세요.

```sh
rm ~/.cache/cozzle/avatars/*.none
```

### 저장하지 않은 편집 탭이 안 닫힌다

한 번은 막고 알림을 띄웁니다. 저장하려면 `⌘S`, 버리려면 한 번 더 닫으세요.

### Git 그래프에서 체크아웃이 실패한다

커밋하지 않은 변경이 체크아웃과 겹치면 git이 거절합니다. 검색 칸 오른쪽에 git 메시지가 그대로 나옵니다. 변경을 커밋하거나 터미널에서 `git stash`로 치운 뒤 다시 하세요.

## 알려진 한계

**운영체제**
- Windows에서는 [작업 중 잠자기 막기](AI-Agents#작업-중-잠자기-막기)가 아직 동작하지 않습니다.
- 브라우저 JS 대화상자(`alert`·`confirm`·`prompt`)는 macOS만 Cozzle이 직접 띄우고, 다른 운영체제는 웹뷰 엔진 기본 동작을 따릅니다.

**화면과 탭**
- 탭은 같은 워크스페이스 안에서만 끌어 옮길 수 있습니다.
- 편집 탭은 복제되지 않습니다.
- 파일 트리는 한 번에 2,000줄까지 펼칩니다.
- 브라우저는 `http`·`https`만 엽니다. 새 창 링크는 같은 탭에서 열립니다.

**Git**
- Git 그래프는 최근 커밋 1,000개까지 보이고, 줄기 8개를 넘으면 그림을 자릅니다.
- 커밋은 항상 모든 변경을 올립니다(`git add --all`). 일부만 커밋하려면 터미널을 쓰세요.
- 프로필 이미지는 작성자 한 명씩 차례로 받습니다. 작성자가 아주 많은 저장소에서는 다 나오기까지 시간이 걸립니다.

**편집기**
- 2MB 넘는 파일, UTF-8이 아닌 파일은 열지 않습니다.
- 밖에서 바뀐 파일을 열린 탭에 자동으로 다시 읽어 오지 않습니다.

**에이전트**
- Claude의 남은 컨텍스트는 어림값입니다. 창 크기를 200K로 보고, 모델 이름에 `[1m]`이 있거나 200K를 넘으면 1M으로 봅니다.
- 검색 결과는 500줄, 알림은 100건, 세션 목록은 50개까지입니다.

## 그 밖의 질문

### 데이터를 어디로 보내나요?

계정·서버·텔레메트리가 없습니다. 밖으로 나가는 요청은 [보안과 개인정보](Security-and-Privacy#밖으로-나가는-네트워크-요청)에 모두 적었습니다.

### 외부 기여(PR)를 받나요?

받지 않습니다. 팀 밖에서 연 PR은 자동으로 닫힙니다. 버그·아이디어·문의는 [이슈](Feedback-and-Issues)로 알려 주세요.
