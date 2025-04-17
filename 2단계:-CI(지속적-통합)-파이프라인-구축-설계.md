# 2단계: CI(지속적 통합) 파이프라인 구축 설계

## ✅ 개요

현재 서비스는 인터넷 뉴스 기사를 수집하고, 유사 주제를 자동으로 묶어 요약한 뒤 4컷 만화 형태로 시각화하여 제공하는 콘텐츠 플랫폼입니다.  
뉴스 수집, AI 요약, 프론트 제공까지 다양한 구성 요소가 긴밀히 연결되어 있어, 코드의 사소한 변경도 전체 흐름에 영향을 줄 수 있습니다.  
이에 따라, 배포 자동화(CD) 이전 단계에서 먼저 **코드 통합 과정의 안정성과 품질을 확보하기 위한 CI(지속적 통합) 시스템을 도입**하게 되었습니다.

---

## ✅ CI 도구 선택 및 도입 배경

### 🔹 선택 도구: GitHub Actions

- GitHub 저장소와의 완벽한 통합
- 설정이 간단하며 유지보수 부담이 적음
- 리눅스 환경에서 빠른 실행, 커뮤니티 지원 풍부
- 브랜치 전략에 따라 워크플로우 분기 가능

---

### 🔹 왜 우리 서비스에 꼭 필요한가?

| 서비스 특성 | CI 필요 이유 |
|-------------|--------------|
| AI 기반 콘텐츠는 한번 생성되면 되돌릴 수 없음 | 백엔드와 AI 서버의 요청/응답 유효성은 커밋 시점에 검증되어야 함 |
| 기사 요약 로직은 외부 포맷에 민감 | LangGraph 워크플로우가 자주 바뀌며, 예상치 못한 오류 방지를 위해 테스트 자동화 필요 |
| 프론트엔드는 S3 정적 배포 | 빌드 실패, 경로 누락 등 오류가 배포되기 전에 테스트해야 함 |
| 서비스 전체가 BE ↔ AI ↔ FE로 유기적 연결 | 하나의 변경이 전체 사용자 경험에 영향을 주므로 통합 테스트가 중요함 |

---

## ✅ 브랜치 전략 및 운영 방침

- **브랜치 구분**
  - `feature/*`: 기능 개발 브랜치
  - `dev`: 테스트 및 통합 브랜치
  - `prod`: 운영 브랜치

- **CI 트리거 정책**

| 브랜치 | 트리거 이벤트 | 수행 작업 |
|--------|----------------|-------------|
| `feature/*` | push, PR 생성 | Lint, 유닛 테스트 |
| `dev` | PR 병합 시 | 전체 빌드 및 테스트 |
| `prod` | PR 병합 시 | 전체 빌드 및 테스트 |

> 배포는 자동화되지 않았으며, 빌드 결과는 운영자가 수동으로 EC2 또는 S3에 업로드합니다.

---

## ✅ 인프라 구조 및 환경 구분

- **단일 VPC 구성**
  - 배포 환경(dev/prod)은 EC2 포트, S3 경로, 도메인(Route53)으로 논리적 분리
  - 운영 부하 및 비용을 고려해 VPC 이중화는 도입하지 않음

- **환경 구분 방식 예시**
  - EC2 포트: `8080 (prod)`, `8081 (dev)`
  - S3 경로: `s3://bucket-name/prod/`, `s3://bucket-name/dev/`
  - 도메인: `news4cut.com`, `dev.news4cut.com`

---

## ✅ 레포지토리별 파이프라인 구성

---

### 🔸 BE (Spring)

| 단계 | 설명 |
|------|------|
| 정적 분석 | Checkstyle / SpotBugs |
| 테스트 | JUnit, Mockito |
| 빌드 | Gradle 사용 |
| 배포 | 운영자가 EC2에 수동 업로드 (SCP, SSH 등) |

<details>
<summary>BE GitHub Actions 설정 (be/.github/workflows/ci.yml)</summary>

```yaml
on:
  push:
    branches: ["feature/**", "dev", "prod"]
  pull_request:
    branches: ["dev", "prod"]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-java@v3
      with:
        java-version: '17'
    - run: ./gradlew check
    - run: ./gradlew build
    - run: ./gradlew test

```

</details>

---

### 🔸 FE(React)

단계 | 설명
-- | --
정적 분석 | ESLint
테스트 | Jest
빌드 | npm run build
배포 | S3에 정적 파일 업로드 (환경별 버킷 분리)

<details> 
<summary>GitHub Actions 설정 (fe/.github/workflows/ci.yml)</summary>

```yaml
on:
  push:
    branches: ["feature/**", "dev", "prod"]
  pull_request:
    branches: ["dev", "prod"]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: 18
    - run: npm ci
    - run: npm run lint
    - run: npm run test
    - run: npm run build
    - run: |
        if [[ "${{ github.ref }}" == "refs/heads/prod" ]]; then
          aws s3 sync ./build s3://prod-frontend-bucket --delete
        else
          aws s3 sync ./build s3://dev-frontend-bucket --delete
        fi
```
</details>

---

### 🔸 AI(FastAPI, LangGraph)

단계 | 설명
-- | --
정적 분석 | black, pylint
테스트 | pytest
배포 | | 단계 | 설명 |
|------|------|
| 정적 분석 | black, pylint |
| 테스트 | pytest |
| 배포 | 운영자가 EC2에 수동 배포 (현재는 Colab API를 호출하는 중계 서버 역할) |


<details>
<summary>GitHub Actions 설정 (ai/.github/workflows/ci.yml)</summary>

```yaml
on:
  push:
    branches: ["feature/**", "dev", "prod"]
  pull_request:
    branches: ["dev", "prod"]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-python@v4
      with:
        python-version: '3.10'
    - run: pip install -r requirements.txt
    - run: black --check .
    - run: pylint src/
    - run: pytest tests/
```

</details>

---

### ✅ 파이프라인 흐름 요약 (텍스트 순서도)

```css
[개발자]
   ↓ Commit or PR 생성
[GitHub Actions]
   ├─ 정적 분석 (ESLint, Checkstyle, black 등)
   ├─ 유닛 테스트 (JUnit, Jest, Pytest)
   ├─ 빌드 (Gradle, npm build)
   ├─ dev/prod 환경에 자동 배포
   └─ 결과 GitHub에 표시 (status badge 등)
```

### ✅ 향후 개선 사항

* SonarQube 도입을 통한 코드 품질 지표 시각화

* 테스트 커버리지 기준 상향

* AI 서버 ECS 또는 Lambda로 전환 시 배포 단계 자동화 추가