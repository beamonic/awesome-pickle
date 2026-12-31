---
title: 피클 미니앱 & 웹 앱 실시간 미러링 — 같은 화면, 같은 데이터
slug: miniapp-web-mirroring
category: computer
effort: 30~60분 (미니앱이 이미 있을 때) · 2~3시간 (처음부터)
needs: [피클 앱(미니앱을 만들 수 있는 계정), 외부 웹 백엔드 하나(Cloudflare Workers + D1 또는 Supabase 등), 그 API의 쓰기 토큰]
payoff: 폰의 피클 미니앱과 브라우저의 웹 앱이 같은 데이터를 읽고 쓴다 — 한쪽에서 체크하면 다른 쪽에도 반영된다
risk: 중 — 외부 API의 쓰기 토큰을 다룬다. 범위를 좁히지 않으면 남의 데이터까지 바뀔 수 있다
verified: 기존 문서에 전체 실행일과 기기 환경이 함께 남아 있지 않음
failed: 본문에 기록된 주의 사례 — 외부 글꼴이나 CDN 스크립트가 로드되지 않으면 미니앱 화면이 깨짐
updated: 2026-12-31
---

# 🌐 피클 미니앱과 웹 앱, 한 몸으로

> **한 줄:** 피클 미니앱은 "인터넷이 끊긴 작은 웹사이트"입니다. 그래서 데이터의 원본을 외부 웹 API에 두고, 미니앱의 백엔드가 그 API를 불러 주게 하면 — 폰의 피클과 브라우저의 웹 앱이 **같은 상태**를 보게 만들 수 있습니다.

웹에 이미 배포한 앱이 있거나, 같은 화면을 웹에도 띄우고 싶을 때 쓰는 레시피입니다. 미니앱을 처음 만드는 사람은 [03 월간 1일 리셋](03-monthly-routine.md)에서 미니앱이 무엇인지 먼저 보세요.

이 레시피로 남는 것:

| 항목 | 결과 |
|---|---|
| 이해 | 미니앱의 프론트·백엔드가 실제로 무엇을 할 수 있고 무엇이 막혀 있는지 |
| 패턴 A | 데이터의 원본을 외부 웹 DB에 두고, 피클은 그 API를 읽고 쓰는 창구가 됨 |
| 패턴 B | 같은 `index.html`을 GitHub Actions → Cloudflare Pages로 웹에도 자동 배포 |
| 판단 기준 | 내 앱에 A가 필요한지, B만으로 충분한지 고르는 표 |
| 안전선 | 토큰을 페이지에 두지 않기, 공유 미니앱에서 쓰기 권한 자르기, 충돌 처리 |

---

## 먼저 알아 둘 것 — 미니앱은 "웹의 복제본"이 아닙니다

피클 미니앱은 **정적 웹 프론트 + 가벼운 Python 백엔드**입니다. 그런데 일반 웹과 세 가지가 다릅니다. 이 셋을 모르면 "왜 웹에서는 되는데 여기서는 안 되지"에서 막힙니다.

1. **페이지는 인터넷이 끊겨 있습니다.** 외부 CDN의 스크립트·스타일·폰트·이미지가 로드되지 않고, 페이지의 `fetch`는 오직 **자기 백엔드(`api/...`)** 에만 닿습니다. 외부 페이지를 `iframe`으로 띄우는 방법도 기대할 수 없습니다.
2. **백엔드는 요청마다 새로 뜹니다.** 메모리에 변수를 남겨 둘 수 없어서, 남길 것은 **SQLite 파일** 같은 디스크에 씁니다.
3. **요청 하나에 10초, 주고받는 몸집은 각 192 KB까지입니다.** 느린 외부 API를 그대로 중계하면 시간 초과로 끊깁니다.

반대로, **백엔드는 밖으로 나갈 수 있습니다.** `requests`로 외부 인터넷 API를 부를 수 있어서, "웹과 같은 데이터"를 만드는 통로가 여기에 있습니다. 이 레시피의 핵심이 그 한 줄입니다.

> 이 문서의 **미니앱 스펙은 2026-12-04에 미니앱을 직접 만들어 확인한 동작**을 기준으로 정리했습니다. 미러링 패턴은 그 스펙 위에서 짠 설계이고, 쓰는 외부 API에 따라 달라집니다. 비공식 정리이므로 플랫폼 스펙은 바뀔 수 있습니다 — 달라진 부분을 발견하면 이슈로 알려 주세요.

---

## 1부 — 미니앱 스펙 (개발자 관점 요약)

### 프론트엔드 — `index.html` + 같은 폴더

