# 2. 시스템 아키텍처

## 2.1 전체 아키텍처 개요

시스템은 React 기반 SPA 프론트엔드와 Spring Boot 기반 백엔드로 구성된 클라이언트-서버 구조를 채택한다.
과목 확장성을 고려하여 도메인 주도 설계(DDD) 기반의 모듈형 구조를 적용한다.

### 기술 스택 요약

| 계층 | 기술 스택 | 역할 |
|------|-----------|------|
| Frontend | React 18 + TypeScript + Vite | SPA, 캔버스, 상태관리 |
| Backend | Spring Boot 3.x + Kotlin | REST API, 비즈니스 로직 |
| Database | MySQL 8.0 + Redis | 영속성, 캐싱 |
| AI Engine | Claude API (Anthropic) | 콘텐츠 자동 생성 |
| Infra | AWS (ECS/RDS/S3/CloudFront) | 배포, 스토리지, CDN |

## 2.2 레이어드 아키텍처 구성도

전체 시스템은 아래와 같은 레이어드 구조를 따른다:

```
┌─────────────────────────────────────────────┐
│  Presentation Layer                          │
│  React SPA + Admin Dashboard                 │
└─────────────────┬───────────────────────────┘
                  │ HTTP / REST API
┌─────────────────▼───────────────────────────┐
│  API Gateway                                 │
│  Spring Cloud Gateway / Nginx                │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│  Application Layer                           │
│  Spring Boot REST Controllers                │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│  Domain Layer                                │
│  Subject → Unit → Theory / Problem (DDD)     │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│  Infrastructure Layer                        │
│  MySQL + Redis + S3 + AI Client              │
└─────────────────────────────────────────────┘
```
