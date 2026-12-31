# 🏮 소원 공모전 마을 v3 — 실시간 동접 켜는 법 (Firebase 무료 Spark)

`village/index.html`은 **아무 설정 없이도 그대로 동작**해요. Firebase 키를 비워 두면 자동으로
`🏮 나만의 소원 모드 (내 기기 저장)`로 열리고, 아래 설정을 한 번만 넣으면 다른 방문자와
**실시간으로 함께 소원을 비는 마을**이 됩니다. (AI 크레딧 0원 · 서버 코드 0줄 · GitHub Pages 그대로)

> ⚠️ 지금 들어 있는 배포용 ZIP(`smile-contest-hub-github-pages-v3-multiplayer.zip`)은 **키가 빈 준비본**이에요.
> 아래 1~4단계로 키를 채운 뒤 `village/index.html`을 올리면 실시간 동접이 켜집니다.

---

## ✅ 무료 Spark 설정 체크리스트 (5분)

1. **프로젝트 만들기** — <https://console.firebase.google.com> → `프로젝트 만들기` → 이름은 아무거나(예: `wish-contest-village`)
   → **Google 애널리틱스는 꺼도 됩니다** → 만들기. (결제 카드 등록 없음 = Spark 무료 플랜)
2. **Realtime Database 만들기** — 왼쪽 메뉴 `빌드 → Realtime Database` → `데이터베이스 만들기`
   → 위치: **싱가포르(asia-southeast1)** (한국에서 가장 가까워요) → 보안 규칙: **잠긴 모드로 시작** → 사용 설정.
   → 상단 `규칙(Rules)` 탭에서 아래 **5줄 규칙**을 그대로 붙여넣고 `게시(Publish)`.
3. **웹 앱 등록 → 설정 복사** — 프로젝트 개요 ⚙️ `프로젝트 설정 → 내 앱 → 웹 앱 추가(</>)`
   → 앱 이름 아무거나 → `앱 등록` → 화면에 나오는 `firebaseConfig` 값 복사
   (특히 `apiKey`, `databaseURL` 두 개가 꼭 있어야 해요).
4. **`village/index.html`에 붙여넣기** — 파일 맨 위쪽(three.min.js 스크립트 바로 위)의
   `window.VILLAGE_FIREBASE_CONFIG = { ... }` 블록을 복사한 값으로 채우고 저장 → 업로드. 끝!
5. **확인** — 마을을 열었을 때 왼쪽 위 배지가 `🟢 지금 1명이 함께 소원 비는 중`으로 바뀌면 성공.
   두 번째 탭/폰에서 같은 주소를 열면 서로의 한복 아바타와 소원등이 보여요.

### 5줄 보안 규칙 JSON (Realtime Database → 규칙 탭에 그대로 붙여넣기)

```json
{ "rules": {
  "presence": { "$room": { ".read": true,
    "$uid": { ".write": "!newData.exists() || (newData.exists() && newData.child('ts').val() == now)", ".validate": "newData.hasChildren(['x','z','ry','color','nick','ts']) && newData.child('x').isNumber() && newData.child('x').val() >= -30 && newData.child('x').val() <= 30 && newData.child('z').isNumber() && newData.child('z').val() >= -30 && newData.child('z').val() <= 30 && newData.child('ry').isNumber() && newData.child('color').isNumber() && newData.child('nick').isString() && newData.child('nick').val().length <= 12 && newData.child('ts').val() == now" } } },
  "wishes": { "$room": { ".read": "query.limitToLast <= 40",
    "$wishId": { ".write": "!data.exists() && newData.exists() && newData.child('ts').val() == now && newData.child('text').val().length <= 40", ".validate": "newData.hasChildren(['text','contest','nick','color','ts']) && newData.child('text').isString() && newData.child('text').val().length > 0 && newData.child('text').val().length <= 40 && newData.child('contest').isString() && newData.child('contest').val().length <= 38 && newData.child('nick').isString() && newData.child('nick').val().length <= 12 && newData.child('color').isNumber() && newData.child('ts').val() == now" } } }
} }
```

이 규칙이 지키는 것:

