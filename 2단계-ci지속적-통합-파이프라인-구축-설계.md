# 🟡 2단계 – CI (Continuous Integration) 파이프라인 구축 설계

## 📌 배포 전략 요약

GitHub에 push된 소스를 자동으로 빌드하고, 아티팩트를 생성하는 **CI 파이프라인**을 구성합니다.

- CodeDeploy 또는 EC2에 수동 배포 전 단계까지 자동화
- 아직 완전 자동 배포는 아니지만, **빌드 과정의 자동화로 일관성과 반복성 확보**

---

## 🎯 도입 목적 (Why)

- 수작업 빌드 과정에서의 **실수 제거**
- 팀원 간 협업 시 **코드 통합의 자동 검증 및 테스트** 가능
- 배포 자동화(CD) 이전에 **코드 품질과 빌드 신뢰성 확보**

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

