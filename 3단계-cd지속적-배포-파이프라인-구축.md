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

### Dev VPC 흐름

1. `dev` 브랜치 merge
2. GitHub Actions 트리거
3. EC2에 SSH 접속, 소스 pull 및 배포 스크립트 실행
4. Spring Boot, FastAPI, React 재배포

### Prod VPC 흐름

1. `main` 브랜치 merge
2. Blue 인스턴스에 배포
3. `/health` 엔드포인트로 헬스 체크
4. 통과 시 ALB 타겟 그룹을 Blue로 전환
5. 실패 시 Green으로 롤백

### 롤백 전략

- 배포 전 `.jar`, `.py`, 정적 파일 백업
- `/health` 실패 시 자동 또는 수동 롤백
- ALB 타겟 그룹을 Green으로 다시 전환

### 모니터링 방안

- 헬스 체크 자동화 (`/health`)
- 향후 CloudWatch + Slack 연동 계획

---

## 3. 파이프라인 구성 명세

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