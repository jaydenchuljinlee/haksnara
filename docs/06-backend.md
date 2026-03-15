# 6. 백엔드 설계

## 6.1 기술 스택

| 영역 | 기술 |
|------|------|
| Language | Kotlin (JDK 21) |
| Framework | Spring Boot 3.x |
| ORM | Spring Data JPA + QueryDSL |
| DB | MySQL 8.0 |
| Cache | Redis (Session, 이론 캐싱) |
| AI Integration | Claude API (Spring WebClient) |
| Storage | AWS S3 (캔버스 이미지 저장) |
| Auth | Spring Security + JWT |
| API Docs | SpringDoc OpenAPI 3.0 |
| Test | JUnit 5 + Mockk + TestContainers |

## 6.2 패키지 구조

도메인 주도 설계(DDD) 기반으로 과목별 모듈 분리:

```
com.haksnara
  ├── common/           ── 공통 유틸, 예외, Base Entity
  ├── auth/             ── 인증/인가 (JWT, Security Config)
  ├── subject/          ── 과목 Aggregate (Subject, Unit, Chapter)
  ├── theory/           ── 이론 도메인 (Theory CRUD, LaTeX 처리)
  ├── problem/          ── 문제 도메인 (Problem, Attempt, 채점)
  ├── canvas/           ── 캔버스 도메인 (S3 업로드, 메타데이터)
  ├── ai/               ── AI 연동 (Claude Client, Prompt Template)
  ├── admin/            ── 어드민 기능 (AI 생성, 콘텐츠 관리)
  └── config/           ── 설정 (Security, Redis, S3, AI)
```

### 모듈별 책임

| 패키지 | 주요 책임 |
|--------|-----------|
| `common` | 공통 예외 처리, BaseEntity, 응답 포맷 |
| `auth` | JWT 발급/검증, Spring Security 설정, 회원가입/로그인 |
| `subject` | 과목·단원·챕터 CRUD, 트리 구조 조회 |
| `theory` | 이론 콘텐츠 CRUD, LaTeX 파싱 및 검증 |
| `problem` | 문제 출제, 답안 채점, 풀이 이력 관리 |
| `canvas` | 캔버스 데이터 저장, S3 이미지 업로드 |
| `ai` | Claude API 클라이언트, 프롬프트 템플릿 관리 |
| `admin` | AI 생성 요청, 콘텐츠 검토/발행, 통계 |
| `config` | Security, Redis, S3, WebClient 설정 |

## 6.3 AI 콘텐츠 생성 상세 설계

AI 콘텐츠 생성은 어드민 전용 기능으로, 콘텐츠 품질 보장을 위해 다음 구조를 따른다:

- **Prompt Template Engine**: 과목/단원/난이도별 프롬프트 템플릿 관리
- **Content Pipeline**: AI 생성 → 구조화 파싱 → 검증 → DRAFT 저장 → 어드민 검토 → PUBLISH
- **LaTeX Validation**: 생성된 수식의 LaTeX 문법 검증 및 미리보기 제공
- **Rate Limiting**: AI API 호출 비용 관리를 위한 일일/월간 호출 제한
