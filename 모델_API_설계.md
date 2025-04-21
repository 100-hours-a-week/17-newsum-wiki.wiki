# 4컷 만화 생성 시스템 API 설계 보고서

**문서 버전:** 1.1 (AI 파트 API 단일화 반영)
**작성일:** 2025년 4월 21일

## 1. 개요 (Overview)

본 문서는 4컷 만화 자동 생성 시스템의 백엔드 API 서버 설계를 정의합니다. 이 시스템은 사용자 입력을 받아 내부 AI 파이프라인(뉴스 검색/요약, 시나리오 생성, 이미지 생성 등)을 통해 4컷 만화를 생성하는 것을 목표로 합니다.

이전 설계(v1.0)에서는 vLLM, 이미지 생성, LangGraph 서버를 분리했으나, **본 버전(v1.1)에서는 외부 시스템(BE)과의 연동 단순화를 위해 단일 AI API 서버 및 단일 엔드포인트(`POST /generate-comic`)를 사용하는 구조로 변경**합니다.

## 2. 설계 배경 및 목표

### 2.1. 왜 필요한가
* AI 기능(뉴스 검색, 요약, 시나리오 생성, 이미지 생성 등)의 서비스 연동을 단순화하고 시스템 전체의 유연성과 유지보수성을 향상시키기 위함입니다.
* 다양한 AI 기능이 내부적으로 존재하지만, 외부 시스템(BE)에서는 하나의 통합된 API만 호출하도록 하여 연동 복잡도를 최소화하고 향후 AI 기능 확장성을 확보하는 것이 목적입니다.

### 2.2. 현황 및 이슈
* BE(풀스택 파트)와 협의를 통해 단일 `/generate-comic` API로 표준화하기로 결정했습니다.
* AI API 서버 내부적으로는 LangGraph 에이전트 또는 내부 로직이 뉴스 검색 → 요약 → 시나리오 생성 → 이미지 프롬프트 생성 → 이미지 생성(SDXL + LoRA) → S3 업로드 순으로 처리할 예정입니다.
* 향후 LangGraph 기반의 내부 워크플로우 자동화 및 고도화가 중요하며, 이것이 완성되지 않으면 단일 API 구조의 장점을 충분히 살리기 어려울 수 있습니다.

### 2.3. 향후 방향
* API 요청/응답 스펙을 고정하고, AI 서버 내부 처리 흐름의 모듈화 및 단위/통합 테스트를 진행합니다.
* LangGraph PoC 개발을 우선적으로 진행하여 내부 처리 자동화 및 안정성을 확보합니다.
* 클라우드 환경 배포 시에도 현재 정의된 API 인터페이스를 유지하면서 내부 구현(예: 서버리스 함수, 컨테이너 등)을 유연하게 가져갈 수 있도록 설계 분리를 고려합니다.

## 3. 공통 사항 (Common Specifications)

### 3.1. API 기본 URL (Base URL)

* AI API 서버: `https://api.ai.example.com/v1` (예시)

### 3.2. 데이터 포맷 (Data Format)

* API 요청 및 응답 본문은 **JSON** 형식을 사용합니다.
* 문자 인코딩은 **UTF-8**을 사용합니다.
* `Content-Type` 헤더는 `application/json`으로 명시합니다.

### 3.3. 인증 방식 (Authentication)

* **전략:** **사전 공유된 고정 토큰 값 (Static API Key) 비교** 방식을 사용합니다.
* **적용:** 공개 엔드포인트(`GET /health`)를 제외한 `/generate-comic` 엔드포인트는 유효한 인증 토큰을 요구합니다.
* **전달 방식:** 클라이언트(BE 서버)는 HTTP 요청의 `Authorization` 헤더에 미리 발급받은 고정 토큰 값을 포함하여 전송합니다. (예: `Authorization: Bearer <PRE_SHARED_STATIC_TOKEN>`)
* **처리:** AI API 서버는 요청 헤더의 토큰 값이 시스템에 저장된 유효한 고정 토큰 값과 일치하는지 비교하여 인증합니다.

### 3.4. 오류 처리 (Error Handling)

