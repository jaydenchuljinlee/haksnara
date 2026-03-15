# 7. 캔버스 풀이 상세 설계

## 7.1 기능 요구사항

- **자유 필기 (Freehand Drawing)**: 터치/펜 입력 지원, 필압 감지(태블릿)
- **도구**: 펜/지우개/색상 선택/두께 조절/스크린샷 저장
- **저장**: 캔버스 데이터를 JSON으로 직렬화하여 백엔드 전송, 이미지로 S3에 백업
- **Undo/Redo**: 히스토리 기반 작업 취소/재실행
- **이력 재생**: 제출 후 캔버스 풀이 과정을 다시 볼 수 있는 기능

## 7.2 기술 구현 방안

| 항목 | 설명 |
|------|------|
| 캔버스 라이브러리 | Fabric.js (Canvas API 추상화, 객체 단위 조작) |
| 데이터 직렬화 | `Fabric.js toJSON()` → `ProblemAttempt.canvasData` |
| 이미지 백업 | `Canvas toDataURL('png')` → S3 Presigned URL 업로드 |
| 자동 저장 | 디바운스(3초) 기반 자동 저장 → localStorage + 서버 동기화 |
| 모바일 최적화 | 터치 이벤트 처리, viewport 조정, 핀치 줌 방지 |

## 7.3 데이터 흐름

```
사용자 필기 입력
  │
  ├─ (실시간) Fabric.js 캔버스 렌더링
  │
  ├─ (3초 디바운스) localStorage 임시 저장
  │
  └─ (답안 제출 시)
        ├─ canvasData (JSON) → POST /api/v1/problems/{id}/attempts
        └─ 이미지 (PNG) → S3 Presigned URL 업로드
```
