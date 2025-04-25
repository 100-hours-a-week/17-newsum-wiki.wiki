**뉴썸(Newsom) AI 서비스 개발 계획 \- 1단계: 모델 API 설계 (초안 v1.7)**

**1\. 문서 개요**

* 본 문서는 "뉴썸(Newsom)" AI 서비스 개발의 전체 8단계 중 1단계인 **모델 API 설계** 및 이와 연관된 **서비스 로직 API 설계**에 대한 내용을 다룹니다.  
* 뉴썸 서비스는 뉴스 기사를 만화 형식으로 요약하여 제공하며, 이를 위해 다양한 AI 모델과 LangGraph 기반 워크플로우를 활용합니다.  
* 본 설계 단계의 목표는 다음과 같습니다.  
  * AI 모델(LLM, 이미지) 기능을 호출하기 위한 **모델 API 서버 인터페이스** 정의 (FastAPI/LangGraph 서버가 클라이언트)  
  * 만화 생성 워크플로우를 시작하고 상태를 추적하기 위한 **서비스 로직 API 서버 (FastAPI/LangGraph) 인터페이스** 정의 (백엔드 서버(BE)가 클라이언트)  
* 이 문서는 초기 MVP 개발 및 향후 확장성을 고려한 API들의 기본 구조와 명세를 정의하는 초안입니다.

**2\. 목표**

* AI 모델 기능 호출을 위한 표준화된 인터페이스 제공 (모델 API 서버)  
* 백엔드(BE)에서 만화 생성을 요청하고 진행 상황을 관리할 수 있는 인터페이스 제공 (서비스 로직 API 서버 \- **폴링 및 스트리밍 방식 포함**)  
* 각 LangGraph Agent의 요구사항을 충족하는 API 엔드포인트 정의 (모델 API 서버)  
* 요청/응답 데이터 형식을 명확히 하여 시스템 간 연동 오류 최소화  
* MVP 단계의 빠른 구현 및 테스트 지원, 향후 확장성 고려

**3\. 대상 모델 (AI Models)**

* **LLM:** unsloth/Llama-3.2-3B-Instruct (Fine-tuned), vLLM 서빙  
* **Image Model:** black-forest-labs/FLUX.1-dev \+ ControlNet (Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro-2.0)

**4\. 서비스 아키텍처 및 구성 요소 역할**

* **전체 흐름 (개략적):**  
  1. 사용자 요청 → 백엔드 서버(BE)  
  2. BE → **서비스 로직 API 서버 (POST /v1/comics 또는 POST /v1/comics/stream) 호출** (만화 생성 요청)  
  3. FastAPI/LangGraph 서버 (워크플로우 시작):  
     * Collectors, Scraper (뉴스 수집/처리)  
     * Analyzer, Humorator, ScenarioWriter → **모델 API 서버 (/v1/llm/generate) 호출**  
     * Imager → **모델 API 서버 (/v1/image/generate 또는 /v1/image/generateWithControlNet) 호출**  
  4. 모델 API 서버 → FastAPI/LangGraph 서버 (LLM/이미지 생성 결과 응답)  
  5. FastAPI/LangGraph 서버 → S3 (결과 저장).  
     * **폴링 방식:** BE가 **서비스 로직 API 서버 (GET /v1/comics/{comicId})** 주기적 호출.  
     * **스트리밍 방식:** FastAPI/LangGraph 서버가 연결된 BE 클라이언트에게 **SSE 이벤트 전송**.  
  6. BE → 사용자 (결과 전달)  
* **주요 구성 요소 역할 및 연동 관계:**  
  * **백엔드 서버 (BE):** 사용자/요청 관리, **서비스 로직 API 서버 호출 클라이언트 역할**. (폴링 또는 스트리밍 연결)  
  * **FastAPI/LangGraph 서버 (Service Logic):** 워크플로우 오케스트레이션, **모델 API 서버 호출 클라이언트 역할**, 스토리지/BE 연동, **백엔드(BE)를 위한 서비스 로직 API 제공 역할** (폴링 및 스트리밍 엔드포인트 포함).  
  * **모델 API 서버 (AI Models):** LLM/이미지 모델 서빙, API 요청 처리, 모델 상태 정보 제공.  
  * **ngrok (MVP):** Colab 모델 API 서버 외부 노출.

**\--- 모델 API 서버 명세 (AI Models API Specification) \---**

**(FastAPI/LangGraph 서버가 호출하는 API)**

**5\. 모델 API 공통 명세 (Common Model API Specifications)**

* **5.1. API 설계 원칙:** RESTful, 명확한 엔드포인트, 버전 관리(/v1/), 일관성.  
* **5.2. 데이터 포맷:** JSON, UTF-8, Content-Type: application/json.  
* **5.3. 인증 방식 (MVP):** Static API Key (Authorization: Bearer \<PRE\_SHARED\_STATIC\_TOKEN\>). /health 제외 모든 엔드포인트 인증 필요.  
* **5.4. 오류 처리:** 표준 HTTP 상태 코드, 오류 응답 본문에 error\_code, error\_message, request\_id 포함.

