### 1. **ALB 생성 (퍼블릭 서브넷 대상)**

- **서브넷**: `prod-public-subnet-a`, `prod-public-subnet-b`
- **리스너**: 80 (HTTP) / 443 (HTTPS, 선택)
- **타겟 그룹**: `blue`, `green` 각각 만들기 (EC2 인스턴스 연결 예정)
- 이후 도메인을 연결할 계획이면 Route53 세팅은 나중에

<details>
<summary>접기/펼치기</summary>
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
<h3>✅ 3. <strong>가용 영역 및 서브넷 선택</strong></h3>
<ul>
<li>VPC: <code>prod-vpc (10.0.0.0/16)</code></li>
<li>서브넷:
<ul>
<li><code>prod-public-subnet-a (10.0.0.0/24)</code></li>
<li><code>prod-public-subnet-b (10.0.10.0/24)</code></li>
</ul>
</li>
</ul>
<p>✅ 퍼블릭 서브넷 2개를 반드시 선택해야 <strong>고가용성 AZ 구성</strong>이 됩니다.</p>
<hr>
<h3>✅ 4. <strong>보안 그룹 선택</strong></h3>
<ul>
<li><strong>새 보안 그룹 생성</strong> 또는 기존 사용</li>
<li>Inbound 규칙:
<ul>
<li><code>TCP 80</code> → <code>0.0.0.0/0</code></li>
<li>(선택) <code>TCP 443</code> → <code>0.0.0.0/0</code> (HTTPS 쓸 경우)</li>
</ul>
</li>
<li>이름: <code>alb-sg</code> 등</li>
</ul>
<hr>
<h3>✅ 5. <strong>대상 그룹 설정</strong></h3>
<ul>
<li>새 대상 그룹 생성
<ul>
<li>이름: <code>tg-blue</code> 또는 <code>tg-green</code></li>
<li>대상 유형: <strong>인스턴스</strong></li>
<li>프로토콜: HTTP</li>
<li>포트: <code>8080</code> (Spring Boot 앱이 이 포트에서 동작할 경우)</li>
<li>헬스체크 경로: <code>/health</code> 또는 <code>/</code> (Spring 앱 상태 체크용)</li>
</ul>
</li>
<li>저장 후 대상 그룹 생성</li>
</ul>
<hr>
<h3>✅ 6. <strong>검토 및 생성</strong></h3>
<ul>
<li>설정 내용 확인 후 “<strong>로드 밸런서 생성</strong>” 클릭</li>
</ul>
<hr>
<h2>✅ [2단계] 대상 그룹에 EC2 인스턴스 등록</h2>
<ol>
<li><strong>대상 그룹으로 이동 → <code>tg-blue</code> 선택</strong></li>
<li><strong>대상 → 등록 편집</strong></li>
<li><strong>Blue 버전 인스턴스 선택 → 포트 8080 입력 → 등록</strong></li>
</ol>
<p>✅ Green도 똑같이 <code>tg-green</code> 만들고 등록하면 됩니다.</p>
<hr>
<h2>✅ 확인</h2>
<ol>
<li>ALB 도메인 확인 (ex: <code>prod-alb-123456.ap-northeast-2.elb.amazonaws.com</code>)</li>
<li>브라우저 접속 시 EC2 인스턴스에서 제공하는 화면이 보여야 함</li>
</ol>
<hr>
<h2>🔒 (선택) HTTPS도 설정할 경우</h2>
<ul>
<li>ACM에서 도메인 인증 후, HTTPS(443) 리스너 추가 가능</li>
<li>Route53에 도메인을 연결하면 완전한 HTTPS 서비스 구축 가능</li>
</ul>
<!-- notionvc: d8f5f67a-1b3d-4c2b-afed-53e0f931cf1c -->

</details>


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

<details>
<summary>접기/펼치기</summary>
<h2>✅ EC2 4개 한 번에 생성하는 방법 (AWS 콘솔 기준)</h2>
<h3>🔹 시작 전 준비 확인</h3>

항목 | 체크
-- | --
AMI | Ubuntu 22.04 또는 Amazon Linux 2
인스턴스 타입 | t3.small 또는 t3.medium
키페어 | SSH 접속용 .pem 파일 준비
보안 그룹 | prod-ec2-was-sg (ALB에서만 8080 접근 허용)
서브넷 | 아래와 같이 지정

