# 학습나라

> AI 기반 고등학교 수학 교육 플랫폼

**Version:** 1.0.0 | **작성일:** 2026.03.14 | **작성자:** 이철진 | **상태:** Initial Draft

---

## 개요

학습나라는 고등학교 수학 교육과정에 맞춰 이론 학습과 문제 풀이를 통합적으로 제공하는 웹 기반 플랫폼입니다.
AI를 활용하여 이론 및 문제 콘텐츠를 자동 생성하고, 캔버스 기반의 풀이 공간을 통해 학습 효과를 극대화합니다.

## 핵심 기능

- **AI 콘텐츠 생성**: 어드민이 AI를 통해 이론 및 문제를 등록·관리
- **이론 학습**: 단원별 개념 설명, 예제, 공식 정리 제공
- **문제 풀이**: 답안 입력 + 캔버스 풀이 공간 제공
- **멀티 과목 확장성**: 수학 → 영어 → 기타 과목으로 확장 가능한 구조

## 기술 스택

| 계층 | 기술 스택 | 역할 |
|------|-----------|------|
| Frontend | React 18 + TypeScript + Vite | SPA, 캔버스, 상태관리 |
| Backend | Spring Boot 3.x + Kotlin | REST API, 비즈니스 로직 |
| Database | MySQL 8.0 + Redis | 영속성, 캐싱 |
| AI Engine | Claude API (Anthropic) | 콘텐츠 자동 생성 |
| Infra | AWS (ECS/RDS/S3/CloudFront) | 배포, 스토리지, CDN |

## 문서 목차

| 문서 | 설명 |
|------|------|
| [01. 프로젝트 개요](docs/01-overview.md) | 목표, 핵심 기능, 대상 사용자 |
| [02. 시스템 아키텍처](docs/02-architecture.md) | 전체 구조, 레이어드 아키텍처 |
| [03. 도메인 모델](docs/03-domain-model.md) | 핵심 엔티티, 과목 확장성 전략 |
| [04. API 설계](docs/04-api-design.md) | REST API 목록, AI 생성 플로우 |
| [05. 프론트엔드 설계](docs/05-frontend.md) | 기술 스택, 화면 구성, 문제 풀이 UI |
| [06. 백엔드 설계](docs/06-backend.md) | 기술 스택, 패키지 구조, AI 연동 |
| [07. 캔버스 풀이](docs/07-canvas.md) | 기능 요구사항, 기술 구현 |
| [08. 인프라 및 배포](docs/08-infra.md) | AWS 구성, CI/CD 파이프라인 |
| [09. 보안 설계](docs/09-security.md) | 인증/인가, API 보안 |
| [10. 마일스톤 및 로드맵](docs/10-roadmap.md) | 개발 단계, 향후 확장 계획 |
