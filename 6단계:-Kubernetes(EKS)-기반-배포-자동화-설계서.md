# 6단계: Kubernetes(EKS) 기반 배포 자동화

## 1. Kubernetes(EKS) 도입 필요성 결정

### 기존 kubeadm 기반 한계

| 항목 | 설명 |
|------|------|
| 운영 자동화 부족 | 수동으로 마스터/워커노드 관리, 인증서 갱신 필요 |
| 인프라 확장 어려움 | EC2 노드 추가 및 조정에 수작업 필요 |
| 부하 대응 한계 | 노드 오토스케일링과 헬스체크 기능이 미흡 |
| 네임스페이스 및 롤 기반 접근제어(RBAC) 구성 복잡 | 별도 설계 및 관리 인프라 필요 |

### EKS 전환 기대 효과

| 항목 | 기대 효과 |
|------|------------|
| 관리형 Kubernetes | 마스터 노드 운영 부담 제거, 안정적 제어 플레인 제공 |
| 클러스터 자동 복구 | Control Plane 이중화 및 고가용성 |
| Node Group 오토스케일링 | EC2 Auto Scaling과 연계 가능 |
| IAM 연동 | Pod 단위 IAM 권한 제어 (IRSA) |
| AWS 인프라 통합 | ALB, EBS, S3 등과의 네이티브 통합 용이 |

---

## 2. 쿠버네티스 배포 아키텍처 설계 (EKS 기반)

### 클러스터 구성

| 구성 요소 | 설정 |
|-----------|------|
| 클러스터 수 | dev 클러스터 1개, prod 클러스터 1개 |
| 노드 구성 | 컨트롤 플레인: AWS 관리형, 워커노드: EC2 Auto Scaling Group |
| 노드 수 | 각 클러스터 워커노드 3개 (Blue/Green 배포 대응) |
| 네임스페이스 전략 | `prod-blue`, `prod-green`, `dev` 네임스페이스 분리 |
| 네트워크 | VPC 내부 프라이빗 서브넷에 EKS 클러스터 배포 |
| 인그레스 | AWS ALB Ingress Controller 사용, 퍼블릭 서브넷에 위치 |
| Storage | EBS CSI Driver 기반의 PVC 사용 |
| Config/Secret 관리 | ConfigMap, Secret 리소스 사용 (ArgoCD로 버전 관리) |

---

## 3. Kubernetes 리소스 명세

### 서비스별 리소스 요약

| 서비스명 | 네임스페이스 | 리소스 | Replica 수 | 리소스 요청/제한 | Auto Scaling |
|----------|---------------|--------|------------|------------------|--------------|
| gateway-service | prod-blue / prod-green | Deployment | 2 | 500m / 1Gi | HPA 설정 |
| news-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | - |
| user-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | - |
| scenario-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | - |
| image-service | prod-blue / prod-green | Deployment | 1 | 500m / 2Gi (GPU 서버 외부 연동) | - |
| comic-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | - |
| redis | redis | StatefulSet | 1 | 300m / 512Mi | - |
| kafka | kafka | StatefulSet | 1 | 300m / 1Gi | - |
| postgresql | postgresql | StatefulSet | 1 | 500m / 2Gi | - |
| search-service | prod-blue / prod-green | Deployment | 1 | 500m / 1Gi | - |
| notification-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | - |

---

### 예시 리소스 정의 (HPA 포함)

````yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: gateway-hpa
  namespace: prod-blue
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: gateway-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
````

## 4. GitOps 및 배포 자동화 구성

### ArgoCD 기반 GitOps 배포

| 항목 | 내용 |
|------|------|
| 배포도구 | ArgoCD, 프라이빗 서브넷 워커노드에서 실행 |
| 배포 전략 | Helm Chart 기반, Namespace 별 Application 정의 |
| Git 레포 구조 | 서비스별 `/charts/<서비스명>/` 폴더 구조 유지 |
| 동작 방식 | Git 변경 → ArgoCD 감지 → 클러스터 적용 (자동 Sync) |
| Web UI 접근 | bastion host를 통해 제한적 접근 또는 port-forward 방식 |

---

### Blue-Green 전략 연계

| 항목 | 내용 |
|------|------|
| 파드 운영 방식 | `prod-blue`와 `prod-green` 네임스페이스에 각각 배포 |
| 트래픽 전환 방식 | ALB Target Group을 Ingress Annotation으로 전환 |
| 롤백 시나리오 | 문제 발생 시 ALB를 다시 Green Target으로 복귀 |
| 모니터링 후 전환 | Prometheus 헬스체크를 기반으로 전환 여부 결정 |

---

### GitOps 적용 흐름 예시

