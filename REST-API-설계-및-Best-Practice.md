# 📘 REST API 설계 사유 및 Best Practice 정리

---

### 📌 핵심 API별 설계 시나리오 및 이유

| 기능 | Method | Endpoint | 설계 이유 및 설명 |
| --- | --- | --- | --- |
| 웹툰 Top 목록 조회 | `GET` | `/api/v1/webtoons/top` | 인기순으로 정렬된 상위 웹툰 목록 조회. 정적 정렬이므로 GET 사용, 캐싱 적용 용이 |
| 메인 웹툰 목록 조회 | `GET` | `/api/v1/webtoons/main` | 홈 화면에 노출될 대표 웹툰 목록. 고정 순서 또는 큐레이션된 데이터 조회 |
| 최근 웹툰 조회 | `GET` | `/api/v1/webtoons/recent` | 최신 등록된 웹툰을 정렬하여 제공. 시간 기준 정렬 적용 |
| 사용자 프로필 수정 | `PATCH` | `/api/v1/users/profile` | 선택 필드 수정이므로 PATCH 사용. 전체 업데이트가 아니므로 PUT보다 적절함 |
| 카카오 소셜 로그인 요청 | `POST` | `/api/v1/oauth2/authorization/kakao` | 외부 인증 서비스와의 연동 시작. redirect_uri를 통해 프론트로 콜백을 받음 |
| 웹툰 기본 정보 조회 | `GET` | `/api/v1/webtoons/{webtoonId}` | 웹툰의 제목, 썸네일, 작가 등 기본 정보 반환 |
| 웹툰 상세 구성 정보 조회 | `GET` | `/api/v1/webtoons/{webtoonId}/details` | 텍스트+이미지 기반 상세 본문 정보 구성용. 별도 요청으로 나누어 비동기 렌더링 가능 |

## 🧠 REST API 설계 Best Practice 정리

### 1. 리소스 중심 URI 설계

- ✅ `/webtoons`, `/comments`, `/ai-authors`, `/keywords` 처럼 **명사형 복수 리소스** 사용
- ❌ `/getWebtoons`, `/likeWebtoon` 같은 **동사형 URL 지양**

### 2. HTTP 메서드 활용 원칙

| 행위 | 메서드 | 설명 |
| --- | --- | --- |
| 데이터 조회 | `GET` | 리소스 검색, 페이징 포함 가능 |
| 리소스 생성 | `POST` | 새 항목 추가 |
| 리소스 수정 | `PATCH` | 부분 업데이트 |
| 리소스 삭제 | `DELETE` | 해당 항목 제거 |

### 3. 계층적 URI 구조

- 댓글, 좋아요 등 종속 관계는 **하위 경로로 표현**

```
GET /webtoons/{id}/comments
POST /webtoons/{id}/likes

```

### 4. 인증 방식

- 인증이 필요한 API는 `Authorization: Bearer {accessToken}` 헤더로 처리

### 5. 응답 형식 통일

```json
{
  "message": "성공 메시지",
  "code": 200,
  "data": { ... }
}

```

- 모든 API 응답은 위 구조를 따름 (`data`는 객체 또는 배열)

### 6. 에러 응답 및 상태 코드 설계

```json
{
  "message": "요청 형식이 올바르지 않습니다.",
  "code": 400,
  "errors": [
    { "field": "email", "reason": "형식이 올바르지 않음" }
  ]
}

```

- 에러 응답은 공통적으로 `message`, `code`, `errors` 필드를 사용하며, `data`는 사용하지 않음
- 이유: 에러와 성공 응답은 의미적으로 다르며 프론트에서 처리 분기를 명확히 하기 위해 구분 필요
- 상태 코드별 의미는 다음과 같음:

| 상태 코드 | 설명 |
| --- | --- |
| `200 OK` | 일반적인 조회/성공 응답 |
| `201 Created` | 리소스 생성 완료 |
| `204 No Content` | 처리 성공, 반환 없음 |
| `400 Bad Request` | 잘못된 요청. 파라미터 또는 유효성 오류 |
| `401 Unauthorized` | 인증 실패 (로그인 필요) |
| `403 Forbidden` | 권한 없음 (로그인 상태지만 접근 불가) |
| `404 Not Found` | 요청한 리소스 없음 |
| `500 Internal Server Error` | 서버에서 예상치 못한 예외 발생 |

---

## 🔚 참고 가이드

- [RESTful API Design – Microsoft REST API Guidelines](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)
- [Google API Design Guide](https://cloud.google.com/apis/design)