* 오류 발생 시 HTTP 상태 코드(4xx, 5xx)와 함께 일관된 JSON 형식의 오류 본문을 반환합니다.
    ```json
    {
      "error": {
        "code": "INTERNAL_ERROR", // 예시 오류 코드
        "message": "이미지 생성 중 오류가 발생했습니다.", // 예시 오류 메시지
        "details": "..." // 선택적 상세 정보
      }
    }
    ```

### 3.5. 버전 관리 (Versioning)

* API 버전은 기본 URL 경로에 포함합니다. (예: `/v1`)

## 4. AI API 서버 (AI Part API 명세)

### 4.1. 역할

* BE 서버로부터 만화 생성 요청을 받아 내부 AI 파이프라인(뉴스 처리, 시나리오 생성, 이미지 생성 등)을 실행하고 최종 결과를 반환합니다.
* 내부 처리의 복잡성을 감추고 외부에는 단일 인터페이스를 제공합니다.

### 4.2. 서비스 아키텍처 상의 역할 및 연동 관계

[BE 서버]|| POST /v1/generate-comic (요청: style, description)v[AI API 서버] --- (내부 파이프라인 / LangGraph) ---> [뉴스 검색 API]|                                                  || <--- 뉴스 결과 ---                                 ||                                                  || --- (내부 파이프라인 / LangGraph) --->           [LLM (요약, 시나리오, 프롬프트 생성)]|                                                  || <--- 텍스트 결과 ---                               ||                                                  || --- (내부 파이프라인 / LangGraph) --->           [이미지 생성 모델 (SDXL+LoRA)]|                                                  || <--- 이미지 데이터 ---                             ||                                                  || --- (내부 파이프라인 / LangGraph) --->           [S3 스토리지]|                                                  || <--- 이미지 URL ---                                ||v[BE 서버] <--- 최종 결과 반환 (응답: title, source_urls, s3_image_urls, cut_dialogues)
### 4.3. API 엔드포인트 목록 및 기능 설명

| 엔드포인트         | 메서드 | 설명                                                                 | 인증   |
| :----------------- | :----- | :------------------------------------------------------------------- | :----- |
| `/health`          | GET    | 서버 상태 확인                                                       | 불필요 |
| `/generate-comic` | POST   | 사용자의 입력을 기반으로 AI 파이프라인을 수행하고 4컷 만화 결과 반환 | **필수** |

### 4.4. 엔드포인트 상세

* **`GET /health`**
    * **설명:** AI API 서버의 정상 동작 상태 확인.
    * **인증:** 불필요.
    * **응답 (성공):** `200 OK`, `{ "status": "ok" }`

* **`POST /v1/generate-comic`**
    * **설명:** 사용자의 입력(뉴스 주제 설명, 스타일)을 받아 내부 AI 파이프라인을 통해 4컷 만화(썸네일 포함 5개 이미지)와 관련 텍스트를 생성하고 결과를 반환합니다. 이 과정은 동기적으로 처리되어 완료 시 전체 결과를 응답합니다.
    * **인증:** **필수** (유효한 고정 토큰 필요).
    * **요청 본문 (Input Schema):**
        ```json
        {
          "style": "ghibli", // 이미지 생성 스타일 (등록된 LoRA 이름 등)
          "description": "ChatGPT로 인해 변화된 소프트웨어 개발 환경", // 다룰 뉴스의 핵심 사건 설명
          "num_panels": 5 // 컷 수 (기본 5, 현재는 고정값 / 썸네일 1장 + 본문 4컷)
        }
        ```
    * **응답 본문 (Output Schema - 성공):**
        ```json
        {
          "title": "AI가 바꾼 개발자의 일상", // 전체 만화 제목
          "source_urls": [ // 사용된 뉴스 기사 출처 URL 리스트
            "[https://itnews.example.com/articles/chatgpt-coding-trend-2025](https://itnews.example.com/articles/chatgpt-coding-trend-2025)"
          ],
          "s3_image_urls": [ // 생성된 썸네일 및 컷별 이미지 S3 URL (썸네일 + 4컷)
            "[https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png](https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png)",
            "[https://s3.bucket-name.amazonaws.com/newscomic/panel1.png](https://s3.bucket-name.amazonaws.com/newscomic/panel1.png)",
            "[https://s3.bucket-name.amazonaws.com/newscomic/panel2.png](https://s3.bucket-name.amazonaws.com/newscomic/panel2.png)",
            "[https://s3.bucket-name.amazonaws.com/newscomic/panel3.png](https://s3.bucket-name.amazonaws.com/newscomic/panel3.png)",
            "[https://s3.bucket-name.amazonaws.com/newscomic/panel4.png](https://s3.bucket-name.amazonaws.com/newscomic/panel4.png)"
          ],
          "cut_dialogues": [ // 컷마다 삽입된 텍스트 (썸네일 제외 4컷)
            "1컷: AI 코딩 도구가 일상이 된 2025년.",
            "2컷: ChatGPT로 함수 구조를 제안받는 개발자들.",
            "3컷: 생산성은 올랐지만 의존성에 대한 우려도...",
            "4컷: '코드 리뷰'의 의미가 달라진 시대."
          ]
        }
        ```

