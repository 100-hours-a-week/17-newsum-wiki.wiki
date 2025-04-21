# 데이터베이스 설계

## 1. user

---

### 테이블 기능

- 사용자 정보를 담는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 사용자 테이블에서 사용하는 PK
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- email : `varchar(100)`
    - 사용자 이메일
    - 제약조건 : `NOT NULL`
- nickname : `varchar(20)`
    - 사용자 닉네임
    - 제약조건 : `NOT NULL`
- profile_image_url : `varchar(1000)`
    - 사용자 프로필 이미지 주소
    - 제약조건 : `NOT NULL`
    - 기본값 : 기본 프로필 이미지 경로
- role : `varchar(20)`
    - 회원 역할
    - 제약조건 : `NOT NULL`
    - 기본값 : USER_BASIC
- created_at : `timestamp`
    - 사용자 생성 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME
- updated_at : `timestamp`
    - 사용자 수정 일시
    - 기본값 : NULL
- deleted_at : `timestamp`
    - 사용자 삭제 일시
    - 기본값 : NULL
- status : `varchar(20)`
    - 사용자 상태값(활성화/비활성화)
    - 제약조건 : `NOT NULL`
    - 기본값 : ACTIVATE

### 추가 설명

- 프로필 이미지 주소의 기본값은 기본 이미지를 저장해두고 사용합니다.
- 사용자 삭제 여부는 deleted_at의 null값 유무로 구분합니다.
- 회원 상태는 ACTIVIATE와 DEACTIVATE로 구분하여 휴면 계정을 구분합니다.

## 2. social_login

---

### 테이블 기능

- 사용자의 소셜 로그인 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 소셜로그인 테이블에서 사용하는 PK
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 소셜로그인을 사용하는 사용자 ID (FK: **user(id)**)
    - 제약조건 : `NOT NULL`
- provider_id : `bigint(20)`
    - 소셜 로그인 제공자에서 발급해주는 고유 사용자 ID
    - 제약조건 : `NOT NULL`
- provider : `varchar(20)`
    - 소셜 로그인 제공자 이름 (예: KAKAO, NAVER 등)
    - 제약조건 : `NOT NULL`
    - 기본값 : KAKAO

### 추가 설명

- 하나의 사용자(`user_id`)는 여러 소셜로그인을 가질 수 있으며, 각 소셜로그인은 `provider`와 `provider_id` 조합으로 유일하게 구분됩니다.
- `provider`는 어떤 소셜 플랫폼을 통해 인증받았는지를 나타내며 기본적으로 KAKAO를 지원합니다.
- 소셜 로그인 기능을 확장할 경우 `provider` 컬럼 값에 Google, Naver 등의 이름이 추가될 수 있습니다.

## 3. webtoon

---

### 테이블 기능

- 웹툰 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 웹툰 테이블의 PK
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- ai_author_id : `bigint(20)`
    - 작가를 식별하기 위한 ID(FK: ai_author**(id)**)
    - 제약조건 : `NOT NULL`
- category : `varchar(20)`
    - 웹툰 카테고리
    - 제약조건 : `NOT NULL`
    - 예시값 : IT, FINANCE, POLITICS 등
- view_count : `bigint(20)`
    - 웹툰의 조회 수
    - 제약조건 : `NOT NULL`
    - 기본값 : 0
- like_count : `bigint(20)`
    - 웹툰의 좋아요 수
    - 제약조건 : `NOT NULL`
    - 기본값 : 0
- created_at : `timestamp`
    - 웹툰 생성 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME
- deleted_at : `timestamp`
    - 웹툰 삭제 일시
    - 기본값 : NULL

### 추가 설명

- 카테고리는 분류별 탐색 및 필터링 기능을 위해 사용됩니다.
- 조회수는 Redis에 캐시되어 실시간으로 증가하며 주기적으로 DB에 반영될 수 있습니다.
- 삭제 여부는 `deleted_at`의 NULL 여부로 판단합니다.

## 4. comment

---

### 테이블 기능

- 웹툰에 작성된 댓글 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 댓글 테이블에서 사용하는 PK
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 댓글 작성자의 회원 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- webtoon_id : `bigint(20)`
    - 댓글이 작성된 웹툰 ID (FK: webtoon**(id)**)
    - 제약조건 : `NOT NULL`
- parent_comment_id : `bigint(20)`
    - 부모 댓글 ID (대댓글일 경우 사용) (FK: comment**(id)**)
    - 제약조건 : `NULL`
- content : `varchar(400)`
    - 댓글 본문 내용
    - 제약조건 : `NOT NULL`
