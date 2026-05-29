# Production auth gate (archived)

배포 시 `env.js`에서 `devBypassAuth: false` (또는 키 제거)로 되돌리면 아래 규칙이 적용됩니다.

## canAccessRecords()

```js
function canAccessRecords() {
  if (!supabaseClient) return true; // Supabase 미설정 → localStorage fallback UI
  return isOwnerSignedIn();
}
```

- Supabase가 설정된 환경: **owner Google 로그인**(`harminis@gmail.com`) 없이는 Home/Records/Stats 기록 UI 비표시
- 로그인 wall + Google 로그인 버튼 표시

## remoteWritesEnabled()

```js
function remoteWritesEnabled() {
  return Boolean(supabaseClient && ALLOW_REMOTE_WRITES && isOwnerSignedIn());
}
```

- owner 로그인 + `allowRemoteWrites: true`일 때만 Supabase `cursor_records` 읽기/쓰기
- 그 외 Supabase 연결 상태에서는 `records = []` (읽기 차단)

## loadData() (프로덕션 분기)

```js
async function loadData() {
  if (remoteWritesEnabled()) {
    await loadSupabaseRecords(); // 실패 시 localStorage fallback
  } else if (!supabaseClient) {
    loadLocalRecords();
  } else {
    records = []; // 로그인 안 됨 → 기록 없음
  }
  rebuildIndexes();
}
```

## openTypePicker()

```js
if (!canAccessRecords()) {
  alert("기록을 추가하려면 로그인이 필요합니다.");
  return;
}
```

## Profile 표시

- owner: "기록 읽기/쓰기 가능"
- 다른 계정 로그인: "허용되지 않은 계정"
- 미로그인: "Google 로그인 필요"

## 배포 env.js 예시

```js
window.CURSOR_HEALTH_CONFIG = {
  supabaseUrl: "...",
  supabaseAnonKey: "...",
  siteUrl: "https://...",
  ownerEmail: "harminis@gmail.com",
  allowRemoteWrites: true
  // devBypassAuth 없음 또는 false
};
```
