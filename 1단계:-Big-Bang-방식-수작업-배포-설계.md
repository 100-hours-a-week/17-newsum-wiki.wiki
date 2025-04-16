# 1단계: Big Bang 방식 수작업 배포 설계

## ✅ 도입 배경 및 한계 분석

| 항목 | 내용 |
|------|------|
| **도입 배경** | - 초기 스타트업/파일럿 서비스 단계로 사용자 트래픽이 적고<br>- 팀 내 DevOps 경험이 적은 상황에서 빠르게 배포하기 위해<br>- 수작업 배포로도 유지 가능하며, 리눅스와 네트워크 운영 학습 목적도 있음 |
| **서비스 특성** | - AI 기반 뉴스 요약과 4컷 만화 이미지 생성이라는 복합 기능 구성<br>- AI는 외부 Colab 환경에서 동작하고 결과를 S3에 저장<br>- React 정적 파일은 S3에서 제공하고, API 서버는 EC2에 수작업 배포 |
| **한계점** | - 수작업 구성으로 인한 실수/누락 가능성<br>- 퍼블릭 서브넷에 주요 서버를 배치해 보안 취약<br>- 장애 모니터링 미비로 문제 발생 시 실시간 대응 어려움<br>- DB 백업 부재 시 사용자 데이터 유실 가능<br>- 트래픽 증가 시 확장 불가, 복구 시간 ↑ |

---

## ✅ 현행 배포 방식 분석

| 구성 요소 | 배포 방식 | 비고 |
|-----------|-----------|------|
| **Frontend (React)** | `npm run build` 후 S3에 업로드 | 정적 사이트 호스팅 |
| **Backend (Spring)** | `scp` 또는 `ftp`로 EC2에 jar 복사 후 실행 | `java -jar` |
| **AI 서버 (FastAPI)** | EC2에 직접 배포 및 실행 | Python + LangGraph |
| **DB (PostgreSQL)** | 로컬 설정 → 덤프 → Bastion 통해 EC2에 복사 후 import | `pg_restore` |
| **AI 모델 (Colab)** | LLM으로 시나리오 생성 → SD로 이미지 생성 → S3 저장 | 외부 Colab 환경, boto3 사용 |

---

## ✅ 배포 절차 설명서

| 단계 | 담당자 | 절차 및 명령 | 예상 소요시간 | 리스크 |
|------|--------|--------------|----------------|--------|
| 1. Spring 서버 배포 | Backend | `scp myapp.jar ec2:/home/ubuntu`<br>`ssh ec2 'java -jar myapp.jar &'` | 5분 | 실행 포트 충돌 가능 |
| 2. FastAPI 배포 | AI 담당 | `scp app.py ec2:/home/ubuntu`<br>`ssh ec2 'python3 app.py &'` | 5분 | 라이브러리 누락 위험 |
| 3. DB import | Backend | 로컬에서 `pg_dump`<br>`scp dump.sql bastion:/tmp`<br>EC2 접속 후 `psql < dump.sql` | 10분 | 데이터 손실 가능 |
| 4. Front 배포 | Frontend | `npm run build`<br>`aws s3 sync ./build s3://my-bucket` | 3분 | 빌드 누락 가능 |
| 5. AI 호출 연결 | AI 담당 | Colab 스크립트 실행하여 FastAPI와 연동 확인 | 2분 | 연결 실패 시 재시작 필요 |

> 💡 **다운타임 예상**: 전체 서비스 재배포 시 약 **5~10분**의 다운타임 발생 가능

---

## ✅ 수작업 배포 아키텍처 구성도

서비스 구조는 다음과 같습니다:

![mvp-브랜치 분리 없는 drawio](https://github.com/user-attachments/assets/10c439ef-ff0b-49a1-8867-27f886e1599d)


**주요 구성 요약:**
- 퍼블릭 서브넷: FastAPI (AI API), LangGraph, Spring 서버
- 프라이빗 서브넷: PostgreSQL DB
- S3: 정적 파일 호스팅 및 이미지 저장
- Colab LLM: 시나리오 생성 / Colab SD: 이미지 생성
- GitHub → EC2: 수작업 배포
- Bastion Host: DB 접근용

---

## ✅ 배포 체크리스트

| 체크 항목 | 완료 여부 |
|-----------|------------|
| Spring 최신 버전 빌드 및 배포 | ☐ |
| FastAPI 코드 최신화 및 라이브러리 설치 | ☐ |
| DB 덤프 및 복구 성공 여부 확인 | ☐ |
| React 빌드 완료 및 S3 업로드 확인 | ☐ |
| Colab 연동 확인 (S3 이미지 업로드 성공) | ☐ |
| 서버 재시작 후 정상 작동 여부 점검 | ☐ |
| 전체 서비스 점검 후 사용자 테스트 | ☐ |
