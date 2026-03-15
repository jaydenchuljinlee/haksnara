# 9. 보안 설계

## 인증 (Authentication)

- JWT 기반 인증
- Access Token: **15분** 만료
- Refresh Token: **7일** 만료
- Token Rotation 전략 적용

## 인가 (Authorization)

- Role 기반 접근 제어: `STUDENT`, `ADMIN`
- 어드민 API(`/api/v1/admin/**`)는 `ADMIN` 역할만 접근 가능

## API 보안

| 항목 | 기술/방법 |
|------|-----------|
| Rate Limiting | Bucket4j |
| CORS | Spring CORS 설정 |
| Input Validation | Bean Validation (Jakarta) |

## AI API 보안

- Claude API Key는 **AWS Secrets Manager**에 저장
- API Key는 백엔드에서만 호출 (프론트엔드 직접 호출 금지)

## 데이터 보안

- 민감 정보 암호화 (비밀번호 BCrypt 해싱)
- SQL Injection 방지 (PreparedStatement / JPA)