- `prod-was-subnet-a` (AZ1)
- `prod-was-subnet-b` (AZ2)

<h3>✅ 1단계: EC2 콘솔에서 인스턴스 생성 시작</h3>
<ol>
<li>AWS 콘솔 접속 → EC2 → <strong>인스턴스 시작</strong></li>
<li><strong>AMI</strong> 선택: Ubuntu 22.04 LTS (예시)</li>
<li><strong>인스턴스 유형</strong> 선택: <code>t3.small</code> 또는 <code>t3.medium</code></li>
<li><strong>키 페어 선택</strong>: 기존 키페어 선택 또는 새로 생성</li>
</ol>
<hr>
<h3>✅ 2단계: 네트워크 및 서브넷 지정</h3>
<ol>
<li><strong>VPC 선택</strong>: <code>prod-vpc (10.0.0.0/16)</code></li>
<li><strong>서브넷</strong>: 아래와 같이 2번 반복 생성
<ul>
<li>첫 2개는 <code>prod-was-subnet-a</code> (AZ1)</li>
<li>다음 2개는 <code>prod-was-subnet-b</code> (AZ2)</li>
</ul>
</li>
<li><strong>퍼블릭 IP 자동 할당</strong>: ❌ 체크 해제</li>
</ol>
<hr>
<h3>✅ 3단계: 고급 설정 – 인스턴스 수 4개 입력</h3>
<ul>
<li><strong>인스턴스 수</strong>: <code>4</code></li>
<li><strong>사용자 데이터 입력 (Docker 설치)</strong></li>
</ul>
<pre><code class="language-bash">#!/bin/bash
apt update -y
apt install -y docker.io
systemctl enable docker
systemctl start docker

</code></pre>
<blockquote>
<p>추후 배포할 Spring Boot 앱은 SSH 접속 후 직접 Docker 이미지 실행</p>
</blockquote>
<hr>
<h3>✅ 4단계: 스토리지 그대로 두고 다음</h3>
<hr>
<h3>✅ 5단계: 태그 설정 (여기서 4개 이름 각각 설정)</h3>
<ol>
<li><code>태그 추가</code> 버튼 4번 누르기</li>
<li>아래와 같이 4개 태그 입력</li>
</ol>

Key | Value
-- | --
Name | prod-was-blue-a
Name | prod-was-blue-b
Name | prod-was-green-a
Name | prod-was-green-b


<blockquote>
<p>⚠️ 한 번에 생성하면 이름이 동일하게 적용됩니다.</p>
<p><strong>개별로 이름을 다르게 하려면</strong> → <strong>인스턴스 생성 후 콘솔에서 각각 이름 수정</strong>해야 합니다.</p>
</blockquote>
<!-- notionvc: d3925a0a-7979-4092-86b0-80e89d1e67f9 -->

### ✅ 6단계: 보안 그룹 선택

- **기존 보안 그룹 선택**
    - `prod-ec2-was-sg` 선택 (ALB → 8080 접근 허용된 SG)

---

### ✅ 7단계: 검토 및 인스턴스 시작

- **검토 → 시작**
- 인스턴스 생성 완료 후 콘솔로 돌아가기

---

## ✅ 8단계: 생성 후 해야 할 일

작업 | 설명
-- | --
이름 변경 | 콘솔에서 4개 인스턴스의 Name 태그 직접 수정 (blue/green, a/b 구분)
SSH 접속 | Spring Boot 컨테이너 직접 실행
ALB 대상 그룹 연결 | blue/green 각각의 인스턴스를 등록
  | sudo apt update<br>sudo apt install docker-ce<br>docker-ce-cli containerd.io -y |  

</details>

<details>
<summary>shared vpc openvpc 구성</summary>
<blockquote>
<p>✅ OpenVPN 서버를 Shared VPC에 두고,</p>
<p>✅ <strong>내 로컬에서 VPN으로 연결하여</strong>,</p>
<p>✅ <strong>프라이빗 EC2에 직접 SSH 접속</strong>하는 방식이 이상적입니다.</p>
</blockquote>
<hr>
<h2>✅ 지금 상황에 OpenVPN이 적합한 이유</h2>