**6\. 모델 API 엔드포인트 정의 (Model API Endpoint Definitions)**

* **6.1. 상태 확인 API:** GET /health (인증 불필요)  
* **6.2. 모델 상태 확인 API:** GET /v1/models/status (인증 필요)  
* **6.3. LLM API:** POST /v1/llm/generate (인증 필요)  
* **6.4. Image Model API (일반):** POST /v1/image/generate (인증 필요, ControlNet 파라미터 *옵션*)  
* **6.5. Image Model API (ControlNet 필수):** POST /v1/image/generateWithControlNet (인증 필요, ControlNet 파라미터 *필수*)

**7\. 모델 API 요청/응답 형식 상세 (Detailed Model API Request/Response Formats)**

* **7.1. LLM API (/v1/llm/generate)** (요청/응답 예시)  
* **7.2. Image Model API (일반) (/v1/image/generate)** (요청/응답 예시)  
* **7.3. 모델 상태 확인 API (/v1/models/status)** (요청/응답 예시)  
* **7.4. Image Model API (ControlNet 필수) (/v1/image/generateWithControlNet)** (요청/응답 예시)

*(각 API의 상세 요청/응답 형식은 v1.6 문서 내용과 동일)*

**\--- 서비스 로직 API 서버 명세 (FastAPI/LangGraph API Specification) \---**

**(백엔드(BE) 서버가 호출하는 API)**

**8\. 서비스 로직 API 공통 명세 (Common Service Logic API Specifications)**

* **8.1. API 설계 원칙:** RESTful, 명확한 엔드포인트(/v1/comics), 상태 코드 활용.  
* **8.2. 데이터 포맷:** JSON, UTF-8, Content-Type: application/json (스트리밍 API 제외).  
* **8.3. 인증 방식 (MVP):** 내부 통신 간주 또는 간단한 API Key 방식 고려.  
* **8.4. 오류 처리:** 표준 HTTP 상태 코드, 오류 응답 본문에 식별 가능한 오류 코드/메시지 포함. (스트리밍 API의 경우, 오류 발생 시 특정 에러 이벤트를 전송하고 연결 종료).

**9\. 서비스 로직 API 엔드포인트 정의 (Service Logic API Endpoint Definitions)**

* **9.1. 만화 생성 시작 API (비동기):** POST /v1/comics  
* **9.2. 만화 상태 및 결과 조회 API (폴링):** GET /v1/comics/{comicId}  
* 미사용기능 제외. ~~**9.3. 만화 생성 피드백/수정 요청 API (옵션):** PATCH /v1/comics/{comicId} (MVP 이후 고려)~~
* 미사용기능 제외. ~~**9.4. 만화 생성 시작 API (스트리밍):** POST /v1/comics/stream~~
***


**10\. 서비스 로직 API 요청/응답 형식 상세 (Detailed Service Logic API Request/Response Formats)**

* **10.1. 만화 생성 시작 API (비동기) (POST /v1/comics)**  
  * **설명:** 새로운 만화 생성을 비동기적으로 시작. LangGraph 워크플로우 트리거.  
  * **요청 본문:** { "user\_id": "...", "initial\_prompt": "...", "style\_preference": "...", "callback\_url": "..." (옵션) }  
  * **성공 응답 (202 Accepted):** { "comic\_id": "...", "status": "pending", "message": "..." }  
* **10.2. 만화 상태 및 결과 조회 API (폴링) (GET /v1/comics/{comicId})**  
  * **설명:** 특정 만화의 상태 및 결과 조회.  
  * **경로 파라미터:** comicId  
  * **성공 응답 (200 OK):** (v1.5 문서와 동일한 상세 상태 정보 JSON)  
    {  
      "comic\_id": "...",  
      "status": "image\_generating\_panel\_1", // 예시 상태  
      "status\_message": "...",  
      // ... 기타 정보 및 패널 데이터  
      "final\_comic\_url": null // 완료 시 URL  
    }

* **10.3. 만화 생성 피드백/수정 요청 API (옵션) (PATCH /v1/comics/{comicId})**  
  * **설명:** (MVP 이후) 사용자 피드백 반영 요청.  
  * **경로 파라미터:** comicId  
  * **요청 본문:** { "action": "edit\_dialogue/regenerate\_image", "panel\_number": X, "data": { ... } }  
  * **성공 응답 (202 Accepted):** { "comic\_id": "...", "status": "processing\_feedback", "message": "..." }  
