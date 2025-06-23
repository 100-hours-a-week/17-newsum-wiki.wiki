<h3>1. <strong>ALB 생성 (퍼블릭 서브넷 대상)</strong></h3>
<ul>
<li>
<p><strong>서브넷</strong>: <code>prod-public-subnet-a</code>, <code>prod-public-subnet-b</code></p>
</li>
<li>
<p><strong>리스너</strong>: 80 (HTTP) / 443 (HTTPS, 선택)</p>
</li>
<li>
<p><strong>타겟 그룹</strong>: <code>blue</code>, <code>green</code> 각각 만들기 (EC2 인스턴스 연결 예정)</p>
</li>
<li>
<p>이후 도메인을 연결할 계획이면 Route53 세팅은 나중에</p>
</li>
<li>
<p><em><strong>자세히</strong></em></p>
<h2>✅ [1단계] ALB 생성 – 퍼블릭 서브넷 대상</h2>
<h3>🔹 AWS 콘솔 위치</h3>
<p><strong>EC2 대시보드 &gt; Load Balancers &gt; “Load Balancer 생성”</strong></p>
<hr>
<h3>✅ 1. <strong>로드 밸런서 유형 선택</strong></h3>
<ul>
<li><strong>Application Load Balancer</strong> 선택</li>
<li>다음 클릭</li>
</ul>
<hr>
<h3>✅ 2. <strong>기본 구성</strong></h3>

항목 | 설정
-- | --
이름 | prod-alb (혹은 원하는 이름)
스킴 | 인터넷 연결형
IP 주소 유형 | IPv4
리스너 | HTTP 80 (추후 HTTPS도 가능)


<hr>
</li>
</ul>
<hr>
<!-- notionvc: d6a4767c-484c-46c7-9122-f5af745a953f -->### 1. **ALB 생성 (퍼블릭 서브넷 대상)**

- **서브넷**: `prod-public-subnet-a`, `prod-public-subnet-b`
- **리스너**: 80 (HTTP) / 443 (HTTPS, 선택)
- **타겟 그룹**: `blue`, `green` 각각 만들기 (EC2 인스턴스 연결 예정)
- 이후 도메인을 연결할 계획이면 Route53 세팅은 나중에
- ***자세히***
    
    ## ✅ [1단계] ALB 생성 – 퍼블릭 서브넷 대상
    
    ### 🔹 AWS 콘솔 위치
    
    **EC2 대시보드 > Load Balancers > “Load Balancer 생성”**
    
    ---
    
    ### ✅ 1. **로드 밸런서 유형 선택**
    
    - **Application Load Balancer** 선택
    - 다음 클릭
    
    ---
    
    ### ✅ 2. **기본 구성**
    
    | 항목 | 설정 |
    | --- | --- |
    | **이름** | `prod-alb` (혹은 원하는 이름) |
    | **스킴** | **인터넷 연결형** |
    | **IP 주소 유형** | IPv4 |
    | **리스너** | HTTP 80 (추후 HTTPS도 가능) |
    
    ---
    
    ### ✅ 3. **가용 영역 및 서브넷 선택**
    
    - VPC: `prod-vpc (10.0.0.0/16)`
    - 서브넷:
        - `prod-public-subnet-a (10.0.0.0/24)`
        - `prod-public-subnet-b (10.0.10.0/24)`
    
    ✅ 퍼블릭 서브넷 2개를 반드시 선택해야 **고가용성 AZ 구성**이 됩니다.
    
    ---
    
    ### ✅ 4. **보안 그룹 선택**
    
    - **새 보안 그룹 생성** 또는 기존 사용
    - Inbound 규칙:
        - `TCP 80` → `0.0.0.0/0`
        - (선택) `TCP 443` → `0.0.0.0/0` (HTTPS 쓸 경우)
    - 이름: `alb-sg` 등
    
    ---
    
    ### ✅ 5. **대상 그룹 설정**
    
    - 새 대상 그룹 생성
        - 이름: `tg-blue` 또는 `tg-green`
        - 대상 유형: **인스턴스**
        - 프로토콜: HTTP
        - 포트: `8080` (Spring Boot 앱이 이 포트에서 동작할 경우)
        - 헬스체크 경로: `/health` 또는 `/` (Spring 앱 상태 체크용)
    - 저장 후 대상 그룹 생성
    
    ---
    
    ### ✅ 6. **검토 및 생성**
    
    - 설정 내용 확인 후 “**로드 밸런서 생성**” 클릭
    
    ---
    
    ## ✅ [2단계] 대상 그룹에 EC2 인스턴스 등록
    
    1. **대상 그룹으로 이동 → `tg-blue` 선택**
    2. **대상 → 등록 편집**
    3. **Blue 버전 인스턴스 선택 → 포트 8080 입력 → 등록**
    
    ✅ Green도 똑같이 `tg-green` 만들고 등록하면 됩니다.
    
    ---
    
    ## ✅ 확인
    
    1. ALB 도메인 확인 (ex: `prod-alb-123456.ap-northeast-2.elb.amazonaws.com`)
    2. 브라우저 접속 시 EC2 인스턴스에서 제공하는 화면이 보여야 함
    
    ---
    
    ## 🔒 (선택) HTTPS도 설정할 경우
    
    - ACM에서 도메인 인증 후, HTTPS(443) 리스너 추가 가능
    - Route53에 도메인을 연결하면 완전한 HTTPS 서비스 구축 가능
    
    ---
    
    ![image.png](attachment:f1a67b44-a665-4cac-b987-de0aaadc4df8:image.png)
    

