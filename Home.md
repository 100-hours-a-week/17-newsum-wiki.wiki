# 📰 뉴스 요약 4컷 만화 서비스 **“뉴썸(NewSum)”**

**뉴썸**은 바쁜 현대인들을 위해 길고 복잡한 뉴스 기사의 핵심 내용을 <br />
 쉽고 흥미로운 **4컷 만화 형식**으로 요약해 제공하는 서비스입니다.  
텍스트 위주의 뉴스에 피로감을 느끼거나, <br />
짧은 시간 안에 주요 뉴스를 파악하고자 하는 사용자에게 최적의 경험을 제공합니다.

## 전체 프로젝트 기간: 2025년 3월 31일 ~ 2025년 8월 1일<br>
## [서비스 바로가기](service-link)

<br>

##  목차
> - [프로젝트 소개](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#-1-%EC%A3%BC%EC%9A%94-%EB%AA%A9%ED%91%9C)
> - [주요 기능](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#2-%EC%A3%BC%EC%9A%94-%EA%B8%B0%EB%8A%A5)
> - [팀원 소개](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#4-%ED%8C%80%EC%9B%90-%EC%86%8C%EA%B0%9C)
> - [기술 스택](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
> - [개발 일정](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95)
> - [아키텍처 구조](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B5%AC%EC%A1%B0)
> - [API 명세서](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#api-%EB%AA%85%EC%84%B8%EC%84%9C)
> - [하위 위키 보기](https://github.com/100-hours-a-week/17-newsum-wiki/wiki#%ED%95%98%EC%9C%84-%EC%9C%84%ED%82%A4-%EB%B3%B4%EA%B8%B0-)

<br>

## 🎯 1. 주요 목표

- **정보 접근성 향상**: 어려운 뉴스를 시각적으로 쉽게 전달
- **시간 효율적인 뉴스 소비**: 핵심만 빠르게 이해
- **새로운 뉴스 경험 제공**: 재미있고 창의적인 방식으로 뉴스 접근 유도

---

## 2. 주요 기능

### 2.1 핵심 뉴스 4컷 만화 제공

- **AI 기반 뉴스 요약 및 만화 생성**
- **다양한 카테고리 지원**: 정치, 경제, 사회, 문화, IT 등
- **썸네일 + 제목 + 요약 + 링크 제공**
- **복잡한 내용도 직관적 구성**
- **원본 뉴스 기사 링크 제공**

### 2.2 사용자 편의 기능

- **소셜 로그인**: 카카오, Google 등 간편 인증
- **일반 회원가입/로그인**
- **게시물 검색 및 정렬**: 키워드 검색, 최신순/인기순 정렬
- **좋아요/싫어요 기능**
- **북마크/즐겨찾기**
- **댓글 기능**
- **키워드/카테고리 구독 및 알림**
- **SNS 공유 기능**: Instagram, KakaoTalk 등 외부 공유 지원

### 2.3 사용자 맞춤 기능 (예정)

- **다양한 그림체 선택**: 선호 스타일에 따른 시각 선택
- **사용자 기반 추천 시스템**: 선호도 분석 기반 콘텐츠 추천
- **맞춤형 뉴스 추천**: 관심사 기반 콘텐츠 선별

### 2.4 관리자 기능

- **콘텐츠 및 사용자 관리**
- **통계/분석 기능**: 사용자 반응, 조회수, 선호도 등 시각화
- **버전별 콘텐츠 관리 및 업데이트 대응**

---

## 3. 기대 효과

- **뉴스 접근 용이성 증대**
- **뉴스 소비 시간 단축**
- **흥미 유발을 통한 뉴스 소비 습관 변화**
- **친숙한 만화를 통한 뉴스 공유 및 대화 활성화**

---

## 4. 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------------------------|-------------|---------------------------|
| sua.song (송윤진)     | 프론트엔드   | UI 개발, 반응형 웹 구현 |
| nick.kim (김한주)     | 백엔드       | Spring Boot API, DB 설계 |
| william.yang (양태욱) | AI           | 시나리오 생성, 프롬프트 최적화 |
| logan.lee (이시욱)     | AI           | 이미지 생성 모델 파이프라인 |
| rok.lee (이현제)       | 클라우드     | AWS 인프라, 배포 자동화 |
| jason.kim (김성준)     | 클라우드     | CI/CD, 모니터링 환경 구축 |
| evan.bang (방현조)     | 클라우드     | 로그/알림 시스템, 보안 관리 |

---


<br>

## 기술 스택

### 📌 프론트엔드

- **Framework**: React (Next.js)
- **스타일링**: TailwindCSS, Framer Motion, ShadCN UI
- **상태관리**: React Query, Zustand
- **SSR/SEO 최적화**: Next.js App Router 기반
- **기타**: PWA 지원 예정, 다국어(i18n), 접근성(A11Y)

---

### 🛠️ 백엔드 (Spring Boot 기반)

- **Framework**: Spring Boot 3.x (Kotlin or Java)
- **API 설계**: RESTful API + WebSocket (실시간 접속자 수)
- **DB**: PostgreSQL (TimescaleDB 확장 고려)
- **ORM**: JPA + QueryDSL
- **인증/인가**: Spring Security + OAuth2 (JWT 기반)
- **문서화**: Swagger/OpenAPI 3

---

### ☁️ DevOps / 인프라 단계별 고도화 로드맵

| 단계 | 주요 목표 | 핵심 기술 | 구현 내용 |
|------|-----------|-----------|-----------|
| **1단계** | 수동 배포 (Big Bang) | EC2, GitHub | - 초기 기능 검증 목적<br>- 수작업 배포 (SSH, SCP 등)<br>- 운영자 직접 확인 중심 |
| **2단계** | CI 도입 | GitHub Actions | - GitHub Actions 기반 빌드 자동화<br>- 코드 푸시 → 빌드 & 아티팩트(S3) 저장<br>- 테스트 자동화 연동 |
| **3단계** | CD 도입 | AWS CodeDeploy (또는 ArgoCD 초기버전) | - 빌드 아티팩트 자동 배포<br>- S3 → EC2 혹은 Kubernetes 환경에 배포 자동화<br>- 배포 실패시 롤백 전략 도입 |
| **4단계** | 컨테이너화 배포 | Docker, Docker Compose | - 앱을 Docker 이미지로 패키징<br>- 개발 환경 로컬 컨테이너 통합<br>- 환경별 `.env` 관리 |
| **5단계** | 오케스트레이션 환경 구성 | Kubeadm, Helm | - Kubernetes 클러스터 구성 (kubeadm 기반)<br>- Helm Chart 통한 앱 배포<br>- 간단한 오토스케일링 및 롤링 배포 |
| **6단계** | 완전 자동화된 클라우드 네이티브 배포 | AWS EKS or ECS, ArgoCD, Prometheus, Grafana, Loki | - EKS/ECS 기반 서비스 운영<br>- ArgoCD로 GitOps 구현<br>- Prometheus + Grafana 대시보드<br>- Loki 또는 ELK로 로깅 집계<br>- 비용 최적화 (Spot + GPU 혼합 운영, CDN 캐시 전략) |


---

### 🧠 AI 모델 (LLM & T2I 기반)

#### 1. **시나리오 생성 (Text Generation)**
- **기반 모델**: GPT 계열 (OpenAI API / KoAlpaca / Llama3 등 선택 가능)
- **최적화 기술**: LangChain 기반 Prompt Orchestration, LangGraph를 통한 뉴스 플로우 설계
- **프롬프팅 전략**:
  - Zero-shot → Few-shot → Structured Prompt로 점진적 고도화
  - JSON 구조 기반 응답 유도
  - 뉴스 요약 → 플롯 → 대사 생성 → 컷별 내레이션 분리

#### 2. **이미지 생성 (Text-to-Image)**
- **기반 모델**: Stable Diffusion 기반 커스텀 모델 (Anime, Ghibli, Realistic 등 다중 스타일 지원)
- **ControlNet / LoRA 활용**: 캐릭터 일관성 유지, 포즈 제어
- **프롬프트 최적화**:
  - 시나리오 분석 → 컷별 프롬프트 분해
  - CutPrompt Adapter 적용 (컷 간 맥락 유지)
  - Negative Prompt 학습으로 퀄리티 향상

#### 3. **AGENT 기반 자동화**
- 뉴스 수집 → 요약 → 시나리오 → 이미지 생성까지 일련의 파이프라인 자동화
- LangGraph 기반 State 관리
- 에이전트 캐싱 및 ReAct 체계 도입 예정

---

### 🎨 기타 연동 요소

- **OAuth 소셜 로그인**: Kakao, Google, Github, Instagram
- **알림 시스템**: Email (SMTP), Webhook 기반 Slack 연동 예정
- **통계 및 추천 시스템**: 사용자 행동 기반 Matrix Factorization, 그림체 클러스터링 추천


<br>

## 프로젝트 일정

총 프로젝트 기간: **2025년 3월 31일(월) ~ 8월 1일(금)**  
총 소요: **18주**

---

## ✅ 전체 일정 개요

| 주차 | 기간 | 주요 작업 | 비고 |
|------|--------------------------|------------------------|---------------------------------------------|
| 1주차 | 2025.03.31 ~ 2025.04.06 | 서비스 기획 시작, 기술 조사 | 기능 정의서, 초안 화면 설계서 작성 |
| 2주차 | 2025.04.07 ~ 2025.04.13 | 세부 기획 및 정리 | 요구사항 확정, 기술 스택 확정 |
| 3주차 | 2025.04.14 ~ 2025.04.20 | 화면 및 시스템 설계 | 전체 UI/UX 흐름 설계 |
| 4주차 | 2025.04.21 ~ 2025.04.27 | 상세 설계 완료 | API 명세서, DB 스키마 설계 |
| 5주차 | 2025.04.28 ~ 2025.05.04 | MVP 개발 시작 | 초기 기능: 로그인, 뉴스 수집 등 |
| 6주차 | 2025.05.05 ~ 2025.05.11 | 주요 기능 개발 | 4컷 생성, 게시물 등록, 반응 기능 |
| **7주차** | **2025.05.12 ~ 2025.05.18** | **QA 및 테스트 주간** | 크로스 브라우징, UX 테스트, 버그 리포트 |
| 8주차 | 2025.05.19 ~ 2025.05.25 | 1차 배포 및 마케팅 개시 | Disquiet, 인스타그램, 카카오 플친 채널 홍보 시작 |
| 9주차 | 2025.05.26 ~ 2025.06.01 | 콜드메일/제휴 홍보 | 스타트업, 에듀, 미디어 타깃 뉴스레터 발송 |
| 10주차 | 2025.06.02 ~ 2025.06.08 | 유지보수 | 피드백 반영, UX 개선 |
| 11주차 | 2025.06.09 ~ 2025.06.15 | 업데이트 개발 (v2) | 추천 시스템, 키워드 구독 등 개발 |
| 12주차 | 2025.06.16 ~ 2025.06.22 | 2차 업데이트 및 홍보 | v2 주요 기능 홍보 콘텐츠 배포 |
| 13주차 | 2025.06.23 ~ 2025.06.29 | 유지보수 | v2 안정화, 통계 반영 |
| 14주차 | 2025.06.30 ~ 2025.07.06 | 업데이트 개발 (v3) | 그림체 선택, AI 추천 개선 |
| 15주차 | 2025.07.07 ~ 2025.07.13 | 3차 업데이트 | SNS/Disquiet 홍보 콘텐츠 릴리즈 |
| 16주차 | 2025.07.14 ~ 2025.07.20 | 유지보수 | 피드백 기반 기능 다듬기 |
| 17주차 | 2025.07.21 ~ 2025.07.27 | 업데이트 개발 (v4) | 커뮤니티 기능, AI 캐릭터 기반 추천 |
| 18주차 | 2025.07.28 ~ 2025.08.01 | 4차 업데이트 및 마무리 | v4 최종 배포 + 전체 홍보 집약 진행 |

---

## 🔍 참고 사항

- **QA 주간**은 7주차에 집중 배치하여 품질 확보 및 사용자 관점 피드백을 반영합니다.
- **홍보 채널**: 인스타그램, 카카오 플러스친구, Disquiet, 뉴스레터, 콜드메일 기반 타깃 확산
- **배포 및 피드백 반영 주기**: 약 3주 단위 업데이트 사이클(v1~v4) 설계
- **개발 범위**: 프론트엔드, 백엔드(Spring Boot), AI(T2I/LLM), 클라우드(AWS 기반 DevOps)
- **마무리 시점**: 8월 1일(금) 기준, 핵심 기능 및 마케팅 1차 사이클 완료

<br />

## 아키텍처 구조
<img width="677" height="636" alt="스크린샷 2025-08-22 오후 3 14 51" src="https://github.com/user-attachments/assets/980f92ef-0bf3-4b68-ad89-b7077777b039" />



<br />

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1pUS4L62NzadZOINL4leEMvwO2SNNCyqJDhOyZ3k8EGE/edit?gid=1878554884#gid=1878554884)

<br /> 

## 하위 위키 보기 <br />
[AI Wiki](https://github.com/100-hours-a-week/17-team-newsum-wiki/wiki/AI-Wiki) <br/>
[Backend Wiki](https://github.com/100-hours-a-week/17-team-newsum-wiki/wiki/Backend-Wiki) <br/>
[Cloud wiki](https://github.com/100-hours-a-week/17-team-newsum-wiki/wiki/Cloud-wiki) <br/>