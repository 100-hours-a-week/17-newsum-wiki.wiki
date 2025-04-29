# 6단계: Kubernetes(EKS) 기반 배포 자동화

## 1. Kubernetes(EKS) 설계 설명 및 타당성

### 1.1. Kubeadm 대비 추가로 충족해야 할 요구사항

우리 서비스는 다수의 마이크로서비스(MSA)로 구성되어 있으며, 실시간 뉴스 기반 콘텐츠 생성, AI 모델 연동, 사용자 상호작용 처리 등 **복잡하고 빠른 배포 주기와 유연한 확장성**이 요구됩니다. 기존 Kubeadm 기반 클러스터로는 다음과 같은 한계가 존재했습니다:

| 기존 Kubeadm 한계 | 추가 요구사항 | Kubernetes(EKS)로 해결 |
|--------------------|----------------|--------------------------|
| 수동 클러스터 관리 | 클러스터 제어 플레인 자동 운영 | EKS는 마스터 노드 관리 및 유지보수 자동화 |
| 수동 인증서 갱신 | 보안 인증 자동화 | EKS가 인증서와 컨트롤 플레인 보안 자동 갱신 |
| 노드 수 수동 증설 | 오토스케일링 | Managed Node Group + Cluster AutoScaler 도입 |
| Blue-Green 배포 복잡성 | 무중단 배포 전략 도입 | ALB + Ingress + Namespace로 Blue/Green 전환 구성 |
| 서비스 증가로 YAML 관리 어려움 | GitOps 기반 통합 배포 | ArgoCD로 Helm Chart 기반 배포 자동화 |
| 모니터링 체계 미비 | 부하/장애 모니터링 + 알림 | Prometheus + Grafana + Alertmanager + Discord 연동 |

---

### 1.2. Kubernetes 리소스 구성 선택 및 의사결정 근거

| 리소스 | 선택 이유 |
|--------|----------|
| **Deployment** | 대부분의 stateless 백엔드 서비스에 적합하여 기본 배포 리소스로 선택 (gateway, news 등) |
| **StatefulSet** | Redis, Kafka, PostgreSQL 등 상태 유지가 필요한 서비스에 안정적 ID 및 스토리지 보장 |
| **HorizontalPodAutoscaler (HPA)** | gateway-service 등에 대해 CPU 사용률 기반 Pod 수 자동 조정 |
| **Namespace(prod-blue/green/dev)** | 배포 환경 구분 및 Blue-Green 전략 실현을 위한 논리적 분리 수단 |
| **Ingress + ALB** | 서비스 진입점을 단일화하면서 Target Group 전환으로 트래픽 이동 제어 |
| **ConfigMap/Secret** | 서비스 설정값과 인증정보를 별도 리소스로 관리하여 보안 및 유지보수 편의성 확보 |

---

### 1.3. Kubernetes 도입 효과 및 설계 요약

- **EKS 관리형 제어 플레인**을 통해 운영 복잡도를 획기적으로 감소시켰으며, 안정성과 가용성을 확보했습니다.
- **Namespace 기반 Blue-Green 배포** 전략을 사용하여 **배포 중단 없이** 버전 전환 및 롤백이 가능해졌습니다.
- **ArgoCD 기반 GitOps** 체계로 Helm Chart를 이용한 통합 버전 관리 및 배포가 가능해졌습니다.
- **HPA + Node AutoScaler**를 통해 트래픽 급증 시 자동으로 자원을 확장하여 **서비스 안정성**을 확보했습니다.
- **모니터링 체계**를 Prometheus + Grafana + Alertmanager로 구성하고, **Discord로 알림 연동**하여 운영 대응 속도를 높였습니다.

---

### 요약

> EKS 전환을 통해, 우리 서비스가 가진 **다수의 마이크로서비스 구조**, **고빈도 업데이트**, **트래픽 급등**, **무중단 운영 요구사항**을 충족할 수 있게 되었으며, GitOps 기반으로 관리 효율성과 배포 안정성을 함께 강화할 수 있습니다.


