## 📌 1. `user`

**기능:** 사용자 정보를 저장하는 테이블

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 사용자 고유 식별자 |
| email | varchar(100) | NOT NULL | - | 사용자 이메일 |
| nickname | varchar(20) | NOT NULL | - | 사용자 닉네임 |
| profile_image_url | varchar(1000) | NOT NULL | 기본 이미지 경로 | 프로필 이미지 |
| role | varchar(20) | NOT NULL | USER_BASIC | 사용자 역할 |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 생성일 |
| updated_at | timestamp |  | NULL | 수정일 |
| deleted_at | timestamp |  | NULL | 삭제일 |
| status | varchar(20) | NOT NULL | ACTIVATE | 활성/비활성 여부 |

> ✅ 기본 프로필 이미지를 사용하고, soft delete는 `deleted_at`으로 관리합니다.

---

## 📌 2. `social_login`

**기능:** 사용자의 소셜 로그인 정보를 저장하는 테이블

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 사용자 ID |
| provider_id | bigint(20) | NOT NULL | - | 소셜 제공자 발급 ID |
| provider | varchar(20) | NOT NULL | KAKAO | 소셜 제공자 (예: NAVER) |

> ✅ 하나의 user가 여러 소셜 계정 연동 가능. `provider + provider_id` 유니크 조건 필요.

---

## 📌 3. `webtoon`

**기능:** 웹툰 정보를 저장하는 테이블

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 웹툰 고유 ID |
| ai_author_id | bigint(20) | FK(ai_author.id), NOT NULL | - | 작가 ID |
| category | varchar(20) | NOT NULL | - | 웹툰 카테고리 |
| view_count | bigint(20) | NOT NULL | 0 | 조회 수 |
| like_count | bigint(20) | NOT NULL | 0 | 좋아요 수 |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 생성일 |
| deleted_at | timestamp |  | NULL | 삭제일 |

> ✅ 조회수/좋아요는 Redis 캐싱, 삭제는 soft delete 방식.

---

## 📌 4. `comment`

**기능:** 댓글과 대댓글 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 댓글 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 작성자 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | - | 웹툰 ID |
| parent_comment_id | bigint(20) | FK(comment.id) | NULL | 부모 댓글 ID |
| content | varchar(400) | NOT NULL | - | 댓글 내용 |
| like_count | bigint(20) | NOT NULL | 0 | 좋아요 수 |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 생성일 |
| updated_at | timestamp |  | NULL | 수정일 |
| deleted_at | timestamp |  | NULL | 삭제일 |

> ✅ `parent_comment_id`로 대댓글 구현. 좋아요 수는 Redis 반영 가능.

---

## 📌 5. `ai_author`

**기능:** 작가 정보 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 작가 ID |
| name | varchar(10) | NOT NULL | - | 작가 이름 |
| style | varchar(100) | NOT NULL | - | 그림체 스타일 |
| introduction | varchar(100) | NOT NULL | - | 소개 |
| profile_image_url | varchar(1000) |  | 기본 이미지 | 프로필 이미지 |

> ✅ 작가 목록은 필터 조건에도 사용되며, 기본 이미지 제공됨.

---

## 📌 6. `keyword`

**기능:** 키워드 정보 저장

| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|-----------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | 고유 키워드 ID |
| content | varchar(50) | NOT NULL | 키워드 내용 |

> ✅ 유저가 구독하거나 즐겨찾기할 수 있는 단어 단위 키워드.

---

## 📌 7. `notification`

**기능:** 알림 정보 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 알림 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 대상 사용자 |
| title | varchar(100) | NOT NULL | - | 제목 |
| content | varchar(100) | NOT NULL | - | 본문 |
| reference_id | bigint(20) | NOT NULL | - | 관련 엔터티 |
| notification_type | varchar(20) | NOT NULL | - | 타입 |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 생성일 |
| is_read | boolean | NOT NULL | false | 읽음 여부 |

## 📌 8. `webtoon_like`

