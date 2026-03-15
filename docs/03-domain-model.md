# 3. 도메인 모델 설계

## 3.1 핵심 도메인 모델

과목 확장성을 위해 `Subject`(=과목)를 최상위 Aggregate Root로 설계하고,
그 하위에 `Unit`(=단원), `Theory`(이론), `Problem`(문제)을 배치한다.

### 엔티티 관계도

```
Subject (과목)
  └── Unit (단원)
        └── Chapter (챕터)
              ├── Theory (이론 콘텐츠)
              └── Problem (문제 콘텐츠)
                    └── ProblemAttempt (풀이 이력)

User (사용자)
  └── ProblemAttempt (풀이 이력)

AIGenLog (AI 생성 이력)
```

### 엔티티 상세

| Entity | 주요 필드 | 관계 | 설명 |
|--------|-----------|------|------|
| Subject | id, name, code, status | PK: id | 과목 (수학, 영어 등) |
| Unit | id, subject_id, name, order | FK: subject_id | 단원 (e.g. 수열, 함수) |
| Chapter | id, unit_id, name, order | FK: unit_id | 챕터 (세부 분류) |
| Theory | id, chapter_id, title, content, latex_content | FK: chapter_id | 이론 콘텐츠 |
| Problem | id, chapter_id, type, question, answer, difficulty | FK: chapter_id | 문제 콘텐츠 |
| ProblemAttempt | id, problem_id, user_id, answer, canvas_data, is_correct | FK: problem_id, user_id | 풀이 이력 |
| User | id, email, role, name | PK: id | 사용자 정보 |
| AIGenLog | id, prompt, response, type, created_by | PK: id | AI 생성 이력 |

## 3.2 과목 확장성 설계 전략

과목(`Subject`)을 독립적인 Aggregate로 설계하여, 새로운 과목 추가 시 기존 코드 변경 없이 확장이 가능하도록 한다.

- **Strategy Pattern**: 과목별 문제 유형(`SubjectProblemStrategy`)을 인터페이스로 정의하고, 과목별 구현체를 등록
- **Plugin Architecture**: 과목별 모듈을 별도 패키지로 분리하여 독립 배포 가능
- **Content Type Registry**: 과목별 콘텐츠 타입(수식, 이미지, 오디오 등)을 등록 기반으로 관리
