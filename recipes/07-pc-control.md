---
title: 내 PC를 피클 손에 — 비공개 레포 + self-hosted runner로 허용된 명령만
slug: pc-control
category: computer
effort: 40~60분 (처음 한 번)
needs: [항상 켜 두는 맥 또는 리눅스 PC, 비공개 GitHub 레포 하나, GitHub Actions 사용 가능 계정]
payoff: 폰에서 한 줄로 집 PC의 상태·로그·빌드·스크린샷 확인, 실행 기록 자동 보관
risk: 높음 — 내 컴퓨터에서 명령이 실행된다. 화이트리스트와 비공개 설정이 필수
updated: 2026-12-04
---

# 🧑‍💻 내 PC를 피클 손에

> **한 줄:** 폰에서 "상태 알려 줘" 한 마디로 집 맥의 화면·로그·빌드 결과를 받습니다. 포트포워딩도, 원격 데스크톱도 없이 **이슈 하나로**.

이 레시피는 [04 에이전트 인계 규약](04-agent-handoff-protocol.md)의 확장입니다. 04가 "일을 주고받는 형식"이라면, 07은 **그 이슈가 실제로 내 컴퓨터에서 실행되게** 만드는 방법입니다.

이 레시피로 남는 것:

| 항목 | 결과 |
|---|---|
| 실행 창구 | 비공개 레포의 이슈 댓글 `/run ...` 한 줄 |
| 허용 목록 | `status`·`logs`·`build`·`restart`·`shot` 다섯 개만 |
| 결과 | 이슈 댓글 + 아티팩트(스크린샷·로그) |
| 감사 기록 | 언제 누가 무엇을 돌렸는지 레포에 남음 |
| 차단 | 삭제·권한 변경·배포·키체인 접근은 **명령이 존재하지 않음** |

---

## 먼저 알아 둘 것

이 구조는 **내 컴퓨터에서 임의 코드가 실행될 수 있는 통로**를 만듭니다. 편한 만큼 위험이 크고, 위험은 대부분 설정 세 개에서 결정됩니다.

1. **레포는 반드시 비공개.** 공개 레포에 러너를 붙이면, 워크플로를 고칠 수 있는 사람이 곧 내 PC에서 명령을 실행할 수 있는 사람입니다.
2. **PR 트리거를 쓰지 않음.** 포크에서 올라온 코드를 내 러너가 실행하면 그게 가장 흔한 사고입니다.
3. **허용 목록 방식.** "명령 문자열을 받아서 실행"이 아니라 **"다섯 개 동작 중 하나만, 정해진 인자로"** 실행합니다. 이 차이가 안전의 전부입니다.

---

## 준비물

- [ ] 항상 켜 두는 맥 또는 리눅스 PC (잠자기 해제, 전원 연결)
- [ ] GitHub 계정 (Actions 사용 가능)
- [ ] 비공개 레포 하나 (이름은 중립적으로)
- [ ] 집 PC의 `gh` 설치·로그인 (`brew install gh && gh auth login`)
- [ ] 40~60분 (처음 한 번만 하면 됩니다)

---

## 구조

```
[폰의 피클]
   │  이슈에 댓글:  /run status
   ▼
[비공개 레포 issue] ──(issue_comment 이벤트)──▶ [GitHub Actions]
                                                   │  워크플로가 큐에 넣음
                                                   ▼
                                            [집 PC의 self-hosted runner]
                                                   │  scripts/allow.sh status
                                                   ▼
                                            결과 → 이슈 댓글 + 아티팩트
```

- 피클은 **이슈에 댓글을 다는 것**까지만 합니다. 실행은 러너가 합니다.
- 러너는 **폴링**합니다. 집 PC가 켜져 있으면 몇 초 안에, 꺼져 있으면 켜질 때까지 대기합니다. 공유기 설정은 필요 없습니다.
- 폰에서 결과를 보려면 이슈를 열면 됩니다. 알림을 켜 두면 댓글이 올 때 푸시로 옵니다.

