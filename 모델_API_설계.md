# 모델 API 설계
### 왜 필요한가:
- AI 기능의 서비스 연동을 단순화하고 시스템 전체의 유연성과 유지보수성을 향상시키기 위함입니다.
- 다양한 AI 기능(번역, 요약, 이미지 생성 등)이 내부적으로 존재하지만, 외부 시스템에서는 하나의 통합 API만 호출하도록 하여 복잡도 최소화 및 확장성 확보가 목적입니다.

### 현황 및 이슈:
- 풀스택 파트와 협의를 통해 단일 이미지 요청 API로 표준화 결정 완료.
- 내부적으로는 LangGraph 에이전트 또는 내부 로직이 LLM 호출 → 번역 → 이미지 생성 순으로 처리 예정.
- 향후 LangGraph 기반 워크플로우가 완성되지 않으면, 이 구조의 장점을 살리기 어려움.

### 향후 방향:
- API 요청 스펙 고정 후 내부 처리 흐름 모듈화 및 테스트 진행.
- LangGraph PoC 우선 개발하여 내부 처리 자동화.
- 클라우드 배포 시에도 이 구조를 유지할 수 있도록 설계 분리 필요.


<br><br>

# 모델 API 설계 문서 (AI 파트 API 명세)

### 1. API 엔드포인트 목록 및 기능 설명

| 엔드포인트       | 메서드 | 설명 |
|------------------|--------|------|
| `/generate-comic` | POST   | 사용자의 입력을 기반으로 AI 파이프라인(뉴스 요약 → 시나리오 생성 → 이미지 생성)을 수행하고 결과 반환 |

---

### 2. API 입력/출력 명세 (JSON 형식 기준)

#### 📥 요청 형식 (Input Schema)

```json
POST /generate-comic
Content-Type: application/json

{
  "style": "ghibli",                  
  "description": "ChatGPT로 인해 변화된 소프트웨어 개발 환경", 
  "num_panels": 5
}
```

- `style`: 이미지 생성 스타일 (등록된 LoRA 이름 등)
- `description`: 다룰 뉴스의 핵심 사건 설명
- `num_panels`: 컷 수 (기본 5, 현재는 고정값 / 썸네일 1장 + 본문 4컷)

---

#### 📤 응답 형식 (Output Schema)

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "title": "AI가 바꾼 개발자의 일상",
  "source_urls": [
    "https://itnews.example.com/articles/chatgpt-coding-trend-2025"
  ],
  "s3_image_urls": [
    "https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/panel1.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/panel2.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/panel3.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/panel4.png"
  ],
  "cut_dialogues": [
    "1컷: AI 코딩 도구가 일상이 된 2025년.",
    "2컷: ChatGPT로 함수 구조를 제안받는 개발자들.",
    "3컷: 생산성은 올랐지만 의존성에 대한 우려도...",
    "4컷: '코드 리뷰'의 의미가 달라진 시대."
  ]
}
```

- `title`: 전체 만화 제목
- `source_urls`: 사용된 뉴스 기사 출처 URL 리스트
- `s3_image_urls`: 생성된 썸네일 및 컷별 이미지 S3 URL (썸네일 + 4컷)
- `cut_dialogues`: 컷마다 삽입된 텍스트 (이미지에도 포함될 수 있음, 썸네일은 없음)

---

### 3. 서비스 아키텍처 상의 역할 및 연동 관계

``` json
[BE]
  |
  | POST /generate-comic
  v
[AI API 서버]
  ├─ 뉴스 검색 (예: Tavily, Google Custom Search 등)
  ├─ 뉴스 요약 (LLM 기반 요약)
  ├─ 시나리오 생성 (컷 수 분할)
  ├─ 이미지 프롬프트 생성
  ├─ 이미지 생성 (SDXL + LoRA)
  ├─ S3 업로드
  └─ 응답 구성
  |
  v
[BE] ← 결과 전달 (프론트로 렌더링)
```

- BE는 단순 요청 전송, 실제 흐름은 AI 서버 내에서 LangGraph 또는 내부 파이프라인으로 처리됨

---

### 4. 호출 예시

#### 요청 예시

``` json
curl -X POST http://localhost:8000/generate-comic \
  -H "Content-Type: application/json" \
  -d '{
    "style": "ghibli",
    "description": "삼성전자, 자체 AI 반도체 'XPU' 공개로 엔비디아에 도전장",
    "num_panels": 5
  }'
```

#### 응답 예시

``` json
{
  "title": "AI 칩 전쟁, 삼성의 도전",
  "source_urls": [
    "https://www.zdnet.co.kr/view/?no=20250401091503"
  ],
  "s3_image_urls": [
    "https://s3.bucket-name.amazonaws.com/newscomic/thumbnail.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/xpu1.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/xpu2.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/xpu3.png",
    "https://s3.bucket-name.amazonaws.com/newscomic/xpu4.png"
  ],
  "cut_dialogues": [
    "1컷: 2025년, 삼성전자가 새로운 AI 칩 'XPU'를 발표.",
    "2컷: 업계는 엔비디아와의 경쟁 구도로 주목.",
    "3컷: 고성능 연산력에 전력 효율까지 잡았다는 평가.",
    "4컷: AI 하드웨어의 미래, 새로운 전쟁이 시작됐다."
  ]
}
```