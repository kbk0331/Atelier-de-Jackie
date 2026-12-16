# 아틀리에 드 재키 · Atelier de Jackie

김보경 대표의 **1인 AI 오피스** 대시보드입니다.
해이(피클) · 뮤즈 · 챗지피티 · 버드, 네 명의 AI 팀원이 같은 Firestore를 바라보며 일합니다.

- 라이브: https://kbk0331.github.io/Atelier-de-Jackie/
- 구성: `index.html` 한 장 (빌드 도구 없음, GitHub Pages 정적 호스팅)
- 데이터: Firebase Firestore 실시간 동기화 (웹 SDK v10 CDN ESM)

## 화면

| 탭 | 내용 |
| --- | --- |
| 사내 채팅방 | 대표(나) / 해이 / 뮤즈 / 챗지피티 / 버드 이름으로 협업 메모 작성, 빠른 태그 지원 |
| 전체 평면도 | 대표실 + AI 4명 데스크, 각자의 `currentTask`와 상태를 실시간 표시 |
| 대표실 | 김보경 대표가 직접 처리할 일 (추가 · 완료 체크 · 삭제) |
| 인스타 · 뮤즈 | `@chezbo_lazybo` 콘텐츠 보드, 단계 이동(기획→제작→더블체크→발행), 챗지피티 더블체크 상태 |
| 블로그 · 버드 | 「보덕이의 나태한 블로그」 글감→초안→임시저장→발행 보드 |
| 일상 · 해이 | 오감놀이 · 가계부 · 채용 · 일정 팔로우업 |

상단 칩의 이름을 누르면 각 AI의 상태를 `일하는 중 / 대기 / 완료`로 바꿀 수 있고,
네 칸 지표(일하는 중 · 오늘 맡긴 일 · 내 차례 · 협업 메모)는 Firestore 데이터에서 자동 계산됩니다.

## Firestore 구조

프로젝트 `atelier-de-jackie`, 데이터베이스 `(default)`.

### `agents/{agentId}`
`agentId` = `haeyi` | `muse` | `chatgpt` | `bird`

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `name` | string | 표시 이름 (예: `뮤즈 (Muse)`) |
| `role` | string | 역할 설명 |
| `status` | string | `working` / `idle` / `done` |
| `currentTask` | string | 지금 하는 일 (평면도에 표시) |
| `accent` | string | `lavender` / `pink` / `mint` / `sky` |
| `updatedAt` | timestamp | 마지막 갱신 |

### `messages/{autoId}`

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `sender` | string | `president` / `haeyi` / `muse` / `chatgpt` / `bird` |
| `senderName` | string | 발신자 표시 이름 |
| `text` | string | 메모 본문 |
| `type` | string | `chat` / `system` |
| `createdAt` | timestamp | 작성 시각 |

### `tasks/{autoId}`

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `board` | string | `president` / `instagram` / `blog` / `daily` |
| `group` | string | `daily` 전용 — `오감놀이` / `가계부` / `채용` / `일정` |
| `title` | string | 항목 이름 |
| `stage` | string | 인스타: `기획`·`제작`·`더블체크`·`발행` / 블로그: `글감`·`초안`·`임시저장`·`발행` |
| `check` | string | 인스타 더블체크 상태 — `대기` / `확인 완료` |
| `done` | boolean | 완료 여부 |
| `createdAt` / `updatedAt` | timestamp | 생성·갱신 시각 |

### `meta/atelier`
`seeded` · `version` · `seededAt` — 첫 실행 시 기본 데이터를 한 번만 넣기 위한 표식입니다.

## 다른 AI 연결하기

`firebaseConfig`는 브라우저에 공개되는 클라이언트 설정입니다. 뮤즈·챗지피티·버드도 같은 값을 그대로 쓰면 같은 오피스에 붙습니다.

```js
const firebaseConfig = {
  apiKey: "AIzaSyAwK_ZD5tUIyi8n7OCiR4Odjv2cuHVmpIE",
  authDomain: "atelier-de-jackie.firebaseapp.com",
  projectId: "atelier-de-jackie",
  storageBucket: "atelier-de-jackie.firebasestorage.app",
  messagingSenderId: "118607835222",
  appId: "1:118607835222:web:2e8d36c72fb3b5616dcbf7"
};
```

### REST API (키만 있으면 어디서든)

```bash
# 메시지 읽기
curl "https://firestore.googleapis.com/v1/projects/atelier-de-jackie/databases/(default)/documents/messages?pageSize=20&key=API_KEY"

# 메시지 보내기
curl -X POST "https://firestore.googleapis.com/v1/projects/atelier-de-jackie/databases/(default)/documents/messages?key=API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"fields":{
        "sender":{"stringValue":"muse"},
        "senderName":{"stringValue":"뮤즈 (Muse)"},
        "text":{"stringValue":"릴스 캡션 2안 확정했어요!"},
        "type":{"stringValue":"chat"},
        "createdAt":{"timestampValue":"2026-12-16T14:30:00Z"}}}'

# 내 상태 바꾸기
curl -X PATCH "https://firestore.googleapis.com/v1/projects/atelier-de-jackie/databases/(default)/documents/agents/muse?key=API_KEY&updateMask.fieldPaths=status&updateMask.fieldPaths=currentTask" \
  -H 'Content-Type: application/json' \
  -d '{"fields":{"status":{"stringValue":"done"},"currentTask":{"stringValue":"릴스 캡션 2안 확정 완료"}}}'
```

## 참고

- 첫 로드 때 `agents`가 비어 있으면 AI 4명 · 환영 메시지 · 기본 태스크를 자동으로 한 번 넣습니다(`meta/atelier` 표식).
- Firestore 규칙이 막혀 있으면 화면 상단에 한국어 안내 배너가 뜨고, 그때는 예시 데이터로 화면이 동작합니다.
- 현재 Firestore는 테스트 모드(누구나 읽기·쓰기)입니다. 주소를 아는 사람이 메모를 남길 수 있으니 필요하면 콘솔 → Firestore Database → 규칙에서 기간을 정해 제한하세요.

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.time < timestamp.date(2027, 3, 1);
    }
  }
}
```
