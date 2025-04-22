# 3단계: CD(지속적 배포) 파이프라인 설계서

## 1. CD 적용 범위 및 방식 결정

### 적용 범위

- **Dev VPC (Continuous Deployment)**  
  - `feature` → `dev` 브랜치 PR 승인 및 merge 시  
  - GitHub Actions로 Dev VPC 내 EC2 한 대에 자동 배포
  - 개발자 테스트 전용 환경

- **Prod VPC (Continuous Delivery + Blue-Green 배포)**  
  - `dev` → `main` 브랜치 PR 승인 및 merge 시  
  - Prod VPC 내 Blue 인스턴스에 배포 후 `/health` 체크 통과 시  
  - ALB 타겟 그룹을 Blue로 전환하여 실서비스 운영

### 배포 전략

- **Blue-Green 배포**
  - Prod VPC에 EC2 두 대 운영 (Green: 기존, Blue: 신규)
  - ALB의 타겟 그룹을 전환해 트래픽을 Blue로 넘김
  - Green은 보존하여 즉시 롤백 가능

- **전략 선택 이유**
  - 4컷 만화 제공 서비스로 출퇴근/점심 시간에 트래픽 집중 예상
  - 무중단 배포 및 롤백이 가능한 구조가 안정성에 유리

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