| 항목 | 실제 동작 | 설계에 미치는 영향 |
|---|---|---|
| 구성 | `index.html` 한 장과 **같은 폴더의** 이미지·폰트·스크립트·스타일. 올릴 때 폴더째 함께 간다 | `src="cover.png"`처럼 **상대 경로**로 쓴다. 밖의 URL은 안 된다 |
| 외부 네트워크 | 다른 호스트의 스크립트·스타일·폰트·이미지 로드 안 됨. `fetch`는 `api/...`만 | jQuery·CDN 차트·구글 폰트·외부 API 직접 호출은 **전부 포기**한다 |
| 폰트 | 이름만 쓰면 표시되는 내장 폰트가 있다 — Pretendard, Hahmlet, Jua, Gaegu, Kirang Haerang, Do Hyeon, Black Han Sans, Hanna, JetBrains Mono, Bodoni Moda, Barlow Condensed, Nanum Pen, Nanum Brush Script, Galmuri11, Press Start 2P, DSEG7 Classic | `font-family: Pretendard, ...`로 끝. 그 외 서체는 폰트 파일을 폴더에 넣고 `@font-face` |
| 넓은 화면 | `<html data-wide>`를 달면 페이지가 받은 폭에 맞춰 넓게 배치된다. 없으면 보기 전용 링크에서 폰 폭 한 줄로 보인다 | 미디어쿼리로 1열/2열을 바꾸고, 루트에 `data-wide`를 단다 |
| iPhone 하단 | 화면이 홈 인디케이터·탭 바 아래까지 이어진다 | 끝부분과 하단 고정 요소에 `env(safe-area-inset-bottom)` 여백 |
| 대화상자 | `alert()`·`confirm()`·`prompt()`는 **뜨지 않는다**(`confirm`은 항상 "아니오") | 삭제 확인 같은 건 페이지 안에 직접 만든다 |
| 카메라·마이크 | `getUserMedia`는 거부된다 | 사진·파일은 `<input type="file">`로. iPhone이면 그 자리에서 촬영도 된다 |
| 위치 | `navigator.geolocation`은 사용자 동의 후 동작. 열거나 새로고침할 때마다 다시 묻는다 | 페이지 로드 때가 아니라 **버튼을 눌렀을 때** 요청한다 |
| 링크 | 파일에 쓴 `<a href>`만 길이다. `https:`·`tel:`은 사용자가 확인하면 열린다 | 전화·지도는 `tel:`, `https:` 링크로 |
| 파일 내보내기 | 페이지가 만든 `blob:`·`data:` 주소의 `<a download>`는 공유 시트를 연다 | CSV·이미지 백업은 이걸로 |
| 나에게 보내기 | `<a href="prompt:...">`는 그 문장을 **내 채팅 메시지**로 띄운다 | "이 목록으로 다음 주 계획 짜 줘" 같은 버튼 |
| 저장 | `localStorage`는 미니앱과 함께 저장되고 **모든 사용자에게 공용**, 기기 간에도 같다. `sessionStorage`는 그 기기에만 | 모두가 같이 보는 값은 `localStorage`, 내 화면 상태·임시 입력은 `sessionStorage` |

**주의 하나.** `localStorage`는 "모두가 같이 보는 칠판"입니다. 한 사람만 봐야 하는 값이나, 페이지가 고쳐 쓰면 안 되는 기록은 여기 두지 말고 백엔드로 보냅니다. 그리고 저장은 **누르거나 입력할 때** 합니다. 페이지가 열릴 때 시작값을 다시 쓰면, 저장해 둔 값을 덮어씁니다.

### 백엔드 — `app.py`

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/api/load")
def load():
    return jsonify(items=read_items())