조건 | 설명
-- | --
EC2가 프라이빗 서브넷에 있음 | 퍼블릭 IP 없음 → 직접 접근 불가
보안 정책상 Bastion 대신 VPN 요구 | SSH만 뚫는 Bastion보다 VPN으로 전체 프라이빗 네트워크 접근을 더 선호하는 조직도 많음
Shared VPC가 있음 | OpenVPN 서버를 shared-vpc에 배치하여 prod-vpc와 Peering 연결 → 바로 접근 가능


<hr>
<h2>✅ 구성 요약도</h2>
<pre><code>[ 내 노트북 ]
    ↓ VPN 연결 (OpenVPN)
[ OpenVPN 서버 (shared-vpc 퍼블릭 서브넷) ]
    ↓ VPC Peering
[ EC2 인스턴스 (prod-vpc 프라이빗 서브넷) ]

</code></pre>
<hr>
<h2>✅ 구성 단계 요약</h2>
<h3>1️⃣ shared-vpc에 OpenVPN 서버 EC2 생성</h3>
<ul>
<li>서브넷: <code>prod-public-subnet-a</code> (shared-vpc에 있음)</li>
<li>퍼블릭 IP <strong>있어야 함</strong></li>
<li>AMI: Ubuntu 22.04 (혹은 Amazon Linux 2)</li>
<li>인스턴스 이름: <code>openvpn-server</code></li>
<li>보안 그룹:
<ul>
<li>UDP 1194 (OpenVPN 기본 포트) → 내 IP 허용</li>
<li>SSH 22 → 내 IP 허용</li>
</ul>
</li>
</ul>
<hr>
<h3>2️⃣ OpenVPN 설치</h3>
<h3>추천 방법: <a href="https://github.com/angristan/openvpn-install"><code>angristan/openvpn-install</code></a></h3>
<pre><code class="language-bash">curl -O &lt;https://raw.githubusercontent.com/angristan/openvpn-install/master/openvpn-install.sh&gt;
chmod +x openvpn-install.sh
sudo ./openvpn-install.sh

</code></pre>
<ul>
<li>설치 중에 기본 설정(UDP 1194, tun0 등) 선택</li>
<li><code>.ovpn</code> 클라이언트 파일 생성됨</li>
</ul>
<hr>
<h3>3️⃣ 내 컴퓨터에 <code>.ovpn</code> 파일 넣고 VPN 접속</h3>
<ul>
<li><strong>Mac</strong>: Tunnelblick</li>
<li><strong>Windows</strong>: OpenVPN GUI</li>
<li><strong>Linux</strong>: <code>openvpn --config client.ovpn</code></li>
</ul>
<hr>
<h3>4️⃣ VPN 연결 후 EC2 프라이빗 IP로 접속</h3>
<pre><code class="language-bash">ssh -i your-key.pem ubuntu@10.0.100.123

</code></pre>
<blockquote>
<p>prod-was-blue-a 같은 EC2의 프라이빗 IP</p>
</blockquote>
<!-- notionvc: 6800949c-b462-45c5-aba2-dbd6c8aae3c2 -->> ✅ OpenVPN 서버를 Shared VPC에 두고,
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

