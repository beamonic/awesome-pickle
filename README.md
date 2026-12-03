<p align="center">
  <img src="assets/banner.png" alt="awesome-pickle — 피클에 읽히는 생활 자동화 레시피" width="100%">
</p>

<h1 align="center">🥒 awesome-pickle</h1>

<p align="center">
  <b>피클(Pickle)에 이 링크 하나 읽히면, 오늘 안에 쓸 수 있는 생활 자동화 4가지.</b><br>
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

## 레시피 4개

| # | 레시피 | 걸리는 시간 | 준비물 | 남는 것 |
|---|---|---|---|---|
| [01](recipes/01-hidden-money.md) | 💰 **놓친 돈 찾기** — 구독·부가서비스·보험 청구 | 20~40분 | 카드 명세서, 통신사 계정 | 월 5,000~30,000원 + 한 번뿐인 청구 |
| [02](recipes/02-reservation-sniper.md) | 🍽️ **취소표·예매 저격** — 취향과 캘린더에 맞춰 잡고, 위약금 0으로 정리 | 15분 + 대기 | 캘린더, 예매처 계정 | 중복 예약 0, 놓친 취소표 0 |
| [03](recipes/03-monthly-routine.md) | 🗓️ **월간 1일 리셋** — ADHD 친화 8가지 루틴 + 체크 화면 | 10분 | 없음 | 매달 잊지 않는 8가지 |
| [04](recipes/04-agent-handoff-protocol.md) | 🤖 **에이전트 인계 규약** — 피클 ↔ 로컬 코딩 에이전트 | 30분 | GitHub 레포 하나 | 이슈 하나로 끝나는 인계 |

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

- 📦 택배·통관 — 배송지 변경, 관부가세, 반송
- 🏥 병원·검진 — 예약, 검사 전 준비물, 결과 확인
- 🧾 세금·환급 — 연말정산 빠뜨린 공제, 종합소득세
- 🚚 이사 — 전입신고, 주소 일괄 변경, 공과금 정산
- 🐕 반려동물 — 접종 일정, 보험, 병원 기록
- 🚗 차량 — 정비 주기, 보험 갱신, 과태료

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