```

| 항목 | 실제 동작 | 설계에 미치는 영향 |
|---|---|---|
| 런타임 | Python 3 + 기본으로 딸려 오는 패키지(Flask, `requests` 등). 내가 따로 `pip install` 한 것은 없다 | 무거운 라이브러리는 쓰지 말고, 써야 하면 **라우트 안에서** import |
| 라우트 | `app`은 Flask 앱, 경로는 `/api/...`. 페이지는 `fetch("api/...")` 상대 경로로 부른다. `<img src="api/...">`도 된다 | 페이지에 호스트를 쓰지 않는다. 웹 배포 때도 같은 코드가 그대로 돈다 |
| 실행 모델 | **요청마다 새로 시작하고, 응답하면 사라진다** | 전역 변수·메모리 캐시는 다음 요청에 없다. 서버가 켜져 있다고 가정하지 않는다 |
| 영구 저장 | 시작 디렉터리(`DATA_DIR`)의 파일. SQLite가 기본 선택 | 목록·체크·기록은 SQLite 테이블로. JSON 파일 하나를 덮어쓰는 방식은 요청이 겹치면 깨진다 |
| 시간 | 요청 하나에 **10초** | 외부 API는 5~6초 타임아웃으로 자르고, 실패하면 짧게 끝낸다 |
| 크기 | 요청 본문·응답 각 **192 KB** | 목록은 `limit`/`cursor`로 나눠 받는다. 이미지는 페이지 폴더나 외부 스토리지로 |
| 외부 인터넷 | `requests`·`urllib`로 **나갈 수 있다** | 웹 API를 읽고 쓰는 프록시가 여기서 가능하다 (패턴 A) |
| 첫 화면 데이터 | 미니앱을 열 때마다 앱이 `GET /api/load`를 먼저 부르고, 그 JSON을 페이지 첫 스크립트 전에 `window.initialData`로 넣어 준다 | 첫 화면은 `initialData`로 그리고, `fetch`를 기다리며 빈 화면을 보여 주지 않는다. 저장해 둔 지난 응답과 달라지면 앱이 새로고침을 제안한다 |
| 탭 전환 | 탭에 있는 페이지는 다른 탭에 가 있어도 살아 있다. 돌아와도 `load`는 다시 돌지 않는다 | 최신이어야 하는 화면은 `visibilitychange`에서 직접 갱신한다 |
| 사용자 구분 | 페이지가 보내는 `fetch`에 앱이 `X-User`(이 미니앱에서 그 사람을 가리키는 id)와 `X-User-Role`(`owner`/`member`)을 붙여 준다. 페이지가 이 값을 바꿀 수는 없다 | 한 사람 몫의 데이터는 이 헤더로 나눈다. `load` 응답은 미니앱을 열 수 있는 모든 사람에게 보이므로 거기엔 개인 데이터를 넣지 않는다 |
| 공유 | 초대를 받아 다른 사람이 쓰기 시작하면 백엔드는 내 `/workspace` 파일과 내 계정 도구에 접근할 수 없다 | 공유를 켤 생각이면 처음부터 백엔드만으로 자족하게 만든다 |

### 데이터가 사는 네 곳

| 어디 | 무엇이 사는가 | 누가 보는가 | 언제 바뀌는가 |
|---|---|---|---|
| `index.html` | 화면 구조, 기본값, 내가 미리 넣어 둔 내용 | 여는 사람 전부 | 내가 파일을 고쳐 다시 올릴 때만 |
| `localStorage` | 체크·입력·선택처럼 모두가 같이 보는 값 | 여는 사람 전부, 기기 간 동일 | 사용자가 누를 때, 또는 내가 값을 써 줄 때 |
| 백엔드 `DATA_DIR` | 개인별 기록, 페이지가 고쳐 쓰면 안 되는 원장 | 백엔드만 (페이지는 API 응답으로만) | API 호출 때 |
| 외부 웹 API | **원본(the source of truth)** — 웹 앱과 미니앱이 같이 보는 데이터 | 웹 앱, 미니앱 백엔드, 나 | 어느 쪽에서 쓰든 |

**외부 웹 API가 네 번째로 들어오는 순간이 패턴 A입니다.** 나머지 셋 중 어디에 무엇을 둘지는 이 한 질문으로 갈립니다. — *"이 값은 웹에도 똑같이 보여야 하나?"* 그렇다면 외부 API, 아니라면 미니앱 안.

### 참고 — 보기 전용 링크는 "웹 배포"가 아닙니다

미니앱 화면의 공유 메뉴에는 **보기 전용 링크**가 있습니다. 브라우저에서 열리긴 하지만,

- 그때의 화면과 저장값을 **보여 주기만** 하고, 거기서 누른 것은 저장되지 않습니다.
- 백엔드도 부르지 못합니다.

그래서 "웹에서도 쓰게" 하려는 용도로는 부족합니다. 그건 패턴 A나 B로 따로 배포해야 합니다. (반대로 "남에게 현재 상태를 보여 주기만" 하면 보기 전용 링크가 가장 빠릅니다. 다만 그 링크를 아는 사람은 저장된 값을 전부 봅니다.)

---

## 2부 — 두 가지 미러링 패턴

| | 패턴 A — 데이터 미러링 | 패턴 B — UI 자동 배포 |
|---|---|---|
| 원본 데이터 | 외부 웹 DB/API | 미니앱 백엔드(또는 외부 API) |
| 웹에서 할 수 있는 일 | 읽기 + 쓰기 (같은 데이터) | 화면 보기 (쓰려면 API를 따로 붙여야 함) |
| 피클에서 한 편집이 웹에 | 바로 보임 (다음 조회 때) | 안 보임 (별도 저장소면) |
| 만드는 일 | API 설계 + `app.py` 프록시 | GitHub Actions + Pages 설정 |
| 걸리는 시간 | 1~2시간 (API가 이미 있으면 30분) | 30분 |
| 이런 사람에게 | 웹과 폰을 **같이 쓰는** 앱 | 웹에는 **같은 화면을 보여 주기만** 하면 되는 앱 |

둘은 배타적이지 않습니다. **B로 화면을 올리고, 그 화면이 A의 API를 부르게** 하면 "같은 UI, 같은 데이터"가 됩니다. 아래에서 A를 먼저 만들고 B를 얹습니다.

---

## 패턴 A — 실시간 양방향 데이터 미러링

### 구조

```
[웹 앱 — Cloudflare Pages / Vercel / 아무 데나]
        │  fetch https://api.example.com/...   (브라우저에서 직접)
        ▼
