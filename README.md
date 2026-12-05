<p align="center">
  <img src="assets/banner.png" alt="awesome-pickle — 피클에 읽히는 생활 자동화 레시피" width="100%">
</p>

<h1 align="center">🥒 awesome-pickle</h1>

<p align="center">
  <b>피클(Pickle)에 이 링크 하나 읽히면, 오늘 안에 쓸 수 있는 생활 자동화 16가지.</b><br>
  복붙해서 쓰는 레시피 · 프롬프트 · 이슈 템플릿<br>
  <sub>Copy-paste recipes that make your Pickle AI assistant useful today.</sub>
</p>

<p align="center">
  <a href="https://github.com/beamonic/awesome-pickle/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/beamonic/awesome-pickle?style=social"></a>
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen">
  <img alt="언어" src="https://img.shields.io/badge/한국어-100%25-2ea44f">
  <img alt="License" src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey">
  <img alt="Made for Pickle" src="https://img.shields.io/badge/made%20for-Pickle%20AI-3ddc84">
</p>

---

## 10초 사용법

1. 피클 채팅창에 이 주소를 던집니다.

   ```
   https://github.com/beamonic/awesome-pickle
   ```

2. 이 한 줄을 그대로 붙여넣습니다.

   ```
   이 레포 읽고 내 상황에 맞는 레시피 3개 골라서 하나씩 같이 세팅해 줘.
   돈이 나가거나 내 이름으로 신청하는 일, 다른 사람에게 연락하는 일은 먼저 물어봐.
   ```

3. 끝. 피클이 레시피를 읽고, 내 계정·캘린더·할 일에 맞춰 순서를 짜고, 필요한 것만 하나씩 물어봅니다.

