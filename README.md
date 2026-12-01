# MatchCut — 3분 컷 게임 파티 매칭 MVP

Next.js (App Router) + TypeScript + Tailwind CSS + Supabase (PostgreSQL/RLS/Realtime) + Google Gemini API + Google Cloud Run + Google Apps Script 연동 프로젝트입니다.

## 주요 기능
- Steam OpenID 2.0 단독 로그인 및 보유 게임 동기화
- 30초 게스트 취향 카드 및 초대 링크(`/invite/[code]`) 합류
- 고정 팟 워크스페이스(`/squad/[squadId]`) · 플레이 로그 · 위시리스트 보드
- Supabase Realtime 기반 실시간 Ready 동기화 로비 & 3분 카운트다운
- 가중치 기반 Rule-based 스코어링 엔진 + 3단계 자동 Fallback (① F2P 포함 → ② 1명 미보유 포함 → ③ 거부권 유지 + 무드 완화)
- 확정 후 다음 방문 시 3버튼(`꿀잼/무난/비추`) 지연 평가 피드백 루프
- Gemini AI 큐레이터 챗봇 (서비스 전용 2중 가드레일)
- `/admin` 화이트리스트(`ADMIN_ALLOWED_EMAILS`) + Supabase RLS 이중 접근 제어
- GAS 연동 엔드포인트 (`GET /health`, `POST /match`, `POST /chat`) 및 `gas/` 소스 포함