[웹 API + DB — Cloudflare Workers + D1, Supabase, 내 서버 …]   ← 원본
        ▲
        │  requests (서버 → 서버, 토큰은 여기에만)
[피클 미니앱 app.py]  ◀── fetch("api/...") ──  [index.html]
```

- **웹 앱**은 API를 직접 부릅니다. 원래 하던 그대로입니다.
- **미니앱 페이지**는 여전히 `api/...`만 부릅니다. 그 `api/...`가 사실은 외부 API를 중계합니다.
- **양쪽 어디서 쓰든 원본이 하나**라서 상태가 갈라지지 않습니다.

### "실시간"의 정직한 의미

이 구조에 상시 연결(웹소켓)은 없습니다. 미니앱 백엔드는 요청이 있을 때만 뜨고, 페이지는 자기 백엔드 밖으로 나갈 수 없기 때문입니다. 그래서 실시간은 **두 시점**으로 만듭니다.

1. **내가 쓸 때** — 쓰기 요청이 끝나면 화면을 그 자리에서 갱신한다.
2. **내가 볼 때** — 탭으로 돌아오거나 페이지를 열 때 `visibilitychange`에서 다시 읽는다.

여기에 필요하면 **화면이 보이는 동안만** 30~60초 간격으로 한 번씩 더 읽습니다. 숨은 탭에서 계속 부르면 크레딧과 API 호출만 축납니다.

### 1단계 — 원본 API 정하기

이미 웹 앱이 있다면 그 앱이 쓰는 API가 원본입니다. 없다면 가장 짧은 길은 **Cloudflare Workers + D1**(SQLite 기반) 또는 **Supabase**(테이블 + REST API가 기본 제공)입니다. 어느 쪽이든 API 모양만 같으면 미니앱 쪽 코드는 같습니다.

API는 **작게, 대칭으로** 만듭니다. 미니앱과 웹이 같은 네 개를 쓰면 됩니다.

| 메서드 | 경로 | 하는 일 |
|---|---|---|
| `GET` | `/api/items?limit=100&cursor=...` | 목록 (192 KB를 넘지 않게 나눠서) |
| `PUT` | `/api/items/{id}` | 한 건 저장 — **id는 클라이언트가 만든다** (재시도해도 중복이 안 생긴다) |
| `DELETE` | `/api/items/{id}` | 한 건 삭제 |
| `GET` | `/api/health` | 살아 있는지 (연결 확인용) |

Worker 하나를 최소 형태로 쓰면 이렇습니다.

```js
// worker.js — 데이터의 원본. 웹과 미니앱이 같은 API를 본다.
// 읽기도 쓰기도 전부 토큰이 필요하다. 토큰 없는 공개 읽기는 "목록을 아는 누구나"의 뜻이 된다.
const ALLOWED_ORIGIN = "https://app.example.com";   // 내 웹 앱 출처 하나만

function cors(req) {
  const h = {
    "Access-Control-Allow-Methods": "GET, PUT, DELETE, OPTIONS",
    "Access-Control-Allow-Headers": "Authorization, Content-Type",
    "Access-Control-Max-Age": "600",
    "Vary": "Origin",
  };
  // 내 출처일 때만 허용 헤더를 붙인다. 다른 출처에는 헤더가 없으니 브라우저가 막는다.
  if (req.headers.get("Origin") === ALLOWED_ORIGIN) {
    h["Access-Control-Allow-Origin"] = ALLOWED_ORIGIN;
  }
  return h;
}

export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const headers = cors(req);

    // 프리플라이트 — 브라우저는 PUT/DELETE 전에 OPTIONS를 먼저 보낸다.
    // 여기서 204를 돌려주지 않으면 "화면은 뜨는데 저장이 안 됨"이 된다.
    if (req.method === "OPTIONS") {
      return new Response(null, { status: 204, headers });
    }

    // 인증은 네 라우트 전부. GET도 예외가 아니다.
    if (req.headers.get("authorization") !== `Bearer ${env.API_TOKEN}`) {
      return Response.json({ error: "unauthorized" }, { status: 401, headers });
    }

    if (url.pathname === "/api/health" && req.method === "GET") {
      return Response.json({ ok: true }, { headers });
    }

    if (url.pathname === "/api/items" && req.method === "GET") {
      const limit = Math.min(Number(url.searchParams.get("limit") || 100), 100);
      const { results } = await env.DB.prepare(
        `SELECT id, title, done, updated_at FROM items
         WHERE (?1 IS NULL OR updated_at < ?1)
         ORDER BY updated_at DESC LIMIT ?2`
      ).bind(url.searchParams.get("cursor"), limit).all();
      const next = results.length === limit ? results[results.length - 1].updated_at : null;
      return Response.json({ items: results, next_cursor: next }, { headers });
    }

    if (url.pathname.startsWith("/api/items/") && req.method === "PUT") {
      const id = decodeURIComponent(url.pathname.split("/").pop());
      const body = await req.json().catch(() => null);
      if (!body || typeof body.title !== "string") {
        return Response.json({ error: "title required" }, { status: 400, headers });
      }
      await env.DB.prepare(
        `INSERT INTO items (id, title, done, updated_at) VALUES (?, ?, ?, ?)
         ON CONFLICT(id) DO UPDATE SET
           title = excluded.title, done = excluded.done, updated_at = excluded.updated_at`
      ).bind(id, body.title.slice(0, 200), body.done ? 1 : 0, new Date().toISOString()).run();
      return Response.json({ ok: true }, { headers });
    }

    if (url.pathname.startsWith("/api/items/") && req.method === "DELETE") {
      const id = decodeURIComponent(url.pathname.split("/").pop());
      const info = await env.DB.prepare("DELETE FROM items WHERE id = ?").bind(id).run();
      // 지울 게 없어도 200/404 중 하나를 분명히 돌려준다. 조용한 성공은 "지워졌다"는 착각을 만든다.
      if (info.meta.changes === 0) {
        return Response.json({ error: "not found" }, { status: 404, headers });
      }
      return Response.json({ ok: true }, { headers });
    }

    return Response.json({ error: "not found" }, { status: 404, headers });
  }
};
```

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS items (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  done INTEGER NOT NULL DEFAULT 0,
  updated_at TEXT NOT NULL
);
```