> **GitHub 쓰기 권한이 꺼져 있으면** 피클이 이슈 댓글을 남길 수 없습니다. 피클의 GitHub 연결 설정에서 "Issues and pull requests" 쓰기가 켜져 있어야 합니다.

---

## 1단계 — 비공개 레포 만들기

```bash
gh repo create home-agent --private --add-readme \
  --description "집 PC 실행 창구 (비공개)"
```

- 이름은 무엇이든 되지만 **`home`·`agent` 같은 중립적인 이름**을 씁니다.
- 협업자는 0명. 다른 사람이 이 레포에 푸시할 수 있으면, 그 사람은 내 PC에서 명령을 실행할 수 있습니다.
- 레포 안에는 **코드만** 둡니다. 비밀번호 파일, 키, 인증서, 개인 문서는 넣지 않습니다.

---

## 2단계 — 러너 등록 (집 PC에서 한 번)

레포 → **Settings → Actions → Runners → New self-hosted runner** → 운영체제 선택 → 화면에 나온 명령을 그대로 실행합니다.

```bash
# 예: macOS. 화면에 나온 버전·토큰을 그대로 씁니다.
mkdir ~/actions-runner && cd ~/actions-runner
curl -o actions-runner.tar.gz -L <화면에 나온 다운로드 URL>
tar xzf actions-runner.tar.gz

./config.sh --url https://github.com/<내계정>/home-agent --token <화면에 나온 토큰> \
  --labels home-mac --name home-mac-1

# 서비스로 등록 (로그인 없이도 뜨게)
./svc.sh install
./svc.sh start
```

확인할 것:

- **Settings → Actions → Runners**에 `Idle`로 보이면 성공.
- 등록 토큰은 **1시간**이면 만료됩니다. 늦었으면 화면에서 다시 받습니다.
- 결과를 이슈 댓글로 남기려면 집 PC에 **`gh`(GitHub CLI)가 설치되어 있고 로그인**되어 있어야 합니다. 없으면 `brew install gh && gh auth login`.
- 러너는 **내 사용자 권한 그대로** 실행됩니다. 그래서 다음 절이 중요합니다.

### 러너를 실행할 계정을 나누는 게 좋습니다

가능하면 **전용 표준 사용자 계정**(예: `agent`)을 만들어 그 계정에서 러너를 돌립니다. 그러면 러너가 읽을 수 있는 범위가 그 계정의 홈으로 줄어듭니다. 계정을 나누기 어렵다면 최소한 아래를 지킵니다.

- 레포 체크아웃은 `~/actions-runner/_work` 아래에만 생기게 하고, 작업 폴더를 홈 최상위로 두지 않습니다.
- `~/.ssh`, `~/Library/Keychains`, 금융·세무 문서 폴더는 **허용 스크립트에서 경로 자체를 거부**합니다.
- 러너를 관리자(sudo)로 실행하지 않습니다.

---

## 3단계 — 워크플로 (이슈 댓글이 방아쇠)

`.github/workflows/pc-agent.yml`을 만듭니다. **PR 트리거는 넣지 않습니다.**

