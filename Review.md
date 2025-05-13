<details>
  <summary><h2>📌 스프린트 1 - 리뷰 </h2></summary>

| **리뷰 항목** | **내용 (시연 결과물)** | **담당자** | **피드백** | **개선 방향** |
|---------------|--------------------------|------------|-------------|----------------|
| 기술명세서 | 1차, 2차 mvp개발 내용 기술명세서 작성 <br> - 기능 흐름 및 시스템 구조 등 명세 정리 | sua, nick | 기술명세서와 화면설계서의 기술의 기술 내용이 일치하지 않은 부분도 있는거 같습니다. | 두 명세서를 잘 비교해서 기술명세서와 화면설계서를 일치된 내용으로 유지하겠습니다. |
| 화면설계서 | 1차, 2차 mvp개발 내용 화면설계서 작성 <br> - 사용자 인터페이스 및 플로우 구성 | sua, nick | 예외 대응이나, 조건 대응에 대한 설계가 부족한거 같습니다. | 좀 더 예외 상황을 예측하고 꼼꼼하게 보완하겠습니다. |
| Github Wiki | Frontent, Backend Github Wiki 작성 <br> - 기술 문서화 및 개발 흐름 공유 | nick | 아직 정해지지 않은 부분이 있는데 업데이트가 필요할거 같습니다. | 스프린트2 때 설계하며 내용 추가하겠습니다. |
| 기획 | 경쟁사분석: 비슷한 주제의 다른 서비스들을 비교 <br> 비즈니스모델: BM을 어떻게 구성할지 결정 <br> 페르소나: 예상 사용자를 설정 <br> 유저저니맵: 사용자가 이 서비스를 사용하면 점점 어떻게 느낄지 작성 <br> IA: 사용자가 사용할때 화면 흐름이 어떻게 될지 작성 | evan, logan | 기획에 대한 자세한 내용들이 없어 아쉬웠던거 같습니다. 그래도 기획 흐름을 벗어나지 않고 잘 정리한거 같습니다. <br><br> 경쟁사 분석에서 각 회사가 어떤 장단점이 있는지 명확하게 작성 되어 있으면 차별점을 도출하기 더 수월 할 듯 합니다. <br><br> 페르소나는 구체적으로 잘 작성되어 있어 서비스에 대한 이해가 더 넓어졌습니다. <br><br> 하지만 유저저니맵에서 페르소나의 인물별로 저니맵이 작성된다면 각 사용자별 특징을 더 추출하기 수월할 듯합니다. <br><br> IA에서 회원탈퇴할 때 북마크한 내역등 더 지워질 사항이 있는 것 같습니다. | 더 많은 내용을 참조하면 구체적인 기획이 되었을거 같습니다. |
| Github Wiki | 생성 후 cloud wiki 탬플릿 작성 | rok | 구체적으로 잘 적혀있어서 좋으나 실현 가능한지 여부가 궁금합니다. <br><br> 템플릿 구조가 잘되있어서 작성할 때 도움이 많이 될 것 같고, 가이드라인이 나왔으니 회의 후 하나씩 채워가면 좋을 것 같습니다. | 개발 일정도 같이 있으면 좋을 것 같습니다. |
| 아키텍처 설계 | draw.io에 아키텍처 그리기 | rok | AI, BE가 어떻게 구성되는지 상세한 설명이 필요해 보입니다. <br><br> ASG 안에 Docker 컨테이너 2개가 돌아가는 그림으로 수정하면 더 잘 표현될 듯 합니다. <br><br> 현재 DB 하나에만 연결 되는데 Czone의 DB가 백업용도라면 백업이라고 표시해주면 좋을 듯 합니다. | 다른 팀과 세부 내용을 협의 후 작성하면 좋을 것 같습니다. |
| 브랜치 전략 수립 | GitLab Flow + Github Flow 브랜치 전략 도입 <br> https://pinto-discovery-6e8.notion.site/Gitlab-Git-flow-1d402774108d801fa140f7fbf9429835?pvs=4 | jason | 전반적인  브랜치 전략을 구체적으로 잘 수립한거 같습니다. <br><br> 시각 자료도 있으면 구조를 이해하는데 도움이 될 것 같습니다. | 더 구체적인 사항들(예외사항, 이슈정리)에 대한 내용이 있으면 좋을거 같습니다. |
| Github Wiki | 공통 문서 및 플래닝 작성 | william, logan | 문서에 대한 작성 시간이나 상세 기획내용이 정해지지 않아. 논리적으로 누락되거나 대형 LLM의 추측에 기대야하는 부분이 많았음. | 오픈소스 모델에 대한 추가 학습을 통해 내용 보완예정. |
| 모델 기능 확인 | LLM 모델 테스트 <br> Stable Diffusion 1.5, XL 테스트 | william, logan | 기획 내용에 불가능한 기능이 포함되지 않도록 하는 것과 향후 설계 작업시 모델의 선정을 위한 내용이나 상세한 내용까지는 진행이 미흡했음. | 모델의 테스트에 보다 많은 시간 투자하고 내용을 상세하게 기록하여 wiki에 공유. |
| 이미지 생성 테스트 | LoRA 생성 및 적용 확인 | logan | 일부 테스트는 진행했으나 결과가 제대로 나지 않아서 공유가 미흡했음. | 테스트 결과를 팀 내 공유 할 수 있도록 카반보드 작성. |
| LLM 프롬포팅 | 기사글 요약 및 프롬포트 생성 테스트 | william | 테스트가 진행되었으나, 각 컷을 위한 프롬포트의 이미지 생성 테스트가 체계적으로 이뤄지지 않은 점이 미흡했음. | 선정된 모델 후보군을 통한 생성 테스트. |


