# 🧾 언어: **Java 17**

## ✅ 선정 이유

- **LTS (Long-Term Support)** 버전으로 안정성과 호환성 확보
- **패턴 매칭**, **record**, **Sealed Classes** 등 현대적 문법 지원으로 가독성 및 유지보수성 향상
- Spring Boot 3.x부터 Java 17 이상을 요구하여 자연스럽게 호환

## 🔁 비교

| 버전 | 핵심 변화 |
| --- | --- |
| Java 8 | **- 람다(lambda) 표현식 도입**
- Stream API, Optional, Functional Interface
- Date/Time API 개선 (java.time)
- Default Method in Interface |
| **Java 11** | - `var` 지역 변수
- 새로운 HTTP Client- String 메서드 개선 (`strip`, `repeat`)
- LTS 버전 |
| **Java 17** | - `record`, `sealed class` 정식 도입
- `instanceof` 패턴 매칭
- switch 문 개선
- **Java 17 이상부터 Spring Boot 3.x 사용 가능** |
| **Java 21 (LTS)** | - `String templates`, `Unnamed classes`, `Virtual threads` 등 풍부한 신기능
- 패턴 매칭 확장, Sequenced Collection 추가 등
- **최신 기능은 많지만 생태계 호환성 미흡**, 실무 적용 신중 필요 |

## ♻️ Garbage Collector

| Java 버전 | GC 종류 | 특징 |
| --- | --- | --- |
| Java 8 | Parallel GC (default) | Throughput 중심, pause time 길음 |
| Java 11 | G1 GC (default) | pause 시간 감소, Full GC 감소, 유지 유용 |
| Java 17 | G1 (default), ZGC, Shenandoah | 대용량 heap 계열에서 <10ms 멈치기만으로 개조 |
| Java 21 | G1, ZGC 개정 | GC 통계 API 개선, 메모리 압력 대응 향상 |

> 결론적으로 G1을 디폴트롤 사용하게 되지만 상황에 따라 ZGC로 개선하는 방법을 고민해보자
> 

### ✔️ 실무 점점:

- Java 8에서 Java 17으로 만 올리는 것으로도 효율 증가
- Java 17+: ZGC / Shenandoah 적용과 테스트 필요

# 🧱 프레임워크: **Spring Boot 3.2.12**

## ✅ 선정 이유

- **Spring Framework 6 기반**, Jakarta EE 10 지원으로 최신 스펙 대응
- **AOT 컴파일 + GraalVM Native Image** 연동 용이
- **Observability (micrometer, tracing)** 기본 내장으로 운영/모니터링 용이
- 보안/성능/테스트/REST API 설계에 필요한 모듈들이 매우 탄탄하게 통합됨
- Spring Boot 3.2.12부터 GraalVM AOT 관련 버그 및 설정 안정화

## 🔁 비교

| Spring Boot 버전 | 주요 특징 |
| --- | --- |
| **2.x (Java 8~11)** | - Spring Framework 5 기반
- `javax.*` 기반 (Java EE 8)
- WebSecurityConfigurerAdapter 사용 |
| **3.x (Java 17 이상 필수)** | - Spring Framework 6 기반- `jakarta.*` 패키지 완전 전환 (Jakarta EE 10)
- `SecurityFilterChain`으로 보안 설정 방식 변경
- AOT 컴파일, Native Image 지원 강화
- Observability 내장 (micrometer, tracing 등) |

---

# 🏗 Build Tools

- **Gradle (Java DSL)**
    - Spring 공식 문서 기준 예제 대부분 Gradle 기반
    - Kotlin DSL보다 진입장벽 낮고 팀 간 공유 편리

### 🔁 비교

- Maven: 안정적이나 설정이 장황하고 속도 느림
→ Gradle은 빌드 속도 및 스크립트 관리 측면에서 우위

---

# 🗄️ DB: **PostgreSQL(v 15)**

## ✅ 선정 이유

### 📌 1. **트랜잭션 처리 방식 (MVCC)**

| 항목 | PostgreSQL | MySQL (InnoDB) |
| --- | --- | --- |
| **MVCC 방식** | ✅ **진짜 MVCC 기반** → 변경 전 데이터를 복사해서 트랜잭션 간 격리 보장 | ❗ Undo 로그 기반 → 복잡한 처리 경합 가능 |
| **동시성 처리** | ✅ 뛰어남 (SELECT → 락 안 걸림) | ⚠️ Read-Write 충돌 상황에서 경합 높음 |
| **VACUUM** | 필요하지만 자동화 가능 (autovacuum) | Undo 로그 저장 및 Purge 비용 증가 가능성 있음 |