```yaml
name: pc-agent

on:
  issue_comment:
    types: [created]
  workflow_dispatch:
    inputs:
      verb:
        description: "status | logs | build | restart | shot"
        required: true
        default: "status"
      arg:
        description: "대상 (예: web, app)"
        required: false
        default: ""
      issue:
        description: "결과를 남길 이슈 번호"
        required: false
        default: ""

permissions:
  contents: read
  issues: write

jobs:
  run:
    # 댓글이 "/run "으로 시작하고, 레포 권한이 있는 사람이 쓴 것만
    if: >
      github.event_name == 'workflow_dispatch' ||
      (startsWith(github.event.comment.body, '/run ') &&
       contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'),
                github.event.comment.author_association))
    runs-on: [self-hosted, home-mac]
    timeout-minutes: 15

    steps:
      - uses: actions/checkout@v4

      - name: 명령 해석
        id: parse
        env:
          BODY: ${{ github.event.comment.body }}
          IN_VERB: ${{ inputs.verb }}
          IN_ARG: ${{ inputs.arg }}
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "verb=$IN_VERB" >> "$GITHUB_OUTPUT"
            echo "arg=$IN_ARG"   >> "$GITHUB_OUTPUT"
          else
            # "/run logs web" → verb=logs arg=web
            set -- $BODY
            echo "verb=${2:-}" >> "$GITHUB_OUTPUT"
            echo "arg=${3:-}"  >> "$GITHUB_OUTPUT"
          fi

      - name: 허용 목록 실행
        run: bash scripts/allow.sh "${{ steps.parse.outputs.verb }}" "${{ steps.parse.outputs.arg }}" | tee out.txt

      - name: 결과 회신
        if: always()
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          ISSUE: ${{ github.event.issue.number || inputs.issue }}
          VERB: ${{ steps.parse.outputs.verb }}
        run: |
          {
            echo "### 실행 결과 — \`${VERB:-?}\`"
            echo '```'
            tail -n 60 out.txt 2>/dev/null || echo "(출력 없음)"
            echo '```'
            echo "실행: $(date '+%Y-%m-%d %H:%M:%S') · $(hostname -s)"
          } > comment.md
          if [ -n "$ISSUE" ]; then gh issue comment "$ISSUE" --body-file comment.md; fi

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: out
          path: out.txt
```

**중요한 두 줄**

- `if:`의 `author_association` 검사가 없으면, 이슈에 댓글을 쓸 수 있는 사람이면 누구나 실행할 수 있습니다.
- `run:`에 이벤트 텍스트를 직접 넣지 않고 `env:`로 넘깁니다. 댓글 본문을 셸에 그대로 붙이면, 본문에 셸 문법을 넣는 것만으로 명령이 실행됩니다.

워크플로 파일은 **기본 브랜치(`main`)에 있어야** 댓글 이벤트로 실행됩니다. 다른 브랜치에만 올려 두면 아무 일도 일어나지 않습니다.

또 하나. 피클이 **봇 계정 이름으로** 댓글을 남기면 `author_association`이 `NONE`으로 보여서 실행이 건너뛰어질 수 있습니다. 그때는 두 가지 중 하나를 고릅니다.

- 검사를 `github.event.comment.user.login == '<내 계정>'`처럼 **로그인 이름 비교**로 바꿉니다.
- 댓글 대신 **`workflow_dispatch`**(수동 실행)로 돌리고, 피클에게는 "이슈에 실행 요청만 남기고, 실행은 내가 버튼으로"로 역할을 나눕니다.

처음에는 **수동 실행으로 한 번 성공시킨 뒤** 댓글 트리거를 켜는 순서가 안전합니다.

---

## 4단계 — 허용 목록 스크립트

`scripts/allow.sh` 하나가 실질적인 자물쇠입니다. **인자를 셸에 넘기지 않고, 정해진 동작만 호출**합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

VERB="${1:-}"; ARG="${2:-}"
OUT="$HOME/agent-out"; mkdir -p "$OUT"
echo "[$(date '+%F %T')] $VERB $ARG" >> "$OUT/audit.log"

case "$VERB" in
  status)
    uptime
    df -h / | tail -1
    echo "— 실행 중인 서비스"
    launchctl list | grep -E 'com\.example\.' || true
    ;;

  logs)
    case "$ARG" in
      web)    tail -n 200 "$HOME/agent-out/web.log" ;;
      app)    tail -n 200 "$HOME/agent-out/app.log" ;;
      *)      echo "허용되지 않은 대상: $ARG"; exit 2 ;;
    esac
    ;;

  build)
    cd "$HOME/projects/site"
    npm ci --silent && npm run build
    ;;

  restart)
    case "$ARG" in
      web) launchctl kickstart -k "gui/$(id -u)/com.example.web" ;;
      *)   echo "허용되지 않은 서비스: $ARG"; exit 2 ;;
    esac
    ;;

  shot)
    # macOS: 러너 프로세스에 '화면 기록' 권한이 필요합니다
    screencapture -x "$OUT/screen-$(date +%Y%m%d-%H%M%S).png"
    echo "저장: $OUT/screen-*.png"
    ;;

  *)
    echo "허용되지 않은 명령: $VERB"
    echo "사용 가능: status | logs <web|app> | build | restart <web> | shot"
    exit 2
    ;;
esac
```

