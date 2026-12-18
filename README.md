# 이성목 센터장실 · 7개 팀 클로드 작업실

맥 미니의 7개 팀 클로드 세션 진행 상황을 Pickle `작업실` 미니앱과 동기화하는 저장소입니다.

## 팀별 상태 파일 (`sessions/*.json`)

- `sessions/team1.json` — 1. 기본개념팀
- `sessions/team2.json` — 2. 핵심요약집팀
- `sessions/team3.json` — 3. 기출회독팀
- `sessions/team4.json` — 4. 회차별문제집팀
- `sessions/team5.json` — 5. 예상문제집팀
- `sessions/team6.json` — 6. 모의고사팀
- `sessions/team7.json` — 7. 광고팀

## JSON 형식

```json
{
  "id": "team1",
  "name": "1. 기본개념팀",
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