- like_count : `bigint(20)`
    - 댓글에 대한 좋아요 수
    - 제약조건 : `NOT NULL`
    - 기본값 : 0
- created_at : `timestamp`
    - 댓글 생성 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME
- updated_at : `timestamp`
    - 댓글 수정 일시
    - 기본값 : NULL
- deleted_at : `timestamp`
    - 댓글 삭제 일시
    - 기본값 : NULL

### 추가 설명

- 대댓글은 `parent_comment_id`를 통해 계층 구조로 구성됩니다. 루트 댓글의 경우 `NULL`입니다.
- 좋아요 수는 Redis와 연동되어 갱신되며 기본값은 0입니다.
- 댓글 삭제 여부는 `deleted_at`이 `NULL`인지 여부로 판단합니다.

## 5. ai_author

---

### 테이블 기능

- 작가의 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 작가 테이블의 PK
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- name : `varchar(10)`
    - 작가 이름
    - 제약조건 : `NOT NULL`
- style : `varchar(100)`
    - 작가의 그림체 스타일
    - 제약조건 : `NOT NULL`
    - 예시값 : GHIBLI
- introduction : `varchar(100)`
    - 작가 소개글
    - 제약조건 : `NOT NULL`
- profile_image_url : `varchar(1000)`
    - 작가의 프로필 이미지 URL
    - 제약조건 : `NULL`
    - 기본값 : 기본 이미지 경로 주소

### 추가 설명

- 작가 프로필 이미지는 기본 이미지가 존재하며 설정하지 않을 경우 기본값으로 대체됩니다.

## 6. keyword

---

### 테이블 기능

- 웹툰 및 사용자와 연관된 키워드 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 키워드 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- content : `varchar(50)`
    - 키워드 내용
    - 제약조건 : `NOT NULL`

## 7. notification

---

### 테이블 기능

- 사용자에게 전달되는 알림 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 알림 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 알림을 받을 회원 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- title : `varchar(100)`
    - 알림 제목
    - 제약조건 : `NOT NULL`
- content : `varchar(100)`
    - 알림 본문 내용
    - 제약조건 : `NOT NULL`
- reference_id : `bigint(20)`
    - 관련된 엔터티의 ID (알림 유형에 따라 참조되는 테이블의 PK)
    - 제약조건 : `NOT NULL`
- notification_type : `varchar(20)`
    - 알림 유형
    - 제약조건 : `NOT NULL`
    - 예시값 : `TOP3`, `FAVORITE_KEYWORD`, `FAVORITE_AUTHOR`, `COMMENT`, `COMMENT_LIKE`
- created_at : `timestamp`
    - 알림 생성 일시
    - 제약조건 : `NOT NULL`
- is_read : `boolean`
    - 알림 읽음 여부
    - 제약조건 : `NOT NULL`
    - 기본값 : `FALSE`

### 추가 설명

- `notification_type` 에 따라 `reference_id`가 참조하는 테이블이 달라집니다.
    - 예: `COMMENT` → comment 테이블, `FAVORITE_AUTHOR` → author 테이블
    - 값이 `MAIN` 인 경우 `reference_id` 값은 0이며 테이블 참조하지 않고 메인페이지로 이동합니다.
- `is_read` 값이 `TRUE`이면 사용자가 해당 알림을 읽은 것으로 간주됩니다.

## 8. webtoon_like

---

### 테이블 기능

- 웹툰 게시물에 대한 좋아요 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 웹툰 좋아요 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 좋아요를 누른 회원 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- webtoon_id : `bigint(20)`
    - 좋아요를 누른 웹툰 게시물 ID (FK: webtoon**(id)**)
    - 제약조건 : `NOT NULL`

### 추가 설명

- 한 회원이 하나의 웹툰에 여러 번 좋아요를 누르지 않도록 `user_id + webtoon_id` 유니크 인덱스를 걸 수 있습니다.
- 총 좋아요 수는 webtoon 테이블과 연결하여 계산하거나 Redis에서 캐싱할 수 있습니다.

## 9. comment_like

---

### 테이블 기능

