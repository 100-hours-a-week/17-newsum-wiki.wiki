# Kubeadm 오케스트레이션

## 1. Kubeadm 도입 필요성 평가

###  현재 운영 방식
- EC2 인스턴스에 직접 Docker 기반으로 컨테이너를 배포
- 서비스별 컨테이너를 수동으로 띄우고 관리
- 단일 호스트 장애 발생 시 전체 서비스 중단 위험

###  기존 문제점
| 문제점 | 설명 |
|--------|------|
| 단일 호스트 의존 | 하나의 EC2에서 모든 서비스 컨테이너를 실행 |
| 수동 배포 | Docker 명령어를 통해 직접 배포 |
| 확장성 부재 | HPA, Auto-scaling 등 자동화 불가 |

### Kubeadm 도입 기대 효과
- 노드 장애 대응: ReplicaSet 및 Self-healing 기능으로 자동 복구
- 무중단 배포: Blue-Green 배포 + ArgoCD 기반 GitOps 적용
- 수평 확장: metrics-server + HPA를 통한 오토스케일링
- 운영 자동화: Helm, GitOps 기반 배포 체계 정착

---

## 2. Kubeadm 클러스터 설계

###  클러스터 구성
- Master Node (1대): kube-apiserver, scheduler, etcd 등 제어 플레인
- Worker Node (2대): 실제 서비스 파드를 배포 및 실행
- CNI: Calico
- Ingress Controller: NGINX
- Load Balancer: ALB + Ingress 연계

### 주요 서비스 배포 계획

| 서비스 | 배포 위치 | 리플리카 수 | 전략 |
|--------|-----------|-------------|------|
| gateway (Spring) | worker1,2 | 2 | Blue-Green 배포 |
| news-service | worker1 | 1 | API 기반 수집 및 agent화 |
| scenario-service | worker2 | 1 | FastAPI + GCP Colab/VM 호출 |
| image-service | worker2 | 1 | Stable Diffusion 이미지 생성 (GPU) |
| auth-service | worker1 | 1 | 소셜 로그인 관리 |
| user-service | worker1 | 1 | 사용자 데이터 관리 |
| comic-service | worker1 | 1 | 4컷 만화 조합 및 S3 업로드 |
| comment-service | worker1 | 1 | 댓글 기능 관리 |
| like-service | worker1 | 1 | 좋아요 기능 (Redis + DB) |
| search-service | worker2 | 1 | Elasticsearch 기반 검색 기능 |
| ai-artist-service | worker1 | 1 | AI 작가 목록 및 구독 관리 |
| notification-service | worker2 | 1 | 메일, 카톡, 웹 알림 전송 |
| redis / kafka | worker1,2 | 각 2 | Helm 차트(StatefulSet 구성) |
| postgresql | worker2 | 1 | StatefulSet + PVC 구성 |


###  스케일링 전략
- metrics-server + HPA 사용
- 트래픽 급증 시 자동으로 파드 수 증가
- 특정 서비스는 수동 스케일 조절도 가능

###  배포 자동화
- Helm Chart로 서비스별 배포 자동화
- ArgoCD로 GitOps 방식 배포 적용

---

## 3. 구성도 및 기술 명세