</details>


<details><summary><h2>📌 스프린트 2 - 리뷰 </h2></summary>

# 풀스택

| 리뷰 항목         | 내용 (시연 결과물)                                                                                                                                                     | 담당자     | 피드백 | 개선 방향 |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|--------|------------|
| ERD 설계         | [ERD 링크](https://www.erdcloud.com/d/F6oSbEJZEfnQTwbB8)                                                                                                             | nick, sua |        |            |
| API 설계         | [API 명세서 문서](https://docs.google.com/spreadsheets/d/1pUS4L62NzadZOINL4leEMvwO2SNNCyqJDhOyZ3k8EGE/edit?usp=sharing), [Best Practice 정리](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/REST-API-%EC%84%A4%EA%B3%84-%EB%B0%8F-Best-Practice) | nick, sua |        |            |
| 기술 검토 및 선정 | [기술 스택 및 선정 노션](https://www.notion.so/BE-1dd1f8c56a95802ba358dacb77dce67e)                                                                                 | nick, sua |        |            |



# AI

| 리뷰 항목 | 내용 (시연 결과물) | 담당자 | 피드백 | 개선 방향 |
| -- | -- | -- | -- | -- |
| AI 설계 과제 | [AI Wiki](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/AI-Wiki) | william | - | - |
| AI 내부 아키텍처<br>(AI 설계 3단계) | [AI Flow](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4_%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98_%EB%AA%A8%EB%93%88%ED%99%94) | william, logan | - | - |
| 뉴스 ~ 이미지 생성 데모 테스트 | [LangGraph Test](https://github.com/100-hours-a-week/17-newsum-ai/tree/dev/pre-test/LangGraph_test)<br>[Flux Test](https://github.com/100-hours-a-week/17-newsum-ai/tree/dev/pre-test/llama-flux-langgraph/init_colab/flux) | william, logan | - | - |
| 이미지 모델 테스트<br>(진행중, 토글 눌러서 사진 확인) | [Colab 링크](https://colab.research.google.com/drive/1pvSxO9tX-zlEVTOuVRTDxWp5wjwJQFp-#scrollTo=MYjICGq2NmFd) | logan | - | - |
<br>

# 클라우드

리뷰 항목 | 내용 (시연 결과물) | 담당자 | 피드백 | 개선 방향
-- | -- | -- | -- | --
[1단계 – Big Bang 수작업 배포 설계](https://github.com/100-hours-a-week/17-newsum-cloud-ver2/issues/18) | [github wiki 문서](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/1%EB%8B%A8%EA%B3%84-big-bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84) | rok | - | 구축 과정에서 문서 수정이 필요
[2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/17-newsum-cloud-ver2/issues/19) | [github wiki 문서](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/2단계-ci지속적-통합-파이프라인-구축-설계) | evan | - | -
[3단계: CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/17-newsum-cloud-ver2/issues/20) | [github wiki 문서](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/3%EB%8B%A8%EA%B3%84-cd%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95) | jason | - | -
CI, CD GCP버전 아키텍처 제작 | [draw.io](https://drive.google.com/file/d/1H8DQs8v7uDj8M6IQ6gdn1o04Cwl0dAyC/view?usp=sharing) | evan | - | - |
쿠버네티스 도입 문서 초안 | [Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/17-newsum-wiki/wiki/Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98) | evan | - | - | ](https://github.com/orgs/100-hours-a-week/projects/223/views/1?pane=issue&itemId=107481540&issue=100-hours-a-week%7C17-newsum-cloud-ver2%7C18)

</details>

<details>
  <summary><h2>📌 스프린트 3 - 리뷰 </h2></summary>

<html><head></head><body><h1>풀스택</h1>

리뷰 항목 | 내용 (시연 결과물) | 담당자 | 피드백 | 개선 방향
-- | -- | -- | -- | --
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  

</body></html>

<html><head></head><body><h1>AI</h1>

리뷰 항목 | 내용 (시연 결과물) | 담당자 | 피드백 | 개선 방향
-- | -- | -- | -- | --
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  

</body></html>

<html><head></head><body><h1>클라우드</h1>

리뷰 항목 | 내용 (시연 결과물) | 담당자 | 피드백 | 개선 방향
-- | -- | -- | -- | --
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  

</body></html>

</details>