웹 쪽 CORS는 **내 웹 앱의 출처 하나만** 허용합니다. 토큰을 쓰는 API에 `*`를 열면, 그 주소를 아는 누구나 쓸 수 있게 됩니다. 그리고 위 코드에서 눈여겨볼 세 가지.

- **읽기도 토큰을 요구합니다.** `GET`만 열어 두면, 주소를 아는 누구나 `curl` 한 줄로 내 체크리스트를 읽습니다. "공개해도 되는 데이터"라면 처음부터 별도 경로(`/api/public/...`)로 나누세요.
- **`OPTIONS`를 먼저 처리합니다.** 브라우저는 `PUT`·`DELETE` 전에 프리플라이트를 보냅니다. 여기서 204를 돌려주지 않으면, 화면은 뜨는데 저장만 조용히 실패합니다.
- **`DELETE`를 구현합니다.** 표에만 있고 코드에 없으면, 화면에서 지운 항목이 다음 새로고침에 되살아납니다.

### 2단계 — `app.py`를 프록시로

미니앱 백엔드는 **원본 API를 부르는 얇은 창구**입니다. 여기에 데이터를 따로 쌓지 않습니다. 쌓으면 원본이 둘이 됩니다.

```python
import os
import requests
from flask import Flask, jsonify, request

app = Flask(__name__)

WEB_API = "https://api.example.com"   # 원본 API 주소 (끝에 / 없이)
# 환경변수가 있으면 그것을, 없으면 파일 안의 값. 둘 다 "이 파일 밖으로 새지 않게" 관리한다.
TOKEN = os.environ.get("WEB_API_TOKEN", "...")   # app.py 안에만. index.html에는 절대 넣지 않는다
TIMEOUT = 6                            # 요청당 10초 제한 안에서 여유를 둔다
HEAD = {"Authorization": f"Bearer {TOKEN}"}

def call(method, path, body=None):
    try:
        r = requests.request(method, WEB_API + path, json=body,
                             headers=HEAD, timeout=TIMEOUT)
    except requests.RequestException:
        return 504, {"error": "원본 API에 닿지 못했습니다"}
    try:
        return r.status_code, r.json()
    except ValueError:
        return 502, {"error": "원본 API가 JSON을 주지 않았습니다"}

@app.get("/api/load")
def load():
    # 첫 화면용. 모든 사용자에게 보이므로 개인 데이터는 넣지 않는다.
    code, data = call("GET", "/api/items")
    return jsonify(data if code == 200 else {"items": []}), (200 if code == 200 else code)

@app.get("/api/items")
def items():
    code, data = call("GET", "/api/items")
    return jsonify(data), code

@app.put("/api/items/<item_id>")
def save(item_id):
    body = request.get_json(silent=True) or {}
    code, data = call("PUT", f"/api/items/{item_id}", body)
    return jsonify(data), code

@app.delete("/api/items/<item_id>")
def remove(item_id):
    code, data = call("DELETE", f"/api/items/{item_id}")
    return jsonify(data), code
```

**이 파일은 공개 레포에 올리지 않습니다.** 토큰이 들어 있기 때문입니다. 토큰이 바뀌면 페이지가 아니라 이 파일만 고칩니다. (플랫폼이 환경변수를 따로 주지 않는다면 상수로 두되, 그 파일의 배포본이 공개되지 않게 관리합니다.)

### 3단계 — 페이지는 그대로, 갱신 시점만 챙긴다

`fetch` 주소는 여전히 `api/...`입니다. 바뀌는 건 "언제 다시 읽는가"뿐입니다.

