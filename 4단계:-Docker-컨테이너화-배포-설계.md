<h1>4단계: Docker 컨테이너화 배포 설계</h1>
<h2>1. Docker 도입 전략 설명서</h2>
<h3>1.1 Docker 도입 필요성</h3>
<ul>
<li>
<p><strong>환경 불일치 문제 해소</strong>: 개발자가 로컬 환경에서 테스트한 결과가 운영 환경에서도 일관되게 재현되도록 함</p>
</li>
<li>
<p><strong>배포 패키지 표준화</strong>: 서비스 구성 요소(Spring Boot, Kafka, PostgreSQL, Redis)를 이미지화하여 누구나 동일한 상태로 실행 가능</p>
</li>
<li>
<p><strong>의존성 관리 편의성</strong>: 각 서비스별 필요한 라이브러리와 환경을 컨테이너에 독립적으로 관리</p>
</li>
<li>
<p><strong>배포 시간 단축</strong>: 컨테이너 이미지 기반으로 서버 추가 시 수분 이내 배포 가능</p>
</li>
<li>
<p><strong>서비스 확장성 향상</strong>: Auto Scaling Group에서 컨테이너 수평 확장이 쉬워짐</p>
</li>
</ul>
<h3>1.2 우리 서비스에 맞는 Docker 도입 범위</h3>

구성 요소 | 컨테이너화 여부 | 비고
-- | -- | --
Backend (Spring Boot) | ✅ | 블루그린 배포용 2세트 컨테이너화
Kafka | ✅ | 퍼블릭 서브넷에서 내부 통신용
PostgreSQL (Master/Slave) | ✅ | 운영환경용, 볼륨 마운트
Redis | ✅ | 세션 캐시 및 임시 저장소용
ALB | ❌ | AWS 리소스 활용, 컨테이너 대상 그룹 사용
OpenVPN 서버 | ❌ | EC2 직접 설치

<h3 data-start="909" data-end="929" class="">1.3 Docker 도입 효과</h3>

항목 | 개선 전 (수작업 배포) | 개선 후 (Docker 컨테이너)
-- | -- | --
서버 프로비저닝 소요시간 | 약 4~6시간 | 약 10분
신규 서버 확장 시간 | 약 2시간 | 약 5분
운영 환경 재현성 | 개발환경과 상이 | 개발환경과 99% 일치
시스템 장애시 복구 시간 | 수시간 소요 | 수십초 이내 컨테이너 교체

## 2. 컨테이너 배포 전략 설계