이 스크립트가 막는 것:

- 셸 주입 — 인자가 `case`로만 비교되고, 명령줄에 붙지 않습니다. `/run logs "web; rm -rf ~"`는 "허용되지 않은 대상"으로 끝납니다.
- 경로 이탈 — 경로가 코드에 고정되어 있고, 밖에서 지정할 수 없습니다.
- 관리자 권한 — 어디에도 `sudo`가 없습니다.

---

## 5단계 — 첫 실행

1. 레포에 이슈 하나를 만들고 제목을 `[AGENT] PC 상태` 정도로 둡니다.
2. 피클에게 "이 이슈에 `/run status` 댓글을 남겨 줘"라고 합니다.
3. 몇 초 뒤 이슈에 결과 댓글이 달립니다.
4. **Actions 탭**에서 실행 기록과 소요 시간을 확인합니다.
5. 스크린샷은 아티팩트로 올라옵니다. 비공개 레포의 아티팩트는 레포 권한이 있는 사람만 받을 수 있습니다.

---

## 보안 — 이 표가 레시피의 본체

| 위험 | 왜 위험한가 | 설정 |
|---|---|---|
| 레포가 공개 | 누구나 워크플로를 고쳐 내 PC에서 실행 | `--private`, 협업자 0명 |
| PR 트리거 | 포크 코드가 그대로 실행 | `on:`에 `pull_request` 넣지 않기 |
| 아무나 댓글 | 외부인이 `/run` 한 줄로 실행 | `author_association` 검사 |
| 이벤트 텍스트를 `run:`에 삽입 | 댓글만으로 셸 명령 실행 | `env:`로 넘기고 인용 |
| 러너가 개인 계정 | 홈 전체·키체인·금융 문서 접근 | 전용 계정, 경로 고정 |
| 토큰 범위 과다 | 레포 밖까지 쓰기 | `permissions:` 최소 (`contents: read`, `issues: write`) |
| 비밀값을 레포에 | 이력에 영구 기록 | Secrets 사용, 코드에 값 없음 |
| 기록 없음 | 무슨 일이 있었는지 모름 | `audit.log` + 이슈 댓글 + Actions 로그 |
| 러너 방치 | 오래된 기기·계정이 계속 살아 있음 | 안 쓰면 `./svc.sh stop` + Settings에서 Remove |

### 명령으로 만들지 않는 것

아래는 **허용 목록에 아예 넣지 않습니다.** "막는 코드"를 쓰는 것보다 "없는 동작"으로 두는 게 안전합니다.

- 파일 삭제·이동·이름 변경 (`rm`, `mv`)
- 권한·소유자 변경 (`chmod`, `chown`), 관리자 권한 (`sudo`)
- 배포·릴리스 (`deploy`, `git push`) — 배포는 사람이 리뷰한 PR로만
- 키체인·비밀번호 접근 (`security`, 브라우저 프로필·쿠키 폴더)
- 결제·금융 사이트 자동 조작
- 메일 발송·메시지 전송 (대외 발신은 05의 승인 절차를 따로)

---

## 프롬프트 (그대로 복사)