###  전체 아키텍처
![mvp-5단계 아키텍처](https://github.com/user-attachments/assets/3a17d087-40a7-42f7-8949-929c850e18d4)


###  kubeadm 명령 예시

```bash
# Master Node
kubeadm init --pod-network-cidr=192.168.0.0/16

# Worker Node
kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

### Deployment 예시 (scenario-generator)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scenario-generator
spec:
  replicas: 2
  selector:
    matchLabels:
      app: scenario-generator
  template:
    metadata:
      labels:
        app: scenario-generator
    spec:
      containers:
      - name: generator
        image: gcr.io/my-ai/scenario:latest
        ports:
        - containerPort: 8000
        env:
        - name: LLM_API_URL
          value: "https://llm-server.gcp"
```
## 4. MSA 구조 설계


### 4.1. 서비스 분리 기준

- 기능별로 독립된 역할을 수행하도록 서비스를 분리합니다.
- 특히 부하가 큰 AI 관련 처리 (LLM, Stable Diffusion)는 별도 관리하여 스케일링 및 장애 격리를 목표로 합니다.


서비스명 | 주요 기능 | 비고
-- | -- | --
news-service | 뉴스 수집, 뉴스 기사 선택 기능, 기사 메타데이터 관리 | API 기반 수집 및 agent화
scenario-service | 시나리오 생성 (LLM), 뉴스 요약 및 4컷 구성 | FastAPI + GCP Colab/VM 호출
image-service | Stable Diffusion 기반 만화 이미지 생성, 썸네일 생성, 이미지 리사이징 | GPU 리소스 필요
auth-service | 소셜 로그인 (Kakao), 회원가입, 회원 탈퇴, 회원 정보 수정, 개인정보 처리방침 | JWT 발급/검증, 카카오 OAuth 연동
user-service | 사용자 데이터 관리 (최근 본 만화, 북마크, 구독, 알림 설정 등) |  
comic-service | 4컷 만화 조합/저장, AI 작가 스타일 적용, 공유 기능 | S3 업로드/저장
comment-service | 댓글 작성, 수정, 삭제, 좋아요 기능 |  
like-service | 만화 좋아요, 댓글 좋아요 처리 | Redis 또는 DB 캐싱 고려
search-service | 게시물 검색, 키워드 구독, 카테고리 확장, 검색 고도화 | Elasticsearch 고려 가능
ai-artist-service | AI 작가 관리 (등록, 수정, 구독, 상세페이지 제공) | 작가별 스타일, 만화 목록 관리
notification-service | 알림 기능 (메일, 웹 알림, 카카오톡 알림) | SNS, WebSocket


---

### 4.2. 서비스 간 통신 방법

구분 | 통신 방식
-- | --
Gateway → 각 서비스 호출 | REST API (HTTP/HTTPS)
내부 비동기 호출 (ex. 시나리오 작성 완료 → 이미지 생성 트리거) | Kafka 메시지 큐
알림 전송 | 내부 이벤트 큐 (Kafka or Redis Streams)
실시간 기능 (ex. 현재 시청자 수) | WebSocket, Redis pub/sub
검색 기능 | REST API → Elasticsearch 서버


---

### 4.3. 공통 요소 관리

| 요소 | 처리 방법 |
|------|-----------|
| 인증(Authentication) | gateway-service에서 JWT 발급 및 검증 |
| 로깅 | 서비스별 로컬 로그 → Fluentd 수집 예정 |
| 모니터링 | Prometheus + Grafana 계획 |
| 공통 모델 | 최소화 (ex: user-id 정도만 공유) |

---

### 4.4. 데이터베이스 설계 방침

서비스 | 데이터베이스
-- | --
news-service | PostgreSQL
scenario-service | Kafka queue + metadata in PostgreSQL
image-service | S3 storage + metadata in PostgreSQL
auth-service | PostgreSQL
user-service | PostgreSQL
comic-service | PostgreSQL
comment-service | PostgreSQL
like-service | Redis (빠른 읽기/쓰기) + PostgreSQL
search-service | Elasticsearch
ai-artist-service | PostgreSQL
notification-service | PostgreSQL + External APIs (SNS/Firebase)


---

### 4.5. 트래픽 흐름 및 API Gateway 구성
(Client)

  ↓

[CloudFront + ALB]

  ↓

[gateway-service]

  ├──> auth-service (로그인, 탈퇴)

  ├──> user-service (최근 본 만화, 북마크, 구독)

  ├──> news-service (뉴스 수집, 기사 선택)

  ├──> scenario-service (시나리오 작성)

  ├──> image-service (컷별 이미지 생성)

  ├──> comic-service (4컷 만화 조합, AI 작가 스타일)

  ├──> comment-service (댓글 작성/좋아요)

  ├──> like-service (좋아요 기능)

  ├──> search-service (게시물/키워드 검색)

  ├──> ai-artist-service (AI 작가 구독, 상세 페이지)

  └──> notification-service (메일, 웹, 카톡 알림)



- Gateway가 모든 API 요청을 받아서 적절한 서비스로 라우팅합니다.

- Kafka를 통해 생성요청 및 비동기 처리를 큐에 분산합니다.

---

### 4.6. 에러 핸들링 및 장애 복구 전략

| 유형 | 대응 방법 |
|------|-----------|
| 개별 서비스 장애 | Kubernetes 재스케줄링 + Gateway에서 fallback 응답 |
| AI 서버 응답 지연 | Kafka 큐 적재 후 비동기 처리 |
| DB 장애 | DB 이중화 (RDS Multi-AZ 또는 복제 구성 고려) |
| 트래픽 급증 | HPA로 Pod 자동 확장 |

---

### 4.7. 배포 및 운영 전략

| 항목 | 방법 |
|------|------|
| 배포 자동화 | Helm Chart 기반 배포 자동화 |
| GitOps | ArgoCD로 Git 기반 지속적 배포 운영 |
| 무중단 배포 | Deployment Rolling Update 사용 |
| 장애 대응 | Node 다운 시 자동 Failover |

---

## 5. 장애 시나리오 예시

### 🧪 워커 노드 장애 시
- 예: `worker-node-1`에서 `user-service`, `redis` 등이 실행 중인 상태에서 장애 발생
- Kubernetes의 ReplicaSet이 파드의 상태를 감지하여, 해당 파드를 `worker-node-2`로 자동 재배포
- 서비스는 무중단으로 유지되며, 외부 트래픽은 ALB 및 Ingress를 통해 자동으로 새 파드로 라우팅됨
- 클러스터 상태는 `kubectl get pods -o wide` 명령으로 확인 가능

### 🧪 Blue-Green 배포 시
- 새로운 버전의 Docker 이미지가 GitHub 저장소에 푸시되면 ArgoCD가 이를 감지
- Helm Chart를 기준으로 새로운 버전 파드를 별도의 **Blue 환경**에 배포
- Blue 환경 파드가 정상 기동 및 헬스체크를 통과하면, ALB(Target Group)를 Green 환경에서 Blue 환경으로 전환
- ALB 전환 완료 후 기존 Green 환경은 유지되므로 롤백이 필요할 경우 빠르게 복구 가능
- 무중단 배포가 이루어지며, 문제가 발견되면 ALB를 다시 Green으로 되돌려 롤백 수행
- 배포 상태 및 헬스체크는 ArgoCD UI 또는 `kubectl get pods`/`kubectl describe` 명령어로 확인 가능

---

## 6. 결론 및 한계

### ✅ 장점
- **유연한 클러스터 운영**: EC2 기반에서 필요한 서비스만 배치해 유연한 운영 가능
- **확장성 확보**: HPA 및 ReplicaSet 기반으로 트래픽 증가 대응
- **서비스 복원력**: Pod 장애/노드 장애 시 자동 재시작 및 재스케줄링으로 서비스 안정성 향상
- **배포 자동화**: Helm + ArgoCD 기반 GitOps 방식으로 반복 가능하고 신뢰성 높은 배포 구조 구현

### ⚠️ 한계 및 고려 사항
| 항목 | 설명 |
|------|------|
| **수동 설정의 복잡도** | 인증서 갱신, 클러스터 업그레이드, 워커 노드 추가 등 kubeadm 사용 시 수작업 필요 |
| **스토리지 구성** | EBS 또는 hostPath 기반의 로컬 스토리지 구성 시 가용성/이중화 고려 필요 |
| **쿠버네티스 이해도 요구** | 초기 진입 장벽이 높은 편으로, 운영 인력의 Kubernetes 이해도가 중요 |
| **모니터링/로깅 미구현 시 한계** | Prometheus/Grafana, EFK/ELK 스택 등의 도입 없이는 운영 가시성 낮음 |

---

