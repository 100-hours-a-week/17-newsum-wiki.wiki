# Newsum Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/17-team-newsum-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
 기간           | 주요 작업 내용                                                  |
|----------------|-----------------------------------------------------------------|
| 03/31 ~ 04/11  | 서비스 기획 및 화면설계서, 기능 설계서 작성 |
| 04/14 ~ 04/25  | ERD설계, API설계, 기술스택 정리 등 서버 개발 설계 |
| 04/28 ~ 05/09  | 1차 개발(소셜 로그인 기반 회원기능, 뉴스 CRUD) |
| 05/12 ~ 05/23  | 1차 배포 및 2차 개발(댓글 및 좋아요 기능) 및 QA 준비 |
| 05/26 ~ 06/13  | 1차 QA 및 2차 개발(댓글, 좋아요/싫어요 기능) |
| 06/16 ~ 06/20  | 2차 개발(키워드 카테고리 구독, 이미지 스타일 선택) |
| 06/23 ~ 07/04  | 2차 배포 및 3차 개발(북마크/즐겨찾기 기능)|
| 07/07 ~ 07/18  | 3차 배포 및 부하테스트 대비|
| 07/21 ~ 08/01  | 4차 개발 및 부하테스트 결과 바탕 성능 고도화|

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정


설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 모든 파일은 UTF-8 인코딩을 사용합니다.
end_of_line | lf | Unix 스타일의 줄바꿈(LF)을 사용합니다.
indent_style | space | 들여쓰기는 space 4칸을 기본으로 합니다.
insert_final_newline | true | 파일 마지막에 빈 줄을 삽입합니다.
trim_trailing_whitespace | true | 라인 끝의 불필요한 공백은 제거합니다.
max_line_length | 120 | 한 줄의 최대 길이는 120자로 제한합니다.


### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | PascalCase (예: UserService)
메서드/변수명 | camelCase (예: getUserInfo, userList)
상수명 | UPPER_SNAKE_CASE (예: MAX_RETRY_COUNT)
패키지명 | 모두 소문자, 점(.)으로 구분 (예: com.newsum.api)
탭 사용 | 금지 (space만 사용)
줄 바꿈 | 연산자 앞에서 줄 바꿈, 가독성 고려
최대 라인 길이 | 120자 (자동 줄 바꿈 설정 권장)
제어문 블록 {} | 항상 사용 (if, for, while 등)
연산자 배치 | 줄 바꿈 시 연산자는 앞에 배치 
import 순서 | java > javax > 외부 라이브러리 > 내부 패키지, 그룹 간 줄바꿈 필수
주석 스타일 | //는 한 줄 주석, /* */는 여러 줄 주석 사용

### 3. 커밋 메시지 컨벤션

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.


타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정 (README, Wiki 등)
style | 코드 스타일, 포맷팅 수정 (논리 변경 없음)
refactor | 코드 리팩토링 (기능 변화 없음)
test | 테스트 코드 추가/수정
build | 빌드 시스템, 의존성 변경
chore | 기타 변경사항 (CI 설정, 패키지 설정 등)
deploy | 배포 관련 작업
content | 컨텐츠 추가 혹은 수정 (예: Dummy data, Static JSON 등)






#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
[Newsum ERD 설계](https://www.erdcloud.com/d/z6M5Ef5wSsmAGZ27c)

<br />

## API
[Newsum API 명세서](https://docs.google.com/spreadsheets/d/1pUS4L62NzadZOINL4leEMvwO2SNNCyqJDhOyZ3k8EGE/edit?gid=1878554884#gid=1878554884)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

도구 | 역할 | 목적
-- | -- | --
JaCoCo | 테스트 커버리지 측정 | 테스트 범위 시각화 및 커버리지 관리
SonarQube | 정적 분석 + 품질 측정 | 코드 스멜, 보안 이슈 탐지 및 리팩토링 가이드
.editorconfig | 에디터 공통 스타일 정의 | 팀원 간 통일된 코딩 환경 유지
Checkstyle | 코드 스타일 검사 | 사전 정의된 Java 스타일 규칙 강제
Java Test Fixtures | 테스트 유틸 재사용 | 공통 테스트 코드 모듈화 및 중복 제거