> ✅ PostgreSQL은 대규모 동시성 환경에 훨씬 유리한 구조입니다.
> 

### 📌 2. **JSON 처리와 인덱싱**

| 항목 | PostgreSQL | MySQL |
| --- | --- | --- |
| **JSON 타입** | ✅ `JSON`과 **`JSONB`(바이너리)** 모두 지원 | ✅ `JSON`만 지원 |
| **인덱스** | ✅ **GIN**, **GiST**, **BTREE** → `JSONB` 필드 인덱싱 가능+ 
✅ **Partial Index**로 `NULL` 조건 최적화 가능 | ❌ JSON 필드 인덱스 없음(가상 컬럼 수동 생성 및 별도 인덱스 필요) |
| **검색 성능** | ✅ 구조화 + 인덱스 활용 가능 → 실시간 알림 조건 조회에 적합
✅ `WHERE json_field IS NULL` 조건에 **Partial Index** 적용해 빠른 필터링 가능 | MySQL은 생성 컬럼이나 특정 상수값 이용 등의 **우회적 설계**가 필요 |

**MySQL 일반 인덱스 vs PostgreSQL Partial Index 성능 비교**

| 항목 | MySQL 일반 인덱스 on `parent_id` | PostgreSQL Partial Index on `parent_id IS NULL` |
| --- | --- | --- |
| **인덱스 대상 행 수** | 전체 행 수 *N* | `parent_id IS NULL`인 행 수 *M* (보통 *M* ≪ *N*) |
| **인덱스 크기** | 약 `O(N)`→ B-Tree 전체 트리 저장 | 약 `O(M)`→ B-Tree에 *M*개 노드만 저장 |
| **쿼리 비용
<`SELECT ... WHERE parent_id IS NULL`>** | - 인덱스 루트에서 리프까지 `log₂(N)` 단계 탐색- 실제 리프 노드 *M*개 스캔
- I/O 비용 ∝ *M* | - 인덱스 루트에서 리프까지 `log₂(M)` 단계 탐색
- 리프 노드 *M*개 스캔
- I/O 비용 ∝ *M* (작은 트리, 더 빠름) |
| **쓰기(INSERT/UPDATE) 오버헤드** | 모든 행 INSERT/UPDATE 시 인덱스 갱신 (항상) | - `parent_id IS NULL`인 경우만 갱신
- 그 외에는 인덱스 불필요 → 쓰기 부하 감소 |
| **디스크 I/O** | 크고 완전한 트리 → 페이지 수가 많아 더 많은 I/O | 작은 부분 트리 → I/O 횟수 감소 |
| **메모리 캐시 활용** | ❌ **전체 인덱스 트리를 캐시에 올려야 하므로 비효율적**
- `parent_id` 전체에 대해 인덱스가 생성되므로, 루트~리프까지 많은 **B-Tree 노드/페이지를 캐시에 적재**해야 함
- 자주 사용되지 않는 대댓글(`parent_id IS NOT NULL`)도 포함되어 **쿼리와 무관한 노드를 캐시**하게 됨 | ✅ **선택된 조건의 소규모 인덱스만 캐시에 적재됨**
- 인덱스에 포함되는 데이터는 `parent_id IS NULL`인 루트 댓글만이므로, **필요한 노드만 캐시에 올라감**
- 인덱스 트리 자체가 작고 단순하여 
**Buffer Pool(Cache Memory) 점유도 낮음**, 쿼리 처리 효율 증가 |
| **관리 복잡도** | 단일 CREATE INDEX 문
`CREATE INDEX idx_parent ON comment(parent_id);` | 조건절 포함 한 줄
`CREATE INDEX idx_root_comments ON comment(parent_id) WHERE parent_id IS NULL;` |

### 📌 3. **확장성과 기능 완성도**

| 기능 | PostgreSQL | MySQL |
| --- | --- | --- |
| CTE / WITH 재귀 쿼리 | ✅ 지원 (문법/성능 모두 우수) | ❌ 재귀 CTE 성능 불안정 |
| Window Function | ✅ 우수 (표준 준수도 높음) | ✅ 가능하지만 기능 제한 있음 |
| Partial Index / Expression Index | ✅ 지원 | ❌ 제한적 |
| Full-Text Search | ✅ 내장 지원 + GIN 인덱스 | ❌ 기본 MySQL은 미흡, 외부 연동 추천 |

### 📌 4. **실무 적용성 및 유지보수**