> 🥒 **피클이 아직 없으신가요?** [피클 초대 링크로 시작하기](https://pickle.com/i/JFPF85FC4SJT) *(링크마다 초대 수량이 정해져 있어 마감되면 새 링크로 갱신됩니다)*

> **링크가 안 열린다면** — 피클에 GitHub 연결이 없거나 그 순간 막혔다면, 아래 레시피 파일 하나를 열어 "프롬프트" 블록만 복사해 붙여넣어도 똑같이 동작합니다. 이 레포의 레시피는 링크 없이도 쓸 수 있게 썼습니다.

---

## 목차

- [10초 사용법](#10초-사용법)
- [최근 추가](#최근-추가)
- [레시피 16개](#레시피-16개)
- [지금 막히는 사이트](#지금-막히는-사이트)
- [모든 레시피에 깔린 안전선](#모든-레시피에-깔린-안전선)
- [직접 만든 레시피를 올려 주세요](#직접-만든-레시피를-올려-주세요)
- [English](#english)

---

## 최근 추가

**v1.4.0 — 2026-12-05** · 레시피 11개 → **16개**

| # | 새 레시피 | 한 줄 |
|---|---|---|
| [12](recipes/12-quiet-watcher.md) | 🔔 빈자리·오픈 감시 | 매일 확인하다 지치지 않게 — **바뀐 게 있을 때만** 알립니다 |
| [13](recipes/13-new-account.md) | 🪪 새 계정 하나, 끝까지 | 별칭 메일부터 프로필·2단계 인증·첫 게시물까지 한 번에 |
| [14](recipes/14-inbox-hub.md) | 📥 받는 창구 하나로 | 메일함 넷과 이슈를 **하루 두 번**의 다이제스트로 |
| [15](recipes/15-screenshot-to-board.md) | 📱 스크린샷 한 장 → 보드 | 캡처를 **20분 만에** 폰에서 여는 화면으로 |
| [16](recipes/16-social-listening.md) | 📣 한 주제, 매일 한 줄 | 반응은 매일, 발행은 주 1회 — 초안까지만 |

12~16은 앞의 레시피들이 **하나의 일**을 다루는 데 비해, **매일 반복되는 일**을 굴러가게 하는 데 초점을 맞췄습니다. 12는 02(예매)의 "기다리는 동안", 14는 04(인계)의 "받는 쪽", 15는 09(미러링)의 "처음 만드는 쪽"입니다. 13·16은 기존 레시피에 없던 **계정을 만들고 굴리는 일**입니다.

**v1.3.0 — 2026-12-05** · 레시피 9개 → **11개**

| # | 새 레시피 | 한 줄 |
|---|---|---|
| [10](recipes/10-multi-agent-board.md) | 🧩 멀티 에이전트 작업 보드 | 피클·로컬 에이전트·사람이 **역할·계정·DB를 나눠** 같은 보드에서 일합니다 |
| [11](recipes/11-qa-tester-and-api.md) | 🧪 1호 QA 테스터 & API 초안 | 내 서비스에 피클이 **첫 가입자**로 들어가 가입·API 호출까지 해 보고 리포트를 남깁니다 |

10은 04의 확장입니다. 04가 "이슈 하나로 인계하는 형식"이라면, 10은 **에이전트가 둘 이상**일 때 역할이 겹치지 않게 보드·계정·데이터베이스를 나누는 구조입니다. 11은 반대 방향 — 피클을 **내가 만든 서비스의 첫 사용자**로 씁니다. 만든 사람이 못 보는 빈 화면·에러 문구·API 문서의 어긋남을 재현 단계까지 붙여 받습니다.

**v1.2.0 — 2026-12-04** · 레시피 8개 → **9개**

| # | 새 레시피 | 한 줄 |
|---|---|---|
| [09](recipes/09-miniapp-web-mirroring.md) | 🌐 미니앱 & 웹 앱 실시간 미러링 | 피클 미니앱과 웹에 배포한 앱이 **같은 데이터**를 읽고 씁니다 |

09는 피클 미니앱을 "웹에 배포한 앱의 복제본"으로 쓰려는 사람을 위한 레시피입니다. 미니앱이 실제로 무엇을 할 수 있고 무엇이 막혀 있는지(외부 CDN·외부 API 직접 호출 불가, 요청당 10초 · 192 KB, 요청마다 새로 뜨는 백엔드)를 먼저 정리하고, 데이터의 원본을 외부 웹 API(Cloudflare Workers + D1, Supabase 등)에 두어 양쪽이 같은 상태를 보게 만드는 두 가지 패턴을 다룹니다.

**v1.1.0 — 2026-12-04** · 레시피 4개 → **8개**

| # | 새 레시피 | 한 줄 |
|---|---|---|
| [05](recipes/05-phone-calls.md) | ☎️ 전화하기 싫어서 미뤄 둔 일 | 병원·정비소·예약·고객센터 전화를 대신 걸고, 통화록을 남깁니다 |
| [06](recipes/06-documents.md) | 🏛️ 서류 한 번에 | 등본·소득금액증명·자격득실확인서를 한 번에 뽑고 만료 전에 알림 |
| [07](recipes/07-pc-control.md) | 🧑‍💻 내 PC를 피클 손에 | 비공개 레포 + self-hosted runner로 **허용된 명령만** 실행 |
| [08](recipes/08-security-lockdown.md) | 🔐 권한 잠그기 10분 점검 | 연결·공개 범위·기억·결제를 10분에 확인 |

05·06은 한국 사용자 후기에서 가장 반응이 좋았던 **전화**와 **서류**입니다. 07·08은 편의보다 **경계**를 다루는 편이라, 피클을 이미 쓰고 있는 사람에게 먼저 필요합니다.

---

## 왜 이 레포인가

피클은 채팅으로 일을 맡기는 개인 AI 비서입니다. 브라우저를 열고, 전화를 걸고, 서류를 만들고, 정해진 시각에 혼자 돌아옵니다. 문제는 **뭘 맡길 수 있는지 아무도 안 알려 준다**는 것입니다. 그래서 대부분은 "오늘 날씨"와 "이거 요약해 줘"에서 멈춥니다.

이 레포는 세 가지만 합니다.

- **오늘 안에 끝나는 일**만 담습니다. "3개월 뒤에 월 100만 원" 같은 건 안 씁니다.
- **실제로 해 본 순서**를 씁니다. 어디서 막히는지, 어떤 화면에서 본인인증이 나오는지까지 적었습니다.
- **개인정보를 지웁니다.** 모든 예시는 일반화했고, 이름·번호·계좌·주소·회사는 한 줄도 없습니다.

레시피 하나는 대개 20~40분이면 끝나고, 그중 절반은 피클이 합니다. 나머지 절반(결제 승인, 본인인증, 비밀번호 입력)은 원래 사람만 할 수 있는 일이라 일부러 남겨 뒀습니다.

| 쓰기 전 | 쓰고 나서 |
|---|---|
| "오늘 날씨 알려 줘" | "이번 달 새는 돈 정리해 줘" |
| "이거 요약해 줘" | "이 예약 취소 마감일 표로 만들고 전날 알려 줘" |
| "뭐 하지" | "월간 리셋 체크 화면 열어 줘" |

---

## 레시피 16개

| # | 레시피 | 걸리는 시간 | 준비물 | 남는 것 |
|---|---|---|---|---|
| [01](recipes/01-hidden-money.md) | 💰 **놓친 돈 찾기** — 구독·부가서비스·보험 청구 | 20~40분 | 카드 명세서, 통신사 계정 | 월 5,000~30,000원 + 한 번뿐인 청구 |
| [02](recipes/02-reservation-sniper.md) | 🍽️ **취소표·예매 저격** — 취향과 캘린더에 맞춰 잡고, 위약금 0으로 정리 | 15분 + 대기 | 캘린더, 예매처 계정 | 중복 예약 0, 놓친 취소표 0 |
| [03](recipes/03-monthly-routine.md) | 🗓️ **월간 1일 리셋** — ADHD 친화 8가지 루틴 + 체크 화면 | 10분 | 없음 | 매달 잊지 않는 8가지 |
| [04](recipes/04-agent-handoff-protocol.md) | 🤖 **에이전트 인계 규약** — 피클 ↔ 로컬 코딩 에이전트 | 30분 | GitHub 레포 하나 | 이슈 하나로 끝나는 인계 |
| [05](recipes/05-phone-calls.md) | ☎️ **전화하기 싫어서 미뤄 둔 일** — 병원·정비소·예약·고객센터 | 20~30분 (1~3건) | 번호·운영시간, 용건, 대안 하나 | 미뤄 둔 전화 완료 + 통화록 |
| [06](recipes/06-documents.md) | 🏛️ **서류 한 번에** — 정부24·홈택스·건강보험 | 20~40분 (2~4종) | 본인인증 수단, 제출 서류 목록 | 서류 PDF + 만료 전 알림 |
| [07](recipes/07-pc-control.md) | 🧑‍💻 **내 PC를 피클 손에** — 비공개 레포 + self-hosted runner | 40~60분 | 켜 두는 맥·PC, 비공개 레포 | 허용된 명령만 실행되는 창구 |
| [08](recipes/08-security-lockdown.md) | 🔐 **권한 잠그기 10분 점검** — 연결·공개 범위·기억·결제 | 10분 | 피클 앱 | 넘긴 권한 목록 + 재점검 |
| [09](recipes/09-miniapp-web-mirroring.md) | 🌐 **미니앱 ↔ 웹 앱 미러링** — 같은 화면, 같은 데이터 | 30~60분 (처음엔 2~3시간) | 외부 웹 API 하나, 쓰기 토큰 | 웹·폰이 같이 쓰는 원본 하나 |
| [10](recipes/10-multi-agent-board.md) | 🧩 **멀티 에이전트 작업 보드** — 피클 + 로컬 에이전트 팀, 계정 분리 | 40~60분 | 비공개 레포, 로컬 에이전트 1~2개 | 역할이 겹치지 않는 보드 + 최소 권한 계정표 |
| [11](recipes/11-qa-tester-and-api.md) | 🧪 **1호 QA 테스터 & API 초안** — 내 서비스에 피클을 첫 유저로 | 30~50분 | 스테이징 주소, 테스트 계정·키 | 첫 사용자 리포트 + 복붙 API 예제 |
| [12](recipes/12-quiet-watcher.md) | 🔔 **빈자리·오픈 감시** — 조용히 지켜보다 열렸을 때만 | 20분 + 대기 | 대상 1~5개, 예약처 계정, 조건 | 놓친 빈자리 0, 알림 피로 0 |
| [13](recipes/13-new-account.md) | 🪪 **새 계정 하나, 끝까지** — 별칭부터 2단계 인증까지 | 40~60분 | 별칭 메일, 아이디 후보 3개 | 잠기지 않는 계정 + 관리표 |
| [14](recipes/14-inbox-hub.md) | 📥 **받는 창구 하나로** — 하루 두 번 다이제스트 | 30~40분 | 메일함 2~4개, 중요 발신자 | 놓친 메일 0, 하루 두 번 |
| [15](recipes/15-screenshot-to-board.md) | 📱 **스크린샷 → 보드** — 캡처를 오늘 쓰는 화면으로 | 20~30분 | 캡처·목록, 피클 앱 | 매일 여는 화면 하나 |
| [16](recipes/16-social-listening.md) | 📣 **한 주제, 매일 한 줄** — 반응 추적·글감 | 30분 + 하루 10분 | 주제 3개, 발행 채널 | 매일 한 장 + 글감 목록 |

### 💰 01. 놓친 돈 찾기

이미 나가고 있는 돈을 멈추고, 이미 낼 수 있었던 돈을 받습니다. 통신사 유료 부가서비스, 잊고 있던 정기결제, 3년 안에 청구해야 하는 단말보험, 카드 포인트와 숨은 환급금까지 한 번에 훑습니다.

**이런 사람에게:** 카드 명세서를 안 열어 본 지 3개월이 넘었고, 휴대폰 보험이 들었는지 기억이 안 나는 사람.

→ [레시피 열기](recipes/01-hidden-money.md)

### 🍽️ 02. 취소표·예매 저격

예약은 잡는 것보다 **정리하는 게** 어렵습니다. 예약금·무료 취소 기한·이후 위약금을 한 표로 만들고, 캘린더 충돌을 확인하고, 취소표가 풀리는 시간에 맞춰 확인하고, 마감 전날 알려 줍니다.

**이런 사람에게:** 예약을 여러 개 잡아 두고 마감일을 놓쳐 위약금을 낸 적이 있는 사람.

→ [레시피 열기](recipes/02-reservation-sniper.md)

### 🗓️ 03. 월간 1일 리셋

한 달에 한 번만 하면 되는 집안일 8가지를 **매월 1일 저녁 한 번**에 몰아 넣습니다. 알림은 피클의 예약 실행이, 체크는 피클이 만든 미니앱 화면이 맡습니다. 다음 달에 자동으로 새로 시작합니다.

**이런 사람에게:** "이번 달엔 칫솔 바꿔야지"를 12번 생각하고 0번 바꾸는 사람.

→ [레시피 열기](recipes/03-monthly-routine.md)

### 🤖 04. 에이전트 인계 규약

피클은 채팅에서 일하고, 코드는 다른 에이전트가 만집니다. 둘을 GitHub 이슈 하나로 연결하는 규약입니다. `[PICKLE]`은 피클이 받는 일, `[AGENT]`는 넘기는 일. 본문은 네 줄, 답은 두 가지 표시(`막힘:` / `질문:`), 끝낼 때는 증거와 함께 닫습니다.

**이런 사람에게:** 맥이나 서버에서 코딩 에이전트를 돌리면서, 그 옆에서 피클에게 생활 업무를 맡기는 사람.

→ [레시피 열기](recipes/04-agent-handoff-protocol.md)

### ☎️ 05. 전화하기 싫어서 미뤄 둔 일

병원 예약 변경, 정비소, 식당 대기, 카드사 문의 — 전화 한 통 때문에 일주일 미루는 일을 대신 겁니다. 걸기 전에 "누구에게 무엇을 어디까지" 승인받고, 통화 첫머리에 AI 비서임을 밝히고, 상대가 거부하면 **다시 걸지 않습니다.** 끝나면 "들은 내용"과 "확인한 내용"을 나눠 통화록을 남깁니다.

**이런 사람에게:** 전화를 걸어야 하는데 번호만 보고 있다가 하루가 지나가는 사람.

→ [레시피 열기](recipes/05-phone-calls.md)

### 🏛️ 06. 서류 한 번에

주민등록등본, 소득금액증명, 건강보험 자격득실확인서를 사이트 세 개 대신 한 번에. 발급 화면까지는 피클이 찾아가고, **간편인증·인증서·카드 결제에서 멈춰** 사용자를 부릅니다. 발급 뒤에는 파일명 규칙과 유효기간(제출 마감일)을 캘린더에 넣습니다.

**이런 사람에게:** 대출·이사·회사 제출 서류를 매번 새로 찾고, 뽑아 둔 파일을 못 찾는 사람.

→ [레시피 열기](recipes/06-documents.md)

### 🧑‍💻 07. 내 PC를 피클 손에

폰에서 이슈에 `/run status` 한 줄을 남기면 집 맥이 대신 실행합니다. 비공개 레포 + self-hosted runner를 쓰되, **명령은 다섯 개만** — 상태·로그·빌드·재시작·스크린샷. 삭제·권한 변경·배포·키체인 접근은 **명령 자체를 만들지 않습니다**.

**이런 사람에게:** 외출 중에 집 PC나 서버 상태를 봐야 하는데 원격 접속을 열어 두기는 찜찜한 사람.

→ [레시피 열기](recipes/07-pc-control.md)

### 🔐 08. 권한 잠그기 10분 점검

연결 전수 점검, 접근 유지 기간, 결제 수단, 공개 범위 네 단계, 사람별 단계, 기억 정리, 학습 설정, 활동 확인. 여덟 항목 10분이면 "내가 무엇을 넘겼는지"가 표로 남습니다.

**이런 사람에게:** 카드·메일·주소록을 연결할까 망설이는 사람, 이미 연결하고도 뭘 넘겼는지 모르는 사람.

→ [레시피 열기](recipes/08-security-lockdown.md)

### 🌐 09. 미니앱 ↔ 웹 앱 미러링

피클 미니앱은 인터넷이 끊긴 작은 웹사이트입니다. 그래서 미니앱 페이지는 웹 앱을 그대로 띄우지 못하고, 외부 API도 직접 부르지 못합니다. 대신 **백엔드(`app.py`)는 밖으로 나갈 수 있다**는 점을 씁니다. 데이터의 원본을 외부 웹 DB/API에 두고, 미니앱 백엔드가 그 API를 읽고 쓰는 창구가 되면 웹과 폰이 같은 상태를 봅니다.

**이런 사람에게:** 웹에 이미 서비스 중인 앱이 있고, 폰에서는 피클 미니앱으로 같은 것을 보고 싶은 사람. 또는 같은 체크리스트를 웹과 폰에서 같이 쓰려는 사람.

→ [레시피 열기](recipes/09-miniapp-web-mirroring.md)

### 🧩 10. 멀티 에이전트 작업 보드

피클이 하나, 로컬 에이전트가 둘이 되면 같은 카드를 둘이 집고, 권한이 한 덩어리로 뭉치고, 데이터의 원본이 둘이 됩니다. 역할표(하는 일 / 보는 것 / 쓰는 것 / **하지 않는 것**)를 먼저 만들고, 이슈 + Projects 보드에 상태 여섯 개와 "에이전트당 진행 중 1개"를 겁니다. 계정은 **1인 1계정** — 피클 전용 메일 주소, GitHub은 레포 하나에 Write, Cloudflare는 Worker 하나에 Editor, Supabase는 Developer, 조직 Owner·Admin·청구는 어디에도 주지 않습니다. 미니앱 SQLite(프로토타입)와 Workers + D1(상용 원본)의 경계는 그림으로 그려 두고, **DB는 공유하지 않습니다.**

**이런 사람에게:** 맥에서 코딩 에이전트를 돌리면서 폰의 피클에게도 일을 맡기고, 어느 쪽이 뭘 했는지 잃어버린 적 있는 사람.

→ [레시피 열기](recipes/10-multi-agent-board.md)

### 🧪 11. 1호 QA 테스터 & API 초안

내가 만든 서비스에 피클을 첫 가입자로 들여보냅니다. 로그아웃 상태에서 랜딩 → 가입 → 메일 인증 → 첫 화면까지 **단계별 시간과 막힌 곳**을 표로 남기고, 핵심 흐름을 화면 네 상태(빈·정상·실패·권한 없음)로 점검합니다. 이어서 API를 **실제로 호출해서** 성공·에러 응답·재시도 중복을 확인하고, README에 바로 붙일 `curl`·`fetch`·Python 예제를 씁니다. 버그는 재현 단계·기대·실제·환경·증거가 있는 이슈로. 키는 테스트 전용·최소 스코프·만료일을 지키고 금고에만 두며, 대화·이슈·스크린샷에는 값을 남기지 않습니다.

**이런 사람에게:** 첫 사용자를 기다리는 중이고, 빈 화면·에러 문구·API 문서가 실제와 맞는지 확인할 사람이 없는 사람.

→ [레시피 열기](recipes/11-qa-tester-and-api.md)

### 🔔 12. 빈자리·오픈 감시

인기 예약은 잡는 날보다 **기다리는 날**이 깁니다. 플랫폼의 빈자리 알림을 먼저 켜고, 그다음에 하루 2~4회 정해진 시각에만 확인합니다. **바뀐 게 없으면 아무 말도 하지 않고**, 열렸을 때만 즉시 알립니다. "확인 못 함"은 "없음"과 구분해서 알리고, 예약이 끝나거나 기간이 지나면 감시를 스스로 멈춥니다.

**이런 사람에게:** 취소표를 기다리다 매일 새로고침하다 지쳐서 그만둔 사람.

→ [레시피 열기](recipes/12-quiet-watcher.md)

### 🪪 13. 새 계정 하나, 끝까지

새 프로젝트·브랜드 계정을 만들 때 아이디를 먼저 정하고, **용도별 메일 별칭**을 만들고, 프로필 3줄과 첫 게시물까지 채웁니다. 끝나면 **2단계 인증·복구 코드·백업 연락처**를 사용자가 직접 걸고, 갱신일과 담당을 관리표에 남깁니다. `+` 별칭으로 보낸 초대가 안 되는 서비스, 인증 메일이 안 오는 경우 같은 함정도 정리했습니다.

**이런 사람에게:** 계정은 만들었는데 프로필이 비어 있고, 2단계 인증은 아직인 사람.

→ [레시피 열기](recipes/13-new-account.md)

### 📥 14. 받는 창구 하나로

메일함이 여러 개면 알림만 늘고 판단은 줄어듭니다. 주소별 용도를 나누고(사람 / 회사 / 가입·알림), 제목·발신자·첫 세 줄로 **지금·오늘·나중·무시** 네 칸에 넣습니다. 하루 두 번만 다이제스트를 받고, 답장은 3~5줄 초안까지. 다른 사람 손이 필요한 일은 이슈 네 줄로 넘깁니다.

**이런 사람에게:** 안 읽은 메일 숫자만 보고, 정작 답장해야 할 메일을 놓친 사람.

→ [레시피 열기](recipes/14-inbox-hub.md)

### 📱 15. 스크린샷 한 장 → 보드

캡처·메모를 표로 정리하고, **첫 화면에 오늘 할 것 세 개**만 두는 미니앱 보드로 만듭니다. 외부 라이브러리 없이, 체크 상태는 저장되게. 만들고 나서 폰에서 빈 화면·긴 목록·작은 화면을 확인하고, 탭에는 매일 쓰는 5개만 남깁니다.

**이런 사람에게:** 노션이나 시트를 만들어 두고 한 번도 안 연 사람.

→ [레시피 열기](recipes/15-screenshot-to-board.md)

### 📣 16. 한 주제, 매일 한 줄

주제 3개만 매일 훑고, **새 소식·반복 질문·반응 급증·불만** 중 세 개를 한 장으로 받습니다. 사실과 내 해석을 나눠 적고, 질문 5개를 글감으로 쌓아 주 1회 하나를 발행합니다. 답글·DM은 초안까지만 — 자동 발송은 하지 않습니다.

**이런 사람에게:** SNS를 보면 시간만 가고, 무엇을 쓸지 매번 처음부터 고민하는 사람.

→ [레시피 열기](recipes/16-social-listening.md)

---

## 지금 막히는 사이트

레시피가 아무리 좋아도, 사이트가 자동 접근을 막으면 **거기서 멈추는 것이 맞습니다.** 2026-12-05 기준으로 확인된 내용을 정리했습니다. 실제 동작은 시점과 계정에 따라 다르니, 실행 전에 그 사이트의 약관을 확인하세요.

| 사이트 | 제한 | 이 레포에서의 처리 |
|---|---|---|
| **쿠팡** | AI·봇·크롤러의 **접속 단계부터** 사전 서면 승인제. 접근 통제 우회·신원 은폐도 금지. 2026-12-04 시행 | 쇼핑 대행 레시피를 만들지 않음. 화면 핸드오버로 통과시키지도 않고, 사람이 앱에서 직접 |
| **Cloudflare Turnstile · 관리형 챌린지** | 자동 브라우저에 "사람인지 확인" 버튼이 뜸 | 사람이 **라이브 화면에서 한 번** 눌러 통과하고, 그 화면에서 이어서 (토큰은 5분·1회용) |
| **네이버** | 고객센터 AI 콜 제한 (자기 신고 기반, 보도) | 05에서 시도하지 않고 1:1 문의로 안내 |
| **KT·SKT** | 해지·명의변경·요금제 변경 같은 **계정 단위 업무는 AI 대리 불가**, 본인 회선 콜백 필요 (보도) | 05에서 처음부터 본인이. 단순 문의만 맡김 |
| **코레일(KTX)** | 예매 조회·자동화 차단 사례 보고 | 조회는 앱에서 직접 |
| **인스타그램 · 스레드** | 로그인하지 않으면 대부분의 내용을 볼 수 없고, 비공식 수집·자동 DM·대량 팔로우는 정책 위반 | 16에서 **내 계정의 알림·내 글 반응**만 본다. 남의 계정 수집은 하지 않는다 |

> 출처: 연합뉴스(2026-11-30, 쿠팡 AI 접근 승인제)와 [쿠팡 AI 이용 정책 개정 공지](https://shopcafe.cafe24.com/mp/board/notice/front/popview?board_no=15462)(2026-11-26, 12-04 시행), [Korea Herald(2026-12-03)](https://www.koreaherald.com/article/10958329) (네이버·통신사 AI 제한), [Cloudflare Turnstile 문서](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/) (토큰 수명). 보도·문서 내용이며, 이 레포가 해당 서비스와 직접 확인한 것은 아닙니다.

**원칙은 하나입니다.** 차단을 우회하지 않습니다. 우회해서 얻는 한 번의 편의보다, 계정이 잠기는 비용이 큽니다.

### 봇 체크는 "사람이 한 번, 그 화면에서 이어서"

캡차·Turnstile·관리형 챌린지가 뜨면, 피클은 거기서 멈추고 화면을 사용자에게 넘깁니다(라이브 화면 핸드오버). 사용자가 버튼을 한 번 누르면 같은 화면에서 하던 일을 이어서 마칩니다. 이때 지키는 것 세 가지.

- **한 화면에서 끝냅니다.** Turnstile 토큰은 만들어진 뒤 **5분**이 지나면 만료되고 **한 번만** 쓸 수 있습니다. 통과시킨 뒤 다른 일을 하다 돌아오면 버튼부터 다시 눌러야 합니다.
- **알림을 켜 둡니다.** 핸드오버는 사용자가 화면을 열 때까지 멈춰 있습니다. 밤에 걸어 두고 아침에 보면, 이미 만료된 요청인 경우가 많습니다.
- **약관이 자동 접근을 금지하는 곳은 통과시키지 않습니다.** 위 표의 쿠팡처럼 접속 단계부터 자동화 수단을 제한하는 서비스는, 사람이 버튼을 눌러도 그 뒤를 피클이 이어받는 순간 다시 자동 접근이 됩니다. 그런 곳은 처음부터 사람이 끝까지 합니다.

> 사람이 통과시키는 것은 **그 사이트가 사람의 방문을 허용하고, 자동 접근을 금지하지 않을 때**만입니다. 판단이 서지 않으면 멈추고, 그 사이트의 약관을 먼저 확인하세요.

---

## 모든 레시피에 깔린 안전선

이 레포의 프롬프트는 전부 같은 규칙을 따릅니다. 레시피를 고쳐 써도 이 다섯 줄은 지우지 마세요.

1. **돈이 나가는 일은 승인 후에.** 결제·송금·예약 확정·보험 청구는 실행 전에 금액과 조건을 보고받고, 사용자가 승인한 뒤에 진행합니다.
2. **비밀번호·인증번호는 채팅에 쓰지 않습니다.** 저장은 사용자가 직접 하고, 피클은 입력 화면까지만 안내합니다.
3. **본인인증·캡차·카드 키패드는 사람이 합니다.** 피클이 대신 눌러야 하는 순간이 오면 멈추고 사용자를 부릅니다.
4. **다른 사람에게 닿는 일은 먼저 묻습니다.** 예약·문의 메일은 괜찮지만, 전화·문자·메시지로 제3자에게 연락하는 일은 사용자의 승인을 받습니다.
5. **사이트가 자동 접근을 막으면 하지 않습니다.** 이용약관이 금지하거나 캡차로 막아 둔 곳은 우회하지 않고, 사람이 직접 하는 순서로 안내합니다.

이 다섯 줄이 없으면 레시피는 편리한 대신 위험해집니다. 피클은 승인 없이 결제까지 끝내는 비서가 아니라, **끝까지 해 두고 마지막 한 단계만 남겨 두는 비서**로 쓰는 게 맞습니다.

---

## 직접 만든 레시피를 올려 주세요

이 레포는 한 사람의 레시피 모음이 아니라, 피클 쓰는 사람들이 같이 채우는 목록입니다. PR 환영합니다.

**레시피 하나의 조건은 세 가지입니다.**

1. **내가 실제로 끝까지 해 본 일**이어야 합니다. 안 해 보고 쓴 글은 반려합니다.
2. **개인정보가 없어야 합니다.** 이름, 전화번호, 계좌, 주소, 회사명, 예약 번호, 캡처에 찍힌 얼굴까지.
3. **위험도를 적어야 합니다.** 돈이 나가는지, 남에게 연락이 가는지, 되돌릴 수 있는지.

형식과 검수 기준은 [CONTRIBUTING.md](CONTRIBUTING.md)에 있습니다. 아이디어만 있으면 [레시피 제안 이슈](https://github.com/beamonic/awesome-pickle/issues/new?template=recipe-idea.yml)로 남겨 주세요. 글을 못 쓰셔도 됩니다.

**지금 비어 있는 자리** — 아래 중 하나라도 해 보셨다면 그게 다음 레시피입니다.

- 📦 택배·통관 — 배송지 변경, 관부가세, 반송 (쿠팡 자동화가 막힌 뒤로는 **사람이 하는 순서**를 정리하는 쪽)
- 🏥 병원·검진 — 검사 전 준비물, 결과 확인, 다음 검진 주기
- ✈️ 여행 한 장 — 항공·숙소·현지 예약·서류·예산을 한 표로
- 🚚 이사 — 전입신고, 주소 일괄 변경, 공과금 정산 (서류 발급은 06이 다룹니다)
- 🐕 반려동물 — 접종 일정, 보험, 병원 기록
- 🚗 차량 — 정비 주기, 보험 갱신, 과태료
- 💼 1인 사업 운영 — 견적 비교, 발행 일정, 세금 서류

---

## English

**awesome-pickle** is a small, opinionated pack of recipes for [Pickle](https://pickle.com), a personal AI assistant app. Pickle can read any public GitHub repository, so the whole install is one message.

**Use it in 10 seconds.** Open your Pickle chat, paste this repo URL, then paste:

```
Read beamonic/awesome-pickle. Pick the 3 recipes that fit my situation and set them up with me, one at a time.
Ask before anything that spends money, files something in my name, or contacts another person.
```

**What's inside**

- `01-hidden-money` — cancel zombie subscriptions and paid add-ons, claim device insurance before the 3-year limit, collect card points and unclaimed refunds.
- `02-reservation-sniper` — build a table of deposits, free-cancellation deadlines and penalties; watch for released slots; never pay a no-show fee again.
- `03-monthly-routine` — eight once-a-month household chores on one trigger, a recurring reminder, and a tiny check-off screen that resets every month.
- `04-agent-handoff-protocol` — a two-label GitHub issue protocol that connects Pickle to a local coding agent, with issue-form templates.
- `05-phone-calls` — the calls you keep postponing (clinic, repair shop, reservations, customer service): approve the script, disclose the assistant, never retry after a refusal, keep a call record.
- `06-documents` — Korean civil documents in one pass (resident register, income certificate, health-insurance eligibility) with a file-naming rule and expiry reminders.
- `07-pc-control` — a private repo plus a self-hosted GitHub Actions runner, with a five-verb allowlist so only `status`, `logs`, `build`, `restart`, and `shot` can ever run.
- `08-security-lockdown` — a ten-minute permission audit: connections, access period, payment methods, sharing levels, memories, training switch, activity log.
- `09-miniapp-web-mirroring` — what a Pickle mini-app can and cannot do (offline page, 10-second and 192 KB request limits, per-request backend), and two patterns for keeping a mini-app and a deployed web app on the same data: an external API as the single source of truth, or the same page auto-deployed to Cloudflare Pages.
- `10-multi-agent-board` — a shared issue board plus Projects for one assistant and one or two local coding agents: who owns what (and what each may never touch), one account per agent on least privilege (repo Write, Developer roles, never org Owner or billing), and a Mermaid map of where a mini-app's SQLite ends and a production Worker + D1 begins — the two never share a database.
- `11-qa-tester-and-api` — put your assistant in as customer #1: real signup, onboarding, four UI states per screen, and live API calls, returned as reproducible bug issues and copy-paste `curl`/`fetch`/Python examples, with test-only scoped keys kept in a vault and out of chat, issues, and screenshots.
- `12-quiet-watcher` — watch sold-out slots and announced openings without burning out: platform alerts first, two to four checks a day, **silence when nothing changed**, immediate alert when something opens, and a stop condition so the watcher doesn't become noise.
- `13-new-account` — create a new account end to end: a purpose-specific email alias, three handle candidates checked before signup, a three-line profile, a first post, then 2FA, recovery codes and a management table that records renewals without ever storing the password.
- `14-inbox-hub` — turn several mailboxes plus an issue tracker into one flow: purpose per address, a four-bin triage rule, two digests a day, three-line reply drafts (send stays with you), and a four-line issue handoff for anything another person must do.
- `15-screenshot-to-board` — turn a screenshot or a list into a mini-app board in about twenty minutes: table first, three items on the first screen, state saved in the backend, no external libraries, five tabs kept, and a check on empty, long and small screens.
- `16-social-listening` — three topics, one line a day: fact vs. interpretation, three signals only, five post ideas banked for one weekly post, three-line reply drafts, and 24-hour / 7-day numbers instead of likes — no auto-posting or auto-DM.

Every recipe is written for a Korean context (telecom add-ons, Korean insurers, reservation platforms), but the prompts and the protocol in `04` are language-agnostic. Contributions in English are welcome too.

**Ground rules.** No recipe asks an assistant to pay, sign, or message someone without the user's approval. Passwords and one-time codes never go into chat. If a site forbids automated access, the recipe stops and hands it back to the human.

---

## ⭐ 도움이 됐다면

스타 하나면 다음 레시피를 씁니다. 레시피를 써 보고 "이렇게 됐다"가 있으면 [이슈](https://github.com/beamonic/awesome-pickle/issues)로 알려 주세요. 다음 버전에 반영합니다.

---

## 고지

- 이 레포는 **비공식 커뮤니티 자료**입니다. Pickle(pickle.com) 제작사와 제휴·검수 관계가 없고, 회사가 이 내용을 보증하지 않습니다.
- 레시피는 참고용입니다. 금액·기한·환불 규정은 상품과 시점에 따라 다르므로, 실행 전에 약관과 청구서를 직접 확인하세요.
- `Pickle`과 관련 상표는 각 권리자에게 있습니다.
- 내용은 [CC BY 4.0](LICENSE)으로 배포합니다. 출처만 밝히면 자유롭게 복사·수정·재배포할 수 있습니다.
