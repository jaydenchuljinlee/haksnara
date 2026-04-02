# 11. 프론트엔드 구현 계획

## 기술 스택

| 영역 | 기술 |
|------|------|
| Framework | React 18 + TypeScript |
| Build | Vite |
| 상태관리 | Zustand (전역) + TanStack Query (서버 상태) |
| 라우팅 | React Router v6 |
| 스타일링 | Tailwind CSS + shadcn/ui |
| 수식 렌더링 | KaTeX |
| 캔버스 | Fabric.js |
| 테스트 | Vitest + React Testing Library |
| Mock | MSW (Mock Service Worker) |

---

## Phase 1: 프로젝트 초기 설정 (Week 1)

### 1-1. 프로젝트 생성 및 설정
- `pnpm create vite haksnara-web --template react-ts`
- TypeScript strict mode 활성화
- ESLint + Prettier 설정

### 1-2. 핵심 의존성 설치
```bash
pnpm add react-router-dom zustand @tanstack/react-query
pnpm add tailwindcss @tailwindcss/vite
pnpm add katex @types/katex
pnpm add fabric
pnpm add -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

### 1-3. shadcn/ui 초기화
- `pnpm dlx shadcn@latest init`
- 기본 컴포넌트: Button, Card, Input, Badge, Dialog, Tabs, Sidebar, Accordion

### 1-4. 프로젝트 구조
```
src/
├── app/                    # App 진입점, 라우터, Provider
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
├── pages/                  # 페이지 컴포넌트
│   ├── home/               # 메인 대시보드
│   ├── subject/            # 과목 상세 (단원/챕터 트리)
│   ├── theory/             # 이론 상세
│   ├── problem/            # 문제 풀이
│   ├── history/            # 풀이 이력
│   ├── auth/               # 로그인/회원가입
│   └── admin/              # 관리자 페이지
├── components/             # 공용 UI 컴포넌트
│   ├── ui/                 # shadcn/ui
│   ├── layout/             # Header, Sidebar, Footer
│   └── common/             # LaTeXRenderer 등
├── stores/                 # Zustand 스토어
├── hooks/                  # 커스텀 훅
├── api/                    # API 클라이언트 + TanStack Query 훅
├── types/                  # TypeScript 타입 정의
├── lib/                    # 유틸리티 함수
└── mocks/                  # MSW 목 데이터
```

### 1-5. Mock API 설정
- `api/client.ts`: fetch wrapper (Authorization 헤더 자동 주입)
- MSW 기반 목 핸들러: docs/04-api-design.md 엔드포인트별 목 응답
- `types/` 디렉토리에 도메인 타입 정의 (Subject, Unit, Chapter, Theory, Problem 등)

---

## Phase 2: 레이아웃 & 인증 (Week 2)

### 2-1. 공통 레이아웃
- `Header`: 로고, 네비게이션 메뉴, 사용자 드롭다운
- `Sidebar`: 과목/단원 트리 네비게이션 (학생용)
- `AdminLayout`: 관리자 전용 사이드바 + 헤더
- 반응형: 모바일에서는 햄버거 메뉴로 전환

### 2-2. 라우팅
```
학생: /, /login, /signup, /subjects/:id/units, /theories/:id, /problems/:id, /my/history
관리자: /admin/dashboard, /admin/generate, /admin/content
```

### 2-3. JWT 인증
- `stores/authStore.ts`: 토큰 + 사용자 정보 관리 (Zustand + persist)
- Access Token 15분 / Refresh Token 7일
- API 인터셉터: 401 시 자동 토큰 갱신
- `ProtectedRoute`: 미인증 시 로그인 리다이렉트, 역할 기반 접근 제어
- 로그인/회원가입 폼 (shadcn/ui Form 활용)

---

## Phase 3: 학습 콘텐츠 페이지 (Week 3-4)

### 3-1. 메인 대시보드 (`/`)
- 과목 카드 그리드 (아이콘 + 제목 + 진도율)
- 최근 학습 이력 리스트
- 학습 진도 프로그레스 바

### 3-2. 과목 상세 (`/subjects/:id/units`)
- Unit → Chapter 트리 구조 (Accordion 컴포넌트)
- 챕터 클릭 → 이론/문제 목록 표시
- 이론/문제 카드에 상태 배지 (읽음/안읽음, 정답률)

### 3-3. 이론 상세 (`/theories/:id`)
- `LaTeXRenderer` 컴포넌트: KaTeX로 수식 렌더링
- 이론 본문 (마크다운 + LaTeX 혼합)
- 예제 섹션, 공식 정리 박스
- 하단: 관련 문제 링크

### 3-4. 풀이 이력 (`/my/history`)
- 문제별 정답률 통계 차트
- 풀이 시도 테이블 (날짜, 정답여부, 소요시간)
- 캔버스 스냅샷 미리보기 + 상세 보기

---

## Phase 4: 문제 풀이 & 캔버스 (Week 5-7)

### 4-1. 문제 풀이 화면 (`/problems/:id`)
4분할 반응형 레이아웃:

```
┌─────────────┬─────────────┐
│  문제 영역   │ 캔버스 영역  │
│ (LaTeX+배지) │ (Fabric.js) │
├─────────────┼─────────────┤
│  답안 입력   │  결과 영역   │
│(객관식/주관식)│(정답/해설)   │
└─────────────┴─────────────┘
```

- 모바일: 세로 스택 레이아웃으로 전환

### 4-2. Fabric.js 캔버스
- `CanvasWorkspace.tsx`: 메인 캔버스 래퍼
- 도구 모음: 펜, 지우개, 색상 팔레트, 굵기 슬라이더
- Undo/Redo: 캔버스 상태 스택 관리
- 자동저장: 3초 디바운스 → localStorage
- 제출 시: `canvas.toJSON()` + `canvas.toDataURL('png')` 전송
- 터치/펜 지원, 핀치줌 방지

### 4-3. 풀이 제출 플로우
1. 문제 로드 → KaTeX 렌더링
2. 캔버스에 풀이 과정 작성
3. 답안 입력 (텍스트 or 수식)
4. 제출 → `{ answer, canvasData }` POST
5. 채점 결과 + 해설 렌더링

---

## Phase 5: 관리자 페이지 (Week 8-9)

### 5-1. 관리자 대시보드 (`/admin/dashboard`)
- 콘텐츠 현황 카드 (DRAFT/PUBLISHED/REJECTED 카운트)
- 최근 AI 생성 이력 테이블
- 사용자 통계 요약

### 5-2. AI 콘텐츠 생성 (`/admin/generate`)
- 3단계 셀렉터: 과목 → 단원 → 챕터
- 생성 옵션: 유형(이론/문제), 난이도, 개수
- 생성 요청 → 로딩 스피너 → 결과 미리보기
- LaTeX 실시간 미리보기 + 인라인 수정
- 승인(PUBLISH) / 수정 / 거절(REJECT) 액션

### 5-3. 콘텐츠 관리 (`/admin/content`)
- 이론/문제 데이터 테이블 (정렬, 필터, 페이지네이션)
- 상태 필터: DRAFT / PUBLISHED / REJECTED
- 인라인 편집 + LaTeX 미리보기
- 벌크 작업: 일괄 게시/삭제

---

## Phase 6: 통합 & 마무리 (Week 10)

### 6-1. 실제 API 연동
- 환경변수(`VITE_API_URL`)로 목/실제 API 전환
- API 에러 핸들링 (toast 알림, retry 로직)
- 로딩/에러/빈 상태 UI 컴포넌트

### 6-2. 테스트
- 컴포넌트 단위 테스트 (Vitest + RTL)
- 라우팅/인증 통합 테스트
- 캔버스 상호작용 테스트

### 6-3. 최적화
- `React.lazy` + `Suspense` 코드 스플리팅
- 이미지/폰트 최적화
- Lighthouse Performance > 90 목표

---

## 구현 일정 요약

| 순서 | 작업 | 기간 |
|------|------|------|
| 1 | 프로젝트 초기 설정 + 구조 | Week 1 |
| 2 | 레이아웃 + 인증 + 라우팅 | Week 2 |
| 3 | 학습 콘텐츠 페이지 | Week 3-4 |
| 4 | 문제 풀이 + 캔버스 | Week 5-7 |
| 5 | 관리자 페이지 | Week 8-9 |
| 6 | API 연동 + 테스트 + 최적화 | Week 10 |