| 기준 | PostgreSQL | MySQL |
| --- | --- | --- |
| 대규모 트랜잭션 처리 | ✅ 우수 | ⚠️ Lock 경합 증가 가능성 |
| 데이터 모델링 유연성 | ✅ JSONB, 하위 쿼리 최적화 다양
관계형 + 반정형(JSON) 데이터를 자연스럽게 함께 사용 가능 | JSON 데이터 활용하려면 비정형 컬럼을 별도 테이블로 분리해야 성능 확보 가능 |
| 확장성 / 샤딩 | ✅ Citus, pg_shard, TimescaleDB 등 외부 모듈을 통해 쉽게 분산처리 가능 파티셔닝 우수 | 별도의 미들웨어나 솔루션(MySQL Fabric, Vitess, ProxySQL)을 통해 샤딩을 구현
 |
| 일관성 모델 | ✅  **강한 일관성**. 
- 트랜잭션 특성상 **모든 쓰기는 일관되게 커밋
-**2PC로 **샤드 간 원자성** 유지. 
- 리플리카 사용 시 PostgreSQL 동기/비동기 복제 옵션에 따름. 
- 기본적으로 단일 노드 수준의 ACID를 분산까지 확장. | **최종 일관성**(eventual consistency) 경향. 
- **기본 MySQL 비동기 복제 사용으로 각 샤드의 primary와 레플리카 간 지연 가능** |

> ✅  **결론
대댓글 검색을 위한 `parent_id IS NULL` 조회 전용**이라면
**PostgreSQL**: `Partial Index` 사용이 가장 효율적
**MySQL**: 일반 인덱스 (`CREATE INDEX idx_parent …`) 만 지원 → 불필요한 모든 행 인덱싱 발생
(인덱스는 `NULL`, `1`, `2`, `3`, ... 등 **모든 값**을 대상으로 만들어짐)
**쓰기 부하**, **디스크 사용량**, **검색 속도** 면에서 PostgreSQL Partial Index가 **더 가볍고 빠르며**, 유지보수 비용도 낮습니다.
> 

---

## 📡 **SSE(Server Sent Event)**

### ✅ 선정 이유

알림 시스템은 단방향 실시간 메시지 전달(서버 → 클라이언트)만을 필요로 하기 때문에, 클라이언트와 서버 간의 복잡한 상호작용은 요구되지 않음. 따라서 SSE(Server-Sent Events)를 알림 전송 방식으로 채택

<aside>
💡

### **🔔 알람 시스템 기술 선정 개요**

알람 시스템은 다음과 같은 **비동기 이벤트 중심 구조**를 가지며, 각 이벤트는 서로 다른 마이크로서비스에서 발생합니다:

- 오전 8시/12시/18시: Top3 알림 (스케줄러 기반)
- 유저 키워드 즐겨찾기 → 새로운 뉴스 발행 시 알림
- 댓글에 답글이 달릴 때 알림
- 댓글 좋아요 수가 일정 임계치(100, 1000 등)를 초과할 경우 알림
    
    → 모든 이벤트는 실시간성, 유저별 맞춤 알람, 빠른 조회/삭제/읽음 처리 기능이 요구됩니다. 따라서 **Kafka + Redis + SEE** 조합을 통해 **이벤트 수집 → 알람 생성 → 알람 전달**의 전 과정을 분리된 컴포넌트로 처리합니다.
    

---

</aside>

### 🔁 **Redis만 사용할 경우와의 차이점**

| 항목 | SSE | Redis Pub/Sub |
| --- | --- | --- |
| 메시지 전송 | 가능 (개별 유저에게 Push) | 가능 (브로드캐스트) |
| 메시지 수신 처리 | ⭕ 서버가 직접 클라이언트에게 전송 | ❌ 직접 수신 불가 (중간 Consumer 필요) |
| 클라이언트 연결 | ⭕ 브라우저에서 직접 연결 유지 | ❌ (Redis는 브라우저 연결 안 됨) |
| 실시간 전송 | ⭕ 실시간 전송 가능 | ❌ 직접 Push 불가능 |

---

# 🧱 메시지 브로커: Kafka(v3.6) + ZooKeeper(v3.8)

## ✅ Kafka 선정 이유

Kafka는 알람 시스템에서 발생하는 **댓글, 좋아요, 키워드 알림, 스케줄링 알림 등 다양한 이벤트를 비동기적으로 처리하기 위한 이벤트 허브**로서 선정되었습니다.

