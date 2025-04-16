# 🟠 1단계 – Big Bang 수작업 배포 설계

## 📌 배포 전략 요약

단일 EC2 인스턴스를 퍼블릭 서브넷에 생성하고, SSH로 직접 접속하여 FastAPI, Spring, PostgreSQL을 **수작업으로 실행**하는 초기 배포 방식입니다.

- GitHub에서 소스를 직접 클론 받아 실행
- DB도 EC2 내부에 직접 설치하여 구성
- CI/CD, IaC, Auto Scaling, 컨테이너화는 **미도입 상태**

---

## 📌 도입 배경 및 필요성 (Why)

- 빠르게 결과물을 확인하고 기능을 검증하는 데 집중
- 복잡한 클라우드 인프라 구성 없이 **직관적이고 빠르게 배포** 가능
- 전체 아키텍처의 개념을 팀원들이 공유하고 이해할 수 있는 **출발점**
</br>

- 현재 프로젝트는 초기 프로토타입 수준으로, 빠른 기능 확인과 팀 내 공유를 위해 **최소 구성의 수작업 배포 방식(Big Bang)** 을 채택함
- CI/CD 환경이 준비되지 않은 상황에서, GitHub에서 소스를 클론하고 EC2에서 직접 실행하여 서비스 운영이 가능함
- 현재는 **일일 배포 빈도가 1건 이하**, 사용자 수도 제한적이라 인적 리소스를 통한 배포가 감당 가능하지만,
- **배포 과정에서 평균 3~5분의 다운타임**이 발생하며, 수작업 과정에서 설정 누락, 포트 충돌, 코드 불일치 등의 **오류 발생 가능성** 존재

---

## 🛠️ 수작업 배포 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **EC2 인스턴스 (Public Subnet)** | FastAPI, Spring, PostgreSQL 모두 설치 |
| **SSH 접속** | 운영자가 직접 접속하여 명령어 입력 |
| **Git** | GitHub에서 소스 직접 클론 |
| **FastAPI (8000)** | AI API 서버 |
| **Spring Boot (8080)** | 백엔드 서버 |
| **PostgreSQL (5432)** | 단일 EC2 내 설치 |
| **수작업 배포 도구** | Git, SSH, shell 명령어 중심 |

---

## 🔧 수작업 배포 절차 시나리오

| 단계 | 담당자 | 내용 | 도구/명령어 |
|------|--------|------|-------------|
| 1 | 클라우드 운영자 | EC2 접속 및 환경 확인 | SSH |
| 2 | 백엔드 개발자 | GitHub에서 Spring 소스 클론 및 빌드 | `git clone`, `./gradlew build` |
| 3 | AI 개발자 | FastAPI 서버 실행 | `uvicorn main:app` |
| 4 | DB 운영자 | PostgreSQL 초기화 및 스키마 구성 | `psql`, `initdb` |
| 5 | 모든 파트 | 브라우저를 통해 상태 점검 | 웹 브라우저 or curl |

> 💡 총 소요 시간: 약 10~15분  
> ⚠️ 배포 중 서비스 접속 불가 (다운타임 존재)

---

## 🗂️ 수작업 체크리스트 (예시)

- [x] EC2 SSH 접속 확인
- [x] GitHub 최신 소스 클론 완료
- [x] FastAPI 서버 백그라운드 실행
- [x] Spring Boot JAR 실행
- [x] DB 스키마 정상 연결 확인
- [ ] 서비스 정상 응답 확인

---

## 📐 아키텍처 다이어그램

```
[ 로컬 운영자 ]
     ↓ 
(SSH) [ EC2 (Public Subnet) ]
 ├── FastAPI (8000) 
 ├── Spring Boot (8080)
 └── PostgreSQL (5432)
```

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
</br>

- 배포 절차가 **사람에 의존적**이고 **실수 발생 위험**이 큼
- 서비스 중단(Downtime) 최소 수 분 발생
- 버전 관리, 롤백, 재현 불가 → **일관성 부족**
- 배포 속도 및 반복성 저하 → **팀 규모가 커질수록 병목 발생**

---

## 📄 제출 항목 정리

- ✅ **아키텍처 다이어그램**: 단일 EC2 기반 수작업 구성 시각화
- ✅ **배포 절차 설명서**: 역할 분담 기반의 단계별 시나리오
- ✅ **도입 배경 및 한계 분석**: 왜 수작업을 선택했는지, 어떤 문제가 발생할 수 있는지
- 🔄 **체크리스트** 및 CLI 명령 목록 포함
- 🧩 **보조 자료(선택)**: 절차 흐름도, 비교표 등

---

> 📌 본 단계는 현 시스템을 그대로 수작업으로 운영하면서도, 향후 자동화 도입의 필요성을 명확히 인식하는 것을 목표로 합니다.

> 💡 다음 단계에서는 **CI/CD 파이프라인을 구성**하여 이 수작업 배포 프로세스를 자동화할 예정입니다.
