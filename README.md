# 이성목 센터장실 · 8개 본부 클로드 작업실

맥 미니의 8개 본부·10개 클로드 세션 진행 상황을 Pickle `작업실` 미니앱과 동기화하는 저장소입니다.

## 본부별 상태 파일 (`sessions/*.json`)

- `sessions/div1.json` — 1. 기본개념본부
  - `sessions/div1_typeset.json` — 1-1. 조판팀 (기본개념본부)
  - `sessions/div1_review.json` — 1-2. 검수팀 (기본개념본부)
- `sessions/div2.json` — 2. 핵심요약본부
- `sessions/div3.json` — 3. 기출회독본부
- `sessions/div4.json` — 4. 기출문제본부
- `sessions/div5.json` — 5. 예상문제본부
- `sessions/div6.json` — 6. 모의고사본부
- `sessions/div7.json` — 7. 디자인본부
- `sessions/div8.json` — 8. 광고본부

## JSON 형식

```json
{
  "id": "div1",
  "name": "1. 기본개념본부",
  "status": "active",
  "summary": "현재 작업 한 줄 요약",
  "tasks": [
    { "text": "진행 중인 작업 항목", "done": false },
    { "text": "완료된 작업 항목", "done": true }
  ],
  "updatedAt": 1797592360000
}
```

- `status`: `"active"` (진행 중), `"blocked"` (막힘/대기), `"done"` (완료)
