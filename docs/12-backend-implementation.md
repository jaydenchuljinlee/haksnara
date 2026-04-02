# 12. 백엔드 구현 계획

## 기술 스택

| 영역 | 기술 |
|------|------|
| Language | Kotlin (JDK 21) |
| Framework | Spring Boot 3.x |
| Build | Gradle (Kotlin DSL) |
| ORM | Spring Data JPA + QueryDSL |
| DB | MySQL 8.0 |
| Migration | Flyway |
| Cache | Redis (세션, 이론 캐싱) |
| AI | Claude API (Spring WebClient) |
| Storage | AWS S3 (캔버스 이미지) |
| Auth | Spring Security + JWT (jjwt) |
| API Docs | SpringDoc OpenAPI 3.0 |
| Test | JUnit 5 + Mockk + TestContainers |
| Containerization | Docker + Docker Compose (로컬 개발) |

---

## Phase 1: 프로젝트 초기 설정 & DB 스키마 (Week 1-2)

### 1-1. Spring Boot 프로젝트 생성
- Spring Initializr: Spring Boot 3.x + Kotlin + Gradle(Kotlin DSL)
- 의존성: Spring Web, Spring Data JPA, Spring Security, Spring Validation
- `application.yml` 프로필 분리: local / dev / prod

### 1-2. Docker Compose (로컬 개발 환경)
```yaml
services:
  mysql:
    image: mysql:8.0
    ports: ["3306:3306"]
    environment:
      MYSQL_DATABASE: haksnara
      MYSQL_ROOT_PASSWORD: local
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
```

### 1-3. Flyway DB 마이그레이션
docs/03-domain-model.md 기반 스키마:

```sql
-- V1__init.sql
CREATE TABLE subjects (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    code VARCHAR(20) NOT NULL UNIQUE,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL
);

CREATE TABLE units (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    subject_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,
    sort_order INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    FOREIGN KEY (subject_id) REFERENCES subjects(id)
);

CREATE TABLE chapters (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    unit_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,
    sort_order INT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    FOREIGN KEY (unit_id) REFERENCES units(id)
);

CREATE TABLE theories (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    chapter_id BIGINT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    latex_content TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    FOREIGN KEY (chapter_id) REFERENCES chapters(id)
);

CREATE TABLE problems (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    chapter_id BIGINT NOT NULL,
    type VARCHAR(30) NOT NULL,          -- MULTIPLE_CHOICE, SHORT_ANSWER
    question TEXT NOT NULL,
    answer VARCHAR(500) NOT NULL,
    explanation TEXT,
    difficulty VARCHAR(20) NOT NULL,     -- EASY, MEDIUM, HARD
    status VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    FOREIGN KEY (chapter_id) REFERENCES chapters(id)
);

CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(50) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'STUDENT',
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL
);

CREATE TABLE problem_attempts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    problem_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    answer VARCHAR(500) NOT NULL,
    canvas_data JSON,
    canvas_image_url VARCHAR(500),
    is_correct BOOLEAN NOT NULL,
    created_at DATETIME NOT NULL,
    FOREIGN KEY (problem_id) REFERENCES problems(id),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE ai_gen_logs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    type VARCHAR(30) NOT NULL,          -- THEORY, PROBLEM
    chapter_id BIGINT NOT NULL,
    prompt TEXT NOT NULL,
    response TEXT NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_by BIGINT NOT NULL,
    created_at DATETIME NOT NULL,
    FOREIGN KEY (chapter_id) REFERENCES chapters(id),
    FOREIGN KEY (created_by) REFERENCES users(id)
);
```

### 1-4. 공통 모듈 (`common`)
- `BaseEntity`: id, createdAt, updatedAt (JPA Auditing)
- `ApiResponse<T>`: 통일된 응답 포맷 `{ success, data, error }`
- `GlobalExceptionHandler`: `@RestControllerAdvice` 기반 예외 처리
- `ErrorCode` enum: 비즈니스 에러 코드 정의

### 1-5. 패키지 구조 생성
```
com.haksnara
├── common/
│   ├── entity/BaseEntity.kt
│   ├── dto/ApiResponse.kt
│   ├── exception/
│   └── config/JpaAuditingConfig.kt
├── auth/
├── subject/
├── theory/
├── problem/
├── canvas/
├── ai/
├── admin/
└── config/
```

---

## Phase 2: 인증/인가 (Week 3)

### 2-1. JWT 인증 구현
- `auth/jwt/JwtTokenProvider.kt`: 토큰 생성/검증 (jjwt 라이브러리)
  - Access Token: 15분 만료
  - Refresh Token: 7일 만료