| 항목 | 설명 |
| --- | --- |
| **이벤트 허브** | 댓글 생성, 좋아요 수 임계 초과, 시간별 랭킹 게시 등 다양한 알림 이벤트를 **하나의 중앙 토픽 체계**로 통합 |
| **내구성 보장** | 메시지를 디스크 기반 로그로 저장하여 **장애 시에도 데이터 유실 없이 복구** 가능 |
| **유저 분기 처리** | Kafka 메시지에 `userId` 포함 → 알림 생성기가 이를 기준으로 **유저별 알림 생성 및 분기 가능** |
| **수평 확장성** | Consumer Group 모델로 병렬 소비 가능 → **유저 수 증가 및 이벤트 폭주 상황 대응 가능** |
| **메시지 재처리** | 오프셋 기반 메시지 소비 구조 → **실패 시 재처리, 순차 처리 보장** |
| **SSE 전송과 연계 용이** | Kafka에서 소비된 메시지를 Redis에 저장 후 → SSE로 실시간 전송하는 **모듈 간 비동기 처리에 최적화** |
| **Spring Boot 호환** | Spring Kafka 3.0+, Spring Boot 3.x와 완벽한 통합성 확보 |

## 🔁 Kafka vs RabbitMQ: 장단점 비교

| 항목 | Kafka | RabbitMQ |
| --- | --- | --- |
| **메시지 처리 모델** | **로그 기반 스트리밍** (Append-only log) | 메시지 큐 기반 (Queue+ACK) |
| **성능** | ✅ 수십만 건/초 처리 가능 (디스크 기반 대용량 스트림에 최적) | ⚠️ 처리량 낮음 (메모리 기반 + ACK 처리 비용 발생) |
| **재처리 지원** | ✅ 오프셋 기반 → 이전 메시지 재소비 가능 | ❌ 기본 구조에서는 불가능 (수동 백업 없으면 유실) |
| **내구성/신뢰성** | ✅ 디스크 로그 + 복제 → 내결함성 우수 | ✅ durable queue로 보장 가능하나 설정 필요 |
| **메시지 순서 보장** | ✅ 파티션 내 순서 보장 | ⚠️ 기본 큐는 병렬 소비 시 순서 보장 어려움 |
| **사용 시나리오** | **대규모 스트리밍**, 알람, 로그 수집, 실시간 이벤트 | **즉시 처리**, 단건 요청 큐잉, RPC(비동기 명령 큐) |

## 🔁 RabbitMQ 사용 시 문제점

| 항목 | 문제점 |
| --- | --- |
| 장기 메세지 보관 어려움 | 큐 특성상 메시지 소비 후 삭제되는 구조로, Kafka처럼 장기 보관 및 리플레이가 어려움 |
| 재처리 구조 미흡 | 메시지가 큐에서 제거되면 다시 처리하거나 특정 시점으로 이동하는 기능이 제한적 → 장애 상황에서 유실/중복처리 대응 어려움 |
| **처리 순서** | 기본적으로 **큐에서 여러 소비자가 병렬로 처리**하기 때문에, 메시지 처리 순서가 보장되지 않음 → **알림 순서 왜곡** 가능성 존재 |

> ✅ 우리 서비스는 실시간 알림을 “이벤트 스트림”으로 처리하고, 사용자별 맞춤 알림을 만들어 Redis/SSE로 넘기는 구조이기 때문에, **Kafka의 고속 스트리밍, 메시지 재처리, 수평 확장성**이 알림 처리에 적합합니다.
> 

## 🔁 Kafka 운영 방식 선택: ZooKeeper vs KRaft (Raft Mode)

Kafka 3.x부터 **ZooKeeper를 제거한 순수 KRaft(Kafka Raft)** 모드가 도입되었지만,

**우리 서비스에서는 안정성과 실전 운영 경험을 기반으로 여전히 ZooKeeper 방식을 선택**했습니다.

| 항목 | Kafka + ZooKeeper | Kafka (KRaft Mode) |
| --- | --- | --- |
| **성숙도** | ✅ 다년간 운영 검증된 클러스터 모델Kafka의 기본 운영 방식으로 많은 가이드와 사례 존재 | ⚠️ Kafka 3.3 이후 **비로소 안정화 중**, 실무 도입은 제한적 |
| **리더 선출** | ✅ ZooKeeper 기반 선출 프로토콜은 **검증된 장애 복구 경험** 다수 존재 | 🟡 Raft 알고리즘 기반으로 자체 리더 선출, 아직 커뮤니티 경험 부족 |
| **운영 툴 호환성** | ✅ 대부분의 Kafka 운영 도구, Metric 시스템은 ZooKeeper 기반 | ⚠️ 일부 도구/운영 툴에서 KRaft 미지원 또는 제한적 지원 |
| **도입 안정성** | ✅ 현시점 기준으로는 대부분 **생산환경 권장** | 🟡 아직 **학습 및 PoC(파일럿 테스트)** 단계에 적합 |