**기능:** 사용자의 웹툰 좋아요 정보 저장

| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|-----------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | 사용자 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | 웹툰 ID |

> ✅ `user_id + webtoon_id` 조합으로 유니크 인덱스 설정하여 중복 방지  
> ✅ 좋아요 수는 `webtoon` 테이블 연계 또는 Redis에서 실시간 처리 가능

---

## 📌 9. `comment_like`

**기능:** 댓글에 대한 좋아요 정보 저장

| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|-----------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | 사용자 ID |
| comment_id | bigint(20) | FK(comment.id), NOT NULL | 댓글 ID |

> ✅ 중복 방지를 위해 `user_id + comment_id` 유니크 인덱스 설정  
> ✅ 댓글의 좋아요 수는 집계 또는 Redis 반영

---

## 📌 10. `webtoon_favorite`

**기능:** 사용자의 웹툰 즐겨찾기 정보 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 사용자 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | - | 웹툰 ID |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 등록 시각 |

> ✅ `user_id + webtoon_id` 유니크 인덱스로 중복 즐겨찾기 방지  
> ✅ 즐겨찾기 기반 추천 서비스에 활용 가능

---

## 📌 11. `author_favorite`

**기능:** 사용자의 작가 즐겨찾기 정보 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 사용자 ID |
| ai_author_id | bigint(20) | FK(ai_author.id), NOT NULL | - | 작가 ID |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 등록 시각 |

> ✅ `user_id + ai_author_id` 유니크 인덱스 설정으로 중복 방지  
> ✅ 작가 알림 및 선호 작가 추천 활용 가능

---

## 📌 12. `keyword_favorite`

**기능:** 사용자가 즐겨찾는 키워드 정보 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 사용자 ID |
| keyword_id | bigint(20) | FK(keyword.id), NOT NULL | - | 키워드 ID |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 등록 시각 |

> ✅ `user_id + keyword_id` 유니크 인덱스 설정  
> ✅ 관심 키워드 기반 알림 기능과 추천 콘텐츠 구현에 활용

---

## 📌 13. `recent_view`

**기능:** 사용자의 최근 본 웹툰 목록 저장

| 컬럼명 | 타입 | 제약조건 | 기본값 | 설명 |
|--------|------|-----------|---------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | - | 고유 ID |
| user_id | bigint(20) | FK(user.id), NOT NULL | - | 사용자 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | - | 웹툰 ID |
| created_at | timestamp | NOT NULL | CURRENT_TIME | 조회 시각 |

> ✅ 최근 조회 목록은 7일 보관 후 삭제 가능  
> ✅ `user_id + webtoon_id` 유니크 인덱스로 최신 기록 유지

---

## 📌 14. `webtoon_detail`

**기능:** 웹툰 상세 내용(이미지와 설명) 저장

| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|-----------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | 고유 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | 웹툰 ID |
| url | varchar(1000) | NOT NULL | 이미지 URL |
| content | varchar(255) | NOT NULL | 텍스트 설명 |
| image_seq | tinyint | NOT NULL | 0 = 썸네일, 1~4 = 본문 순서 |

> ✅ 클라이언트에서 순서 기반으로 이미지+설명을 매칭  
> ✅ 썸네일과 본문 내용을 구분하는 image_seq 필드 중요

---

## 📌 15. `news_source`

**기능:** 웹툰과 연결된 외부 뉴스 출처 저장

| 컬럼명 | 타입 | 제약조건 | 설명 |
|--------|------|-----------|------|
| id | bigint(20) | PK, NOT NULL, AUTO_INCREMENT | 고유 ID |
| webtoon_id | bigint(20) | FK(webtoon.id), NOT NULL | 웹툰 ID |
| url | varchar(1000) | NOT NULL | 뉴스 기사 링크 URL |

> ✅ 하나의 웹툰에 여러 뉴스 출처 연결 가능  
> ✅ 원본 추적, 정보 신뢰도 제공을 위해 사용