- `auth/jwt/JwtAuthenticationFilter.kt`: OncePerRequestFilter
- `auth/dto/`: LoginRequest, SignupRequest, TokenResponse

### 2-2. Spring Security 설정
- `config/SecurityConfig.kt`:
  - 공개 경로: `/api/v1/auth/**`, Swagger UI
  - 학생 경로: `/api/v1/**` (STUDENT, ADMIN)
  - 관리자 경로: `/api/v1/admin/**` (ADMIN only)
  - CORS 설정 (프론트엔드 origin 허용)
  - CSRF 비활성화 (JWT 사용)

### 2-3. 사용자 도메인
- `User` Entity + `UserRepository`
- `AuthService`: 회원가입 (BCrypt 해싱), 로그인, 토큰 갱신
- `AuthController`: POST /auth/login, POST /auth/signup, POST /auth/refresh

### 2-4. API 엔드포인트
```
POST /api/v1/auth/signup   → 회원가입
POST /api/v1/auth/login    → 로그인 (Access + Refresh Token 발급)
POST /api/v1/auth/refresh  → 토큰 갱신
```

---

## Phase 3: 과목/단원/챕터 (Week 4)

### 3-1. 과목 도메인 (`subject`)
- Entity: Subject, Unit, Chapter
- Repository: SubjectRepository, UnitRepository, ChapterRepository
- Service: `SubjectService` (과목 목록, 단원/챕터 트리 조회)
- Controller: `SubjectController`

### 3-2. API 엔드포인트
```
GET  /api/v1/subjects                              → 과목 목록
GET  /api/v1/subjects/{subjectId}/units             → 단원 목록 (챕터 포함 트리)
GET  /api/v1/chapters/{chapterId}                   → 챕터 상세 (이론/문제 수 포함)
```

### 3-3. 관리자 CRUD
```
POST /api/v1/admin/subjects                         → 과목 생성
POST /api/v1/admin/subjects/{subjectId}/units       → 단원 생성
POST /api/v1/admin/units/{unitId}/chapters          → 챕터 생성
```

### 3-4. 초기 데이터 (수학 교과과정)
Flyway `V2__seed_math.sql`:
- Subject: 수학
- Unit: 수와 연산, 문자와 식, 함수, 기하, 확률과 통계
- Chapter: 각 단원별 세부 챕터

---

## Phase 4: 이론 모듈 (Week 5-6)

### 4-1. 이론 도메인 (`theory`)
- Entity: `Theory` (chapter_id, title, content, latex_content, status)
- Status: DRAFT → PUBLISHED / REJECTED
- Repository: `TheoryRepository` (QueryDSL for 필터/정렬)
- Service: `TheoryService`

### 4-2. API 엔드포인트
```
GET  /api/v1/subjects/{subjectId}/chapters/{chapterId}/theories  → 이론 목록 (PUBLISHED만)
GET  /api/v1/theories/{theoryId}                                  → 이론 상세
```

### 4-3. 관리자 API
```
POST   /api/v1/admin/theories                → 이론 등록 (DRAFT)
PUT    /api/v1/admin/theories/{theoryId}      → 이론 수정
PATCH  /api/v1/admin/theories/{theoryId}/status → 상태 변경 (PUBLISH/REJECT)
GET    /api/v1/admin/theories                 → 전체 이론 목록 (상태 필터)
```

### 4-4. Redis 캐싱
- PUBLISHED 이론 상세 조회: `@Cacheable("theory:{theoryId}")`
- 수정/상태변경 시: `@CacheEvict`

---

## Phase 5: 문제 & 채점 모듈 (Week 7-8)

### 5-1. 문제 도메인 (`problem`)
- Entity: `Problem` (type, question, answer, explanation, difficulty, status)
- ProblemType: MULTIPLE_CHOICE, SHORT_ANSWER
- Difficulty: EASY, MEDIUM, HARD
- Entity: `ProblemAttempt` (answer, canvasData, canvasImageUrl, isCorrect)

### 5-2. 채점 로직
```kotlin
// 객관식: 정답 번호 비교
// 주관식: 정규화 후 문자열 비교 (공백/특수문자 무시)
fun grade(problem: Problem, userAnswer: String): Boolean {
    val normalized = userAnswer.trim().replace("\\s+", "")
    return normalized == problem.answer.trim().replace("\\s+", "")
}
```

### 5-3. API 엔드포인트
```
GET  /api/v1/chapters/{chapterId}/problems           → 문제 목록 (PUBLISHED만)
GET  /api/v1/problems/{problemId}                     → 문제 상세
POST /api/v1/problems/{problemId}/attempts            → 답안 제출 + 채점
GET  /api/v1/problems/{problemId}/attempts            → 풀이 이력
GET  /api/v1/my/attempts                              → 내 전체 풀이 이력
```

