---
name: Claude Cron Configuration
about: Claude Cron 스케줄러 설정을 관리합니다
title: 'Claude Cron Config'
labels: claude-cron-config
---

## Claude Cron 설정

아래 JSON 블록을 편집하여 스케줄을 설정하세요.

```json
{
  "timezone": "Asia/Seoul",
  "sessions": [
    {
      "time": "09:00",
      "days": ["Mon", "Tue", "Wed", "Thu", "Fri"],
      "title": "Daily Morning Session",
      "prompt": "레포지토리를 리뷰하고 현재 상태를 요약해주세요."
    }
  ]
}
```

## 설정 가이드

| 필드 | 설명 | 예시 |
|------|------|------|
| `timezone` | IANA 타임존 | `Asia/Seoul`, `America/New_York`, `UTC` |
| `sessions` | 세션 배열 | 아래 참조 |
| `sessions[].time` | 실행 시간 (HH:MM, 24시간) | `09:00`, `14:30` |
| `sessions[].days` | 활성 요일 | `["Mon", "Tue", "Wed", "Thu", "Fri"]` |
| `sessions[].title` | 세션 제목 | `Daily Morning Session` |
| `sessions[].prompt` | Claude에게 전달할 프롬프트 | 자유 형식 텍스트 |

### 참고사항

- 크론은 **30분 간격**으로 실행됩니다. `time`은 30분 단위로 설정하는 것을 권장합니다 (예: `09:00`, `09:30`, `10:00`).
- `days`를 생략하면 기본값은 **평일(Mon~Fri)**입니다.
- 여러 세션을 `sessions` 배열에 추가할 수 있습니다.
- 이 issue를 닫으면 크론이 비활성화됩니다.
- 세션 issue에서 `@claude`로 댓글을 달면 후속 대화를 이어갈 수 있습니다.
