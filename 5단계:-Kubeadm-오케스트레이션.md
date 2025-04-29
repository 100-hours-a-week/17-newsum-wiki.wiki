# Kubeadm 오케스트레이션

## 1. Kubeadm 도입 필요성 평가

### 현재 운영 방식
- EC2 인스턴스에 직접 Docker 기반으로 컨테이너를 배포
- 서비스별 컨테이너를 수동으로 띄우고 관리
- 단일 호스트 장애 발생 시 전체 서비스 중단 위험

### 기존 문제점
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

### 클러스터 구성
- Master Node (1대): kube-apiserver, scheduler, etcd 등 제어 플레인
- Worker Node (3대): 실제 서비스 파드를 배포 및 실행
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

### 스케일링 전략
- metrics-server + HPA 사용
- 트래픽 급증 시 자동으로 파드 수 증가
- 특정 서비스는 수동 스케일 조절도 가능

### 배포 자동화
- Helm Chart로 서비스별 배포 자동화
- ArgoCD로 GitOps 방식 배포 적용
- Blue-Green 배포 전략 사용

---

## 3. 구성도 및 기술 명세

### 전체 아키텍처

![mvp-5단계 아키텍처 (3)](https://github.com/user-attachments/assets/633eebb9-f3e4-4bd8-bda2-952742d4e920)


### kubeadm 명령 예시

````bash
# Master Node
kubeadm init --pod-network-cidr=192.168.0.0/16

# Worker Node
kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
````

#### Deployment 예시 (scenario-generator)

````yaml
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
````

## 4. MSA 구조 설계

### 4.1. 서비스 분리 기준

| 서비스명 | 주요 기능 | 비고 |
|:---------|:----------|:-----|
| news-service | 뉴스 수집, 기사 메타데이터 관리 | API 기반 agent화 |
| scenario-service | 4컷 시나리오 생성 (LLM) | GCP Colab 연동 |
| image-service | 만화 이미지 생성 및 리사이징 | GPU 서버 필요 |
| auth-service | 소셜 로그인, 회원관리 | JWT 인증 |
| user-service | 최근 본 만화, 북마크, 구독 관리 | |
| comic-service | 만화 조합, AI 작가 스타일 적용 | |
| comment-service | 댓글 관리 | |
| like-service | 좋아요 기능 관리 | Redis 활용 가능 |
| search-service | 게시물/키워드 검색 | Elasticsearch 사용 |
| ai-artist-service | AI 작가 구독 및 목록 제공 | |
| notification-service | 메일, 웹, 카톡 알림 전송 | SNS/Firebase 연동 |

---

### 4.2. 서비스 간 통신 방법

| 구분 | 통신 방식 |
|:-----|:----------|
| Gateway → 각 서비스 호출 | REST API (HTTP/HTTPS) |
| 내부 비동기 호출 | Kafka 메시지 큐 |
| 알림 전송 | Kafka / Redis Streams |
| 실시간 기능 | WebSocket, Redis pub/sub |
| 검색 기능 | Elasticsearch API 호출 |

---

### 4.3. 공통 요소 관리

| 요소 | 처리 방법 |
|------|-----------|
| 인증(Authentication) | gateway-service에서 JWT 발급 및 검증 |
| 로깅 | Fluentd 수집 (또는 Fluent Bit 고려 가능) |
| 모니터링 | Prometheus + Grafana |
| 공통 모델 최소화 | user-id 정도만 공유 |

---

### 4.4. 데이터베이스 설계 방침

| 서비스 | 데이터베이스 |
|:--------|:-------------|
| news-service | PostgreSQL |
| scenario-service | Kafka queue + metadata in PostgreSQL |
| image-service | S3 storage + metadata in PostgreSQL |
| auth-service | PostgreSQL |
| user-service | PostgreSQL |
| comic-service | PostgreSQL |
| comment-service | PostgreSQL |
| like-service | Redis + PostgreSQL |
| search-service | Elasticsearch |
| ai-artist-service | PostgreSQL |
| notification-service | PostgreSQL + 외부 API |

---

### 4.5. 트래픽 흐름 및 API Gateway 구성

```plaintext
(Client)
  ↓
[CloudFront + ALB]
  ↓
[gateway-service]
  ├──> auth-service
  ├──> user-service
  ├──> news-service
  ├──> scenario-service
  ├──> image-service
  ├──> comic-service
  ├──> comment-service
  ├──> like-service
  ├──> search-service
  ├──> ai-artist-service
  └──> notification-service
```

### 4.7. 배포 및 운영 전략

| 항목 | 방법 |
|------|------|
| 배포 자동화 | Helm Chart 기반 배포 |
| GitOps | ArgoCD 통한 Git 기반 지속적 배포 |
| 무중단 배포 | Deployment **Blue-Green** 방식 |
| 장애 대응 | Node 다운 시 자동 Failover |

---

## 5. 장애 시나리오 예시

### 워커 노드 장애 시
- Kubernetes의 ReplicaSet이 파드 상태를 감지하여 다른 워커노드로 자동 재배포
- 무중단 유지 (Ingress, ALB를 통한 라우팅 유지)

### Blue-Green 배포 시
- 새로운 버전의 파드를 별도 Blue 환경에 배포
- 헬스체크 통과 후 ALB Target Group을 Green → Blue로 전환
- 롤백 시 ALB Target Group을 Green으로 다시 전환
- 모든 과정은 무중단으로 수행
- ArgoCD UI 또는 `kubectl get pods`, `kubectl describe` 명령어로 상태 확인 가능

---

## 6. 결론 및 한계

### 장점
- 유연한 클러스터 운영 (EC2 고정)
- 트래픽 급증 대응 가능 (HPA 기반 Pod 오토스케일링)
- 무중단 배포 (Blue-Green + ALB 스위칭)
- GitOps 기반 신뢰성 높은 배포 프로세스

### 한계 및 고려사항
| 항목 | 설명 |
|------|------|
| 수동 설정 부담 | kubeadm 기반 수작업 유지보수 필요 (인증서 갱신, 클러스터 업그레이드 등) |
| 스토리지 복구 전략 필요 | EBS 장애 발생 시 데이터 복구를 위한 복제/스냅샷 전략 필수 |
| 쿠버네티스 운영 난이도 | 초기 진입 장벽 높음, 운영 인력 Kubernetes 이해도 필수 |
| 모니터링/로깅 미구현 시 한계 | Prometheus, Fluent Bit/Fluentd, Grafana 스택 도입 필요 |

---