# 🧠 인덱스 설계

## 📍 1. 유저 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE UNIQUE INDEX idx_user_email ON 유저(email); | B‑Tree | 로그인, 이메일 중복 체크 |

## 📍 2. 작가즐겨찾기 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE UNIQUE INDEX idx_fav_author_user_author ON 작가즐겨찾기(유저_id, 작가_id); | B‑Tree | 유저→작가 즐겨찾기 조회 |

## 📍 3. 키워드즐겨찾기 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE UNIQUE INDEX idx_fav_keyword_user_keyword ON 키워드즐겨찾기(유저_id, 키워드_id); | B‑Tree | 유저→키워드 즐겨찾기 조회 및 중복 방지 |
| CREATE INDEX idx_fav_keyword_keyword ON 키워드즐겨찾기(키워드_id); | B‑Tree | 키워드 단위 유저 조회 최적화 |

## 📍 4. 웹툰 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE INDEX idx_webtoon_artist_date ON 웹툰(작가_id, 업로드일자 DESC); | B‑Tree | 작가별 최신 웹툰 Top 조회 최적화 |
| CREATE INDEX idx_webtoon_views_desc ON 웹툰(조회수 DESC); | B‑Tree | 인기순 조회 정렬 시 최적화 |
| CREATE INDEX idx_webtoon_created_brin ON 웹툰(업로드일자) USING BRIN; | BRIN | 전체 업로드일자 범위 스캔 최적화 |

## 📍 5. 웹툰상세내용 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE INDEX idx_webtoon_detail_fts ON 웹툰상세내용 USING GIN(to_tsvector('simple', content)); | GIN (Full‑Text) | 웹툰 설명 내용 검색 최적화 |

## 📍 6. 최근본작품 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE UNIQUE INDEX idx_recent_webtoon_user_webtoon ON 최근본작품(유저_id, 웹툰_id); | B‑Tree | 유저-웹툰 단일 조회 최적화 |
| CREATE INDEX idx_recent_webtoon_time ON 최근본작품(유저_id, 본시각 DESC); | B‑Tree | 최근 본 웹툰 정렬 최적화 |

## 📍 7. 댓글 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE INDEX idx_comment_writer ON 댓글(작성자_id); | B‑Tree | 유저 댓글 전체 조회 최적화 |
| CREATE INDEX idx_comment_parent ON 댓글(parent_id); | B‑Tree | 대댓글 조회 최적화 |

## 📍 8. 댓글좋아요 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE INDEX idx_comment_like_comment ON 댓글좋아요(댓글_id); | B‑Tree | 댓글별 좋아요 수 집계 최적화 |
| CREATE UNIQUE INDEX idx_comment_like_user_comment ON 댓글좋아요(유저_id, 댓글_id); | B‑Tree | 중복 좋아요 방지, 좋아요 여부 확인 |

## 📍 9. 웹툰좋아요 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE UNIQUE INDEX idx_webtoon_like_user_webtoon ON 웹툰좋아요(유저_id, 웹툰_id); | B‑Tree | 중복 좋아요 방지 및 조회 최적화 |
| CREATE INDEX idx_webtoon_like_webtoon ON 웹툰좋아요(웹툰_id); | B‑Tree | 웹툰별 좋아요 수 통계 최적화 |

## 📍 10. 알람 테이블

| **인덱스 정의** | **종류** | **설명** |
|----------------|----------|-----------|
| CREATE INDEX idx_alarm_user_type_created ON 알람(유저_id, 알람타입, 생성일시 DESC); | B‑Tree | 유저별, 타입별 최신 알림 조회 |
| CREATE INDEX idx_alarm_unread ON 알람(유저_id) WHERE is_read = false; | Partial B‑Tree | 읽지 않은 알람만 스캔 범위 축소 |
| CREATE INDEX idx_alarm_created_brin ON 알람(생성일시) USING BRIN; | BRIN | 알람 전체 블럭 단위 정리 최적화 |