> ✅ ZooKeeper 기반 Kafka는 실전에서 수많은 장애와 복구 사례를 통해 검증된 모델입니다.
> 
> 
> → **안정성, 운영 툴 호환성, 커뮤니티 자료** 등을 고려하여 현시점에서는 **Kafka + ZooKeeper 구성이 더 실용적**입니다.
> 

---

## 🔁 Kafka 미사용 시 발생할 수 있는 문제

| 문제점 | 설명 |
| --- | --- |
| **서비스 간 결합도 증가** | 알림 이벤트마다 Redis나 DB에 직접 접근하게 되어 **도메인 간 의존도 상승** |
| **유실 위험** | Redis Pub/Sub만 사용할 경우, **구독 중이 아닌 유저의 메시지는 유실됨** |
| **재처리 불가** | 메시지에 대한 로그가 없기 때문에, **에러 발생 시 복구나 재처리 불가** |
| **순서 보장 어려움** | Redis는 순서 보장 구조가 아니므로, **유저 알림의 시퀀스 관리 어려움** |
| **대량 트래픽에 불안정** | Redis는 기본적으로 메모리 기반이기 때문에 **장기 저장 및 병렬 분산 처리 어려움** |

## ✅ 정리

> Kafka는 알람 시스템에서 발생하는 다양한 이벤트(댓글, 좋아요, 스케줄러 등)를 내결함성 있게 처리하고, 분산 환경에서도 안정적으로 유저별 알림 흐름을 분기할 수 있게 도와줍니다.
> 
> 
> RabbitMQ는 소규모 RPC 요청이나 단건 큐잉에는 적합하지만, 재처리 불가, 순서 보장 한계, 확장성 부족으로 인해 **우리처럼 사용자 이벤트 흐름에 따라 지연 없이 알림을 처리해야 하는 서비스에는 부적합**합니다.
> 
> 또한, 운영 안정성을 고려해 **Kafka + ZooKeeper 구성**을 우선 선택하고, 차후 Kafka 4.x에서 KRaft가 안정화되면 전환을 검토하는 것이 바람직합니다.
> 

---

# 🚀 Redis (v7.2.4) & Caffeine 기반 하이브리드 캐시 구조

## 🌐 하이브리드 캐시 전략 도입 배경

우리 서비스는 웹툰/게시판 기반의 **알림 시스템, 조회수 및 좋아요 집계, OAuth 인증** 등 다양한 기능에서

**다수의 WAS 인스턴스 간 데이터 일관성과 고속 응답성**을 동시에 충족시켜야 하는 환경입니다.

단일 캐시 방식으로는 이런 요구사항을 모두 만족시키기 어렵기 때문에,

우리는 Redis(Global Cache)와 Caffeine(Local Cache)를 함께 사용하는 **하이브리드 캐시 구조**를 도입했습니다.

---

## 🔁 Local Cache만 사용할 경우의 문제점

| 문제점 | 설명 |
| --- | --- |
| **데이터 불일치** | WAS 간 캐시가 서로 달라, 서버마다 알림 목록이나 좋아요 수가 다를 수 있음 |
| **확장성 제약** | 인스턴스 수가 늘수록 캐시 중복 증가로 메모리 낭비 발생 |
| **세션 공유 어려움** | OAuth 인증 후 세션 정보가 인스턴스마다 분리되어 인증 오류 발생 가능 |
| **캐시 무효화 복잡성** | 하나의 인스턴스에서 갱신된 캐시를 다른 인스턴스가 인지하지 못함 |

---

## ⚙️ 하이브리드 캐시 전략 개요

### ✅ Caffeine(Local Cache)의 역할

| 항목 | 설명 |
| --- | --- |
| **초고속 응답** | 자주 조회되는 데이터에 대해 Redis 접근 없이 WAS 메모리에서 처리 |
| **로드 감소** | Redis로의 반복 요청을 줄여 전체 시스템 부하 완화 |
| **사용 예시** | 고정된 카테고리 목록, 정적 태그 정보, 최근 몇 초 내 동일 알림 재조회 등 |

### ✅ Redis(Global Cache)의 역할