```html
<script>
const state = { items: (window.initialData && window.initialData.items) || [] };

function draw() {
  // state.items로 목록을 그린다. 항목마다 data-id를 붙인다.
}

async function load() {
  const r = await fetch("api/items");
  if (r.ok) { state.items = (await r.json()).items || []; draw(); }
}

async function toggle(item) {
  const next = { ...item, done: !item.done };
  const r = await fetch("api/items/" + encodeURIComponent(item.id), {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(next)
  });
  if (r.ok) { Object.assign(item, next); draw(); }
  else { /* 실패를 화면에 남긴다 — 조용히 되돌리지 않는다 */ }
}

// 탭으로 돌아오거나 페이지를 다시 열 때
document.addEventListener("visibilitychange", () => {
  if (document.visibilityState === "visible") load();
});

draw();   // 첫 화면은 initialData로 즉시
load();   // 그다음 최신으로 맞춘다
</script>
```

### 4단계 — 충돌을 어떻게 다룰지 미리 정한다

두 곳에서 같은 값을 고칠 수 있으면 언젠가 부딪힙니다. **조용히 한쪽을 이기게 하지 말고, 규칙을 정하고 화면에 보이게** 합니다.

| 방식 | 이럴 때 | 주의 |
|---|---|---|
| **마지막 쓰기 승리** (`updated_at` 비교) | 한 사람이 쓰는 체크리스트 | 덮어썼다는 사실을 화면에 한 줄 남긴다 |
| **필드 단위 저장** (제목만, 체크만 따로) | 여러 사람이 같은 항목의 다른 부분을 고칠 때 | API를 필드별로 나눈다 |
| **덧붙이기(append)만** | 기록·로그·체크 이력 | 지우지 않고 쌓은 뒤 현재 상태를 계산 — 충돌 자체가 없다 |

가장 튼튼한 건 세 번째입니다. "체크했다"를 상태가 아니라 **사건**으로 쌓으면, 두 사람이 동시에 눌러도 둘 다 남습니다. 목록이 길어지면 오래된 사건을 주기적으로 접습니다.

### 5단계 — 양쪽에서 확인

1. 웹 앱에서 항목을 하나 바꾼다 → 피클 미니앱을 열어 같은 값인지 본다.
2. 미니앱에서 체크한다 → 브라우저를 새로고침해 웹에 반영됐는지 본다.
3. 원본 API를 잠시 막아 본다 → 미니앱이 **"원본에 닿지 못했습니다"** 를 보여 주는지, 마지막 값을 최신인 척 보여 주지 않는지 확인한다.

세 번째가 이 레시피에서 가장 중요한 시험입니다. 실패를 숨기면, 사용자는 두 곳이 같다고 믿다가 한쪽 기록을 잃습니다.

---

## 패턴 B — 같은 UI를 웹에도 자동 배포

미니앱 페이지를 **한 곳에서만 고치고** 웹에도 같은 화면을 띄우는 방법입니다. 저장소에 `index.html`을 두고, `main`에 올리면 Cloudflare Pages로 배포합니다.

```
repo/
  apps/checklist/index.html        ← 미니앱과 웹이 함께 쓰는 화면
  apps/checklist/functions/api/[[path]].js   ← 웹에서 api/... 를 원본 API로 넘기는 얇은 함수
  .github/workflows/deploy-web.yml
```

워크플로는 이 정도면 됩니다.

```yaml
name: deploy-web
on:
  push:
    branches: [main]
    paths: ["apps/checklist/**"]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          command: pages deploy apps/checklist --project-name=checklist
```

**여기서 많이 걸리는 곳.** 페이지의 `fetch("api/items")`는 Pages에 그냥 두면 404입니다. Pages에는 Python 백엔드가 없기 때문입니다. 그래서 `functions/api/[[path]].js` 같은 **얇은 프록시**를 두어 원본 API로 넘기거나, 처음부터 웹 페이지가 원본 API 주소를 직접 부르게 합니다(이때는 미니앱용 페이지와 주소만 다르게). 화면이 떴는데 데이터가 비어 있다면 십중팔구 이 부분입니다.

**패턴 B의 한계도 분명합니다.** 이것은 **화면의 복사본**입니다. 미니앱 백엔드의 SQLite에만 저장하는 앱이라면, 웹에서는 아무것도 못 읽습니다. 웹에서도 읽고 쓰려면 결국 패턴 A가 필요합니다.

---

## 순서 — 누가 무엇을 하나

