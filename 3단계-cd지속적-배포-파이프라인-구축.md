# 3단계: CD(지속적 배포) 파이프라인 설계서

## 1. CD 적용 범위 및 방식 결정

### 1-1. 적용 범위

- **Dev VPC (Continuous Deployment)**  
  - `feature` → `dev` 브랜치 PR 승인 및 merge 시  
  - GitHub Actions로 Dev VPC 내 EC2 한 대에 자동 배포
  - 개발자 테스트 전용 환경

- **Prod VPC (Continuous Delivery + Blue-Green 배포)**  
  - `dev` → `main` 브랜치 PR 승인 및 merge 시  
  - Prod VPC 내 Green 인스턴스에 배포 후 `/health` 체크 통과 시  
  - ALB 타겟 그룹을 Blue로 전환하여 실서비스 운영
  - 기존 인스턴스는 Green으로 전환하여 백업 보존 및 업데이트 준비

<br/>

### 1-2. 적용 범위 결정 이유

처음에는 안정성을 위해 스테이징 환경을 두어 테스트 및 배포 후 QA를 진행 하고, 

스테이징 환경은 테라폼 코드를 통해 자동화하여 빠르게 테스트 환경을 구축하고 업데이트 할 계획이었으나,
 
배포 전략을 고민하며 Blue-Green 배포 전략을 사용하면, 

Green에 업데이트를 하고 테스트를 수행 한 이후에 트래픽을 Green으로 한번에 이동시키기 때문에 

Green이 스테이징 환경의 역할을 한다고 생각하였고, 

스테이징 환경을 제외함으로써 배포 단계를 줄여 릴리즈 사이클을 가속화 할 수 있다고 생각하여 위와 같이 적용 범위를 결정하였습니다.

---

### 1-3. 배포 전략

- **Blue-Green 배포**
  - Prod VPC에 EC2 두 대 운영 (Green: 기존, Blue: 신규)
  - ALB의 타겟 그룹을 전환해 트래픽을 Blue로 넘김
  - Green은 보존하여 즉시 롤백 가능

<br/>

### 1-4. 배포 전략 여러가지 중 왜 Blue-Green 배포인가?

우선 공수 측면에서 생각해보았을 때, 카나리 베포가 제외되었습니다.

카나리 배포의 장점인 A/B테스트는 UI 개발이 주가 되어 두 가지 UI중 어떤 UI가 반응이 좋은지 파악하고 뭐를 쓸지 결정하는 것인데, 프론트엔드 개발자의 부재로 인해 구현이 어려울 것으로 판단되어 제외했습니다.

실현 가능성 측면에서 생각해보았을 때, 롤링-업데이트 배포가 제외 되었습니다.

저희 프로젝트는 단일 인스턴스에 모든 서버를 배포합니다. 롤링-업데이트 방식은 여러 인스턴스가 띄워져 있을 때, 일부 인스턴스의 라우팅을 끊고 거기에 업데이트 버전을 배포하고 라우팅을 변경하는 방식인데 이는 단일 인스턴스로 구현하기 불가능할거라 판단하여 제외하였습니다.

그래서 블루-그린 배포 방식을 선택하였습니다.

선택하게 된 가장 큰 이유가 단일 인스턴스 특성 상 한 서버가 실패하면 전체 서버가 다운되어 안정성이 낮기 때문에 백업과 롤백이 필수적이였습니다. 
블루-그린 배포 방식을 사용하면 이전 버전이 보존 되어있어 장애가 발생하였을 때 롤백이 용이하다는 장점이 있고, 이는 에러가 자주 발생할 수 있는 서비스 초기 단계에 적절한 선택이라고 생각했습니다. 또한, 블루-그린 배포의 단점이 시스템 자원이 2배로 필요해 비용이 많이 든다는 단점이 있는데, 저희 프로젝트는 단일 인스턴스를 하나 더 띄우는 것이기 때문에 이는 비용을 크게 증가시키지 않아 단점이 상쇄 되는 부분이 있고, 구현 또한 간단하기 때문에 선택하였습니다.