- 댓글에 대한 좋아요 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 댓글 좋아요의 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY`
- user_id : `bigint(20)`
    - 좋아요를 누른 회원의 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- comment_id : `bigint(20)`
    - 좋아요 대상이 되는 댓글의 ID (FK: comment**(id)**)
    - 제약조건 : `NOT NULL`

### 추가 설명

- 하나의 사용자는 하나의 댓글에 한 번만 좋아요를 누를 수 있도록 `user_id + comment_id` 유니크 제약 조건을 둘 수 있습니다.
- 댓글의 총 좋아요 수는 Redis 또는 집계 쿼리로 계산할 수 있습니다.

## 10. webtoon_favorite

---

### 테이블 기능

- 사용자가 즐겨찾기한 웹툰 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 즐겨찾기 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 즐겨찾기한 사용자 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- webtoon_id : `bigint(20)`
    - 즐겨찾기된 웹툰 게시물 ID (FK: webtoon**(id)**)
    - 제약조건 : `NOT NULL`
- created_at : `timestamp`
    - 즐겨찾기 등록 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME

### 추가 설명

- 중복 즐겨찾기를 방지하기 위해 `user_id + webtoon_id` 조합에 유니크 인덱스를 설정할 수 있습니다.

## 11. author_favorite

---

### 테이블 기능

- 사용자가 즐겨찾기한 작가 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 즐겨찾기 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 즐겨찾기한 회원의 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- ai_author_id : `bigint(20)`
    - 즐겨찾기된 작가의 ID (FK: author**(id)**)
    - 제약조건 : `NOT NULL`
- created_at : `timestamp`
    - 즐겨찾기 등록 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME

### 추가 설명

- 동일 사용자가 동일 작가를 중복으로 즐겨찾기하지 않도록 `user_id + ai_author_id` 조합에 유니크 제약을 둘 수 있습니다.

## 12. keyword_favorite

---

### 테이블 기능

- 사용자가 즐겨찾기한 키워드 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 즐겨찾기 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 즐겨찾기한 사용자 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- keyword_id : `bigint(20)`
    - 즐겨찾기된 키워드 ID (FK: keyword**(id)**)
    - 제약조건 : `NOT NULL`
- created_at : `timestamp`
    - 즐겨찾기 등록 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME

### 추가 설명

- 동일 사용자가 동일 키워드를 중복 즐겨찾기하지 않도록 `user_id + keyword_id` 조합에 유니크 인덱스를 둘 수 있습니다.

## 13. recent_view

---

### 테이블 기능

- 사용자가 최근에 본 웹툰 목록을 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 최근 본 기록의 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- user_id : `bigint(20)`
    - 웹툰을 조회한 회원의 ID (FK: user**(id)**)
    - 제약조건 : `NOT NULL`
- webtoon_id : `bigint(20)`
    - 조회한 웹툰 ID (FK: webtoon**(id)**)
    - 제약조건 : `NOT NULL`
- created_at : `timestamp`
    - 웹툰을 본 일시
    - 제약조건 : `NOT NULL`
    - 기본값 : CURRENT_TIME

### 추가 설명

- 최근 본 작품은 최대 7일까지 저장하며 이후 데이터는 일일 단위로 삭제합니다.

## 14. webtoon_detail

---

### 테이블 기능

- 웹툰 상세 내용을 구성하는 이미지와 텍스트 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 이미지 단위의 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- webtoon_id : `bigint(20)`
    - 해당 이미지가 속한 웹툰 ID (FK: webtoon(id))
    - 제약조건 : `NOT NULL`
- url : `varchar(1000)`
    - 이미지 파일 경로 (URL)
    - 제약조건 : `NOT NULL`
- content : `varchar(255)`
    - 이미지에 해당하는 텍스트 설명
    - 제약조건 : `NOT NULL`
    - 예시: "존이는 AI와 협의 필요. 0은 제목, 1~4는 내용 요약"
- image_seq : `tinyint`
    - 이미지 순서를 나타내는 인덱스
    - 제약조건 : `NOT NULL`
    - 의미: 0은 썸네일, 1~4는 본문 내용

### 추가 설명

- 하나의 웹툰은 여러 개의 이미지와 텍스트로 구성되며, `image_seq`를 기준으로 순서를 표현합니다.
- 썸네일과 본문 내용을 구분하기 위해 `image_seq` 값에 의미를 부여하고 있습니다 (0=썸네일, 1~4=본문).

## 15. news_source

---

### 테이블 기능

- 웹툰과 연결된 뉴스 기사 출처 정보를 저장하는 테이블입니다.

### 테이블 컬럼 설명

- id : `bigint(20)`
    - 뉴스 출처 고유 ID
    - 제약조건 : `NOT NULL PRIMARY KEY AUTO_INCREMENT`
- webtoon_id : `bigint(20)`
    - 해당 뉴스가 연결된 웹툰 ID (FK: webtoon(id))
    - 제약조건 : `NOT NULL`
- url : `varchar(1000)`
    - 뉴스 기사 원문 URL
    - 제약조건 : `NOT NULL`

### 추가 설명

- 웹툰 제작 또는 추천에 참고된 외부 뉴스 자료를 추적하기 위해 사용됩니다.
- 하나의 웹툰에는 다수의 뉴스 출처가 연결될 수 있으며, 사용자는 출처를 통해 콘텐츠 신뢰성을 확인할 수 있습니다.

# **Index 설계**

### 1. 유저 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE UNIQUE INDEX idx_user_email ON 유저(email); | B‑Tree | 로그인, 이메일 중복 체크 |

### 2.작가즐겨찾기 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE UNIQUE INDEX idx_fav_author_user_author ON 작가즐겨찾기(유저_id, 작가_id); | B‑Tree  | 유저→작가 즐겨찾기 조회 |

### 3.키워드즐겨찾기 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE UNIQUE INDEX idx_fav_keyword_user_keyword ON 키워드즐겨찾기(유저_id, 키워드_id); | B‑Tree | 유저→키워드 즐겨찾기 조회 및 중복 방지. |
| CREATE INDEX idx_fav_keyword_keyword ON 키워드즐겨찾기(키워드_id); | B‑Tree | 키워드 단위로 즐겨찾기한 유저 조회 최적화. |

### 4.웹툰 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE INDEX idx_webtoon_artist_date ON 웹툰(작가_id, 업로드일자 DESC); | B‑Tree | 특정 작가의 최신 웹툰 Top 조회 시, WHERE+ORDER BY 동시에 최적화 |
| CREATE INDEX idx_webtoon_views_desc ON 웹툰(조회수 DESC); | B‑Tree | 인기순 조회할때  최적화 ORDER BY 조회수 DESC LIMIT 쓸 때 정렬 없이 인덱스 스캔만으로 처리 |
| CREATE INDEX idx_webtoon_created_brin ON 웹툰(업로드일자) USING BRIN; | BRIN | 업로드일자 전체 블럭으로 범위 스캔 |

### 5.웹툰상세내용 테이블(미정)

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE INDEX idx_webtoon_detail_fts ON 웹툰상세내용 USING GIN(to_tsvector('simple', content)); | GIN (Full‑Text) | 내용 검색 |

### 6.최근본작품 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE UNIQUE INDEX idx_recent_webtoon_user_webtoon ON 최근본작품(유저_id, 웹툰_id); | B‑Tree | 조회 최적화 |
| CREATE INDEX idx_recent_webtoon_time ON 최근본작품(유저_id, 본시각 DESC); | B‑Tree | 유저별 최근 본 웹툰 순서 조회 최적화 |

### 7.댓글 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE INDEX idx_comment_writer ON 댓글(작성자_id); | B‑Tree | 유저가 작성한 댓글 전체 조회 최적화 |
| CREATE INDEX idx_comment_parent ON 댓글(parent_id); | B‑Tree | 대댓글 조회 최적화 (WHERE parent_id = ?) |

### 8.댓글좋아요 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE INDEX idx_comment_like_comment ON 댓글좋아요(댓글_id); | B‑Tree | 댓글별 좋아요 수 집계 시 그룹핑 최적화 |
| CREATE UNIQUE INDEX idx_comment_like_user_comment ON 댓글좋아요(유저_id, 댓글_id); | B‑Tree | 좋아요 중복 방지, 특정 유저가 좋아요 눌렀는지 체크 |

### 9.웹툰좋아요 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE UNIQUE INDEX idx_webtoon_like_user_webtoon ON 웹툰좋아요(유저_id, 웹툰_id); | B‑Tree | 좋아요 중복 방지, 특정 유저의 좋아요 여부 조회 |
| CREATE INDEX idx_webtoon_like_webtoon ON 웹툰좋아요(웹툰_id); | B‑Tree | 웹툰별 좋아요 수 집계 최적화 |

### 10.알람 테이블

| **인덱스 정의** | **종류** | **설명** |
| --- | --- | --- |
| CREATE INDEX idx_alarm_user_type_created ON 알람(유저_id, 알람타입, 생성일시 DESC); | B‑Tree | 유저별·타입별 최신 알람 조회 최적화 (WHERE 유저_id=? AND 알람타입=? ORDER BY 생성일시 DESC) |
| **Partial Index** 
CREATE INDEX idx_alarm_unread ON 알람(유저_id) WHERE is_read = false; | Partial B‑Tree | 읽지 않은(unread) 알람만 자주 조회할 때 스캔 범위 축소 |
| CREATE INDEX idx_alarm_created_brin ON 알람(생성일시) USING BRIN; | BRIN | 전체 알람 중 기간 블럭 단위 범위 스캔(예: 한 달 전 알람 전체 삭제) 최적화 |