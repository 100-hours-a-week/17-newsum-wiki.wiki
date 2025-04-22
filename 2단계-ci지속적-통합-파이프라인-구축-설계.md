# 2단계 – CI (Continuous Integration) 파이프라인 구축 설계


## 1. CI 도입 필요성 및 CI도구 선정 이유

### CI 도입 필요성
- 현재 수작업 빌드 과정에서 인적 오류로 인해 버전 불일치, 의존성 누락 등 실수 발생 빈도 증가
- 잦은 기능 개발로 인해 코드 병합 후 테스트 누락 문제 발생 가능성 증가
- 프론트/백/AI 등 각 파트의 코드가 동시 변경될 때 통합 테스트 자동화 필요
- 초기에는 수작업이 가능했지만, 이제는 배포 이전에 신뢰할 수 있는 빌드/테스트 자동화 과정이 필요
- 초기에는 수작업으로도 할만했지만, 서비스가 고도화 되며 점점 배포해야할 대상이 많아져 배포 소요시간이 5분 이상 늘어남


### **선택 도구:** GitHub Actions

**선택 이유:**
- 팀이 GitHub 기반으로 협업 중이며, 추가 설정 없이 바로 사용 가능하다.
- 팀원 전부 Github Actions를 사용해본 경험이 있어 러닝커브가 낮다.
- 소규모 프로젝트에 사용하기에 무료 플랜에서 충분한 리소스를 제공한다.  
- YAML 파일을 통해 직관적으로 파이프라인을 작성할 수 있어 경험이 많이 없는 입장에서 빠르게 시작할 수 있다.
- GitHub Secrets를 활용한 보안 자격 증명 관리가 용이하다.
- 별도 서버를 관리할 필요가 없어 가볍게 시작 가능하고 서버 비용 절감이 가능하다.

**CI 도구 종류와 우리 프로젝트에 적합하지 않은 이유:**
도구 | 장점 | 단점 | 우리 프로젝트에 부적합한 이유
-- | -- | -- | --
Jenkins | 다양한 플러그인을 통한 커스터마이징이 가능하다. | 초기 설정이 복잡하고, 별도의 서버가 필요하다. | 초기 설정이 복잡하고 별도의 서버 비용이 많이 부과되어 부적합
GitLab CI | GitLab 리포지토리와 자연스럽게 통합할 수 있다. | GitLab에 의존적이다. | Github를 코드 저장소로 사용하기 때문에 부적합
CircleCI | 고성능 빌드 최적화, 복잡한 파이프라인 관리, 강력한 보안 및 역할 관리를 할 수 있다. | 서버를 관리하거나 외부 도구 설정이 필요하고, 초기 설정이 복잡하다. | 소규모 프로젝트로 고성능 빌드와 복잡한 파이프라인 관리를 위해 복잡한 초기설정을 감수할 필요가 없다.
Travis CI | GitHub과의 원활한 통합, 설정이 간편하다. | 추가적인 설정 및 외부 도구 연결이 필요하다. 확장 시 유료 전환으로 인해 확장이 제한 될 수 있다. | Github 레포지토리와 연결 시 추가적인 설정이 필요하고, 러닝커브가 있다.
TeamCity | 직관적이고 다양한 관리 기능을 제공한다. | 초기 설정이 복잡하다. | 설정 복잡성으로 빠른 배포와 테스트가 필요한 우리 프로젝트에 부적합하다.
Bamboo | JIRA와 완벽한 통합, 고급 기능 및 배포 자동화 제공 | 비용이 높고 설정이 복잡, 서버 관리가 필요 | 설정 복잡성과 비용이 소규모 프로젝트에 과도할 수 있다.
Apidog | API 설계 및 문서화에 최적화, 협업 기능 제공 | CI/CD 기능 부족, 고급 API 테스트 기능이 부족 | CI/CD 및 고급 테스트 기능 부족으로 자동화된 배포나 빌드가 필요한 프로젝트에 부적합하다.
Azure DevOps | 강력한 보안, 배포 자동화, 전체 개발 파이프라인 관리 기능 제공 | 설정이 복잡하고, 비용이 발생할 수 있음, Microsoft 환경에 최적화되어 있어 다른 환경에서는 과할 수 있음 | 설정 복잡성과 비용이 소규모 프로젝트에는 과도할 수 있으며, Microsoft 환경에 의존적이다.

---