---

## 2. CD 파이프라인 설계

![mvp-CD 최종아키텍처 drawio](https://github.com/user-attachments/assets/de5cc751-05c5-4628-ac63-76bb1604270e)


![mvp-CD 파이프라인 다이어그램 drawio](https://github.com/user-attachments/assets/d2244099-88a3-4777-b49c-88f3915468de)


<!-- ![mvp-CD 파이프라인 다이어그램 drawio](https://github.com/user-attachments/assets/ab8c977d-cd18-456a-91dc-236509adf393) -->

### Dev VPC 흐름

1. `dev` 브랜치 merge
2. GitHub Actions 트리거
3. EC2에 SSH 접속, 소스 pull 및 배포 스크립트 실행
3. EC2에 SCP로 빌드된 파일 업로드 및 실행
4. Spring Boot, FastAPI, React 재배포

### Prod VPC 흐름

1. `main` 브랜치 merge
2. Blue 인스턴스에 배포
3. `/health` 엔드포인트로 헬스 체크
4. 통과 시 ALB 타겟 그룹을 Blue로 전환
5. 실패 시 Green으로 롤백

### 롤백 전략

- 배포 전 `.jar`, `.py`, 정적 파일 백업
- `/health` 실패 시 타겟 그룹을 Green으로 전환
- 자동 롤백 이후 알람 디스코드로 알람 전송

### 모니터링 방안

- 헬스 체크 자동화 (`/health`)
- CloudWatch + SNS + lambda 를 통한 디스코드 알람 설정

---

## 3. 파이프라인 구성 명세

### 3-1. 프론트엔드
<details>
  <summary>dev 브랜치(.github/workflows/dev-ci.yml)</summary>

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

      # 빌드된 리액트 앱을 아티팩트로 저장
      - name: Upload React Build as Artifact
        uses: actions/upload-artifact@v2
        with:
          name: react-build
          path: ./build/

```
</details>

<details>
  <summary>main 브랜치(.github/workflows/main-ci.yml)</summary>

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

      # 빌드된 파일을 아티팩트로 업로드
      - name: Upload React Build Artifact
        uses: actions/upload-artifact@v2
        with:
          name: react-build
          path: ./build/



```

</details>

### 3-2. 백엔드

<details>
  <summary>dev 브랜치(.github/workflows/dev-cicd.yml)</summary>

```yaml

name: Spring Boot CI/CD

on:
  pull_request:
    branches:
      - dev

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 백엔드 레포지토리 체크아웃
      - name: Checkout Spring Boot Repository
        uses: actions/checkout@v3
        with:
          repository: your-org/spring-boot-repo  # Spring Boot 레포지토리 주소

      # GitHub 아티팩트 다운로드 (리액트 빌드)
      - name: Download React Build Artifact
        uses: actions/download-artifact@v2
        with:
          name: react-build

      # 리액트 빌드 파일을 Spring Boot static 폴더로 복사
      - name: Copy React Build to Spring Boot Static Folder
        run: |
          cp -r ./react-build/* ./src/main/resources/static/

      # JDK 셋업 (스프링 부트 앱 빌드를 위해 설정)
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
      - name: Run Checkstyle (Static Analysis)
        run: ./gradlew checkstyleMain

      # [유닛 테스트] 서비스 로직 테스트
      - name: Run Unit Tests (JUnit)
        run: ./gradlew test

      # 스프링 부트 빌드 후 .jar 파일 생성
      - name: Build Spring App
        run: ./gradlew build

      # .jar 파일 아카이브
      - name: Archive JAR
        run: zip -r backend-artifact.zip build/libs/

      # 서버로 JAR 파일 전송
      - name: Upload JAR to EC2
        run: |
          scp -o StrictHostKeyChecking=no $GITHUB_WORKSPACE/build/libs/*.jar ${{ secrets.REMOTE_USER }}@${{ secrets.REMOTE_HOST }}:${{ secrets.REMOTE_DIR }}/

      # 기존 서버 종료
      - name: Stop Existing Server on EC2
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.REMOTE_USER }}@${{ secrets.REMOTE_HOST }} "pkill -f $JAR_NAME || true"

      # 백그라운드로 새 서버 실행
      - name: Start New Server on EC2
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.REMOTE_USER }}@${{ secrets.REMOTE_HOST }} "nohup java -jar ${REMOTE_DIR}/$JAR_NAME > ${REMOTE_DIR}/server.log 2>&1 &"

      # 배포 완료
      - name: Deployment Complete
        run: |
          echo "배포 완료"

```

</details>

<details>
  <summary>main 브랜치(.github/workflows/main-cicd.yml)</summary>


```yaml

name: Spring Boot CI Pipeline with Blue-Green Deployment

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # 1. 스프링 부트 레포지토리 체크아웃
      - name: Checkout Spring Boot Repository
        uses: actions/checkout@v3
        with:
          repository: your-org/spring-boot-repo  # Spring Boot 레포지토리 주소

      # 2. 리액트 빌드 파일 아티팩트 다운로드
      - name: Download React Build Artifact
        uses: actions/download-artifact@v2
        with:
          name: react-build

      # 3. 리액트 빌드 파일을 Spring Boot static 폴더로 복사
      - name: Copy React Build to Spring Boot Static Folder
        run: |
          cp -r ./react-build/* ./src/main/resources/static/

      # 4. AWS CLI 설정 (AWS 인증 정보 설정)
      - name: Set up AWS CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      # 5. EC2 인스턴스의 IP 가져오기 (Blue 환경)
      - name: Get Blue Environment EC2 IP
        id: blue_ip
        run: |
          BLUE_IP=$(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Blue" --query "Reservations[].Instances[].PublicIpAddress" --output text)
          echo "BLUE_IP=$BLUE_IP" >> $GITHUB_ENV

      # 6. EC2 인스턴스의 IP 가져오기 (Green 환경)
      - name: Get Green Environment EC2 IP
        id: green_ip
        run: |
          GREEN_IP=$(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Green" --query "Reservations[].Instances[].PublicIpAddress" --output text)
          echo "GREEN_IP=$GREEN_IP" >> $GITHUB_ENV

      # 7. JDK 셋업 (스프링 부트 앱 빌드를 위해 설정)
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      # 8. 스프링 부트 의존성 설치 및 빌드
      - name: Build Spring App
        run: ./gradlew build

      # 9. 보안 취약점 검사
      - name: Run OWASP Dependency Check
        run: ./gradlew dependencyCheckAnalyze

      # 10. 커버리지 + 유닛 테스트
      - name: Run Unit Tests with Coverage
        run: ./gradlew test jacocoTestReport

      # 11. 통합 테스트
      - name: Run Integration Tests
        run: ./gradlew integrationTest

      # 12. EC2 서버로 JAR 파일 전송 (Green 환경)
      - name: Upload JAR to EC2 Green Environment
        run: |
          scp -o StrictHostKeyChecking=no $GITHUB_WORKSPACE/build/libs/*.jar ${{ secrets.REMOTE_USER }}@${{ env.GREEN_IP }}:${{ secrets.REMOTE_DIR }}/

      # 13. Green 환경에서 새로운 서버 실행
      - name: Start New Server on EC2 Green
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.REMOTE_USER }}@${{ env.GREEN_IP }} "nohup java -jar ${REMOTE_DIR}/$JAR_NAME > ${REMOTE_DIR}/server.log 2>&1 &"

      # 14. ALB 트래픽을 Green 환경으로 전환
      - name: Switch ALB Traffic to Green Environment
        run: |
          aws elbv2 modify-listener \
            --listener-arn arn:aws:elasticloadbalancing:${{ secrets.AWS_REGION }}:123456789012:listener/app/my-load-balancer/50dc6c495c0c9188/ \
            --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:${{ secrets.AWS_REGION }}:123456789012:targetgroup/my-target-group-green/ \
            --region ${{ secrets.AWS_REGION }}

      # 15. 기존 서버 종료 (Blue 환경)
      - name: Stop Existing Server on EC2 Blue
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.REMOTE_USER }}@${{ env.BLUE_IP }} "pkill -f $JAR_NAME || true"

      # 16. Blue -> Green, Green -> Blue 태그 변경
      - name: Switch EC2 Tags (Blue -> Green, Green -> Blue)
        run: |
          aws ec2 create-tags \
            --resources $(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Blue" --query "Reservations[].Instances[].InstanceId" --output text) \
            --tags Key=Environment,Value=Green

          aws ec2 create-tags \
            --resources $(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Green" --query "Reservations[].Instances[].InstanceId" --output text) \
            --tags Key=Environment,Value=Blue

      # 17. 배포 완료
      - name: Deployment Complete
        run: |
          echo "배포 완료"


```

</details>

### 3-3. AI

<details>
  <summary>dev 브랜치(.github/workflows/dev-cicd.yml)</summary>

```yaml

name: FastAPI CI/CD Pipeline

on:
  pull_request:
    branches:
      - dev

jobs:
  build:
    runs-on: ubuntu-latest  # CI 파이프라인이 실행될 환경 (Ubuntu 최신 버전)

    steps:
      # GitHub 리포지토리에서 소스 코드 체크아웃
      - name: Checkout repository
        uses: actions/checkout@v3

      # Python 3.11 환경 설정 (FastAPI는 Python 3.11 이상 필요)
      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: '3.11'  # FastAPI 애플리케이션을 빌드하고 실행할 Python 버전 설정

      # 환경 변수 설정
      - name: Set environment variables
        run: |
          echo "DB_URL=${{ secrets.DB_URL }}" >> $GITHUB_ENV
          echo "DB_USERNAME=${{ secrets.DB_USERNAME }}" >> $GITHUB_ENV
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> $GITHUB_ENV
          echo "API_SECRET_KEY=${{ secrets.API_SECRET_KEY }}" >> $GITHUB_ENV

      # 의존성 설치 (requirements.txt에 정의된 모든 패키지 설치)
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # 코드 포맷 검사
      - name: Check Code Format (black)
        run: black --check .

      # 정적 분석 (pylint)
      - name: Run Static Analysis (pylint)
        run: pylint . || true

      # 유닛 테스트
      - name: Run Unit Tests (pytest)
        run: pytest

      # FastAPI 앱을 EC2에 배포하기 위한 준비
      - name: Prepare Deployment to EC2
        run: |
          # SSH를 통해 EC2에 접속할 준비를 합니다.
          echo "Preparing to deploy FastAPI app to EC2"

      # EC2 서버로 FastAPI 애플리케이션 배포
      - name: Deploy to EC2
        run: |
          # EC2에 접속하여 FastAPI 애플리케이션 실행
          scp -o StrictHostKeyChecking=no -r . ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:${{ secrets.EC2_DEPLOY_DIR }}

      # EC2 서버에서 FastAPI 애플리케이션 실행
      - name: Start FastAPI on EC2
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }} << 'EOF'
            cd ${REMOTE_DIR}  # EC2에 복사한 디렉토리로 이동
            pip install -r requirements.txt  # EC2에서 의존성 설치
            nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > server.log 2>&1 &
          EOF

      # EC2에서 FastAPI 애플리케이션 상태 확인
      - name: Verify FastAPI is running
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }} "curl -f http://localhost:8000/health || exit 1"



```

</details>

<details>
  <summary>main 브랜치(.github/workflows/main-cicd.yml)</summary>


```yaml

name: FastAPI CI/CD Pipeline with Blue-Green Deployment

on:
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest  # CI 파이프라인이 실행될 환경 (Ubuntu 최신 버전)

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: '3.11'  # FastAPI 애플리케이션을 빌드하고 실행할 Python 버전 설정

      - name: Set environment variables
        run: |
          echo "DB_URL=${{ secrets.DB_URL }}" >> $GITHUB_ENV
          echo "DB_USERNAME=${{ secrets.DB_USERNAME }}" >> $GITHUB_ENV
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> $GITHUB_ENV
          echo "API_SECRET_KEY=${{ secrets.API_SECRET_KEY }}" >> $GITHUB_ENV

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Check Code Format (black)
        run: black --check .

      - name: Run Static Analysis (pylint)
        run: pylint . || true

      # 유닛 테스트 실행
      - name: Run Unit Tests (pytest)
        run: pytest

      # AI 관련 테스트 (파이프라인에 통합된 AI 테스트)
      - name: Run Tests with Coverage
        run: pytest --cov=app tests/

      # 통합 테스트 실행 (AI 통합 테스트)
      - name: Run Integration Tests
        run: pytest tests/integration/

      # AWS CLI 설정
      - name: Set up AWS CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      # Get Blue and Green EC2 IPs using tags
      - name: Get Blue Environment EC2 IP
        id: blue_ip
        run: |
          BLUE_IP=$(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Blue" --query "Reservations[].Instances[].PublicIpAddress" --output text)
          echo "BLUE_IP=$BLUE_IP" >> $GITHUB_ENV

      - name: Get Green Environment EC2 IP
        id: green_ip
        run: |
          GREEN_IP=$(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Green" --query "Reservations[].Instances[].PublicIpAddress" --output text)
          echo "GREEN_IP=$GREEN_IP" >> $GITHUB_ENV

      # FastAPI 앱을 Green 환경에 배포
      - name: Upload FastAPI app to EC2 Green Environment
        run: |
          scp -o StrictHostKeyChecking=no -r . ${{ secrets.EC2_USER }}@${{ env.GREEN_IP }}:${{ secrets.EC2_DEPLOY_DIR }}

      # FastAPI 앱을 EC2 Green에서 실행
      - name: Start FastAPI on EC2 Green
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.EC2_USER }}@${{ env.GREEN_IP }} << 'EOF'
            cd ${REMOTE_DIR}  # EC2에 복사한 디렉토리로 이동
            pip install -r requirements.txt  # EC2에서 의존성 설치
            nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > server.log 2>&1 &
          EOF

      # ALB 트래픽을 Green 환경으로 전환
      - name: Switch ALB Traffic to Green Environment
        run: |
          aws elbv2 modify-listener \
            --listener-arn arn:aws:elasticloadbalancing:${{ secrets.AWS_REGION }}:123456789012:listener/app/my-load-balancer/50dc6c495c0c9188/ \
            --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:${{ secrets.AWS_REGION }}:123456789012:targetgroup/my-target-group-green/ \
            --region ${{ secrets.AWS_REGION }}

      # EC2 Blue 환경에서 기존 서버 종료
      - name: Stop Existing Server on EC2 Blue
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.EC2_USER }}@${{ env.BLUE_IP }} "pkill -f app.main || true"

      # EC2 태그 변경 (Blue -> Green, Green -> Blue)
      - name: Switch EC2 Tags (Blue -> Green, Green -> Blue)
        run: |
          aws ec2 create-tags \
            --resources $(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Blue" --query "Reservations[].Instances[].InstanceId" --output text) \
            --tags Key=Environment,Value=Green

          aws ec2 create-tags \
            --resources $(aws ec2 describe-instances --filters "Name=tag:Environment,Values=Green" --query "Reservations[].Instances[].InstanceId" --output text) \
            --tags Key=Environment,Value=Blue

      # FastAPI가 Green 환경에서 실행 중인지 확인
      - name: Verify FastAPI is running
        run: |
          ssh -o StrictHostKeyChecking=no ${{ secrets.EC2_USER }}@${{ env.GREEN_IP }} "curl -f http://localhost:8000/health || exit 1"

      # 배포 완료
      - name: Deployment Complete
        run: |
          echo "배포 완료"


```

<details/>


### 브랜치 및 배포 대상

| 브랜치 | VPC 대상 | 배포 조건 |
|--------|----------|-----------|
| `dev` | Dev VPC | PR merge 시 자동 배포 |
| `main` | Prod VPC | PR merge 시 Blue 인스턴스 배포 후 전환 |

### 배포 스크립트 예시 (`deploy.sh`)

```bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
pg_dump -U postgres -F c -f /home/ubuntu/db_backup_$TIMESTAMP.backup mydb

pkill -f 'java.*spring'
pkill -f 'uvicorn'

cd /home/ubuntu/project
git pull origin main
./gradlew build

nohup java -jar build/libs/app.jar &
nohup uvicorn main:app --host 0.0.0.0 --port 8000 &

cp -r frontend/build/* /var/www/html/
curl -f http://localhost:8080/health || exit 1
```

### ALB 전환 예시 (AWS CLI)

```bash
aws elbv2 modify-listener \
  --listener-arn <ALB_LISTENER_ARN> \
  --default-actions Type=forward,TargetGroupArn=<BLUE_TARGET_GROUP_ARN>
```

`<ALB_LISTENER_ARN>`: 현재 운영 중인 ALB 리스너의 ARN 값

`<BLUE_TARGET_GROUP_ARN>`: 새 버전(Blue 인스턴스)이 포함된 Target Group의 ARN

이 명령어는 운영 중인 ALB 리스너가 참조하는 타겟 그룹을 기존 Green에서 새 Blue로 전환하여 실사용자 트래픽을 넘기는 역할을 한다.

### 보안 및 시크릿 관리

- **GitHub Secrets에 저장된 항목**
  - `EC2_KEY`: 배포 대상 EC2에 SSH 접속하기 위한 개인 키
  - `EC2_HOST`: 배포 대상 EC2의 공인 IP 또는 도메인
  - `DB_USER`, `DB_PASSWORD`: 데이터베이스 접속 정보
  - 기타 API Key, S3 자격 증명 등도 GitHub Secrets를 통해 관리

- **EC2 내부의 시크릿 관리 방식**
  - `.env` 파일에 민감 정보를 저장하여 서비스에서 로드
  - 또는 AWS Systems Manager Parameter Store, Secrets Manager를 통해
    - 배포 시점에 안전하게 주입
    - GitHub Actions에서 AWS CLI를 통해 읽어올 수도 있음

---

## 제출 항목

### CD 파이프라인 흐름도

1. `feature` → `dev` 브랜치 PR 승인 및 merge → Dev VPC의 EC2에 자동 배포
2. `dev` → `main` 브랜치 PR 승인 및 merge → Prod VPC의 Blue 인스턴스에 배포
3. `/health` 체크 통과 시 → ALB 타겟 그룹을 Blue로 전환
4. 실패 시 → Green 유지 및 롤백 수행

### CD 설계 설명서

- **배포 전략**: Blue-Green
- **도입 목적**: 운영 중인 서비스의 무중단 배포 및 신속한 롤백
- **기대 효과**:
  - 서비스 중단 없는 운영 환경 전환
  - 트래픽 집중 시간대에도 안정적 배포 가능
- **구성 요소**:
  - Dev VPC: 개발 테스트용 EC2 인스턴스 1대
  - Prod VPC: 운영 환경용 EC2 인스턴스 2대 (Blue / Green)
  - ALB를 통한 트래픽 제어 및 헬스 체크 기반 전환

### 설정 및 스크립트 명세

- **GitHub Actions**
  - `dev` 브랜치에 merge 시 Dev VPC 배포 트리거
  - `main` 브랜치에 merge 시 Prod VPC의 Blue 인스턴스 배포 트리거

- **배포 스크립트 (deploy.sh)**
  - 서비스 종료
  - 소스코드 Pull → 빌드
  - 서비스 재기동 (Spring Boot, FastAPI, React 정적 파일 복사)
  - `/health` API 호출로 상태 확인
  - 실패 시 `exit 1` 처리 → 롤백 트리거

- **ALB 전환 명령어**
  ```bash
  aws elbv2 modify-listener \
    --listener-arn <ALB_LISTENER_ARN> \
    --default-actions Type=forward,TargetGroupArn=<BLUE_TARGET_GROUP_ARN>
  ```