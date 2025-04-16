# 🟠 1단계 – Big Bang 수작업 배포 설계

## 📌 배포 전략 요약

단일 EC2 인스턴스를 퍼블릭 서브넷에 생성하고, SSH로 직접 접속하여 FastAPI, Spring, PostgreSQL을 **수작업으로 실행**하는 초기 배포 방식입니다.

- GitHub에서 소스를 직접 클론 받아 실행
- DB도 EC2 내부에 직접 설치하여 구성
- CI/CD, IaC, Auto Scaling, 컨테이너화는 **미도입 상태**

---

## 🎯 도입 목적 (Why)

- 빠르게 결과물을 확인하고 기능을 검증하는 데 집중
- 복잡한 클라우드 인프라 구성 없이 **직관적이고 빠르게 배포** 가능
- 전체 아키텍처의 개념을 팀원들이 공유하고 이해할 수 있는 **출발점**

---

## 🛠️ 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **EC2 인스턴스 (Public Subnet)** | FastAPI, Spring, PostgreSQL 모두 단일 인스턴스에 설치 |
| **SSH** | 운영자 접근용 (보안 그룹에서 IP 제한) |
| **Git** | 배포 시 GitHub에서 직접 소스코드 클론 |
| **FastAPI (8000포트)** | Python 기반 AI API 서버 |
| **Spring Boot (8080포트)** | Java 기반 백엔드 API 서버 |
| **PostgreSQL (5432포트)** | 같은 인스턴스 내에 설치하여 내부에서만 사용 |

---

## 📐 아키텍처 다이어그램

> 아래 다이어그램은 Bastion을 제거한 단순화된 1단계 구성입니다.

![1단계 아키텍처 다이어그램](https://github.com/user-attachments/assets/f8a15dd3-5b78-455b-862a-ad02e01c82b6) <!-- 실제 이미지 경로로 수정 필요 -->

---

## 🔧 EC2 내부 실행 방식 (수작업)

```bash
# 1. EC2 내부 패키지 설치
sudo yum update -y
sudo yum install -y git python3 java-17-openjdk postgresql-server

# 2. FastAPI 실행
git clone https://github.com/yourrepo/fastapi-app.git
cd fastapi-app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 &

# 3. Spring Boot 실행
wget https://yourrepo/spring-app.jar
java -jar spring-app.jar &

# 4. PostgreSQL 설치 및 실행
sudo postgresql-setup initdb
sudo systemctl start postgresql
```

## 🔒 보안 그룹 포트 설정

| 포트 | 용도 | 외부 공개 여부 |
|------|------|----------------|
| **22** | SSH 접속 | ✅ 제한된 IP만 허용 |
| **8000** | FastAPI | ✅ 공개 |
| **8080** | Spring | ✅ 공개 |
| **5432** | PostgreSQL | ❌ 비공개 (EC2 내부만 사용) |

---

## ⚠️ 한계 및 리스크

- 수작업 배포로 인해 **실수 발생 가능성** 높음
- **배포 자동화, 로깅, 모니터링 등 운영 기능 미흡**
- **트래픽 증가 시 확장성 부족** (스케일 아웃 불가)
- **보안 설정 누락 시 외부 노출 위험**

---

## 📄 제출 항목 예시

- 수작업 배포 명령어 정리 (`start.sh` 등)
- 보안 그룹 구성 문서
- EC2 설정 스크린샷 또는 설명
- 위 아키텍처 다이어그램
- EC2 내부 서비스 구조 설명 (이 문서)

---

> 💡 다음 단계에서는 **CI/CD 파이프라인을 구성**하여 이 수작업 배포 프로세스를 자동화할 예정입니다.
