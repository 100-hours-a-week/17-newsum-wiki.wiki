# 프로젝트 이름 Cloud Wiki
  
[Cloud Repository](https://github.com/100-hours-a-week/17-newsum-cloud-ver2)
<br>
[Cloud Wiki 바로가기 ](https://github.com/100-hours-a-week/17-newsum-cloud/wiki)
<br>

## ☁️ DevOps / 인프라 단계별 고도화 로드맵

| 단계 | 주요 목표 | 핵심 기술 | 구현 내용 |
|------|-----------|-----------|-----------|
| **1단계** | 수동 배포 (Big Bang) | EC2, GitHub | - 초기 기능 검증 목적<br>- 수작업 배포 (SSH, SCP 등)<br>- 운영자 직접 확인 중심 |
| **2단계** | CI 도입 | GitHub Actions | - GitHub Actions 기반 빌드 자동화<br>- 코드 푸시 → 빌드 & 아티팩트(S3) 저장<br>- 테스트 자동화 연동 |
| **3단계** | CD 도입 | AWS CodeDeploy (또는 ArgoCD 초기버전) | - 빌드 아티팩트 자동 배포<br>- S3 → EC2 혹은 Kubernetes 환경에 배포 자동화<br>- 배포 실패시 롤백 전략 도입 |
| **4단계** | 컨테이너화 배포 | Docker, Docker Compose | - 앱을 Docker 이미지로 패키징<br>- 개발 환경 로컬 컨테이너 통합<br>- 환경별 `.env` 관리 |
| **5단계** | 오케스트레이션 환경 구성 | Kubeadm, Helm | - Kubernetes 클러스터 구성 (kubeadm 기반)<br>- Helm Chart 통한 앱 배포<br>- 간단한 오토스케일링 및 롤링 배포 |
| **6단계** | 완전 자동화된 클라우드 네이티브 배포 | AWS EKS or ECS, ArgoCD, Prometheus, Grafana, Loki | - EKS/ECS 기반 서비스 운영<br>- ArgoCD로 GitOps 구현<br>- Prometheus + Grafana 대시보드<br>- Loki 또는 ELK로 로깅 집계<br>- 비용 최적화 (Spot + GPU 혼합 운영, CDN 캐시 전략) |
<br>

[1단계: Big Bang 방식 수작업 배포 설계](1단계-big-bang-방식-수작업-배포-설계)
<br>

[2단계: CI(지속적 통합) 파이프라인 구축 설계](2단계-ci지속적-통합-파이프라인-구축-설계)
<br>

[3단계: CD(지속적 배포) 파이프라인 구축](3단계-cd지속적-배포-파이프라인-구축)
<br>

[4단계: Docker 컨테이너화 배포 설계](4단계:-Docker-컨테이너화-배포-설계)

[5단계: Kubeadm 오케스트레이션](5단계:-Kubeadm-오케스트레이션)

[6단계: Kubernetes(EKS) 기반 배포 자동화 설계서](6단계:-Kubernetes(EKS)-기반-배포-자동화-설계서)
[왜why](왜why)