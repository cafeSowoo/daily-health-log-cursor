# 오늘의 기록 (Cursor)

개인용 건강 기록 SPA — `tennis-homepage` 구조를 참고한 Cursor 전용 버전.

## 로컬 실행

```bash
cd /Users/dorm/coding/daily-health-log-cursor
python3 -m http.server 4178
```

브라우저: http://localhost:4178/

로컬에서 로그인 없이 UI를 보려면 `env.js`의 `devBypassAuth: true`를 사용합니다 (현재 활성). 배포 시 `false`로 되돌리거나 제거하세요. 프로덕션 인증 규칙은 `archived/production-auth-gate.md` 참고.

## Supabase

- 프로젝트: `daily-health-log-codex` (`uitjxkdhrbqkhsalmdeh`)
- 테이블: `cursor_records` (Codex `codex_` 테이블과 분리)
- localStorage fallback key: `cursor.localRecords`

마이그레이션 적용 (Supabase SQL Editor 또는 CLI):

```bash
# SQL Editor에 supabase/migrations/20260529_cursor_records.sql 내용 붙여넣기
```

## Google OAuth

Supabase Dashboard → Authentication → URL Configuration 에 아래 redirect URL 추가:

- `http://localhost:4178/`
- 배포 URL (Netlify/GitHub Pages 등)

## 화면

- **Home**: 캘린더 + 선택 날짜 기록 요약
- **Records**: 날짜별 기록 목록
- **Stats**: 월별 운동·독서·우울감·음주 통계
- **Profile**: 계정 / 저장소 정보

## Prefix 규칙

이 프로젝트는 `cursor_` prefix만 사용합니다. `codex_`, `claude_` 객체는 수정하지 마세요.