```
집 PC를 내 이슈 댓글로 조작할 수 있게 세팅해 줘. 04의 이슈 규약을 그대로 쓰고, 실행만 추가하는 방식이야.

1. 비공개 레포를 하나 만들고 이름을 알려 줘 (중립적인 이름으로).
2. 집 PC에서 self-hosted runner를 등록하는 명령을 순서대로 알려 줘. 내가 직접 실행할게.
   라벨은 home-mac, 서비스로 등록까지.
3. 이슈 댓글 "/run <명령> [대상]"으로만 실행되는 워크플로를 만들어 줘.
   - 트리거는 issue_comment와 workflow_dispatch만. pull_request는 절대 넣지 마.
   - 댓글 작성자가 레포 권한자인지 검사해 줘.
   - 댓글 본문을 셸에 직접 넣지 말고 env로 넘겨 줘.
4. 허용 명령은 다섯 개만: status, logs <web|app>, build, restart <web>, shot.
   인자는 case로만 비교하고, 경로는 코드에 고정해 줘. 그 외 명령은 "허용되지 않음"으로 끝나게.
5. 결과는 이슈 댓글로 남기고, 출력 파일은 아티팩트로 올려 줘.
6. 삭제·이동·권한 변경·sudo·배포·키체인·비밀번호 폴더 접근은 명령 자체를 만들지 마.
7. 실행할 때마다 audit.log에 시각·명령·대상을 남겨 줘.

규칙:
- 레포는 반드시 private, 협업자 0명.
- 비밀번호·토큰·카드·주민번호는 레포 파일에도, 이슈에도 넣지 마.
- 무언가 실행되면 "무엇이 실제로 실행됐는지"를 Actions 로그로 확인해서 알려 줘.
- 러너가 꺼져 있으면 실행되지 않는다는 걸 먼저 알려 줘.
```

---

## 결과 보고 형식

실행할 때마다 이 여섯 줄이 남습니다. 이슈 댓글에도 같은 내용이 들어갑니다.

| 항목 | 보고에 들어갈 것 |
|---|---|
| 실행한 명령 | `verb` + `arg` (예: `restart web`) |
| 실행 시각·기기 | 날짜·시각, hostname |
| 결과 | 성공 / 실패 + 출력 마지막 3줄 |
| 증거 | 이슈 댓글 링크, Actions 실행 번호, 아티팩트 이름 |
| 부작용 | 재시작한 서비스, 바뀐 파일 |
| 실행하지 않은 것 | 거부된 명령과 이유 |

---

## 자주 걸리는 곳

| 걸리는 곳 | 결과 | 고치기 |
|---|---|---|
| 공개 레포에 러너 | 누구나 내 PC에서 명령 | 무조건 private |
| `pull_request` 트리거 | 포크 코드 실행 | 트리거에서 제외 |
| 댓글 본문을 `run:`에 삽입 | 셸 주입 | `env:` + 인용 |
| 명령 문자열을 `bash -c`로 실행 | 허용 목록이 무의미 | 동작별 `case` |
| 개인 계정으로 러너 실행 | 홈 전체 접근 | 전용 계정 |
| 맥이 잠자기 | 요청이 큐에 쌓임 | `caffeinate` 또는 전원 설정 |
| 봇 이름으로 댓글 → `NONE` | 실행이 조용히 건너뛰어짐 | 로그인 비교로 바꾸거나 수동 실행 |
| 오래된 요청이 뒤늦게 실행 | 엉뚱한 시각에 재시작 | 실행 전 30분 지난 요청은 건너뛰기 |
| 스크린샷이 안 됨 | macOS 권한 문제 | 화면 기록 권한 부여 |
| 러너를 잊음 | 계속 열린 통로 | 안 쓸 때 stop + Remove |

---

## 응용

- **외출 중 서버 점검** — `/run logs web` 한 줄로 로그 200줄을 폰에서. 집에 돌아와서 보는 것보다 빠릅니다.
- **빌드 실패 확인** — `/run build`로 실패 지점만 댓글로. CI를 새로 만들 필요 없이 기존 PC의 환경을 그대로 씁니다.
- **화면 확인** — `/run shot`으로 지금 화면 한 장. 원격 데스크톱처럼 조작은 안 되지만, "지금 어떤 상태인지"는 대부분 이걸로 충분합니다.
- **정기 점검** — 매주 월요일 09:00에 `workflow_dispatch`로 `status`를 자동 실행하고 결과를 이슈에 쌓습니다.
- **윈도우라면** — 이 레시피는 맥·리눅스 기준입니다. 윈도우에서 화면·마우스를 직접 제어하는 방식은 공개 레포 [`nahyunseok/pickle-pc-control`](https://github.com/nahyunseok/pickle-pc-control)이 다룹니다. 이쪽은 "허용된 명령만"이라 성격이 다릅니다.