### 5-4. 관리자 API
```
POST   /api/v1/admin/problems                         → 문제 등록
PUT    /api/v1/admin/problems/{problemId}              → 문제 수정
PATCH  /api/v1/admin/problems/{problemId}/status       → 상태 변경
GET    /api/v1/admin/problems                          → 전체 문제 목록
```

---

## Phase 6: 캔버스 & S3 (Week 9-10)

### 6-1. 캔버스 도메인 (`canvas`)
- 답안 제출 시 `canvasData` (JSON) DB 저장
- 캔버스 이미지 (PNG) S3 업로드

### 6-2. S3 연동
```kotlin
@Service
class CanvasStorageService(
    private val s3Client: S3Client
) {
    // Presigned URL 발급 (프론트에서 직접 업로드)
    fun generateUploadUrl(attemptId: Long): String

    // 또는 서버 사이드 업로드
    fun uploadCanvasImage(attemptId: Long, imageData: ByteArray): String
}
```

### 6-3. API
```
POST /api/v1/canvas/presigned-url    → S3 업로드용 Presigned URL 발급
```

### 6-4. S3 설정
- Bucket: `haksnara-canvas-{env}`
- 경로: `canvas/{userId}/{attemptId}.png`
- CloudFront CDN 연동 (읽기)

---

## Phase 7: AI 콘텐츠 생성 (Week 11-13)

### 7-1. Claude API 클라이언트 (`ai`)
```kotlin
@Service
class ClaudeApiClient(
    private val webClient: WebClient
) {
    suspend fun generateTheory(request: TheoryGenRequest): TheoryGenResponse
    suspend fun generateProblems(request: ProblemGenRequest): ProblemGenResponse
}
```

### 7-2. 프롬프트 템플릿 (`ai/prompt`)
- `TheoryPromptTemplate`: 과목/단원/챕터 정보 → 이론 생성 프롬프트
- `ProblemPromptTemplate`: 난이도/유형/개수 → 문제 생성 프롬프트
- 응답 포맷: JSON (title, content, latex_content 등 구조화)

### 7-3. 콘텐츠 생성 파이프라인
```
요청 → 프롬프트 생성 → Claude API 호출 → JSON 파싱 → LaTeX 검증 → DRAFT 저장 → AIGenLog 기록
```

### 7-4. 관리자 API
```
POST /api/v1/admin/ai/generate-theory     → AI 이론 생성 (비동기)
POST /api/v1/admin/ai/generate-problems   → AI 문제 생성 (비동기)
GET  /api/v1/admin/ai/logs                → AI 생성 이력 조회
```

### 7-5. Rate Limiting
- Bucket4j 기반: 관리자별 일일/월간 AI 호출 제한
- 기본값: 일 50회, 월 500회

---

## Phase 8: 통합 & 최적화 (Week 14-16)

### 8-1. API 문서화
- SpringDoc OpenAPI 3.0 자동 문서 생성
- Swagger UI: `/swagger-ui.html`
- 엔드포인트별 요청/응답 예제

### 8-2. 테스트
- **단위 테스트**: 서비스 레이어 (Mockk)
- **통합 테스트**: API 엔드포인트 (TestContainers + MySQL)
- **AI 테스트**: Claude API 목 클라이언트

### 8-3. 성능 최적화
- QueryDSL: N+1 방지 (fetchJoin)
- Redis 캐싱: 이론/문제 목록 캐시
- 페이지네이션: Cursor-based (대량 데이터)

### 8-4. 배포 준비
- Dockerfile (멀티스테이지 빌드)
- 환경별 `application-{profile}.yml`
- Health check 엔드포인트: `/actuator/health`
- Graceful shutdown 설정

---

## 구현 일정 요약

| 순서 | 작업 | 기간 |
|------|------|------|
| 1 | 프로젝트 설정 + DB 스키마 + 공통 모듈 | Week 1-2 |
| 2 | 인증/인가 (JWT + Spring Security) | Week 3 |
| 3 | 과목/단원/챕터 CRUD + 초기 데이터 | Week 4 |
| 4 | 이론 모듈 (CRUD + 캐싱) | Week 5-6 |
| 5 | 문제 모듈 (CRUD + 채점) | Week 7-8 |
| 6 | 캔버스 S3 연동 | Week 9-10 |
| 7 | AI 콘텐츠 생성 (Claude API) | Week 11-13 |
| 8 | 통합 테스트 + 최적화 + 배포 | Week 14-16 |