<h3 data-start="471" data-end="495" class="">2.1 컨테이너 이미지 빌드 및 관리</h3>
<ul data-start="497" data-end="729">
<li data-start="497" data-end="564" class="">
<p data-start="499" data-end="564" class=""><strong data-start="499" data-end="517">Github Actions</strong>를 통해 PR(Pull Request) 병합 시 자동으로 Docker Build 실행</p>
</li>
<li data-start="565" data-end="620" class="">
<p data-start="567" data-end="620" class="">빌드 완료 후 **AWS ECR(Elastic Container Registry)**에 Push</p>
</li>
<li data-start="621" data-end="692" class="">
<p data-start="623" data-end="632" class="">이미지 태깅 전략</p>
<ul data-start="635" data-end="692">
<li data-start="635" data-end="663" class="">
<p data-start="637" data-end="663" class="">개발환경(dev): <code data-start="648" data-end="663">dev-브랜치명-커밋해시</code></p>
</li>
<li data-start="666" data-end="692" class="">
<p data-start="668" data-end="692" class="">운영환경(prod): <code data-start="680" data-end="692">prod-릴리즈버전</code></p>
</li>
</ul>
</li>
<li data-start="693" data-end="729" class="">
<p data-start="695" data-end="729" class="">오래된 이미지 주기적 정리(예: 30일 이상 미사용 시 삭제)</p>
</li>
</ul>
<h3 data-start="731" data-end="751" class="">2.2 컨테이너 간 연동 방식</h3>
<ul data-start="753" data-end="956">
<li data-start="753" data-end="785" class="">
<p data-start="755" data-end="785" class="">같은 VPC, 프라이빗 서브넷 내에서 컨테이너 간 통신</p>
</li>
<li data-start="786" data-end="864" class="">
<p data-start="788" data-end="864" class="">서비스 이름(DNS) 기반으로 연결:<br data-start="808" data-end="811">
예) BE 서버가 <code data-start="823" data-end="835">kafka:9092</code>, <code data-start="837" data-end="846">db:5432</code>, <code data-start="848" data-end="860">redis:6379</code>로 접근</p>
</li>
<li data-start="865" data-end="910" class="">
<p data-start="867" data-end="910" class="">Kafka, DB, Redis는 서로 별도 Docker 네트워크 그룹으로 관리</p>
</li>
<li data-start="911" data-end="956" class="">
<p data-start="913" data-end="956" class="">ALB Target Group에 BE 컨테이너 등록하여 외부 사용자 접근 연결</p>
</li>
</ul>
<h3 data-start="958" data-end="981" class="">2.3 호스트 머신 자원 할당 방안</h3>
<ul data-start="983" data-end="1248">
<li data-start="983" data-end="1032" class="">
<p data-start="985" data-end="1032" class="">EC2 인스턴스 타입: <code data-start="998" data-end="1008">m5.large</code> (2 vCPU, 8GB RAM) 이상 사용</p>
</li>
<li data-start="1033" data-end="1191" class="">
<p data-start="1035" data-end="1069" class="">컨테이너별 자원 제한 설정 (Docker Compose 기준)</p>
<ul data-start="1072" data-end="1191">
<li data-start="1072" data-end="1100" class="">
<p data-start="1074" data-end="1100" class="">BE 서버: 1 vCPU / 2GB 메모리 제한</p>
</li>
<li data-start="1103" data-end="1131" class="">
<p data-start="1105" data-end="1131" class="">Kafka: 1 vCPU / 2GB 메모리 제한</p>
</li>
<li data-start="1134" data-end="1167" class="">
<p data-start="1136" data-end="1167" class="">PostgreSQL: 1 vCPU / 2GB 메모리 제한</p>
</li>
<li data-start="1170" data-end="1191" class="">
<p data-start="1172" data-end="1191" class="">Redis: 512MB 메모리 제한</p>
</li>
</ul>
</li>
<li data-start="1192" data-end="1248" class="">
<p data-start="1194" data-end="1248" class="">ECS나 Kubernetes 없이 <strong data-start="1213" data-end="1239">EC2에 직접 Docker Compose</strong>로 컨테이너 관리</p>
</li>
</ul>
<h3 data-start="1250" data-end="1284" class="">2.4 개발환경(dev) vs 운영환경(prod) 차이</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

구분 | 개발환경 (dev.newsum.com) | 운영환경 (newsum.com)
-- | -- | --
배포 방식 | Github Actions → Docker Compose 수동 적용 | Github Actions → CodeDeploy 통한 Auto Scaling Group 업데이트
Docker 이미지 태깅 | dev-브랜치명-커밋ID | prod-버전
데이터베이스 | dev용 Postgres | prod용 이중화된 Postgres Master/Slave
스케일링 정책 | 수동 (필요시 개발자 직접 스케일업) | Auto Scaling Group 연동
AI 서버 연동 | GCP dev 인스턴스 또는 Colab | GCP GPU 서버 (Meta Llama3, Flux SD)