* **10.4. 만화 생성 시작 API (스트리밍) (POST /v1/comics/stream)**  
  * **설명:** 새로운 만화 생성을 시작하고, Server-Sent Events (SSE)를 사용하여 생성 과정의 각 단계별 결과를 실시간으로 스트리밍합니다. 클라이언트(BE)는 이 연결을 유지하며 이벤트를 수신합니다.  
  * **인증:** 필요 (8.3 인증 방식 참조).  
  * **요청 본문 (Request Body):** (비동기 API와 유사, callback\_url 불필요)  
    {  
      "user\_id": "user123",  
      "initial\_prompt": "우주를 여행하는 강아지 만화",  
      "style\_preference": "귀여운 카툰 스타일"  
      // 기타 필요한 메타데이터  
    }

  * **성공 응답 (Success Response \- 200 OK):**  
    * **헤더:** Content-Type: text/event-stream, Cache-Control: no-cache, Connection: keep-alive  
    * **본문:** 연결이 성공적으로 수립되었음을 알리는 초기 메시지 후, 생성 과정에 따라 SSE 이벤트 스트림 전송 시작.  
  * **스트리밍 이벤트 (SSE Format):**  
    * 각 이벤트는 event: \<event\_type\>\\ndata: \<json\_data\>\\n\\n 형식으로 전송됩니다.  
    * **초기 연결 확인:**  
      event: connected  
      data: {"message": "스트리밍 연결이 시작되었습니다.", "comic\_id": "comic\_stream\_xyz\_1713755000"}

    * **스토리 생성 완료:**  
      event: story\_update  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "story\_generated", "story\_idea": "우주선 창밖을 바라보는 강아지 '별똥이'..."}

    * **패널 정보 업데이트 (묘사, 이미지 URL, 대사 등 생성 시 마다):**  
      event: panel\_update  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "image\_generating\_panel\_1", "panel\_number": 1, "description": "별똥이가 우주선 창밖을 신기하게 바라본다"}

      event: panel\_update  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "dialogue\_generating\_panel\_1", "panel\_number": 1, "image\_url": "s3://.../panel\_1.png"}

      event: panel\_update  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "image\_generating\_panel\_2", "panel\_number": 1, "dialogue": \[{"character": "별똥이", "text": "와\! 저 별은 뭐지?"}\]}

      *(이런 식으로 각 패널의 정보가 업데이트될 때마다 panel\_update 이벤트 전송)*  
    * **전체 생성 완료:**  
      event: completion  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "completed", "message": "만화 생성이 완료되었습니다.", "final\_comic\_url": "s3://.../final\_comic.zip"}

    * **오류 발생:**  
      event: error  
      data: {"comic\_id": "comic\_stream\_xyz\_1713755000", "status": "failed", "error\_code": "IMAGE\_GENERATION\_TIMEOUT", "error\_message": "이미지 생성 시간 초과"}

      *(오류 발생 시 이 이벤트를 보내고 서버는 연결을 종료할 수 있음)*  
  * **실패 응답 (Failure Response \- Non-200 OK):** 400 Bad Request (요청 형식 오류), 401 Unauthorized, 500 Internal Server Error (스트리밍 시작 전 오류).

**11\. 시스템 구성 및 배포 환경 고려사항 (System Configuration and Deployment Considerations)**

* **모델 서빙 환경 (MVP):** Colab \+ vLLM, ngrok. (모델 API 서버)  
* **서비스 로직 환경 (FastAPI & LangGraph \- MVP):** GCP. 백엔드(BE)와 통신 (폴링 및 스트리밍 API 제공), 모델 API 호출. **SSE 지원을 위한 ASGI 서버(Uvicorn 등) 설정 필요.**  
* **단계별 배포 계획:**  
  * **MVP:** Colab+ngrok, FastAPI on GCP, Static API Key (모델 API), 내부 통신/Key (서비스 로직 API). 스트리밍 기능 구현.  
  * **2차 배포:** 모델 정교화, Vector DB 적용, API 확장 검토.  
  * **3차 배포:** AWS 이전, MCP 적용, 인증 강화. **로드밸런서 환경에서 SSE 연결 유지 설정 고려 (예: Sticky sessions).**

**12\. 향후 개선 및 고려사항 (Future Improvements and Considerations)**

* 성능 최적화 (모델 API, LangGraph 워크플로우, **SSE 이벤트 전송 효율화**).  
* RAG 적용, MCP 활용, 모니터링 강화 (모델 상태, LangGraph 추적, **SSE 연결 상태 모니터링**).  
* AWS 이전 시 인프라 재구성, API Gateway (**WebSocket 지원 검토**), 인증 강화.  
* ControlNet 활용 전략 구체화.  
* 모델 상태 API 응답 정보 상세화.  
* 서비스 로직 API: 콜백 메커니즘, 피드백/수정 기능 상세 설계, 상태 관리 정책 정의, **SSE 이벤트 상세 명세 및 재연결 로직 고려**.  
* API 통합 가능성 검토 (/v1/image/generate vs /v1/image/generateWithControlNet).

**다음 단계:**

이 업데이트된 초안(v1.7)에는 Server-Sent Events(SSE)를 사용하는 스트리밍 방식의 만화 생성 API가 추가되었습니다. 검토 및 피드백 후 확정된 설계에 따라 각 API 서버 구현을 시작합니다. 이 문서가 1단계의 결과물이며, 다음 단계로 진행하기 위한 준비가 되었습니다.