### 4.5. 호출 예시

* **요청 예시 (cURL):**
    ```bash
    curl -X POST [https://api.ai.example.com/v1/generate-comic](https://api.ai.example.com/v1/generate-comic) \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer <YOUR_PRE_SHARED_STATIC_TOKEN>" \
      -d '{
        "style": "ghibli",
        "description": "삼성전자, 자체 AI 반도체 'XPU' 공개로 엔비디아에 도전장",
        "num_panels": 5
      }'
    ```

* **응답 예시 (성공):**
    ```json
    {
      "title": "AI 칩 전쟁, 삼성의 도전",
      "source_urls": [
        "[https://www.zdnet.co.kr/view/?no=20250401091503](https://www.zdnet.co.kr/view/?no=20250401091503)"
      ],
      "s3_image_urls": [
        "[https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png](https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png)",
        "[https://s3.bucket-name.amazonaws.com/newscomic/xpu1.png](https://s3.bucket-name.amazonaws.com/newscomic/xpu1.png)",
        "[https://s3.bucket-name.amazonaws.com/newscomic/xpu2.png](https://s3.bucket-name.amazonaws.com/newscomic/xpu2.png)",
        "[https://s3.bucket-name.amazonaws.com/newscomic/xpu3.png](https://s3.bucket-name.amazonaws.com/newscomic/xpu3.png)",
        "[https://s3.bucket-name.amazonaws.com/newscomic/xpu4.png](https://s3.bucket-name.amazonaws.com/newscomic/xpu4.png)"
      ],
      "cut_dialogues": [
        "1컷: 2025년, 삼성전자가 새로운 AI 칩 'XPU'를 발표.",
        "2컷: 업계는 엔비디아와의 경쟁 구도로 주목.",
        "3컷: 고성능 연산력에 전력 효율까지 잡았다는 평가.",
        "4컷: AI 하드웨어의 미래, 새로운 전쟁이 시작됐다."
      ]
    }
    ```

## 5. 향후 고려 사항 (Future Considerations)

* **상세 스키마 정의:** OpenAPI Specification (Swagger) 등을 사용하여 `/generate-comic` API의 요청/응답 데이터 구조 및 제약 조건을 더욱 상세하게 정의합니다.
* **오류 처리 고도화:** 내부 파이프라인 단계별(뉴스 검색 실패, 요약 실패, 이미지 생성 실패 등) 발생 가능한 오류 케이스를 명확히 정의하고, 구체적인 오류 코드를 BE 서버에 전달하여 문제 해결을 용이하게 합니다.
* **비동기 처리 옵션:** 현재는 동기 처리 방식이지만, 만화 생성 시간이 길어질 경우를 대비하여 비동기 처리 방식(요청 시 작업 ID 반환 후, 별도 엔드포인트로 상태/결과 조회 또는 웹훅/콜백 방식) 도입을 검토할 수 있습니다.
* **내부 파이프라인 안정성:** LangGraph 또는 내부 로직으로 구현될 AI 파이프라인의 각 단계별 안정성 확보 및 예외 처리 강화가 중요합니다.
* **로깅 및 모니터링:** AI API 서버의 요청 처리 시간, 내부 파이프라인 단계별 소요 시간, 오류 발생률 등을 추적하기 위한 로깅 및 모니터링 시스템 구축을 고려합니다.
* **인가 로직:** 현재는 고정 토큰으로 인증만 하지만, 추후 API 호출 주체(BE 서버)별로 사용량 제한이나 특정 기능 접근 제어 등 인가 로직이 필요할 경우 확장 방안을 고려합니다.