| 단계 | 피클이 하는 일 | 내가 하는 일 |
|---|---|---|
| 1 | 미니앱의 현재 데이터 구조를 읽고 "무엇이 원본이어야 하는지" 목록을 만든다 | 어느 값이 웹에도 보여야 하는지 정한다 |
| 2 | 원본 API의 경로·필드· id 규칙을 제안한다 | Worker/Supabase 프로젝트를 만들고 토큰을 발급한다 |
| 3 | `app.py` 프록시와 페이지의 갱신 코드를 쓴다 | `app.py`에 토큰을 넣고, 그 파일이 공개되지 않게 한다 |
| 4 | `curl`로 `GET`·`PUT`·`DELETE`와 **토큰 없음(401)·`OPTIONS`(204)** 를 호출해 검증한다 | 웹 앱에서 한 번, 미니앱에서 한 번 바꿔 본다 |
| 5 | 패턴 B를 원하면 Pages 설정과 워크플로를 만든다 | Cloudflare API 토큰을 GitHub Secrets에 넣는다 |
| 6 | 어긋난 값·실패한 호출을 표로 보고한다 | 남길지 되돌릴지 정한다 |

---

## 프롬프트 (그대로 복사)

```
내 피클 미니앱 하나를, 웹에 배포한 앱과 같은 데이터를 쓰게 만들어 줘.
지금은 미니앱 백엔드 SQLite에만 저장돼서 웹과 상태가 따로 놀아.

1. 먼저 미니앱의 index.html과 app.py를 읽고, 지금 데이터가 어디에 어떤 모양으로 저장되는지 표로 알려 줘.
2. 그중 "웹에도 똑같이 보여야 하는 값"과 "미니앱에만 있어도 되는 값"을 나눠서 제안해 줘. 내가 고를게.
3. 원본은 외부 웹 API 하나로 두자. Cloudflare Workers + D1 기준으로
   GET /api/items (limit·cursor), PUT /api/items/{id}, DELETE /api/items/{id}, GET /api/health 네 개를 만들어 줘.
   - id는 클라이언트가 만들게 해서 재시도해도 중복이 안 생기게.
   - 네 라우트 전부 Bearer 토큰을 검사하게 (읽기도 토큰이 필요하게).
   - 브라우저 프리플라이트를 위해 OPTIONS는 204로 답하고,
     Access-Control-Allow-Origin은 내 웹 출처 하나만, 헤더는 Authorization·Content-Type만 허용해.
   - updated_at을 저장하고, 동시에 고쳤을 때 어떻게 할지 규칙을 정해서 알려 줘.
4. 미니앱 app.py는 그 API를 requests로 중계하는 얇은 프록시로 바꿔 줘.
   - 요청당 10초 제한이 있으니 외부 호출 타임아웃은 6초로.
   - 실패하면 마지막 값을 최신인 척 보여 주지 말고, 실패를 화면에 표시해 줘.
   - 토큰은 app.py 안에만 두고 index.html에는 절대 넣지 마.
5. 페이지는 fetch("api/...") 그대로 두고,
   - 첫 화면은 window.initialData로 바로 그리고
   - 탭으로 돌아올 때(visibilitychange)와 쓰기 직후에 다시 읽게 해 줘.
   - 목록이 192KB를 넘을 수 있으니 페이지네이션을 넣어 줘.
6. 다 만든 뒤 curl로 GET·PUT·DELETE를 실제로 호출하고, 토큰 없이 부르면 401이 오는지,
   OPTIONS가 204와 CORS 헤더를 돌려주는지까지 확인해서 결과를 보여 주고,
   웹에서 바꾼 값이 미니앱에, 미니앱에서 바꾼 값이 웹에 보이는지 확인한 내용을 표로 알려 줘.

규칙:
- 돈이 나가거나 계약이 바뀌는 동작은 실행 전에 물어봐.
- 비밀번호·토큰·인증번호는 채팅에 쓰지 말고, 어디에 저장해야 하는지만 알려 줘.
- 확인하지 못한 것은 "확인 못 함"으로 적어. 테스트했다고 쓰지 마.
- 공개 레포에는 토큰·개인 데이터를 넣지 마.
```

---

## 결과 보고 형식

| 항목 | 보고에 들어갈 것 |
|---|---|
| 원본 | API 주소, 데이터베이스 종류, 테이블·필드 |
| 바꾼 파일 | `app.py`, `index.html`, 워크플로 (경로까지) |
| 검증한 호출 | `GET`·`PUT`·`DELETE`·`OPTIONS` 각각의 상태 코드와 응답 요약, 토큰 없음(401) 확인 |
| 양쪽 확인 | 웹 → 미니앱, 미니앱 → 웹 각각 무엇을 바꿔서 무엇이 보였는지 |
| 실패 시 동작 | 원본 API를 막았을 때 화면이 무엇을 보여 줬는지 |
| 남은 일 | 토큰 회전, 도메인, 백업처럼 사람이 해야 하는 것 |

---

## 안전선