## 2. CI 파이프라인 설계
### 2-1. 브랜치별 CI 설계
**CI 트리거 조건:**
- dev 또는 main 브랜치에 PR 요청 되었을 때 자동 실행

브랜치 | 목적 | CI 트리거 | 검사 항목
-- | -- | -- | --
feature/* | 기능 개발 | 없음 | X
dev | 통합 테스트 | PR to dev | Lint, Unit Test
main | 운영 배포 전 검증 | PR to main | 환경 설정 검사, 보안 검사, 테스트 커버리지, 통합 테스트, 빌드, 스모크 테스트

**dev 브랜치 (통합용 PR)**

- **정적 분석 단계**: 코드 스타일 검사
    - FE: ESLint
    - BE: Checkstyle
    - AI: black, pylint
- **단위 테스트 단계**: 유닛 테스트
    - FE: Jest (React Testing Library 포함 가능)
    - BE: JUnit5
    - AI: pytest
- **빌드 단계**: dev VPC 없음, 생략
- **산출물 저장**: 미사용

**main 브랜치 (운영 배포 전 최종 검증)**

- **1. 환경 설정 누락 검사**
    - `.env.prod`, `application-prod.yml`, `secrets` 파일 존재 여부
    - 각 서비스별 명령어 또는 쉘 스크립트로 검사
- **2. 보안 취약점 검사**
    - FE: `npm audit --audit-level=high`
    - BE: OWASP Dependency-Check, `./gradlew dependencyCheckAnalyze`
    - AI: `pip-audit` 또는 `safety check`
- **3. 테스트 커버리지 검사**
    - FE: `jest --coverage` → 80% 이상
    - BE: `jacoco` 설정으로 80% 이상
    - AI: `pytest --cov` 기준 80% 이상
- **4. 통합 테스트**
    - FE ↔ BE API 연동 테스트 (mock 또는 test server)
    - BE ↔ DB, AI 연동 테스트 (FastAPI ↔ PostgreSQL ↔ 모델 연동)
- **5. 최종 빌드 단계**
    - FE: `npm run build` → `./build` 디렉토리 생성
    - BE: `./gradlew build` → `build/libs/*.jar` 생성
    - AI: 모델 서버용 스크립트 또는 Docker 빌드
- **6. 스모크 테스트**
    - 빌드된 서버 또는 정적 파일을 로컬로 띄운 뒤 `curl` 등으로 응답 확인
- **7. 산출물 보관 (선택)**
    - GitHub Actions의 `actions/upload-artifact` 사용 가능


### 2-2. 단계별 구성 요약:

**dev 브랜치**
| 단계 | 설명 |
|------|------|
| **Checkout** | GitHub 저장소에서 소스코드 클론 |
| **Test** | 정적 분석 단계, 단위 테스트 도입 |
| **Build** | 애플리케이션의 빌드를 수행 |
| **Archive** | 빌드된 `.jar` 또는 `zip` 파일 생성 |

**main 브랜치**
| 단계 | 설명 |
|------|------|
| **Checkout** | GitHub 저장소에서 소스코드 클론 |
| **Test** | 환경 설정 누락 검사, 보안 취약점 검사, 테스트 커버리지 검사, 통합 테스트, 스모크 테스트 도입 |
| **Build** | 애플리케이션의 빌드를 수행 |
| **Archive** | 빌드된 `.jar` 또는 `zip` 파일 생성 |
---

## 3. 파이프라인 구성 명세 
### 레포별 브랜치 검사 방식 상세 비교

**dev 브랜치**
항목 | FE (React) | BE (Spring Boot) | AI (FastAPI/모델)
-- | -- | -- | --
정적 분석 | ESLint(eslint) | Checkstyle(checkstyleMain) | pylint(pylint .)
유닛 테스트 | Jest(jest) | JUnit(./gradlew test) | pytest(pytest)


**main 브랜치**
항목 | FE (React) | BE (Spring Boot) | AI (FastAPI/모델)
-- | -- | -- | --
환경 설정 검사 | .env.prod 존재 여부 | application-prod.yml, secrets | .env.prod, 모델 경로 등
보안 검사 | npm audit | dependencyCheck, OWASP | pip-audit, safety
커버리지 검사 | jest --coverage | jacoco 리포트 | pytest --cov
통합 테스트 | FE ↔ BE API 통신 확인 (mock) | DB / AI API와 연동 | AI API 호출 결과, DB 저장 여부
최종 빌드 | npm run build → build/ 폴더 생성 | ./gradlew build → jar 파일 생성 | FastAPI 실행 스크립트 or Docker 이미지 생성
스모크 테스트 | npx serve 후 curl로 상태 확인 | java -jar 실행 후 /actuator/health 등 확인 | python main.py 후 /health, /predict 호출 등


### 3-1. 프론트엔드 
**dev 브랜치(.github/workflows/dev-ci.yml)**
```yaml
name: React CI Pipeline
# dev 브랜치로 Pull Request 생성 시 CI 파이프라인 실행
on:
  pull_request:
    branches:
      - dev

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 소스코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      # 노드 환경 설정(버전은 추후 변경 될 수 있음)
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '16'  # Set the node version used for your React app

      # 환경변수 설정(내역은 변경 될 수 있음)
      - name: Set environment variables
        run: |
          echo "REACT_APP_API_URL=${{ secrets.REACT_APP_API_URL }}" >> $GITHUB_ENV
          echo "REACT_APP_ENVIRONMENT=${{ secrets.REACT_APP_ENVIRONMENT }}" >> $GITHUB_ENV

      # 의존성 설치
      - name: Install dependencies
        run: npm ci

      # [정적 분석] 코드 스타일/문법 검사
      # - 도구: ESLint
      # - 목적: 팀 코딩 컨벤션 유지, 오류 예방
      # - 실패 시: 에러 라인과 사유 출력, 머지 차단
      - name: Run ESLint (Style & Syntax Check)
        run: npm run lint

      # [유닛 테스트] 기능 단위 테스트
      # - 도구: Jest
      # - 목적: 컴포넌트 및 함수 단위 로직 검증
      # - 실패 시: 어떤 테스트가 실패했는지 로그 출력
      - name: Run Unit Tests (Jest)
        run: npm run test

      # 리액트 앱 빌드
      - name: Build React app
        run: npm run build

```

**main 브랜치(.github/workflows/main-ci.yml)**
```yaml
name: FE MAIN CI

on:
  pull_request:
    branches: [main]

jobs:
  fe-main-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install Dependencies
        run: npm ci

      # 환경 설정 누락 검사
      - name: Check .env.main existence
        run: |
          if [ ! -f .env.main ]; then
            echo ".env.main is missing"; exit 1
          fi

      # 보안 검사
      - name: Run Security Audit
        run: npm audit --audit-level=high

      # 커버리지 + 유닛 테스트
      - name: Run Tests with Coverage
        run: npm run test -- --coverage

      # 통합 테스트
      - name: Run Integration Tests
        run: npm run test:integration

      # 최종 빌드
      - name: Build App
        run: npm run build

      # 스모크 테스트
      - name: Smoke Test (serve build)
        run: |
          npx serve -s build &
          sleep 3
          curl -f http://localhost:3000 || exit 1

```


* 프론트엔드 CI 빌드 후 결과물(build내부 파일들)
```
my-react-app/
  ├── build/
  │   ├── index.html              # 기본 HTML 파일 (앱의 엔트리 포인트)
  │   ├── static/
  │   │   ├── css/                # 최적화된 CSS 파일들
  │   │   ├── js/                 # 최적화된 JavaScript 번들
  │   │   └── media/              # 이미지 파일 등 (이미지, 폰트 등)
  │   ├── favicon.ico             # 아이콘 파일
  │   ├── asset-manifest.json     # 빌드된 자산 파일 목록
  │   └── manifest.json           # PWA 관련 메타데이터 (선택적)
  ├── node_modules/               # 프로젝트 의존성
  ├── public/                     # 공개 폴더 (빌드 전 소스)
  └── src/                        # React 애플리케이션 소스 코드
  
```

### 3-2. 백엔드
**dev 브랜치(.github/workflows/dev-ci.yml)**
```yaml
name: CI Pipeline
# dev 브랜치로 Pull Request 생성 시 CI 파이프라인 실행
on:
  pull_request:
    branches:
      - dev

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 소스코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      # JDK 셋업
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      # 환경 변수 설정
      - name: Set environment variables
        run: |
          echo "DB_URL=${{ secrets.DB_URL }}" >> $GITHUB_ENV
          echo "DB_USERNAME=${{ secrets.DB_USERNAME }}" >> $GITHUB_ENV
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> $GITHUB_ENV

      # application.yml 파일 생성
      - name: Create application.yml
        run: |
          echo "spring:" > src/main/resources/application.yml
          echo "  datasource:" >> src/main/resources/application.yml
          echo "    url: ${DB_URL}" >> src/main/resources/application.yml
          echo "    username: ${DB_USERNAME}" >> src/main/resources/application.yml
          echo "    password: ${DB_PASSWORD}" >> src/main/resources/application.yml

      # [정적 분석] 코드 스타일 검사
      # - 도구: Checkstyle
      # - 목적: Java Style Guide 위반 여부 확인
      # - 실패 시: 위반 파일 및 줄 번호 출력
      - name: Run Checkstyle (Static Analysis)
        run: ./gradlew checkstyleMain

      # [유닛 테스트] 서비스 로직 테스트
      # - 도구: JUnit
      # - 목적: 핵심 로직, 서비스 계층의 동작 검증
      # - 실패 시: 테스트 이름, 실패 사유 출력
      - name: Run Unit Tests (JUnit)
        run: ./gradlew test

      # 스프링 빌드 후 .jar 파일 생성
      - name: Build Spring App
        run: ./gradlew build

      # .jar 파일 아카이브
      - name: Archive JAR
        run: zip -r backend-artifact.zip build/libs/

```

**main 브랜치(.github/workflows/main-ci.yml)**
```yaml
name: BE MAIN CI

on:
  pull_request:
    branches: [main]

jobs:
  be-main-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          java-version: '17'

      - name: Grant execute permission for Gradle
        run: chmod +x ./gradlew

      # 환경 설정 누락 검사
      - name: Check application-main.yml
        run: |
          if [ ! -f src/main/resources/application-main.yml ]; then
            echo "Missing application-main.yml"; exit 1
          fi

      # 보안 취약점 검사
      - name: Run OWASP Dependency Check
        run: ./gradlew dependencyCheckAnalyze

      # 커버리지 + 유닛 테스트
      - name: Run Unit Tests with Coverage
        run: ./gradlew test jacocoTestReport

      # 통합 테스트
      - name: Run Integration Tests
        run: ./gradlew integrationTest

      # 빌드
      - name: Build JAR
        run: ./gradlew build

      # 스모크 테스트
      - name: Smoke Test (Jar)
        run: |
          java -jar build/libs/*.jar &
          sleep 5
          curl -f http://localhost:8080/actuator/health || exit 1

```

* 백엔드 CI 빌드 후 결과물(build 내부 .jar 파일)
```
my-spring-app/
  ├── build/
  │   ├── libs/
  │   │   └── my-spring-app.jar   # 빌드된 .jar 파일
  │   └── classes/                 # 빌드된 클래스 파일
  ├── src/                         # 소스 코드
  ├── gradle/                      # Gradle 설정
  └── build.gradle                 # 빌드 설정 파일

```


### 3-3. AI 
**dev 브랜치(.github/workflows/dev-ci.yml)**
```yaml

name: FastAPI CI Pipeline

# dev 브랜치로 Pull Request 생성 시 CI 파이프라인 실행
on:
  pull_request:
    branches:
      - dev

jobs:
  build:
    runs-on: ubuntu-latest  # CI 파이프라인이 실행될 환경 (Ubuntu 최신 버전)

    steps:
      # GitHub 리포지토리에서 소스 코드를 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3  # GitHub Actions에서 리포지토리 소스 코드 체크아웃

      # Python 3.11 환경 설정 (FastAPI는 Python 3.11 이상 필요)
      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: '3.11'  # FastAPI 애플리케이션을 빌드하고 실행할 Python 버전 설정

      # 환경 변수 설정
      - name: Set environment variables
        run: |
          # GitHub Secrets에서 가져온 값을 환경 변수로 설정
          echo "DB_URL=${{ secrets.DB_URL }}" >> $GITHUB_ENV  # 데이터베이스 URL 환경 변수 설정
          echo "DB_USERNAME=${{ secrets.DB_USERNAME }}" >> $GITHUB_ENV  # 데이터베이스 사용자 이름 설정
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> $GITHUB_ENV  # 데이터베이스 비밀번호 설정
          echo "API_SECRET_KEY=${{ secrets.API_SECRET_KEY }}" >> $GITHUB_ENV  # API 비밀 키 설정

      # 의존성 설치 (requirements.txt에 정의된 모든 패키지 설치)
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip  # pip 업그레이드
          pip install -r requirements.txt  # requirements.txt 파일에 정의된 의존성 설치

      # [포맷 검사] 코드 포맷 확인
      # - 도구: black
      # - 목적: 자동 포맷 기준 위반 여부 확인
      # - 실패 시: 자동 수정이 필요한 부분 안내
      - name: Check Code Format (black)
        run: black --check .

      # [정적 분석] 코드 품질 및 리팩토링 포인트
      # - 도구: pylint
      # - 목적: 변수명, 사용 안되는 코드, 구조 점검
      # - 실패 시: 점수 기반 경고 (PR 막진 않음)
      - name: Run Static Analysis (pylint)
        run: pylint . || true

      # [유닛 테스트] 기능 API 테스트
      # - 도구: pytest
      # - 목적: FastAPI 로직의 정확성 확인
      # - 실패 시: 실패 테스트, 예외 출력
      - name: Run Unit Tests (pytest)
        run: pytest

      # FastAPI 애플리케이션 실행 (FastAPI 앱을 실행하는 단계)
      - name: Build FastAPI app
        run: |
          uvicorn app.main:app --reload  # FastAPI 애플리케이션을 실행 (개발 모드로 --reload 옵션 사용)

```

**main 브랜치(.github/workflows/main-ci.yml)**
```yaml
name: AI MAIN CI

on:
  pull_request:
    branches: [main]

jobs:
  ai-main-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # 환경 설정 검사
      - name: Check .env.main file
        run: |
          if [ ! -f .env.main ]; then
            echo ".env.main is missing"; exit 1
          fi

      # 보안 취약점 검사
      - name: Run pip-audit
        run: pip-audit

      # 커버리지 + 테스트
      - name: Run Tests with Coverage
        run: pytest --cov=app tests/

      # 통합 테스트
      - name: Run Integration Tests
        run: pytest tests/integration/

      # 최종 빌드 (옵션 – Dockerizing 또는 FastAPI 실행)
      - name: Run FastAPI for smoke test
        run: |
          uvicorn app.main:app --host 0.0.0.0 --port 8000 &
          sleep 5
          curl -f http://localhost:8000/health || exit 1

```

* AI CI 빌드 후 결과물(app폴더 내부 파일들)
```
my-fastapi-app/
  ├── app/
  │   ├── __init__.py             # FastAPI 애플리케이션 초기화 파일
  │   ├── main.py                 # 애플리케이션의 진입점
  │   ├── api/                    # API 관련 모듈들
  │   ├── models/                 # 데이터 모델
  │   └── services/               # 서비스 관련 로직
  ├── requirements.txt            # 애플리케이션의 의존성 목록
  ├── fastapi-app.tar.gz          # 애플리케이션 압축 파일 (배포용)
  ├── Dockerfile                  # Docker 빌드를 위한 파일 (선택적)
  └── README.md                   # 애플리케이션 설명
```

---

## 4. CI 파이프라인 다이어그램

![mvp-CI 아키텍처 최종 drawio](https://github.com/user-attachments/assets/8f1ef8d3-af95-4490-b0b0-76e64e42afd3)


![mvp-CI 파이프라인 다이어그램 drawio (2)](https://github.com/user-attachments/assets/e7656e30-ecab-4c5c-9e30-595a00c1a605)


---

## 5. 추가 자료 (선택)
- CI 도입 전: 빌드 실패 1~2회/주 발생, 수작업 누락 3건 이상

- CI 도입 후: PR 시 빌드 자동 실행 → 코드 오류 조기 발견 가능


> 다음 단계(3단계)에서는 CI 결과물(ZIP)을 기반으로 EC2에 자동 배포(CD) 하는 파이프라인을 구성할 예정입니다.
---

## 6. 배포 전략 요약

GitHub main브랜치에 P&R 요청 된 소스를 자동으로 빌드하고, 아티팩트를 생성하는 프로세스를 자동화하였습니다.

자동화된 빌드 시스템을 통해 코드 변경사항을 실시간으로 검증하고, 아티팩트가 안정적으로 생성되는 환경을 구축하였으며, 빌드 과정에서의 일관성과 반복 가능성을 확보하였습니다. 

향후 배포 자동화로의 확장을 계획하고 있습니다.

---

## 7. 한계 및 리스크

- 아직 배포는 자동화되지 않음 (CD는 3단계에서 처리 예정)
- EC2에 직접 복사하거나 수동 배포 필요

---