| 항목 | 설명 |
| --- | --- |
| **데이터 일관성 유지** | 모든 인스턴스가 같은 Redis에 접근하여 동일한 데이터를 조회 |
| **복잡한 연산 처리** | ZSet 기반 정렬, 조회수 증가, TTL 삭제, 순위 계산 등 |
| **SSE 및 이벤트 연동** | Kafka 이벤트 기반으로 Redis에 저장 후 SSE로 사용자에게 실시간 전달 |
| **사용 예시** | 알림 목록, OAuth 세션, 좋아요 상태, 최근 본 콘텐츠, 인기 콘텐츠 등 |

---

## 🧠 글로벌 캐시 인메모리 DB 후보: Redis vs Memcached

| 인메모리 DB | 설명 |
| --- | --- |
| **Redis** | Key-Value + 다양한 자료구조(ZSet, Hash 등)를 지원, 정렬/세션/통계에 적합 |
| **Memcached** | Key-Value 중심의 단순 캐시, TTL 기반 데이터 캐싱에 적합 |

---

## 🎯 그중 Redis를 선택한 이유

| 항목 | Redis | Memcached | Redis를 선택한 이유 |
| --- | --- | --- | --- |
| 자료구조 | ✅ ZSet, Hash, List 등 | ❌ Key-Value만 | 알림 정렬, 좋아요 처리, 세션 관리 등 다양한 로직 구현 가능 |
| 정렬 기능 | ✅ ZSet 기반 정렬 | ❌ 정렬 기능 없음 → 데이터 정렬은 별도 DB나 애플리케이션 로직에서 처리해야 함 | 알림 시간순 정렬, 인기 콘텐츠 순위 구현 |
| 세션 관리 | ✅ SETEX 등 TTL 설정 지원
(SETEX, EXPIRE) 용이 | ⚠️ TTL만 가능하며, 세션 구조 관리 어려움 (직렬화/역직렬화 필요)	 | OAuth 토큰/세션 저장 용이 |
| 클러스터링 | ✅ Redis Cluster, Sentinel 지원 | ❌ 기본적으로 단일 인스턴스, 수동 샤딩 필요 | 사용자 증가 대비 수평 확장 가능 |
| 운영 도구 | ✅ RedisInsight, AOF, 모니터링 툴 다양 | ⚠️ 운영 도구 제한적, 기본적인 캐시 용도로 설계됨 | 장애 복구, 운영 자동화에 유리 |
| SSE 연계 | ✅ Kafka ↔ Redis ↔ SSE 연동 자연스러움 | ⚠️ 메시지 스트림 기반 아키텍처와 직접 연동 어려움 | 이벤트 기반 실시간 알림 처리 최적화 |

---

## ➕ Redis 활용: 알림 외 주요 영역

| 기능 | 설명 |
| --- | --- |
| **조회수 캐싱** | `INCR` → 5분마다 배치로 DB 반영 (성능 부하 감소) |
| **좋아요 상태 관리** | `SETNX` 중복 방지, `ZINCRBY` 집계, `DEL` 취소 처리 |
| **OAuth2 세션 관리** | `SETEX`로 토큰 TTL 설정 → 빠른 인증 응답 |
| **최근 본 콘텐츠** | `LPUSH` + `LTRIM`으로 유저별 최근 콘텐츠 리스트 관리 |
| **요청 속도 제한** | `INCR` + `EXPIRE`로 API rate limit 적용 가능 |

---

## ⚠️ Redis 단독 사용 시 한계 및 보완 전략

| 한계 | 설명 | 보완 방법 |
| --- | --- | --- |
| Pub/Sub 유실 가능 | 연결이 없을 경우 알림 누락 | Kafka로 이벤트 기록 후 Redis 저장 |
| 데이터 소실 위험 | Redis 재시작 시 휘발 가능 | AOF/RDB 백업 + PostgreSQL 연계 저장 |
| 메모리 사용량 증가 | 알림 수 많아질수록 RAM 부담 | TTL 설정 + 사용자별 ZSet 수 제한 |
| 네트워크 부하 | 모든 요청이 Redis로 집중될 수 있음 | Caffeine을 통해 빈번한 조회는 WAS 내에서 처리 |

---

## ✅ 최종 요약 및 결론

우리 서비스는 Caffeine(Local Cache)과 Redis(Global Cache)를 병행하는 **하이브리드 캐시 전략**을 통해,  성능(속도)과 데이터 일관성(정확성)을 충족하려고 합니다.

### Redis는 다음과 같은 이유로 글로벌 캐시 구조에 최적입니다:

- `ZSet`, `Hash`, `List` 등으로 다양한 데이터 요구에 대응
- Kafka와 연계한 SSE 기반 실시간 알림 처리
- OAuth 인증, 좋아요, 조회수 등 실시간 사용자 데이터를 안정적으로 처리
- 클러스터링 및 운영 도구 지원으로 고가용성 확보

### Caffeine은 다음과 같은 상황에서 Redis를 보완합니다:

- 고정 데이터, 반복 조회 등 Redis 요청이 불필요한 항목을 WAS 메모리에서 직접 처리
- Redis 트래픽을 분산시켜 전체 응답 속도 향상
- 최근 조회 결과 재사용 등에서 ms 단위 응답 제공

이 하이브리드 구조는 향후 **서비스 트래픽 증가나 시스템 확장**에도 유연하게 대응 가능하며,

**성능, 확장성, 안정성을 동시에 갖춘 캐시 아키텍처입니다.**

---

# `🛠️` ElasticSearch(V8.x)

## ✅ 선정 이유

ElasticSearch는 **대용량 텍스트 기반 검색**에 최적화된 분산형 검색엔진으로, 키워드 기반 알림 및 웹툰 탐색 기능에서 빠르고 유연한 검색을 제공하기 위해 도입을 고려했습니다.

특히, 사용자가 직접 구독한 키워드를 기준으로 웹툰 내용을 **부분 일치, 형태소 분석, 자동 완성** 등을 통해 검색할 수 있어 사용자 경험(UX)을 극대화할 수 있습니다.

| 항목 | 설명 |
| --- | --- |
| 전문 검색 | 전체 텍스트(Full-Text) 기반 검색 지원 → 웹툰 제목, 설명, 태그 등 키워드 검색에 적합 |
| 형태소 분석 | **한국어 형태소 분석기(Nori 등)**를 통해 문장 내 키워드 추출 및 일치도 높은 결과 제공 |
| 유연한 쿼리 | AND/OR, 범위, 우선순위 설정 등 다양한 검색 연산 지원 |
| 오토컴플리션 | 검색 입력 시 실시간 자동 완성 기능 지원 → UX 강화 |
| 확장성 | 수백만 건의 문서에 대해 빠른 응답 성능을 유지하며, 수평 확장에 유리 |

## ✅ 적용 시나리오

| 시나리오 | 상세 |
| --- | --- |
| 🔍 키워드 기반 탐색 | 사용자가 입력한 키워드를 기반으로 전체 웹툰 DB에서 관련 작품 탐색 |
| ✏️ 자동완성 | 사용자가 입력 도중, 관련 키워드를 자동 완성 형태로 제시하여 검색 UX 향상 |
| 📈 검색 로그 분석 | 키워드 클릭 수, 검색 수 등을 집계하여 인기 키워드 및 사용자 선호 파악 |
| 🧠 한국어 형태소 분석 
**(Nori Tokenizer)** | 사용자의 검색어를 형태소 단위로 분해하여 오탈자, 조사 포함, 어간 형태 차이 등에도 유연하게 대응하여 더 정확한 검색 결과 제공 |

## ✅ 정리

> ElasticSearch는 웹툰 서비스의 키워드 기반 알림 및 탐색 기능에서 빠르고 유연한 검색 기능을 제공하여, 사용자 만족도를 극대화할 수 있는 핵심 구성 요소입니다. RDB만으로는 구현하기 어려운 형태소 분석, 오토컴플리션, 유사도 정렬 등을 손쉽게 제공하며, Kafka와 연동하여 실시간 색인도 가능합니다.
> 

---

# 🧰 유틸 및 라이브러리 비교

| 목적 | 도구 | 비교/선정 이유 |
| --- | --- | --- |
| API 문서 | SpringDoc(OpenAPI 3) | SpringBoot 3.x 호환성과 자동화 측면에서 유리 |
| 페이징 | Spring Data Pageable | Pageable은 정형화된 방식 제공, 유지보수 용이 |
| Query 최적화 | QueryDSL | QueryDSL은 IDE 지원과 표현력이 훨씬 뛰어남 |
| 캐시 | Redis + Caffeine | Redis는 분산용, Caffeine은 in-memory 성능 우수한 하이브리드 구성 |
| 암호화 | spring-security-crypto | 보안 인증된 공식 모듈 사용으로 안정성 확보 |
| 외부 HTTP 통신 | WebClient | RestTemplate은 deprecated, WebClient는 비동기 대응 가능 |
| DB 마이그레이션 | Flyway | Flyway는 직관적이고 가볍고, 커뮤니티 활발함 |
| 템플릿 렌더링 | Thymeleaf | JSP는 구식, Mustache는 확장성 부족. Thymeleaf는 Spring과 가장 높은 호환성 |
| 개발 생산성 | Lombok | 필드/Getter/생성자 반복 제거로 유지보수 효율 향상 |

