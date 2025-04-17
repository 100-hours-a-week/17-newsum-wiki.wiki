# 2단계: CI(지속적 통합) 파이프라인 구축 설계

## ✅ CI 도구 선택 및 필요성

### 선택 도구: GitHub Actions

### 📌 도입 배경 및 서비스 특화 필요성

본 서비스는 **뉴스 기사 수집 → AI 요약 → 4컷 만화 생성 → 사용자 제공**이라는 복합적인 자동화 파이프라인 기반의 플랫폼입니다. 다음과 같은 특성상 CI 도입이 반드시 필요합니다:

1. **AI 기반 콘텐츠 생성의 비가역성**
   - 한 번 잘못된 요청으로 생성된 만화는 사용자에게 바로 노출됩니다.
   - 백엔드와 AI 서버의 유효성 체크 로직은 커밋될 때마다 자동 테스트로 검증되어야 합니다.

2. **LangGraph 중심 기사 요약 로직의 지속적 업데이트**
   - 외부 뉴스 포맷 변경에 자주 대응해야 하므로 테스트 자동화가 필수입니다.

3. **정적 파일 기반의 프론트엔드**
   - React는 S3를 통해 정적 배포되기 때문에, 빌드 오류가 발생해도 사용자에게 그대로 반영됩니다.
   - CI를 통해 빌드 전후의 품질 확인이 필요합니다.

4. **뉴스 수집 → AI 처리 → 클라이언트 연동의 체인 구조**
   - 세 컴포넌트(BE/AI/FE)가 유기적으로 연동되며, 하나라도 오류가 나면 전체 흐름이 끊기므로 통합 테스트가 필수입니다.

### 🎯 기대 효과

| 항목 | 도입 전 | 도입 후 |
|------|---------|----------|
| 요약 실패 탐지 | 운영 후 확인됨 | 커밋 시점 탐지 |
| 프론트 오류 | 사용자 접속 후 확인 | 빌드 시점 탐지 |
| 서비스 체인 오류 | 수작업 테스트로 확인 | 자동 테스트로 빠르게 확인 |
| 배포 일관성 | 환경별 수동 구분 | dev/prod 자동 분리 배포 |

---

## ✅ 공통 브랜치 전략 및 트리거 정책

| 브랜치 | 트리거 이벤트 | 주요 동작 |
|--------|----------------|-----------|
| `feature/*` | push, PR 생성 | 정적 분석, 유닛 테스트 |
| `dev` | PR 병합 시 | 전체 테스트 + dev 환경 배포 |
| `prod` | PR 병합 시 | 전체 테스트 + prod 환경 배포 |

---

## ✅ 레포지토리별 파이프라인 구성

---

### 🔸 BE(Spring)

| 단계 | 설명 |
|------|------|
| 정적 분석 | Checkstyle / SpotBugs |
| 테스트 | JUnit / Mockito |
| 빌드 | Gradle (`./gradlew build`) |
| 배포 | EC2에 SCP 또는 CodeDeploy로 자동 배포 |

<details>
<summary>GitHub Actions 설정 (be/.github/workflows/ci.yml)</summary>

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
배포 | 현재 없음 (Colab 기반 운영)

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