---

### 2. **EC2 인스턴스 배포**

- 시작은 BE 서버 먼저 (Spring Boot, Blue/Green 각각 2대)
- **서브넷**: `prod-was-subnet-a`, `prod-was-subnet-b`
- **AMI**: Ubuntu 22.04
- **역할**:
    - 도커 설치
    - Spring Boot `v1`, `v2` 컨테이너 실행 (docker-compose로 구성해도 좋음)
- **보안 그룹**:
    - ALB → EC2: 8080 허용
    - Bastion 또는 SSH 접근용 IP → 22 포트 허용
- ***자세히***
    
    ## ✅ EC2 4개 한 번에 생성하는 방법 (AWS 콘솔 기준)
    
    ### 🔹 시작 전 준비 확인
    
    | 항목 | 체크 |
    | --- | --- |
    | AMI | Ubuntu 22.04 또는 Amazon Linux 2 |
    | 인스턴스 타입 | `t3.small` 또는 `t3.medium` |
    | 키페어 | SSH 접속용 `.pem` 파일 준비 |
    | 보안 그룹 | `prod-ec2-was-sg` (ALB에서만 8080 접근 허용) |
    | 서브넷 | 아래와 같이 지정 |
    - `prod-was-subnet-a` (AZ1)
    - `prod-was-subnet-b` (AZ2)
    
    ---
    
    ### ✅ 1단계: EC2 콘솔에서 인스턴스 생성 시작
    
    1. AWS 콘솔 접속 → EC2 → **인스턴스 시작**
    2. **AMI** 선택: Ubuntu 22.04 LTS (예시)
    3. **인스턴스 유형** 선택: `t3.small` 또는 `t3.medium`
    4. **키 페어 선택**: 기존 키페어 선택 또는 새로 생성
    
    ---
    
    ### ✅ 2단계: 네트워크 및 서브넷 지정
    
    1. **VPC 선택**: `prod-vpc (10.0.0.0/16)`
    2. **서브넷**: 아래와 같이 2번 반복 생성
        - 첫 2개는 `prod-was-subnet-a` (AZ1)
        - 다음 2개는 `prod-was-subnet-b` (AZ2)
    3. **퍼블릭 IP 자동 할당**: ❌ 체크 해제
    
    ---
    
    ### ✅ 3단계: 고급 설정 – 인스턴스 수 4개 입력
    
    - **인스턴스 수**: `4`
    - **사용자 데이터 입력 (Docker 설치)**
    
    ```bash
    #!/bin/bash
    apt update -y
    apt install -y docker.io
    systemctl enable docker
    systemctl start docker
    
    ```
    
    > 추후 배포할 Spring Boot 앱은 SSH 접속 후 직접 Docker 이미지 실행
    > 
    
    ---
    
    ### ✅ 4단계: 스토리지 그대로 두고 다음
    
    ---
    
    ### ✅ 5단계: 태그 설정 (여기서 4개 이름 각각 설정)
    
    1. `태그 추가` 버튼 4번 누르기
    2. 아래와 같이 4개 태그 입력
    
    | Key | Value |
    | --- | --- |
    | `Name` | `prod-was-blue-a` |
    | `Name` | `prod-was-blue-b` |
    | `Name` | `prod-was-green-a` |
    | `Name` | `prod-was-green-b` |
    
    > ⚠️ 한 번에 생성하면 이름이 동일하게 적용됩니다.
    > 
    > 
    > **개별로 이름을 다르게 하려면** → **인스턴스 생성 후 콘솔에서 각각 이름 수정**해야 합니다.
    > 
    
    ---
    
    ### ✅ 6단계: 보안 그룹 선택
    
    - **기존 보안 그룹 선택**
        - `prod-ec2-was-sg` 선택 (ALB → 8080 접근 허용된 SG)
    
    ---
    
    ### ✅ 7단계: 검토 및 인스턴스 시작
    
    - **검토 → 시작**
    - 인스턴스 생성 완료 후 콘솔로 돌아가기
    
    ---
    
    ## ✅ 8단계: 생성 후 해야 할 일
    
    | 작업 | 설명 |
    | --- | --- |
    | 이름 변경 | 콘솔에서 4개 인스턴스의 `Name` 태그 직접 수정 (blue/green, a/b 구분) |
    | SSH 접속 | Spring Boot 컨테이너 직접 실행 |
    | ALB 대상 그룹 연결 | blue/green 각각의 인스턴스를 등록 |
    |  | sudo apt update
    sudo apt install docker-ce docker-ce-cli [[containerd.io](http://containerd.io/)](http://containerd.io/) -y
     |
    
    ---
    
    ## ✅ 보너스: 태그 일괄 수정 예시
    
    1. EC2 → 인스턴스 목록
    2. 4개 체크
    3. `태그 → 태그 편집`
    4. 각각의 인스턴스에 맞는 `Name` 입력
    
    ---
    
    ## 🧩 필요 시 대체 방법: AWS CLI 또는 Terraform
    
    - CLI로 `-tag-specifications` 사용해 한 번에 네이밍 구분 가능
    - Terraform이면 `count` + `for_each` 활용해 `blue-a`, `blue-b`, `green-a`, `green-b` 자동 생성 가능
    
    원하시면 CLI 또는 Terraform 코드도 바로 만들어드릴 수 있습니다.
    
    먼저 콘솔로 해보시고, 자동화를 원할 때 알려주세요!
    
- shared vpc openvpc 구성
    
    > ✅ OpenVPN 서버를 Shared VPC에 두고,
    > 
    > 
    > ✅ **내 로컬에서 VPN으로 연결하여**,
    > 
    > ✅ **프라이빗 EC2에 직접 SSH 접속**하는 방식이 이상적입니다.
    > 
    
    ---
    
    ## ✅ 지금 상황에 OpenVPN이 적합한 이유
    
    | 조건 | 설명 |
    | --- | --- |
    | EC2가 프라이빗 서브넷에 있음 | 퍼블릭 IP 없음 → 직접 접근 불가 |
    | 보안 정책상 Bastion 대신 VPN 요구 | SSH만 뚫는 Bastion보다 **VPN으로 전체 프라이빗 네트워크 접근**을 더 선호하는 조직도 많음 |
    | Shared VPC가 있음 | OpenVPN 서버를 `shared-vpc`에 배치하여 `prod-vpc`와 Peering 연결 → 바로 접근 가능 |
    
    ---
    
    ## ✅ 구성 요약도
    
    ```
    [ 내 노트북 ]
        ↓ VPN 연결 (OpenVPN)
    [ OpenVPN 서버 (shared-vpc 퍼블릭 서브넷) ]
        ↓ VPC Peering
    [ EC2 인스턴스 (prod-vpc 프라이빗 서브넷) ]
    
    ```
    
    ---
    
    ## ✅ 구성 단계 요약
    
    ### 1️⃣ shared-vpc에 OpenVPN 서버 EC2 생성
    
    - 서브넷: `prod-public-subnet-a` (shared-vpc에 있음)
    - 퍼블릭 IP **있어야 함**
    - AMI: Ubuntu 22.04 (혹은 Amazon Linux 2)
    - 인스턴스 이름: `openvpn-server`
    - 보안 그룹:
        - UDP 1194 (OpenVPN 기본 포트) → 내 IP 허용
        - SSH 22 → 내 IP 허용
    
    ---
    
    ### 2️⃣ OpenVPN 설치
    
    ### 추천 방법: [`[angristan/openvpn-install](https://github.com/angristan/openvpn-install)`](https://github.com/angristan/openvpn-install)
    
    ```bash
    curl -O https://raw.githubusercontent.com/angristan/openvpn-install/master/openvpn-install.sh
    chmod +x openvpn-install.sh
    sudo ./openvpn-install.sh
    
    ```
    
    - 설치 중에 기본 설정(UDP 1194, tun0 등) 선택
    - `.ovpn` 클라이언트 파일 생성됨
    
    ---
    
    ### 3️⃣ 내 컴퓨터에 `.ovpn` 파일 넣고 VPN 접속
    
    - **Mac**: Tunnelblick
    - **Windows**: OpenVPN GUI
    - **Linux**: `openvpn --config client.ovpn`
    
    ---
    
    ### 4️⃣ VPN 연결 후 EC2 프라이빗 IP로 접속
    
    ```bash
    ssh -i your-key.pem ubuntu@10.0.100.123
    
    ```
    
    > prod-was-blue-a 같은 EC2의 프라이빗 IP
    > 
    
    ---
    
- NAT Instance 구성
    
     **Amazon Linux의 최신 네이밍 규칙 (predictable network interface names)** 때문입니다.
    
    ---
    
    ## ✅ 지금 수정해야 할 명령 (올바른 인터페이스 이름 반영)
    
    방금 잘못된 `eth0`으로 MASQUERADE 설정했기 때문에
    
    **정확하게 작동하게 하려면 `enX0`로 다시 설정해주셔야 합니다.**
    
    ### 🔧 1. 잘못된 규칙 제거 (옵션)
    
    ```bash
    sudo iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
    
    ```
    
    ---
    
    ### 🔧 2. 올바른 규칙 추가
    
    ```bash
    sudo iptables -t nat -A POSTROUTING -o enX0 -j MASQUERADE
    ```
    
    ---
    
    ### 🔍 3. 확인
    
    ```bash
    sudo iptables -t nat -L -v -n
    
    ```
    
    ✅ 아래처럼 `enX0` 인터페이스로 등록된 MASQUERADE 룰이 보이면 성공:
    
    ```
    Chain POSTROUTING (policy ACCEPT)
     pkts bytes target     prot opt in  out   source    destination
        0     0 MASQUERADE all  --  *   enX0  0.0.0.0/0  0.0.0.0/0
    
    ```
    
    ---
    
    ### ✅ 4. 마지막: prod EC2에서 확인
    
    ```bash
    curl https://google.com
    ping 8.8.8.8
    sudo apt update
    
    ```
    
    이제 정상 작동할 것입니다.
    
    MASQUERADE는 정확한 인터페이스 명칭과 매핑되어야만 NAT 변조가 동작합니다.
    
    ---
    
    ## ✅ 추가 팁
    
    | 항목 | 설명 |
    | --- | --- |
    | 영구 설정 | 부팅 시 `iptables -t nat -A POSTROUTING -o enX0 -j MASQUERADE` 자동 실행 |
    | 방법 | `rc.local`, `cloud-init`, `iptables-save` 등 사용 가능 |
    
    ---
    
    드디어 거의 끝났습니다!
    
    연결 확인되면 바로 Docker 설치하러 넘어가면 되겠습니다 🎉
    
    테스트 결과 알려주세요!
    
- 이미지 구성
    
    ✅ 아주 중요한 에러입니다:
    
    ```
    exec /usr/local/openjdk-17/bin/java: exec format error
    
    ```
    
    ---
    
    ## ❗ 원인
    
    **Docker 이미지가 ARM64(예: M1/M2 맥)에서 빌드된 후**,
    
    **AMD64(x86_64) 기반 EC2 인스턴스에서 실행되었기 때문**입니다.
    
    즉,
    
    > ❌ 이미지와 EC2의 CPU 아키텍처가 다르다!
    > 
    > 
    > 그래서 EC2에서는 실행 자체가 불가능합니다.
    > 
    
    ---
    
    ## ✅ 해결 방법: 플랫폼 지정해서 다시 빌드
    
    ### ✅ 1. Mac에서 Docker 이미지 재빌드
    
    ```bash
    docker build --platform linux/amd64 -t newsum-be:latest .
    
    ```
    
    이렇게 하면 **x86_64 기반 EC2에서 실행 가능한 이미지**가 만들어집니다.
    
    ---
    
    ### ✅ 2. 새 이미지 파일로 저장
    
    ```bash
    docker save newsum-be:latest > newsum-be-amd64.tar
    
    ```
    
    ---
    
    ### ✅ 3. EC2로 전송
    
    ```bash
    scp -i ~/Downloads/newsum-prod-key.pem \
      newsum-be-amd64.tar \
      ubuntu@<EC2_IP>:/var/www/newsum/
    
    ```
    
    ---
    
    ### ✅ 4. EC2에서 다시 로드 및 실행
    
    ```bash
    docker load < newsum-be-amd64.tar
    
    docker run -d \
      --env-file /var/www/newsum/.env \
      -p 8080:8080 \
      --name newsum-be \
      newsum-be:latest
    
    ```
    
    ---
    
    ## ✅ 요약
    
    | 작업 | 필요 여부 |
    | --- | --- |
    | `--platform linux/amd64`로 재빌드 | ✅ 필수 |
    | 기존 이미지 삭제 | ❌ 굳이 필요 없음 (이름 겹치면 자동 덮어씀) |
    | `.env` 그대로 사용 | ✅ 사용 가능 |
    
    ---
    
    🛠 직접 도와드릴까요?
    
    원하시면 아래처럼 한 줄로 정리도 해드릴 수 있습니다:
    
    ```bash
    docker build --platform linux/amd64 -t newsum-be:latest . && \
    docker save newsum-be:latest > newsum-be.tar && \
    scp -i ~/Downloads/newsum-prod-key.pem newsum-be.tar ubuntu@<EC2_IP>:/var/www/newsum/
    
    ```
    
    이후 EC2에서는 `docker load` → `docker run` 하시면 됩니다.
    

---

### 3. **PostgreSQL 마스터/슬레이브 EC2 배포**

- **서브넷**:
    - 마스터 → `prod-db-subnet-a`
    - 슬레이브 → `prod-db-subnet-b`
- 보안그룹 :
    - PostgreSQL : 5432포트 허용
    - SSH 접근용 IP → 22포트 허용
- docker-compose로 PostgreSQL 컨테이너를 올리고 복제 구성
- 도커 볼륨
    
    ## ✅ 1. 현재 데이터 백업 (선택 사항)
    
    만약 중요한 데이터가 있다면, 먼저 덤프를 떠두세요:
    
    ```bash
    docker exec -t postgres-master pg_dump -U newsum_user -d newsum > backup.sql
    
    ```
    
    ---
    
    ## ✅ 2. 기존 컨테이너 중지 및 삭제
    
    ```bash
    docker stop postgres-master
    docker rm postgres-master
    
    ```
    
    ---
    
    ## ✅ 3. Docker 볼륨 생성
    
    ```bash
    docker volume create pgdata-master
    
    ```
    
    ---
    
    ## ✅ 4. 컨테이너 재생성 (볼륨 마운트 포함)
    
    ```bash
    docker run -d \
      --name postgres-master \
      -e POSTGRESQL_REPLICATION_MODE=master \
      -e POSTGRESQL_REPLICATION_USER=repl_user \
      -e POSTGRESQL_REPLICATION_PASSWORD=repl_pass \
      -e POSTGRESQL_USERNAME=newsum_user \
      -e POSTGRESQL_PASSWORD=zkxpqn17 \
      -e POSTGRESQL_DATABASE=newsum \
      -p 5432:5432 \
      -v pgdata-master:/bitnami/postgresql \
      bitnami/postgresql:15
    
    ```
    
    ---
    
    ## ✅ 5. (선택) 백업 데이터 복원
    
    ```bash
    docker cp backup.sql postgres-master:/backup.sql
    docker exec -it postgres-master psql -U newsum_user -d newsum -f /backup.sql
    
    ```
    
    ---
    
    ### 🧠 요약
    
    | 상황 | 가능 여부 |
    | --- | --- |
    | 실행 중인 컨테이너에 볼륨 추가 | ❌ 안 됨 |
    | 새 컨테이너 만들면서 볼륨 마운트 | ✅ 가능 |
    
    데이터 유실 없이 안전하게 이전하려면 위처럼 **백업 → 컨테이너 재생성 → 복원** 흐름으로 작업하세요.
    
- 자세히
    
    ## ✅ 목표 인스턴스 구성 요약
    
    | 인스턴스 이름 | 역할 | 서브넷 | 보안 그룹 예시 | 퍼블릭 IP | 설명 |
    | --- | --- | --- | --- | --- | --- |
    | `prod-db-master` | 마스터 DB | `prod-db-subnet-a` | `prod-db-sg` (5432 허용) | ❌ 없음 | 쓰기/읽기 가능 |
    | `prod-db-replica` | 슬레이브 DB | `prod-db-subnet-b` | `prod-db-sg` (5432 허용) | ❌ 없음 | 읽기 전용 복제 |
    
    > 프라이빗 서브넷이므로 OpenVPN 또는 Bastion을 통해 접근합니다.
    > 
    
    ---
    
    ## ✅ EC2 인스턴스 설정 가이드
    
    ### 1. 인스턴스 기본 정보
    
    | 항목 | 설정 |
    | --- | --- |
    | AMI | Ubuntu 22.04 LTS |
    | 인스턴스 타입 | `t3.small` 이상 권장 |
    | 스토리지 | 30GB EBS |
    | 네트워크 | prod VPC |
    | 서브넷 | 각각 a/b에 하나씩 분산 |
    | 보안 그룹 | Redis/Kafka 때와 동일하게 `prod-db-sg` 생성 추천 |
    
    ---
    
    ### 2. 보안 그룹 설정 예시 (`prod-db-sg`)
    
    | 유형 | 프로토콜 | 포트 | 소스 |
    | --- | --- | --- | --- |
    | PostgreSQL | TCP | 5432 | `10.0.0.0/16` or 웹서버 SG, replica SG |
    | SSH (임시) | TCP | 22 | OpenVPN 인스턴스 IP 또는 관리자 IP |
    
    ---
    
    ### 3. 인스턴스 이름 제안
    
    - `prod-db-master`
    - `prod-db-replica`
    
    > 태그로도 Role=master, Role=replica를 지정하면 나중에 관리 편해요.
    > 
    
    ---
    
    좋습니다! 이제 두 EC2 인스턴스(`prod-db-master`, `prod-db-replica`)에 차례로 Docker를 설치해보죠.
    
    운영 환경이라면 안정성과 자동 시작까지 고려해서 설정하는 걸 추천합니다.
    
    ---
    
    ## ✅ Ubuntu EC2에서 Docker 설치 (공통 명령)
    
    아래 명령을 **두 인스턴스에 각각 접속해서 그대로 실행**하세요.
    
    ```bash
    # 1. 패키지 업데이트
    sudo apt update
    
    # 2. Docker 설치
    sudo apt install -y docker.io
    
    # 3. Docker 데몬 시작 및 부팅 시 자동 실행 설정
    sudo systemctl start docker
    sudo systemctl enable docker
    
    # 4. 현재 사용자에게 docker 권한 부여 (선택)
    sudo usermod -aG docker $USER
    
    ```
    
    👆 마지막 줄은 `sudo` 없이 `docker run` 명령을 쓰기 위한 설정입니다.
    
    적용하려면 **로그아웃 후 다시 접속**해야 반영됩니다.
    
    ---
    
    ## ✅ 설치 확인
    
    ```bash
    docker --version
    
    ```
    
    예시 출력:
    
    ```
    Docker version 24.0.x, build xxxxx
    
    ```
    
    ---
    
    ## ✅ PostgreSQL 마스터 컨테이너 실행 (Bitnami)
    
    ```bash
    docker run -d --name postgres-master \
      -e POSTGRESQL_REPLICATION_MODE=master \
      -e POSTGRESQL_REPLICATION_USER=repl_user \
      -e POSTGRESQL_REPLICATION_PASSWORD=repl_pass \
      -e POSTGRESQL_USERNAME=newsum_user \
      -e POSTGRESQL_PASSWORD=zkxpqn17 \
      -e POSTGRESQL_DATABASE=newsum \
      -p 5432:5432 \
      bitnami/postgresql:15
    
    ```
    
    ---
    
    ## ✅ 이어서 복원 단계
    
    ### 1. EC2에 덤프 파일이 `/home/ubuntu/backup.dump`로 복사되어 있다고 가정
    
    ```bash
    docker cp /home/ubuntu/backup.dump postgres-master:/backup.dump
    
    ```
    
    ### 2. 복원 실행
    
    ```bash
    docker exec -i postgres-master pg_restore \
      -U newsum_user -d newsum /backup.dump
    
    ```
    
    ---
    
    ## ✅ 확인
    
    ```bash
    docker exec -it postgres-master psql -U newsum_user -d newsum
    
    ```
    
    → SQL 프롬프트 들어가서 테이블 확인:
    
    ```sql
    \dt
    
    ```
    
    ---
    
    ## ✅ 슬레이브 구성 요약
    
    - 마스터에서 복제 계정(`repl_user`)으로 접근
    - 슬레이브는 읽기 전용
    - 자동으로 데이터 복제 진행
    
    ---
    
    ## ✅ 1. 마스터 인스턴스 정보 확인
    
    | 항목 | 값 |
    | --- | --- |
    | 마스터 IP | `10.0.200.71` (예시, 정확히 확인 필요) |
    | DB 사용자 | `newsum_user` |
    | DB 이름 | `newsum` |
    | 복제 계정 | `repl_user` / `repl_pass` |
    | 포트 | `5432` (기본) |
    
    👉 슬레이브는 `repl_user`로 `10.0.200.71:5432`에 연결해 데이터를 복제합니다.
    
    ---
    
    ## ✅ 2. 슬레이브 EC2에서 컨테이너 실행
    
    ```bash
    docker run -d --name postgres-replica \
      -e POSTGRESQL_REPLICATION_MODE=slave \
      -e POSTGRESQL_MASTER_HOST=10.0.200.71 \
      -e POSTGRESQL_REPLICATION_USER=repl_user \
      -e POSTGRESQL_REPLICATION_PASSWORD=repl_pass \
      -e POSTGRESQL_PASSWORD=zkxpqn17 \
      -p 5432:5432 \
      bitnami/postgresql:15
    
    ```
    
    > 💡 마스터의 프라이빗 IP 주소를 정확히 입력하세요 (hostname -I 등으로 확인 가능)
    > 
    
    ---
    
    ## ✅ 3. 보안 그룹 확인
    
    | 슬레이브 → 마스터 | 허용 조건 |
    | --- | --- |
    | TCP 5432 | 슬레이브 인스턴스 IP 또는 서브넷 CIDR (`10.0.0.0/16`) 허용 |
    
    👉 마스터 인스턴스의 보안 그룹에서 **인바운드: TCP 5432**이 열려 있어야 슬레이브가 접근 가능
    
    ---
    
    ## ✅ 4. 슬레이브 확인
    
    ```bash
    docker exec -it postgres-replica psql -U newsum_user -d newsum
    
    ```
    
    → 읽기 전용으로 접속되며, `\dt`로 테이블 확인 가능
    
    → 쓰기 시도 시 에러 발생해야 정상
    
    ---
    
    ## ✅ 다음으로 할 일
    
    - 슬레이브 컨테이너 실행
    - 정상적으로 붙는지 `psql`로 확인
    - 복제가 자동으로 시작되는지 확인
    
    ---
    
    📌 복제 실패 시 로그 확인:
    
    ```bash
    docker logs postgres-replica
    
    ```
    
    명령 실행하고 결과 알려주세요!
    
    필요하면 `pg_stat_replication`로 동기 상태도 확인 도와드릴게요.
    

---

### 4. **Redis EC2 인스턴스 배포**

- **서브넷**: `prod-db-subnet-a` 또는 `prod-db-subnet-b`
- 보안그룹:
    - Redis : 6379포트 허용
    - SSH 접근용 IP → 22포트 허용
- 단일 노드로 먼저 시작, Docker로 Redis 실행
- ***자세히***
    
    ---
    
    ## ✅ 1. EC2 인스턴스 생성 (Redis, Kafka용 각각 1대)
    
    ### 공통 설정:
    
    | 항목 | 값 |
    | --- | --- |
    | AMI | Ubuntu 22.04 LTS |
    | 인스턴스 타입 | `t2.micro` 또는 `t3.small` |
    | 퍼블릭 IP | ❌ 없음 (OpenVPN으로 접근) |
    | 서브넷 | `prod-db-subnet-a` 또는 `prod-db-subnet-b` |
    | 보안 그룹 | 내부 VPC(`10.0.0.0/16`)에서 포트 허용 |
    | 이름 예시 | `prod-redis-a`, `prod-kafka-a` |
    
    ---
    
    ## ✅ 2. Docker 설치 (각 인스턴스 접속 후)
    
    ```bash
    sudo apt update
    sudo apt install -y docker.io
    sudo systemctl start docker
    sudo systemctl enable docker
    
    ```
    
    ---
    
    ## ✅ 3. Redis 컨테이너 실행 (on `prod-redis-a`)
    
    ```bash
    docker run -d --name redis \
      -p 6379:6379 \
      redis:7
    
    ```
    
    - 보안 그룹 인바운드 규칙:
        - 포트 `6379` → 소스: `10.0.0.0/16` (또는 Spring Boot 웹서버의 SG ID)
    
    ---
    
    ## ✅ 4. Kafka 컨테이너 실행 (on `prod-kafka-a`)
    
    Kafka는 단독 실행도 가능하지만, 조금 더 쉽게 운영하려면 **Bitnami Kafka 이미지**를 사용하는 것이 좋습니다.
    
    ### 🔧 Bitnami Kafka + Zookeeper 함께 실행
    
    ```bash
    docker network create kafka-net
    
    ```
    
    ```bash
    # Zookeeper
    docker run -d --name zookeeper \
      --network kafka-net \
      -e ALLOW_ANONYMOUS_LOGIN=yes \
      bitnami/zookeeper:latest
    
    ```
    
    ```bash
    # Kafka
    docker run -d --name kafka \
      --network kafka-net \
      -e KAFKA_BROKER_ID=1 \
      -e KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181 \
      -e KAFKA_CFG_LISTENERS=PLAINTEXT://:9092 \
      -e KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://10.0.200.48:9092 \
      -e KAFKA_CFG_ENABLE_KRAFT_MODE=no \
      -e ALLOW_PLAINTEXT_LISTENER=yes \
      -p 9092:9092 \
      bitnami/kafka:latest
    
    ```
    
    > <프라이빗 IP>는 prod-kafka-a의 내부 IP 주소로 대체하세요.
    > 
    > 
    > `ip a` 또는 `hostname -I`로 확인 가능
    > 
    
    ---
    
    ## ✅ 5. 보안 그룹 설정 요약
    
    | 인스턴스 | 포트 | 허용 대상 |
    | --- | --- | --- |
    | Redis | 6379 | `10.0.0.0/16` |
    | Kafka | 9092 | `10.0.0.0/16` |
    | Kafka+ZK 내부 | Docker 브리지 네트워크 사용 (필요 없음) |  |
    
    ---
    
    ## ✅ 6. Spring Boot 연결 설정 예시
    
    ```yaml
    spring:
      data:
        redis:
          host: prod-redis-a
          port: 6379
    
    kafka:
      bootstrap-servers: prod-kafka-a:9092
    
    ```
    
    ---
    
    ## ✅ 다음 단계
    
    - [ ]  `prod-redis-a`, `prod-kafka-a` 인스턴스 생성
    - [ ]  Docker 설치
    - [ ]  Redis & Kafka 컨테이너 실행
    - [ ]  Spring Boot에서 연결 테스트
    
    ---
    
    필요하시면 각 단계마다 자동화 스크립트나 terraform으로 인프라 정의도 도와드릴 수 있습니다.
    
    지금 EC2 만들러 콘솔 가시겠어요, 아니면 CLI나 Terraform으로 하실 생각이신가요?
    
- 실행
    
    ---
    
    ## ✅ 1. Redis 실행 명령
    
    ```bash
    docker run -d --name redis \
      -p 6379:6379 \
      redis:7
    
    ```
    
    ---
    
    ## ✅ 2. 실행 확인
    
    ```bash
    docker ps
    
    ```
    
    예상 출력:
    
    ```
    CONTAINER ID   IMAGE      COMMAND                  CREATED       STATUS       PORTS                    NAMES
    abcd1234...    redis:7    "docker-entrypoint.s…"   10 seconds ago   Up 10s   0.0.0.0:6379->6379/tcp   redis
    
    ```
    
    ---
    
    ## ✅ 3. Redis 내부 테스트 (선택)
    
    ```bash
    docker exec -it redis redis-cli
    
    ```
    
    ```
    127.0.0.1:6379> set test "hello"
    OK
    127.0.0.1:6379> get test
    "hello"
    
    ```
    
    ---
    
    ## ✅ 4. 외부(Spring Boot 등)에서 접근하려면?
    
    - 보안 그룹에서 **6379 포트**에 대해 Spring Boot 웹서버가 속한 보안 그룹 또는 `10.0.0.0/16` 허용 필요
    - Spring Boot 설정 예:
    
    ```yaml
    spring:
      data:
        redis:
          host: prod-redis-a
          port: 6379
    
    ```
    
    (실제 IP를 쓰거나, hosts 파일 또는 DNS 설정으로 이름 매핑 가능)
    

---

### 5. **Kafka 클러스터 EC2 배포**

- 최소 2개, 권장 3개
- **서브넷**: `prod-was-subnet-a`, `prod-was-subnet-b`에 분산
- 보안그룹:
    - Kafka : 9092포트 허용
    - SSH 접근용 IP → 22포트 허용
- Docker로 Kafka + Zookeeper 실행 (도커컴포즈 or 직접 run)
- 실행
    
    ## ✅ Kafka 구성 핵심 요약
    
    Kafka는 **Zookeeper**와 함께 동작해야 합니다.
    
    → 그래서 일반적으로 다음 2개의 컨테이너를 띄웁니다:
    
    | 컨테이너 | 포트 | 설명 |
    | --- | --- | --- |
    | Zookeeper | 2181 | Kafka 메타데이터 관리 |
    | Kafka | 9092 | 메시지 브로커 자체 |
    
    ---
    
    ### 🔹 1. 기존 컨테이너 모두 삭제
    
    ```bash
    docker stop kafka zookeeper
    docker rm kafka zookeeper
    
    ```
    
    ---
    
    ### 🔹 2. 새 네트워크 생성 (있으면 생략)
    
    ```bash
    docker network create kafka-net
    
    ```
    
    ---
    
    ### 🔹 3. Zookeeper 실행 (Confluent 버전)
    
    ```bash
    docker run -d --name zookeeper \
      --network kafka-net \
      -e ZOOKEEPER_CLIENT_PORT=2181 \
      -e ZOOKEEPER_TICK_TIME=2000 \
      confluentinc/cp-zookeeper:7.6.0
    
    ```
    
    ---
    
    ### 🔹 4. Kafka 실행
    
    ```bash
    docker run -d --name kafka \
      --network kafka-net \
      -e KAFKA_BROKER_ID=1 \
      -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 \
      -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://10.0.200.48:9092 \
      -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
      -p 9092:9092 \
      confluentinc/cp-kafka:7.6.0
    
    ```
    
    > 10.0.200.48는 Kafka 인스턴스의 프라이빗 IP입니다. 바뀌었으면 hostname -I | awk '{print $1}'로 다시 확인해서 반영하세요.
    > 
    
    ---
    
    ## ✅ 5. 실행 확인
    
    ```bash
    docker ps
    
    ```
    
    Kafka, Zookeeper 둘 다 `Up`이면 성공입니다.
    
    ---
    
    ## ✅ 6. 토픽 테스트
    
    ```bash
    docker exec -it kafka bash
    kafka-topics --create --topic test --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
    kafka-topics --list --bootstrap-server localhost:9092
    
    ```
    
    ---
    
    ## ✅ 이후 단계
    
    - Spring Boot `application.yml`에 `bootstrap-servers: 10.0.200.48:9092`
    - producer/consumer 테스트
    - (선택) Kafka UI 도구 설치 (Kafdrop 등)

---

### 6. **S3 + CloudFront 구성 (프론트 배포)**

- `S3 버킷` 만들고 정적 웹 호스팅 켜기
- `CloudFront` 배포 구성
- 보안을 위해 **OAI** 설정 → S3 직접 접근 차단
- 자세히
    
    ## ✅ OAC (Origin Access Control) 기반 CloudFront + S3 구성
    
    > 🎯 목표: 퍼블릭 차단된 S3 버킷에 CloudFront만 HTTPS로 접근하도록 설정
    > 
    
    ---
    
    ## ✅ 1단계: S3 버킷 준비 (`newsum-web`)
    
    - 정적 웹 호스팅은 켜지 않아도 OK (CloudFront가 직접 접근함)
    - **퍼블릭 접근 차단 전체 ON**
    - `.env.production` 적용해서 빌드 → `dist/` 업로드
    
    ---
    
    ## ✅ 2단계: CloudFront 배포 생성 (OAC 사용)
    
    ### 오리진 설정
    
    | 항목 | 값 |
    | --- | --- |
    | 오리진 도메인 | `newsum-web.s3.ap-northeast-2.amazonaws.com` (**정적 웹호스팅 URL 아님**) |
    | 오리진 액세스 | **Origin Access Control (OAC)** 새로 생성 |
    | 이름 | 예: `oac-newsum-web` |
    | 서명 방법 | **"확장된 서명 (SigV4)"** |
    | 오리진 유형 | **S3** 선택 |
    
    ### 배포 설정
    
    | 항목 | 값 |
    | --- | --- |
    | Viewer Protocol Policy | Redirect HTTP to HTTPS |
    | Caching Policy | `CachingDisabled` (index.html 캐시 무효화 목적) |
    | Alternate Domain Name | `new-sum.com`, `www.new-sum.com` |
    | SSL 인증서 | ACM에서 발급받은 도메인 인증서 선택 |
    
    ---
    
    ## ✅ 3단계: S3 버킷 권한 설정
    
    CloudFront OAC에서 S3에 접근할 수 있도록 **정책 추가 필요**
    
    ### 📄 버킷 정책 예시 (OAC용)
    
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowCloudFrontServicePrincipalReadOnly",
          "Effect": "Allow",
          "Principal": {
            "Service": "cloudfront.amazonaws.com"
          },
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::newsum-web/*",
          "Condition": {
            "StringEquals": {
              "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DIST_ID>"
            }
          }
        }
      ]
    }
    
    ```
    
    - `<ACCOUNT_ID>`: AWS 계정 ID
    - `<DIST_ID>`: CloudFront 배포 ID (생성 후 확인 가능)
    
    > 정책은 배포 완료 후 추가해도 OK
    > 
    
    ---
    
    ## ✅ 4단계: 도메인 연결
    
    도메인 DNS 설정:
    
    | 호스트 | 타입 | 값 |
    | --- | --- | --- |
    | `@` | A (Alias) | CloudFront 배포 도메인 |
    | `www` | CNAME | CloudFront 배포 도메인 |
    
    ---
    
    ## ✅ 배포 완료 후 테스트
    
    - `https://new-sum.com` 으로 접속
    - React 앱 로딩 확인
    - 브라우저 개발자 도구 → 네트워크 탭에서 응답 헤더 확인
        - `via: cloudfront.net` 등 → 성공적 배포

---

### 7. **도커 이미지 준비**

- 로컬에서 빌드한 Spring/Redis/Kafka/PostgreSQL 이미지
- EC2에 직접 `scp` 또는 `ECR` + `docker pull` 활용 가능

---

### 8. **로드밸런서 타겟 그룹에 EC2 연결**

- ALB의 target group `blue`/`green`에 각각 v1/v2 인스턴스 연결
- `/health` 등 헬스체크 엔드포인트 구성 권장
- ***자세히***
    
    ### ✅ 1. **ALB 대상 그룹 구성 확인**
    
    > ALB → 대상 그룹 →
    > 
    > 
    > `blue-tg-group`, `green-tg-group` 각각 있음
    > 
    - 각각 블루/그린 EC2 인스턴스를 포함하고 있는지 확인
    - 포트는 `80`, 혹은 Docker 컨테이너 포트 `8080`으로 맞춤 필요
    
    ---
    
    ### ✅ 2. **웹서버(Spring Boot) Docker 컨테이너 올리기**
    
    1. 4개 EC2 모두에 `newsum-be` Docker 이미지 실행
    2. 각 인스턴스에서 포트 `8080`으로 열어두기 (ALB가 접근할 수 있도록 보안그룹 허용)
    3. `docker run -d -p 8080:8080 your-image` 실행
    
    ---
    
    ### ✅ 3. **ALB 리스너 구성 (블루/그린 스위치)**
    
    > ALB → 리스너 탭 → 포트 443 (또는 80) 설정
    > 
    - 기본 대상 그룹: `blue-target-group` 설정
    - 스위칭 시 수동으로 `green-target-group`으로 전환
    
    ---
    
    ### ✅ 4. **테스트 및 전환 시나리오**
    
    | 단계 | 작업 내용 |
    | --- | --- |
    | 초기 배포 | 블루 인스턴스에만 API 서버 실행 → ALB 연결 테스트 |
    | 전환 시 | 그린 인스턴스에 새 버전 배포 → 대상 그룹 스위칭 |
    | 문제 발생 시 | 다시 블루로 롤백 가능 (ALB 대상 그룹만 바꾸면 됨) |
    
    ---
    

---