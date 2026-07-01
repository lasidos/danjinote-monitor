# danjinote-monitor

단지노트 API(Fastify + MariaDB, Tailscale Funnel) 외부 헬스 모니터.

- `.github/workflows/health.yml` — 10분마다 `/health` + `/api/complexes/nearby`(DB 읽기) 점검.
- **실패 시** 워크플로 실패 → GitHub이 repo 소유자(zigur82@gmail.com)에게 이메일 알림.
- 비밀 없음(Funnel URL은 공개 HTTPS). public repo라 Actions 분 무료 무제한.

## 더 빠른/강한 알림이 필요하면
[UptimeRobot](https://uptimerobot.com) 무료 플랜(5분 간격, 이메일/SMS/앱푸시) 추가 권장:
1. 가입 → Add New Monitor → HTTP(s)
2. URL `https://danjinote-api.taile2a89c.ts.net/health`, 키워드 모니터 `"ok":true`
3. 알림 연락처(이메일/휴대폰) 지정