1. **쓰기 토큰은 페이지에 두지 않습니다.** `index.html`은 여는 사람 누구나 볼 수 있고, 보기 전용 링크는 저장값까지 보여 줍니다. 토큰은 백엔드에만.
2. **토큰 범위를 그 데이터 하나로 자릅니다.** 내 계정 전체를 쓸 수 있는 키를 미니앱에 넣지 않습니다. 발급할 때 권한과 대상 DB를 확인합니다.
3. **공유 미니앱은 "남이 내 토큰으로 쓴다"는 뜻입니다.** 초대를 켜면 같이 쓰는 사람의 요청도 내 백엔드를 지나 원본에 닿습니다. 그래서 (a) 지우기·초기화 같은 동작은 서버에서 한 번 더 확인하고, (b) 사람별 데이터는 `X-User`로 나누고, (c) 정말 필요할 때만 초대를 켭니다.
4. **CORS는 내 웹 출처 하나만.** `*`는 토큰이 없는 공개 읽기 전용일 때만.
5. **실패를 숨기지 않습니다.** 원본에 못 닿았을 때 옛 값을 최신처럼 보여 주면, 사용자는 두 곳이 같다고 믿습니다.
6. **공개 레포에는 화면만.** `app.py`·토큰·개인 데이터는 비공개로 두고, 배포도 공개 저장소의 Secrets로 합니다.
7. **자동 접근을 막는 서비스는 우회하지 않습니다.** 원본 API가 내가 만든 것이 아니라 남의 서비스라면, 그 서비스의 약관과 호출 한도를 먼저 확인합니다. 이 레포의 다른 레시피와 같은 규칙입니다.

---

## 자주 걸리는 곳

| 걸리는 곳 | 결과 | 고치기 |
|---|---|---|
| CDN 스크립트·구글 폰트 | 로드 안 됨, 화면이 깨짐 | 내장 폰트 이름, 폴더 안 파일, 순수 JS/CSS |
| 페이지에서 외부 API 직접 `fetch` | 실패 (자기 백엔드만 닿음) | `app.py`를 거친다 |
| `alert`/`confirm` | 아무 일도 안 일어남, 확인은 항상 "아니오" | 페이지 안 확인 UI |
| 백엔드 전역 변수에 캐시 | 다음 요청에서 사라짐 | SQLite 또는 원본 API |
| 느린 외부 API | 10초에 끊김, 사용자는 실패만 봄 | 6초 타임아웃 + 짧은 실패 응답 + 재시도 버튼 |
| 목록이 192 KB 초과 | 응답이 잘리거나 실패 | `limit`/`cursor` 페이지네이션 |
| `load`에서 개인 데이터 반환 | 미니앱을 여는 모두에게 보임 | 개인 값은 `X-User`가 붙는 라우트로 |
| 탭에 있다가 돌아옴 | 값이 그대로 (load가 다시 안 돎) | `visibilitychange`에서 갱신 |
| 숨은 탭에서 계속 폴링 | 호출·크레딧 낭비 | 보일 때만, 간격은 30~60초 |
| Pages에 `api/...` 없음 | 화면은 뜨는데 데이터가 빔 | 얇은 프록시 함수 또는 원본 API 직접 호출 |
| 보기 전용 링크로 쓰기 테스트 | 눌러도 저장 안 됨 | 그건 읽기 전용. A/B로 배포한다 |
| 두 곳에서 동시에 수정 | 한쪽이 조용히 사라짐 | `updated_at` 규칙 또는 덧붙이기 |
| `GET`에만 인증이 없음 | 주소를 아는 누구나 내 목록을 `curl`로 읽음 | 네 라우트 전부 토큰 검사 (읽기도) |
| 저장은 되는데 화면에 안 보임 | `OPTIONS`·CORS 헤더가 없어 프리플라이트에서 실패 | `OPTIONS` 204 + 출처 하나만 허용 |
| 지운 항목이 되살아남 | `DELETE` 핸들러가 없음(표에만 있음) | `DELETE` 구현 + 응답 코드 확인 |
| 토큰을 페이지에 넣음 | 링크를 아는 누구나 내 데이터에 씀 | 토큰은 백엔드로, 이미 넣었다면 즉시 회전 |

---

## 응용

- **가족·팀 체크리스트** — 웹에서 배우자가 체크하고, 내 폰의 피클에서 같이 본다. `X-User`로 개인 메모만 나눈다.
- **이미 웹에 있는 앱의 폰 창구** — 웹 앱은 그대로 두고, 피클 미니앱만 "폰에서 빠르게 여는 창"으로 붙인다. 원본이 하나라 관리할 것이 늘지 않는다.
- **웹은 보여 주기만** — 패턴 B만으로 충분. 같은 `index.html`을 Pages에 올리고, 저장은 미니앱 백엔드에 둔다. (웹에서는 읽기 전용)
- **여러 기기 동기화** — `localStorage`는 기기 간에도 같지만 "한 사람만의 값"은 못 담는다. 개인 기록은 원본 API로 보내면 폰·태블릿·PC가 같아진다.
- **점검 화면** — 원본 API에 `/api/health`를 두고, 미니앱 상단에 "원본 연결됨 / 마지막 확인 12:04"를 표시한다. 두 곳을 쓰는 앱에서 가장 먼저 필요한 한 줄이다.