| 경로 | 누가 쓰나 | 규칙이 막는 것 |
|---|---|---|
| `presence/{room}` 읽기 | everyone | 공개 아바타 정보(닉네임·좌표·색·시각)만 읽힘 — 쓰기는 못 함 |
| `presence/{room}/{uid}` | 각자 자기 익명 세션 | 필드 모양·좌표 범위(-30~30)·닉네임 12자·**서버 시각(`ts == now`)** 이 아닌 위조 쓰기, 이상한 필드 추가 |
| `wishes/{room}/{wishId}` | 소원등을 띄운 사람 | **한 번 쓴 소원은 수정·삭제 불가**(`!data.exists()`), 문구 40자·공모전 38자·닉네임 12자 제한, 서버 시각이 아닌 쓰기 |
| `wishes/{room}` 읽기 | everyone | `limitToLast(40)` 없이 통째로 긁어가는 읽기 금지 (`query.limitToLast <= 40`) |
| 그 밖의 경로 | 아무도 못 씀 | 규칙에 없는 경로는 기본 전부 거부 |

> `ts == now` 는 클라이언트가 보낸 시계가 아니라 **Firebase 서버 시각**(`ServerValue.TIMESTAMP`)을 요구하는 규칙이에요.
> 마을 코드는 이미 서버 시각으로 `ts`를 보내니 손댈 것 없어요.
>
> ⚠️ presence의 `.read`는 `$uid`가 아니라 **방(`$room`)에** 둬야 해요. 앱이 `presence/{room}` 전체를 `child_added`로 들어서 다른 방문자 아바타를 그리기 때문에, `$uid`에만 읽기를 주면 방 읽기가 거부돼 서로의 아바타·닉네임이 보이지 않아요.

---

## 🪙 무료(Spark) 한도 — 2026년 기준

| 항목 | Spark 무료 | 참고 |
|---|---|---|
| 동시 연결 | **100명** (탭/폰 1대 = 1연결) | 넘으면 새 연결만 거절되고 이미 들어온 사람은 계속 동작 |
| 저장 용량 | 1GB | presence는 `onDisconnect`로 사라지고, wishes는 40개씩만 읽어요 |
| 다운로드 | 월 10GB | 한도를 넘기면 그 달은 DB가 꺼져요 → 아래 정리 팁 |
| 결제 | **0원** (카드 등록 불필요) | Blaze로 올리지 않는 한 청구 없음 |

- **가끔 정리하기**: Firebase 콘솔 → Realtime Database → 데이터 → `wishes/main`에서 오래된 소원등을 가끔 지워 주세요(한 달에 한 번이면 충분). `presence`는 다들 나가면 자동으로 비워집니다.
- **방 나누기**: 주소 뒤에 `?room=봄` 처럼 붙이면 방이 나뉘어요. (`village/?room=main`이 기본)

## 🔒 개인정보·안전

- 쓰는 건 **익명 랜덤 세션 ID**(`v` + 무작위 10자, 탭을 닫으면 사라짐)뿐 — 이메일·전화번호·IP를 저장하지 않아요.
- 닉네임 기본값은 `여행자 #1234`(무작위 숫자), 직접 바꿀 수 있고 최대 12자.
- 닉네임·소원 문구는 화면에 `textContent`로만 표시(HTML로 해석하지 않음 = XSS 불가).
- 연속 발송은 **3초에 1번**으로 제한, 문구 40자·공모전 38자·닉네임 12자 제한, 간단한 욕설 목록 차단.
- 이 마을의 아바타 위치와 소원은 **누구나 볼 수 있는 공개 데이터**예요. 개인적인 이야기는 적지 마세요.

## 🛠️ 문제 해결

- **배지가 계속 `🏮 나만의 소원 모드`** → `apiKey` 또는 `databaseURL`이 비었거나, 규칙을 게시하지 않았거나, school/회사 네트워크에서 CDN이 막힌 경우예요. 마을은 그대로 정상 동작합니다.
- **`databaseURL`이 안 보임** → Realtime Database를 만든 뒤 `프로젝트 설정 → 내 앱 → 웹 앱`의 `firebaseConfig`에 `databaseURL`이 들어 있어요. (`https://<프로젝트>-default-rtdb.asia-southeast1.firebasedatabase.app`)
- **콘솔에 `PERMISSION_DENIED`** → 규칙의 `"ts": ...` 조건과 코드가 보내는 `ts`(서버 시각)가 같은지, 규칙을 게시했는지 확인하세요.
- **설정을 되돌리고 싶을 때** → `window.VILLAGE_FIREBASE_CONFIG` 안 값을 다시 `""`로 비우면 즉시 '나만의 소원 모드'로 돌아가요.
