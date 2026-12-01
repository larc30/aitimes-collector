# aitimes-collector — EDCF×AI 반월 픽

AI타임스 기사를 자동 수집하고, Claude가 EDCF 업무 관점으로 선별·요약한 픽을 매월 1일·16일 메일로 발송하는 저장소.

## 전체 흐름

```
[매일 07·13·19시 KST] collect.yml → articles.json / articles.md 누적 (31일 보관)
        ↓
[매월 1일·16일 08:50 KST] Claude 예약 작업 → 선별·요약 → picks/YYYY-MM-DD.json·.html push
        ↓
[picks/*.html push 감지] send-pick.yml → Gmail SMTP → 수신처 메일
```

| 단계 | 구성 | AI 사용 |
|---|---|---|
| 수집 | GitHub Actions + `collect.py` (requests, BeautifulSoup) | X |
| 선별·요약·HTML 생성 | Claude 예약 작업 "EDCF×AI 반월 픽 (Code)" + `render_pick.py` | O |
| 발송 | GitHub Actions + `send_pick.py` (Gmail SMTP) | X |
| 대체 발송 | push·Actions 실패 시 Claude가 Gmail 커넥터로 발송 | O |

## 파일

| 파일 | 역할 |
|---|---|
| `collect.py` | 목록 페이지 3쪽 스크래핑, 리드문 보완(상세 페이지 최대 15건), 31일치 누적 병합 |
| `backfill.py` | 과거 기사 복원 / 잘린 리드문 일괄 교체 (수동 실행) |
| `render_pick.py` | 픽 JSON → 메일용 HTML (table 레이아웃 + 인라인 스타일) |
| `send_pick.py` | HTML을 Gmail SMTP로 발송, `<title>`을 메일 제목으로 사용, 링크 변환 없음 |
| `articles.json` / `articles.md` | 수집 결과 (title, url, date, lead) |
| `picks/` | 회차별 픽 JSON·HTML (발행 이력) |

## 워크플로

| 워크플로 | 트리거 | 내용 |
|---|---|---|
| `collect.yml` | cron `0 22,4,10 * * *` (UTC) + 수동 | 기사 수집·커밋 |
| `backfill.yml` | 수동 전용 | `backfill` / `refresh_leads` 모드 |
| `send-pick.yml` | `picks/*.html` push + 수동(재발송할 파일 경로 입력) | 메일 발송 |

## 발송 설정

- Secrets: `GMAIL_USER`, `GMAIL_APP_PASSWORD` (Gmail 앱 비밀번호)
- 수신처: `send-pick.yml`의 `MAIL_TO`
- 재발송: Actions → "Send EDCF AI Pick" → Run workflow → `picks/YYYY-MM-DD.html` 입력

## 픽 작성 규칙 (Claude 예약 작업 지시문 요약)

- 대상 기간: 1일 실행 시 지난달 16일~말일, 16일 실행 시 당월 1~15일
- 선별 10~13건. 키워드 필터 없이 기간 내 제목 전체 검토
- 섹션(고정, 순서대로): 국내 AI 정책 / AI 신뢰·규제 / AI 인프라·조달 리스크 / 주목할 기술·활용
- 제외: `[`로 시작하는 모음·단신 기사, MOU·수주·투자·홍보 기사, 순수 에너지 기사, 일반론으로밖에 시사점을 못 쓰는 기사
- TOP 3: 규칙·리스크·사례 칸별 1건, why는 "무엇이 드러났나 — 업무에서 어디에 참고하나" 한 줄
- 항목: summary 1~2문장, insight 2문장. 리드문이 부족하면 원문 확인, 실패 시 `(제목 기준)` 표시
- 낯선 약어는 괄호 풀이, 내부 사업코드 사용 금지, '~함/~임' 체

## 픽 JSON 구조

```json
{
  "period": "2026.11.16~11.30",
  "highlights": [{"no": 2, "tag": "규칙", "why": "..."}],
  "sections": [
    {"title": "국내 AI 정책", "items": [
      {"no": 1, "title": "...", "url": "...", "date": "YYYY-MM-DD", "summary": "...", "insight": "..."}
    ]}
  ]
}
```

※ 저장소는 public 유지 (private 전환 시 일부 기능이 동작하지 않았음). 기사 제목·링크만 담기므로 공개해도 무방.