```## ✅ 지금 수정해야 할 명령 (올바른 인터페이스 이름 반영)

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


</details>
<details>
<summary>NAT Instance 구성</summary>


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


## ✅ 추가 팁
</details>

### 3. **PostgreSQL 마스터/슬레이브 EC2 배포**

- **서브넷**:
    - 마스터 → `prod-db-subnet-a`
    - 슬레이브 → `prod-db-subnet-b`
- 보안그룹 :
    - PostgreSQL : 5432포트 허용
    - SSH 접근용 IP → 22포트 허용
- docker-compose로 PostgreSQL 컨테이너를 올리고 복제 구성

<details>
<summary>접기/펼치기</summary>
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
</details>

<details>
<summary>DB 이중화 접기/펼치기</summary>
<ul>
<li>
<p>SSH 접근용 IP → 22포트 허용</p>
</li>
<li>
<p>docker-compose로 PostgreSQL 컨테이너를 올리고 복제 구성</p>
</li>
<li>
<p>도커 볼륨</p>
<h2>✅ 1. 현재 데이터 백업 (선택 사항)</h2>
<p>만약 중요한 데이터가 있다면, 먼저 덤프를 떠두세요:</p>
<pre><code class="language-bash">docker exec -t postgres-master pg_dump -U newsum_user -d newsum &gt; backup.sql

</code></pre>
<hr>
<h2>✅ 2. 기존 컨테이너 중지 및 삭제</h2>
<pre><code class="language-bash">docker stop postgres-master
docker rm postgres-master

</code></pre>
<hr>
<h2>✅ 3. Docker 볼륨 생성</h2>
<pre><code class="language-bash">docker volume create pgdata-master

</code></pre>
<hr>
<h2>✅ 4. 컨테이너 재생성 (볼륨 마운트 포함)</h2>
<pre><code class="language-bash">docker run -d \\
  --name postgres-master \\
  -e POSTGRESQL_REPLICATION_MODE=master \\
  -e POSTGRESQL_REPLICATION_USER=repl_user \\
  -e POSTGRESQL_REPLICATION_PASSWORD=repl_pass \\
  -e POSTGRESQL_USERNAME=newsum_user \\
  -e POSTGRESQL_PASSWORD=zkxpqn17 \\
  -e POSTGRESQL_DATABASE=newsum \\
  -p 5432:5432 \\
  -v pgdata-master:/bitnami/postgresql \\
  bitnami/postgresql:15

</code></pre>
<hr>
<h2>✅ 5. (선택) 백업 데이터 복원</h2>
<pre><code class="language-bash">docker cp backup.sql postgres-master:/backup.sql
docker exec -it postgres-master psql -U newsum_user -d newsum -f /backup.sql

</code></pre>
<hr>
<h3>🧠 요약</h3>

상황 | 가능 여부
-- | --
실행 중인 컨테이너에 볼륨 추가 | ❌ 안 됨
새 컨테이너 만들면서 볼륨 마운트 | ✅ 가능


<hr>
<h3>3. 인스턴스 이름 제안</h3>
<ul>
<li><code>prod-db-master</code></li>
<li><code>prod-db-replica</code></li>
</ul>
<blockquote>
<p>태그로도 Role=master, Role=replica를 지정하면 나중에 관리 편해요.</p>
</blockquote>
</li>
</ul>
<!-- notionvc: 94dec4d8-721d-4e0c-b5c9-373479339c87 -->
</details>


### 4. **Redis EC2 인스턴스 배포**

- **서브넷**: `prod-db-subnet-a` 또는 `prod-db-subnet-b`
- 보안그룹:
    - Redis : 6379포트 허용
    - SSH 접근용 IP → 22포트 허용
- 단일 노드로 먼저 시작, Docker로 Redis 실행

<details>
<summary>접기/펼치기</summary>
<h2>✅ 1. EC2 인스턴스 생성 (Redis, Kafka용 각각 1대)</h2>
<h3>공통 설정:</h3>

항목 | 값
-- | --
AMI | Ubuntu 22.04 LTS
인스턴스 타입 | t2.micro 또는 t3.small
퍼블릭 IP | ❌ 없음 (OpenVPN으로 접근)
서브넷 | prod-db-subnet-a 또는 prod-db-subnet-b
보안 그룹 | 내부 VPC(10.0.0.0/16)에서 포트 허용
이름 예시 | prod-redis-a, prod-kafka-a


<hr>
<h2>✅ 6. Spring Boot 연결 설정 예시</h2>
<!-- notionvc: 7e589031-dd2b-4359-9587-f0b59c90060a -->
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

</details>

<details>
<summary>실행 방법</summary>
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
</details>

### 5. **Kafka 클러스터 EC2 배포**

- 최소 2개, 권장 3개
- **서브넷**: `prod-was-subnet-a`, `prod-was-subnet-b`에 분산
- 보안그룹:
    - Kafka : 9092포트 허용
    - SSH 접근용 IP → 22포트 허용
- Docker로 Kafka + Zookeeper 실행 (도커컴포즈 or 직접 run)

<details>
<summary>접기/펼치기</summary>
<h2>✅ Kafka 구성 핵심 요약</h2>
<p>Kafka는 <strong>Zookeeper</strong>와 함께 동작해야 합니다.</p>
<p>→ 그래서 일반적으로 다음 2개의 컨테이너를 띄웁니다:</p>

컨테이너 | 포트 | 설명
-- | -- | --
Zookeeper | 2181 | Kafka 메타데이터 관리
Kafka | 9092 | 메시지 브로커 자체


<hr>
<h3>🔹 1. 기존 컨테이너 모두 삭제</h3>
<pre><code class="language-bash">docker stop kafka zookeeper
docker rm kafka zookeeper

</code></pre>
<hr>
<h3>🔹 2. 새 네트워크 생성 (있으면 생략)</h3>
<pre><code class="language-bash">docker network create kafka-net

</code></pre>
<hr>
<h3>🔹 3. Zookeeper 실행 (Confluent 버전)</h3>
<pre><code class="language-bash">docker run -d --name zookeeper \\
  --network kafka-net \\
  -e ZOOKEEPER_CLIENT_PORT=2181 \\
  -e ZOOKEEPER_TICK_TIME=2000 \\
  confluentinc/cp-zookeeper:7.6.0

</code></pre>
<hr>
<h3>🔹 4. Kafka 실행</h3>
<pre><code class="language-bash">docker run -d --name kafka \\
  --network kafka-net \\
  -e KAFKA_BROKER_ID=1 \\
  -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 \\
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://10.0.200.48:9092 \\
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \\
  -p 9092:9092 \\
  confluentinc/cp-kafka:7.6.0

</code></pre>
<blockquote>
<p>10.0.200.48는 Kafka 인스턴스의 프라이빗 IP입니다. 바뀌었으면 hostname -I | awk '{print $1}'로 다시 확인해서 반영하세요.</p>
</blockquote>
<hr>
<h2>✅ 5. 실행 확인</h2>
<pre><code class="language-bash">docker ps

</code></pre>
<p>Kafka, Zookeeper 둘 다 <code>Up</code>이면 성공입니다.</p>
<hr>
<h2>✅ 6. 토픽 테스트</h2>
<pre><code class="language-bash">docker exec -it kafka bash
kafka-topics --create --topic test --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
kafka-topics --list --bootstrap-server localhost:9092

</code></pre>

</details>

### 6. **S3 + CloudFront 구성 (프론트 배포)**

- `S3 버킷` 만들고 정적 웹 호스팅 켜기
- `CloudFront` 배포 구성
- 보안을 위해 **OAI** 설정 → S3 직접 접근 차단

<details>
<summary>접기/펼치기</summary>
<h2>✅ OAC (Origin Access Control) 기반 CloudFront + S3 구성</h2>
<blockquote>
<p>🎯 목표: 퍼블릭 차단된 S3 버킷에 CloudFront만 HTTPS로 접근하도록 설정</p>
</blockquote>
<hr>
<h2>✅ 1단계: S3 버킷 준비 (<code>newsum-web</code>)</h2>
<ul>
<li>정적 웹 호스팅은 켜지 않아도 OK (CloudFront가 직접 접근함)</li>
<li><strong>퍼블릭 접근 차단 전체 ON</strong></li>
<li><code>.env.production</code> 적용해서 빌드 → <code>dist/</code> 업로드</li>
</ul>
<hr>
<h2>✅ 2단계: CloudFront 배포 생성 (OAC 사용)</h2>
<h3>오리진 설정</h3>

항목 | 값
-- | --
오리진 도메인 | newsum-web.s3.ap-northeast-2.amazonaws.com (정적 웹호스팅 URL 아님)
오리진 액세스 | Origin Access Control (OAC) 새로 생성
이름 | 예: oac-newsum-web
서명 방법 | "확장된 서명 (SigV4)"
오리진 유형 | S3 선택


<hr>
<h2>✅ 배포 완료 후 테스트</h2>
<ul>
<li><code>https://new-sum.com</code> 으로 접속</li>
<li>React 앱 로딩 확인</li>
<li>브라우저 개발자 도구 → 네트워크 탭에서 응답 헤더 확인
<ul>
<li><code>via: cloudfront.net</code> 등 → 성공적 배포</li>
</ul>
</li>
</ul>
<!-- notionvc: 5a47572d-a74b-4e66-b913-9a631d9818fa -->
</details>

### 7. **도커 이미지 준비**

- 로컬에서 빌드한 Spring/Redis/Kafka/PostgreSQL 이미지
- EC2에 직접 `scp` 또는 `ECR` + `docker pull` 활용 가능

### 8. **로드밸런서 타겟 그룹에 EC2 연결**

- ALB의 target group `blue`/`green`에 각각 v1/v2 인스턴스 연결
- `/health` 등 헬스체크 엔드포인트 구성 권장


<details>
<summary>접기/펼치기</summary>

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
</details>