```plaintext
[개발자 Git Push]
    ↓
[GitHub Repository]
    ↓
[ArgoCD 자동 감지]
    ↓
[Helm Chart 적용 → EKS 클러스터 업데이트]
    ↓
[prod-green or prod-blue 네임스페이스 반영]
    ↓
[Ingress Target 전환 → 무중단 서비스 제공]
```

---

### ArgoCD Application 예시

````yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gateway-service-blue
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/my-org/my-repo'
    targetRevision: main
    path: charts/gateway-service
    helm:
      valueFiles:
        - values-blue.yaml
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: prod-blue
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
````

## 5. 부하테스트 & 실시간 모니터링

### 부하테스트 구성

| 항목 | 내용 |
|------|------|
| 부하테스트 도구 | k6 또는 The Grinder 사용 |
| 테스트 대상 | Ingress → gateway-service → MSA 전체 흐름 부하 |
| 테스트 시나리오 | 로그인, 게시물 조회, 만화 생성 요청 등 다양한 API 호출 시뮬레이션 |
| 분산 부하 테스트 | k6 Cloud 또는 여러 EC2 인스턴스 활용 |

---

### 모니터링 구성

| 구성 요소 | 역할 |
|------------|------|
| Prometheus | Kubernetes 메트릭 수집 (CPU, 메모리, 네트워크, 요청 지표) |
| Grafana | Prometheus 데이터를 실시간 대시보드로 시각화 |
| Alertmanager | 임계치 초과 시 알람 트리거 |
| Discord Webhook | Alertmanager로부터 실시간 경고 수신 |

---

### 부하테스트 + 모니터링 전체 흐름

```plaintext
[부하 발생 (k6/Grinder)]
    ↓
[서비스(Pod) 부하 증폭]
    ↓
[Prometheus 메트릭 수집]
    ↓
[Grafana 대시보드 실시간 모니터링]
    ↓
[Alertmanager 알람 발송]
    ↓
[Discord 채널 실시간 알림 도착]
```

---

### Discord 알림 설정 (Alertmanager config 예시)

```yaml
receivers:
- name: 'discord-notifications'
  webhook_configs:
  - url: 'https://discord.com/api/webhooks/{your-webhook-id}/{your-webhook-token}'
    send_resolved: true
route:
  receiver: 'discord-notifications'
  group_wait: 10s
  group_interval: 5m
  repeat_interval: 3h
```

- **group_wait**: 처음 알람 그룹을 모을 때 기다리는 시간 (10초 동안 유사 알람 묶음)
- **group_interval**: 동일 그룹 알람 간 최소 간격 (5분마다 한번씩 묶어서 알림)
- **repeat_interval**: 같은 알람 반복 전송 주기 (3시간마다 반복 전송)

---

### 부하 테스트 시 주요 모니터링 지표

| 지표 항목 | 모니터링 이유 |
|-----------|---------------|
| CPU 사용률 | 부하 시 과부하 여부 확인 |
| 메모리 사용률 | 메모리 누수/부족 여부 체크 |
| HTTP Request Rate | 요청량 정상 증가 확인 |
| HTTP Error Rate (5xx) | 서비스 오류 감지 (서버 내부 문제 탐지) |
| Response Latency (p95, p99) | 응답 속도 SLA 유지 여부 확인 (지연 감지) |

---

## 6. 결론 및 기대 효과

### 종합 결론

| 항목 | 기대 효과 |
|------|------------|
| EKS 도입 | 클러스터 운영 자동화, 고가용성, AWS 서비스 통합 |
| GitOps 적용 | 모든 배포 이력 관리, 배포 안정성 강화 |
| Blue-Green 무중단 배포 | 신규 버전 배포 시 무중단 서비스 제공 및 롤백 용이 |
| 부하테스트 구축 | 시스템의 최대 처리량 및 한계점 조기 파악 가능 |
| 모니터링 및 알람 연동 | 문제 발생 시 빠른 탐지 및 대응 체계 확립 |
| Discord 실시간 알림 | 운영팀과 개발팀의 빠른 인지 및 협업 지원 |

---

### 향후 계획 및 고려사항

| 항목 | 고려사항 |
|------|-----------|
| 노드 오토스케일링 최적화 | 부하에 따라 노드 수 동적 증가/감소 설정 |
| Helm Chart 고도화 | Helm Values.yaml 분리 및 재사용성 강화 |
| CI/CD 통합 | GitHub Actions와 ArgoCD 통합으로 풀파이프라인 구축 |
| 모니터링 세분화 | 서비스별 별도 대시보드 및 Alert Rule 세분화 |
| 보안 강화 | Secret 암호화, Pod Security Policy, NetworkPolicy 적용 |

---
