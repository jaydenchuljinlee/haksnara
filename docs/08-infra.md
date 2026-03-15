# 8. 인프라 및 배포

## 8.1 AWS 인프라 구성

| 영역 | 서비스 | 설명 |
|------|--------|------|
| Compute | AWS ECS Fargate | 컨테이너 기반 백엔드 배포 |
| Database | AWS RDS MySQL 8.0 | 멀티 AZ, 자동 백업 |
| Cache | AWS ElastiCache (Redis) | 세션, 이론 캐싱 |
| Storage | AWS S3 | 캔버스 이미지, 정적 파일 |
| CDN | AWS CloudFront | React SPA + S3 정적 호스팅 |
| CI/CD | GitHub Actions + ArgoCD | 자동 빌드/배포 |
| Monitoring | Datadog | APM, 로그, 메트릭 |

## 8.2 배포 파이프라인

```
Feature Branch
  └── PR → Code Review → Merge to develop
                                │
                    GitHub Actions 빌드
                                │
                    Docker Image 생성
                                │
                       ECR Push
                                │
              ArgoCD: ECR 이미지 변경 감지
                                │
                       ECS 배포
```

### 브랜치 전략

| 브랜치 | 배포 환경 | 배포 방식 |
|--------|-----------|-----------|
| `feature/*` | - | PR 기반 코드 리뷰 |
| `develop` | Staging | 자동 배포 (ECS) |
| `main` | Production | Blue-Green 배포 |
