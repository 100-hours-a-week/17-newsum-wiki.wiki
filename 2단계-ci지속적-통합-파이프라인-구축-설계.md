# 2단계 – CI (Continuous Integration) 파이프라인 구축 설계


## 🔧 1. CI 도입 필요성 및 CI도구 선정 이유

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

## 🔧 2. CI 파이프라인 설계

**CI 트리거 조건:**
- `main` 브랜치에 푸시되었을 때 자동 실행
- PR 생성 시에도 자동 실행 가능하도록 설정 예정

**단계별 구성:**

| 단계 | 설명 |
|------|------|
| **Checkout** | GitHub 저장소에서 소스코드 클론 |
| **Build (Spring)** | `./gradlew build` 수행 (React는 사전 빌드 or 별도 단계로 분리 가능) |
| **Test (선택적)** | 향후 단위 테스트, 통합 테스트 도입 예정 |
| **Archive** | 빌드된 `.jar` 또는 `zip` 파일 생성 |

---

## 📄 3. 파이프라인 구성 명세 (예시 `.github/workflows/ci.yml`)

```yaml
name: CI Pipeline

on:
  pull_request:
    branches:
      - main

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

      # 스프링 빌드 후 .jar 파일 생성
      - name: Build Spring App
        run: ./gradlew build

      # .jar 파일 아카이브
      - name: Archive JAR
        run: zip -r backend-artifact.zip build/libs/

```
📐 CI 파이프라인 다이어그램 (개념 흐름)
```
[ GitHub Push ]
      ↓
[ GitHub Actions ]
      ↓
[ Gradle Build (.jar 생성) ]
      ↓
[ zip 압축 ]
```
---

📊 추가 자료 (선택)
- CI 도입 전: 빌드 실패 1~2회/주 발생, 수작업 누락 3건 이상

- CI 도입 후: PR 시 빌드 자동 실행 → 코드 오류 조기 발견 가능

- 향후 Lint, Test, Code Coverage 툴(PMD, JUnit 등) 연동 예정

> ✨ 다음 단계(3단계)에서는 CI 결과물(ZIP)을 기반으로 EC2에 자동 배포(CD) 하는 파이프라인을 구성할 예정입니다.
---
<br/>

## 📌 배포 전략 요약

GitHub에 push된 소스를 자동으로 빌드하고, 아티팩트를 생성하는 **CI 파이프라인**을 구성합니다.

- CodeDeploy 또는 EC2에 수동 배포 전 단계까지 자동화
- 아직 완전 자동 배포는 아니지만, 빌드 과정의 자동화로 일관성과 반복성 확보

---

## 🎯 도입 목적 (Why)

- 수작업 빌드 과정에서의 실수 방지
- 팀원 간 협업 시 코드 통합의 자동 검증 및 테스트 가능
- 배포 자동화(CD) 이전에 코드 품질과 빌드 신뢰성 확보

---

## 🛠️ 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **GitHub Actions** | CI 워크플로우 실행 트리거 (push, PR 등) |
| **`.github/workflows/ci.yml`** | 빌드/테스트/압축 자동화 설정 파일 |
| **빌드 결과물 (ZIP)** | S3 업로드 또는 수동 배포를 위한 아티팩트 |
| **IAM 사용자 + 정책** | GitHub에서 S3 업로드 가능한 권한 설정 |
| **S3 (선택)** | 배포 파일을 저장하는 저장소 (CodeDeploy 연동 가능) |

---

## 🔧 GitHub Actions 워크플로우 예시 (`ci.yml`)

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Set up JDK
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'

    - name: Build Spring Boot App
      run: ./gradlew build

    - name: Archive JAR
      run: zip -r build-artifact.zip build/libs/

    - name: Upload to S3 (optional)
      uses: jakejarvis/s3-sync-action@master
      with:
        args: --acl public-read --follow-symlinks
      env:
        AWS_S3_BUCKET: ${{ secrets.AWS_S3_BUCKET }}
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        AWS_REGION: ap-northeast-2
        SOURCE_DIR: "./"
        DEST_DIR: "build/"
```

## 🔒 IAM 권한 정책 예시 (S3 업로드용)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:PutObjectAcl"],
      "Resource": "arn:aws:s3:::my-deploy-artifacts-bucket/*"
    }
  ]
}
```

## 📐 아키텍처 다이어그램 (CI 단계)

> GitHub Actions를 통한 빌드 및 S3 업로드의 흐름
```
[ GitHub Push ]
      ↓
[ GitHub Actions (CI) ]
      ↓
[ ZIP 파일 생성 ]
      ↓
[ S3 버킷 업로드 ] ← (선택 사항)
```
<!-- 실제 이미지 경로로 아래를 수정해 주세요 -->
![CI 아키텍처 다이어그램](../path/to/ci-diagram.png)

---

## ⚠️ 한계 및 리스크

- 아직 배포는 자동화되지 않음 (CD는 3단계에서 처리 예정)
- EC2에 직접 복사하거나 수동 배포 필요
- 테스트 자동화 미도입 시 CI의 효과가 반감될 수 있음

---

## 📄 제출 항목 예시

- `.github/workflows/ci.yml` 워크플로우 코드
- IAM 사용자 이름 및 권한 문서
- S3 버킷 정책 예시
- 빌드된 결과물 구조
- CI 아키텍처 다이어그램

