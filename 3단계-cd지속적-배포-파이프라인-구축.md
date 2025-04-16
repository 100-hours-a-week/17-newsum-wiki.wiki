# 🟢 3단계 – CD (지속적 배포) 파이프라인 설계

## 📌 배포 전략 요약

- GitHub Actions에서 빌드된 아티팩트를 **S3에 업로드**한 후  
  **AWS CodeDeploy**를 통해 EC2 인스턴스에 자동 배포
- `appspec.yml`과 `deploy.sh`로 배포 실행 및 서비스 실행 제어
- 배포 대상 EC2에는 **CodeDeploy Agent**가 설치되어 있어야 함

---

## 🎯 도입 목적 (Why)

- 수동 복사 및 서버 접속 없이 **자동으로 최신 코드 배포**
- 실수 방지, 빠른 롤백, 일관성 확보
- 향후 무중단 배포 전략으로 확장할 기반 마련

---

## 🛠️ 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **GitHub Actions** | 빌드 및 배포 자동화 |
| **AWS CodeDeploy** | EC2에 아티팩트 배포 |
| **S3** | 빌드 ZIP 아티팩트 저장소 |
| **appspec.yml** | 파일 복사 경로, 후처리 스크립트 정의 |
| **deploy.sh** | EC2 내에서 실행할 배포 명령 정의 |
| **EC2 인스턴스** | CodeDeploy Agent 설치 필요 |
| **IAM 역할들** | S3 접근, CodeDeploy 배포 허용 권한 필요 |

---

## 🔧 GitHub Actions 내 CodeDeploy 단계 예시

```yaml
- name: Deploy to EC2 via CodeDeploy
  uses: webfactory/create-aws-codedeploy-deployment@v1
  with:
    application-name: my-codedeploy-app
    deployment-group: my-deployment-group
    deployment-config-name: CodeDeployDefault.OneAtATime
    bundle-location: s3://my-deploy-artifacts-bucket/build/build-artifact.zip
    region: ap-northeast-2
    wait-until-deployed: true
  env:
    AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
    AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## 🗂️ `appspec.yml` 예시

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /home/ec2-user/app
hooks:
  AfterInstall:
    - location: deploy.sh
      timeout: 300
      runas: ec2-user
```
## 📐 아키텍처 다이어그램 (CD 단계)

> GitHub에서 Push → 빌드 ZIP → S3 업로드 → CodeDeploy 자동 배포
```
[ GitHub Push ] 
      ↓
[ GitHub Actions ] 
      ↓
[ S3에 ZIP 업로드 ] 
      ↓
[ AWS CodeDeploy ] 
      ↓
[ EC2 자동 배포 (appspec.yml + deploy.sh) ]
```

<!-- 실제 이미지 경로로 수정 -->
![CD 아키텍처 다이어그램](../path/to/deploy-diagram.png)

---

## ⚠️ 한계 및 리스크

- **무중단 배포가 아님** (단일 인스턴스 덮어쓰기 방식)
- **EC2 장애 시 자동 복구 미적용** (Auto Scaling 없음)
- `deploy.sh` 오류 발생 시 **배포 실패 가능**

---

## 📄 제출 항목 예시

- `.github/workflows/deploy.yml` 또는 통합 `.yml` 파일
- `appspec.yml` 구성 파일
- `deploy.sh` 실행 스크립트
- IAM 역할/정책 정의 문서
- 배포 성공 로그 또는 캡처 이미지
- 아키텍처 다이어그램

---

> 💡 다음 단계에서는 **Blue-Green 또는 Canary 배포**로 확장 가능한 구조를 설계할 예정입니다.
