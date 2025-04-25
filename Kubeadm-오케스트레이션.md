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
| 배포 자동화 미흡 | Rolling Update, Blue-Green 불가 |

### Kubeadm 도입 기대 효과
- 노드 장애 대응: ReplicaSet 및 Self-healing 기능으로 자동 복구
- 무중단 배포: Rolling Update, ArgoCD 기반 자동화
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

###  주요 서비스 배포 계획
| 서비스 | 배포 위치 | 리플리카 수 | 전략 |
|--------|-----------|-------------|------|
| gateway (Spring) | worker1,2 | 2 | Rolling Update |
| user-service | worker1 | 1 | DB 연동 |
| news-scraper | worker1 | 1 | Kafka consumer |
| scenario-generator | worker2 | 1 | GCP Colab or VM 호출 |
| image-generator | worker2 | 1 | GCP Colab or VM 호출 |
| comic-assembler | worker1 | 1 | S3 업로드 |
| redis / kafka | worker1 | 1 | Helm 차트 |
| postgresql | worker2 | 1 | StatefulSet + PVC |

###  스케일링 전략
- metrics-server + HPA 사용
- 트래픽 급증 시 자동으로 파드 수 증가
- 특정 서비스는 수동 스케일 조절도 가능

###  배포 자동화
- Helm Chart로 서비스별 배포 자동화
- ArgoCD로 GitOps 방식 배포 적용

---

## 3. 구성도 및 기술 명세

###  클러스터 구조 다이어그램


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
## 4. 장애 시나리오 예시

### 🧪 워커 노드 장애 시
- 예: `worker-node-1`에서 `user-service`, `redis` 등이 실행 중인 상태에서 장애 발생
- Kubernetes의 ReplicaSet이 파드의 상태를 감지하여, 해당 파드를 `worker-node-2`로 자동 재배포
- 서비스는 무중단으로 유지되며, 외부 트래픽은 ALB 및 Ingress를 통해 자동으로 새 파드로 라우팅됨
- 클러스터 상태는 `kubectl get pods -o wide` 명령으로 확인 가능

### 🧪 롤링 업데이트 시
- 새로운 버전의 Docker 이미지가 GitHub 저장소에 푸시되면 ArgoCD가 이를 감지
- 변경된 이미지 태그가 반영된 Helm chart를 기준으로 Deployment가 순차적으로 업데이트됨
- 기존 파드는 점진적으로 종료되고, 새 버전 파드가 순서대로 올라오며 **무중단 배포**가 이루어짐
- `kubectl rollout status deployment/<app-name>` 명령어로 진행 상태 확인 가능

---

## 5. 결론 및 한계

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