### 2.5 컨테이너 구조 다이어그램 
![mvp-4단계 아키텍처(Docker) (1)](https://github.com/user-attachments/assets/ae0509f5-cd6a-4068-abeb-e4b5efda3ad6)


모든 BE 서버, Kafka, DB, Redis는 각각 별도의 Docker 컨테이너로 구동

하나의 EC2에 여러 컨테이너를 띄우되 서비스별 리소스 분리

Kafka, PostgreSQL, Redis는 각각 별도의 Docker 네트워크로 관리하여 내부 통신 보장

### 2.6 시스템 모니터링 및 알림 전략

Docker Compose 기반으로 컨테이너를 운영하는 특성을 고려하여, 가볍고 단독 실행 가능한 시스템 모니터링 도구인 **Glances**를 도입하였다. Glances는 Python 기반 경량 모니터링 도구로, 컨테이너 내부에서 Web UI 및 API 형태로 상태를 확인할 수 있으며, 사용자 정의 스크립트를 통한 알림 전송도 지원한다.

특히, 시스템 상태 변화에 따라 자동으로 **Discord Webhook**으로 알림을 전송할 수 있도록 구성하였다. 예를 들어, CPU 사용률이 90%를 초과하거나 메모리 사용량이 급등하는 경우, 미리 정의된 스크립트를 통해 Discord의 알림 채널로 실시간 알림이 전달된다.

#### 구성 방식 요약

| 항목 | 설명 |
|------|------|
| 모니터링 도구 | Glances (Docker 컨테이너 실행) |
| 알림 방식 | Python 스크립트를 통한 Discord Webhook 전송 |
| 연동 방식 | Glances 내부 알림 트리거에 사용자 정의 스크립트 연결 |
| 활용 예시 | CPU 사용률 90% 초과 시 Discord 채널로 알림 발송 |

#### Glances Docker Compose 설정 예시

```yaml
glances:
  image: nicolargo/glances
  container_name: glances
  restart: unless-stopped
  pid: host
  network_mode: host
  environment:
    - GLANCES_OPT=-w
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock:ro
    - /:/host:ro
```

#### Discord 알림용 Python 스크립트 예시

```python
import requests
import json

DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/xxx/yyy"

def send_alert(message):
    payload = {
        "content": f"🚨 시스템 알림: {message}"
    }
    requests.post(DISCORD_WEBHOOK_URL, data=json.dumps(payload), headers={"Content-Type": "application/json"})

send_alert("CPU 사용률이 90%를 초과했습니다.")

```
이러한 구성은 운영 리소스가 제한된 환경에서도 실시간 모니터링과 경고를 가능하게 하여, 서비스 장애 대응 속도를 획기적으로 줄이는 데 기여한다.

<h2 data-start="1527" data-end="1548" class="">3. 시스템 구성도 및 기술 명세</h2>
<h3 data-start="1550" data-end="1570" class="">3.1 주요 컨테이너 구성요소</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

항목 | 세부 내용
-- | --
BE 컨테이너 | Base Image: openjdk:17-jdk, Spring Boot 앱 패키징 후 실행
Kafka 컨테이너 | Base Image: bitnami/kafka:3.6, 내부 통신용
PostgreSQL 컨테이너 | Base Image: postgres:15, master/slave 설정 및 volume mount
Redis 컨테이너 | Base Image: redis:7, 비밀번호 설정 및 메모리 최적화 설정
FastAPI (AI) | Base Image: python:3.11-slim, boto3 설치 후 S3 통신 지원

</div></div>
<h3 data-start="1936" data-end="1963" class="">3.2 Dockerfile 주요 내용 예시</h3>
</div></div>

```Dockerfile
# Spring Boot BE 서버 Dockerfile 예시

FROM openjdk:17-jdk
WORKDIR /app
COPY build/libs/app.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

<h3 data-start="2135" data-end="2160" class="">3.3 컨테이너 네트워크 및 볼륨 설정</h3>
<ul data-start="2162" data-end="2327">
<li data-start="2162" data-end="2207" class="">
<p data-start="2164" data-end="2207" class="">Kafka, PostgreSQL, Redis는 별도 Docker 네트워크 생성</p>
</li>
<li data-start="2208" data-end="2271" class="">
<p data-start="2210" data-end="2271" class="">PostgreSQL은 <code data-start="2222" data-end="2248">/var/lib/postgresql/data</code>를 EBS에 마운트하여 데이터 지속성 보장</p>
</li>
<li data-start="2272" data-end="2327" class="">
<p data-start="2274" data-end="2327" class="">Redis는 메모리 최적화 설정(<code data-start="2292" data-end="2323">maxmemory-policy volatile-lru</code> 적용)</p>
</li>
</ul>
<h3 data-start="2329" data-end="2349" class="">3.4 환경변수 및 포트 목록</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

컨테이너 | 주요 환경변수 | 사용 포트
-- | -- | --
Spring Boot | DB 연결정보, Kafka 브로커주소 | 8080
Kafka | Zookeeper 주소, 클러스터 ID | 9092
PostgreSQL | POSTGRES_USER, POSTGRES_PASSWORD | 5432
Redis | REDIS_PASSWORD 설정 | 6379
FastAPI | AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY | 8000

</div></div>

## 4. 추가 자료
 
### 4.1 Docker Compose 예시 (로컬 개발용)

```Dockerfile
version: "3"
services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=secret
  kafka:
    image: bitnami/kafka:3.6
    ports:
      - "9092:9092"
  db:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=secret
    volumes:
      - db-data:/var/lib/postgresql/data
  redis:
    image: redis:7
    ports:
      - "6379:6379"
volumes:
  db-data:
```

<h3 data-start="3299" data-end="3330" class="">4.2 Docker 도입 전후 프로세스 비교 요약</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

단계 | 기존 방식 | Docker 기반
-- | -- | --
코드 빌드 | 로컬 빌드 후 수작업 배포 | Github Actions → 이미지 빌드/Push
서버 프로비저닝 | 수동 설정 | ASG로 컨테이너 자동 확장
서비스 장애 대응 | 서버 재설치 필요 | 컨테이너 교체로 즉시 복구