---

# ✅ 테스트 도구

| 구분 | 도구 | 이유 |
| --- | --- | --- |
| 단위 테스트 | JUnit 5 | JUnit은 Spring 공식 지원, 생태계 친화적 |
| 통합 테스트 | Testcontainers | Testcontainers는 실제 환경과 유사하게 테스트 가능 |
| Mocking | Mockito | Mockito가 사용성, 문서, 지원 측면에서 우위 |
| 커버리지 분석 | Jacoco | Jacoco는 최신 Gradle과의 호환성 우수, 커뮤니티 활발 |
| 정적 분석 | SonarQube | 코드 품질 및 보안 결함을 정적 분석으로 식별, CI/CD와 통합 용이 |
| API 테스트 | Rest Assured | 직관적인 문법으로 REST API 테스트 작성 가능, Spring과의 통합 우수 |

---

# 🔐 인증 / 인가 도구

- **Spring Security 6.2.x** 기반 보안 구조 적용
- **OAuth2 기반 소셜 로그인 (Kakao)**
    - `spring-security-oauth2-client`를 활용한 OAuth2 로그인
    - 카카오 플랫폼을 통한 사용자 인증 처리
- **JWT + Refresh Token** 기반 토큰 인증 설계
    - Access Token: 짧은 수명의 토큰으로 사용자 인증
    - Refresh Token: 장기 유지용, Access Token 재발급용
- **Role vs Permission 기반 인가 정책**
    - Role: `ROLE_USER`, `ROLE_ADMIN` 등 사용자 역할 기반 권한 설정 가능(추후 변경 가능)
    - Permission: 특정 리소스에 대한 세분화된 접근 권한 가능

---

## 📜 Logging / Monitoring 도구

| 항목 | 도구 | 이유 |
| --- | --- | --- |
| Logging | SLF4J + Logback + MDC | Logback은 Spring Boot 기본 내장, MDC(Mapped Diagnostic Context)로 사용자별 로그 트레이싱 가능 |
| 모니터링 | Spring Boot Actuator + Prometheus + Grafana | 시스템 상태 및 커스텀 메트릭 노출에 Actuator 사용, Prometheus는 시계열 데이터 수집에 강점, Grafana는 시각화 탁월 |
| 로그 집계/분석 (옵션) | ELK Stack (Elasticsearch, Logstash, Kibana) | 분산 환경 로그 집계에 적합, 정제 및 시각화 가능 |
| 경고 및 알림 | Alertmanager | Prometheus와 연동되어 조건 기반 경고 및 Slack/Email 알림 전송 가능 |

---

# 🛠 DevTool 및 설정

| 항목 | 도구 | 이유 |
| --- | --- | --- |
| Lombok | 컴파일 전용 애노테이션 도구로 생산성 향상 | Getter, Setter 등 반복되는 코드 최소화 |
| Flyway  | DB 마이그레이션, DDL 관리 자동화 | 편리한 비밀번호 버전관리 |
| Thymeleaf | HTML 기반 서버 사이드 렌더링 템플릿 | 이메일 알림 전송 시 사용 |
| P6Spy | `com.github.gavlyukovskiy:p6spy-spring-boot-starter` | SQL 로그 및 성능 분석을 위한 투명한 쿼리 로깅 도구 |

---

# 🧪 코드 품질 관리

| 항목 | 도구 | 설명 |
| --- | --- | --- |
| 코드리뷰 자동화 | CodeRabbit | GitHub 기반 PR 리뷰 자동화 툴로 협업 생산성 향상 |
| 코드 스타일 정적 분석 | Checkstyle | Google Java Style 또는 사내 룰셋 기반으로 코드 스타일 검사 수행. 사전 커밋 훅이나 CI 단계에 통합 가능. |

---

## 🧩 기타 고려 사항

- Kafka vs RabbitMQ: 실시간 알림 기반 메시징에 Kafka가 더 적합 (내결함성, 확장성)
- Caffeine vs Ehcache: Local 캐싱은 Caffeine이 속도 및 구성 측면에서 더 단순
- 외부 API 통신은 WebClient (RestTemplate은 deprecated)
- 멀티 모듈 구조로 계층 분리: `:core`, `:api`, `:infra`