---

## 2. 쿠버네티스 배포 아키텍처 설계 (EKS 기반)
### 아키텍처 다이어그램

![mvp-6단계 아키텍처](https://github.com/user-attachments/assets/e048e9fa-d758-4097-b0d6-a5a8547b54f9)


### 클러스터 구성

| 구성 요소 | 설정 |
|-----------|------|
| 클러스터 수 | dev 클러스터 1개, prod 클러스터 1개 |
| 노드 구성 | Control Plane: AWS 관리형, Worker: EC2 |
| 노드 수 | dev 2개, prod 6개 (AZ 2개에 각각 3개, Blue/Green 배포 대응) |
| 네임스페이스 전략 | dev, prod-blue, prod-green |
| 네트워크 | VPC 내 private subnet 구성 (NATGW 통신) |
| Ingress 구성 | AWS ALB Ingress Controller (pod 형태, private subnet) + ALB (public subnet) |
| Storage | EBS CSI Driver 기반 PVC |
| Config/Secret | ArgoCD로 GitOps 버전 관리 |

---

## 3. Kubernetes 리소스 명세

### 서비스별 리소스 요약 (prod 기준)

| 서비스명 | 네임스페이스 | 리소스 | Replica 수 | 요청/제한 | Auto Scaling |
|----------|---------------|--------|------------|-------------|--------------|
| gateway-service | prod-blue / prod-green | Deployment | 2 | 500m / 1Gi | ✅ |
| news-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | ❌ |
| user-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | ❌ |
| scenario-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | ❌ |
| image-service | prod-blue / prod-green | Deployment | 1 | 500m / 2Gi | ❌ |
| comic-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | ❌ |
| search-service | prod-blue / prod-green | Deployment | 1 | 500m / 1Gi | ❌ |
| notification-service | prod-blue / prod-green | Deployment | 1 | 300m / 512Mi | ❌ |
| redis | prod-blue / prod-green | StatefulSet | 1 | 300m / 512Mi | ❌ |
| kafka | prod-blue / prod-green | StatefulSet | 1 | 300m / 1Gi | ❌ |
| postgresql | prod-blue / prod-green | StatefulSet | 1 | 500m / 2Gi | ❌ |

---

### HPA 예시 (gateway-service)

```yaml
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
```

<h2 data-start="3411" data-end="3435" class="">4. GitOps 및 배포 자동화 구성</h2>
<h3 data-start="3437" data-end="3450" class="">ArgoCD 구조</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

항목 | 구성
-- | --
실행 위치 | dev/prod 각각 프라이빗 서브넷의 워커노드 pod로 배포
접근 방식 | port-forward 또는 Bastion Host
배포 방식 | Namespace 단위 Application 정의 + Helm Chart
Git 연동 | GitHub Push 감지 → 자동 배포 (Sync)
모니터링 | ArgoCD UI에서 상태 확인 (Sync/OutOfSync)


```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gateway-service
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
```

### 배포 흐름
```plaintext
개발자 Git Push
 → GitHub
 → ArgoCD 감지
 → Helm Chart → EKS 배포
 → blue-green namespace 분기
 → ALB Ingress 통해 전환
```

## 5. 모니터링 및 부하테스트 구성

### 모니터링 구성 (prod만 적용)

| 구성 요소      | 역할                                      |
|----------------|-------------------------------------------|
| Prometheus     | EKS 클러스터의 메트릭 수집               |
| Grafana        | Prometheus 데이터를 기반으로 시각화      |
| Alertmanager   | 정의된 알림 조건에 따라 경고 전송        |
| Discord Webhook| Alertmanager와 연동된 실시간 알림 채널 |

- 모니터링 구성 요소는 `prod` VPC의 프라이빗 서브넷 내부에 위치한 워커노드에서 실행됩니다.
- Discord Webhook 전송은 NAT Gateway를 통해 외부로 통신합니다.

---

### 부하 테스트

| 항목            | 구성 설명                                      |
|-----------------|-------------------------------------------------|
| 도구            | k6 또는 The Grinder                             |
| 실행 위치       | 외부 EC2 인스턴스 또는 Cloud 기반 환경          |
| 테스트 대상     | ALB → Ingress → gateway-service → MSA 전체 흐름 |
| 주요 시나리오   | 로그인, 뉴스 조회, 만화 생성 요청 등 다양한 API 시뮬레이션 |
| 목적            | 서비스 병목 지점 식별, 최대 처리량 측정, Auto Scaling 동작 확인 |

---

### Discord 알림 설정 (Alertmanager 설정 예시)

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

* group_wait: 동일한 경고 묶음을 기다리는 시간 (예: 10초)

* group_interval: 같은 그룹 내 경고 전송 간격 (예: 5분)

* repeat_interval: 같은 경고 반복 전송 간격 (예: 3시간)

<h3 data-start="1408" data-end="1428" class="">부하테스트 + 모니터링 흐름도</h3>

```plaintext
[부하 발생 (k6 / Grinder)]
    ↓
[서비스(Pod) 부하 증가]
    ↓
[Prometheus 메트릭 수집]
    ↓
[Grafana 대시보드에서 시각화]
    ↓
[Alertmanager 알림 트리거]
    ↓
[Discord로 실시간 경고 전달]
```

</span></span></code></div></div></pre>
<hr data-start="1602" data-end="1605" class="">
<h3 data-start="1607" data-end="1630" class="">부하 테스트 시 주요 모니터링 지표</h3>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">

지표 항목 | 모니터링 이유
-- | --
CPU 사용률 | Auto Scaling 필요 여부 및 부하 발생 탐지
메모리 사용률 | 리소스 부족, 메모리 누수 문제 탐지
HTTP Request Rate | 정상 요청 흐름 및 처리량 확인
HTTP Error Rate (5xx) | 서버 오류 및 장애 탐지
Response Latency (p95) | 평균적인 응답 속도 외 SLA 유지 상태 확인
Response Latency (p99) | 예외적으로 느린 요청 탐지

</div></div>

## 6. 결론 및 기대 효과

### 종합 결론

| 항목 | 기대 효과 |
|------|-----------|
| EKS 도입 | 클러스터 운영 자동화, 고가용성, AWS 서비스 통합 |
| GitOps 적용 | 모든 배포 이력 관리, 배포 안정성 강화 |
| Blue-Green 무중단 배포 | 신규 버전 배포 시 무중단 서비스 제공 및 롤백 용이 |
| 부하테스트 구축 | 시스템의 최대 처리량 및 병목 지점 조기 파악 가능 |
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
| 비용 최적화 | NAT Gateway 최적 구성, 모니터링 리소스 슬림화 고려 |
| 데이터베이스 이중화 | prod 환경 PostgreSQL Master-Slave 구성 유지 및 개선 검토 |
| GCP 연동 안정화 | GCP 기반 API 호출 및 통신 최적화 방안 지속 개선 |

---

## 추가 참고사항

- EKS 클러스터는 퍼블릭 액세스를 차단하고, 관리용 접속은 Bastion Host 또는 VPN을 통한 포트포워딩 방식을 사용합니다.
- ALB는 Route 53 도메인에 연결되어 있으며, `prod`는 `newsum.com`, `dev`는 `dev.newsum.com` 도메인으로 분기됩니다.
- 부하테스트는 별도 EC2 또는 외부 툴을 활용하여, 주기적으로 서비스 성능 점검 및 용량 계획에 반영합니다.
- Prometheus, Grafana, Alertmanager는 prod 프라이빗 서브넷에 배포되며, 모니터링 메트릭 수집은 EKS 클러스터 전체를 대상으로 진행합니다.
- Discord Webhook 알림은 NAT Gateway를 경유하여 발송되며, 모니터링 이상 탐지 시 즉각 알림이 가능합니다.
