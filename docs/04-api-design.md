# 4. API 설계

## 4.1 주요 REST API 목록

| 도메인 | Endpoint | 설명 |
|--------|----------|------|
| 이론 | `GET /api/v1/subjects/{subjectId}/chapters/{chapterId}/theories` | 챕터별 이론 목록 조회 |
| | `GET /api/v1/theories/{theoryId}` | 이론 상세 조회 (LaTeX 렌더링 포함) |
| 문제 | `GET /api/v1/chapters/{chapterId}/problems` | 챕터별 문제 목록 조회 |
| | `POST /api/v1/problems/{problemId}/attempts` | 답안 제출 (answer + canvasData) |
| | `GET /api/v1/problems/{problemId}/attempts` | 문제별 풀이 이력 조회 |
| Admin | `POST /api/v1/admin/ai/generate-theory` | AI 이론 콘텐츠 생성 요청 |
| | `POST /api/v1/admin/ai/generate-problems` | AI 문제 콘텐츠 생성 요청 |
| | `POST /api/v1/admin/theories` | 이론 등록 (검토 후 확정) |
| | `POST /api/v1/admin/problems` | 문제 등록 (검토 후 확정) |
| 인증 | `POST /api/v1/auth/login` | 로그인 |
| | `POST /api/v1/auth/signup` | 회원가입 |

## 4.2 AI 콘텐츠 생성 플로우

어드민이 AI 콘텐츠 생성을 요청하면, 백엔드에서 Claude API를 호출하여 콘텐츠를 생성한 후,
어드민이 검토·수정·확정하는 플로우를 따른다.

```
어드민
  │
  ├─ 1) 과목/단원/챕터 선택 → 생성 요청
  │
  ▼
백엔드
  ├─ 2) Claude API 호출 → 이론/문제 콘텐츠 생성
  ├─ 3) 생성된 콘텐츠 DRAFT 상태로 저장
  │
  ▼
어드민 검토
  ├─ 4) 미리보기에서 검토 후 수정
  └─ 5) PUBLISHED 상태 변경 → 학생에게 노출
```

### 콘텐츠 상태 흐름

```
DRAFT → (어드민 검토/수정) → PUBLISHED
              └── (거절) → REJECTED
```
