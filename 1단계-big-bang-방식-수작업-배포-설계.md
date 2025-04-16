<h2 data-start="89" data-end="119" class="">🟠 1단계 – Big Bang 수작업 배포 설계</h2>

<h3 data-start="121" data-end="136" class="">📌 배포 전략 요약</h3>

<ul data-start="137" data-end="327">
<li data-start="137" data-end="232" class="">
<p data-start="139" data-end="232" class="">단일 EC2 인스턴스를 퍼블릭 서브넷에 생성하고, SSH로 직접 접속하여 FastAPI, Spring, PostgreSQL을 <strong data-start="209" data-end="221">수작업으로 실행</strong>하는 초기 배포 방식</p>
</li>
<li data-start="233" data-end="285" class="">
<p data-start="235" data-end="285" class="">GitHub에서 소스를 직접 클론 받아 실행하고, DB도 EC2 내부에 직접 설치하여 구성</p>
</li>
<li data-start="286" data-end="327" class="">
<p data-start="288" data-end="327" class="">CI/CD, IaC, Auto Scaling, 컨테이너화는 미도입 상태</p>
</li>
</ul>
<hr data-start="329" data-end="332" class="">
<h3 data-start="334" data-end="352" class="">🎯 도입 목적 (Why)</h3>
<ul data-start="353" data-end="465">
<li data-start="353" data-end="382" class="">
<p data-start="355" data-end="382" class="">빠르게 결과물을 확인하고 기능을 검증하는 데 집중</p>
</li>
<li data-start="383" data-end="423" class="">
<p data-start="385" data-end="423" class="">복잡한 클라우드 인프라 구성 없이 <strong data-start="404" data-end="423">직관적이고 빠르게 배포 가능</strong></p>
</li>
<li data-start="424" data-end="465" class="">
<p data-start="426" data-end="465" class="">전체 아키텍처의 개념을 팀원들이 공유하고 이해할 수 있는 <strong data-start="458" data-end="465">출발점</strong></p>
</li>
</ul>
<hr data-start="467" data-end="470" class="">

<h3 data-start="472" data-end="485" class="">🛠️ 구성 요소</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows group relative"><span class="absolute end-2 top-2 z-10" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span>

구성 요소 | 설명
-- | --
EC2 인스턴스 (Public Subnet) | FastAPI, Spring, PostgreSQL 모두 단일 인스턴스에 설치
SSH | 운영자 접근용 (보안 그룹에서 IP 제한)
Git | 배포 시 GitHub에서 직접 소스코드 클론
FastAPI (8000포트) | Python 기반 AI API 서버
Spring Boot (8080포트) | Java 기반 백엔드 API 서버
PostgreSQL (5432포트) | 같은 인스턴스 내에 설치하여 내부에서만 사용

</div></div>
<hr data-start="1728" data-end="1731" class="">
<h3 data-start="1733" data-end="1748" class="">⚠️ 한계 및 리스크</h3>
<ul data-start="1750" data-end="1861">
<li data-start="1750" data-end="1775" class="">
<p data-start="1752" data-end="1775" class="">수작업 배포로 인해 실수 발생 가능성 높음</p>
</li>
<li data-start="1776" data-end="1809" class="">
<p data-start="1778" data-end="1809" class="">배포 자동화, 로깅, 모니터링 등 <strong data-start="1797" data-end="1809">운영 기능 미흡</strong></p>
</li>
<li data-start="1810" data-end="1839" class="">
<p data-start="1812" data-end="1839" class="">트래픽 증가 시 확장성 부족 (스케일 아웃 불가)</p>
</li>
<li data-start="1840" data-end="1861" class="">
<p data-start="1842" data-end="1861" class="">보안 설정 누락 시 외부 노출 위험</p>
</li>
</ul>
<hr data-start="1863" data-end="1866" class="">
<h3 data-start="1868" data-end="1883" class="">📄 제출 항목 예시</h3>
<ul data-start="1885" data-end="1991">
<li data-start="1885" data-end="1916" class="">
<p data-start="1887" data-end="1916" class="">수작업 배포 명령어 정리 (<code data-start="1902" data-end="1912">start.sh</code> 가능)</p>
</li>
<li data-start="1917" data-end="1930" class="">
<p data-start="1919" data-end="1930" class="">보안 그룹 구성 문서</p>
</li>
<li data-start="1931" data-end="1950" class="">
<p data-start="1933" data-end="1950" class="">EC2 설정 스크린샷 or 설명</p>
</li>
<li data-start="1951" data-end="1965" class="">
<p data-start="1953" data-end="1965" class="">위 아키텍처 다이어그램</p>
</li>
<li data-start="1966" data-end="1991" class="">
<p data-start="1968" data-end="1991" class="">EC2 내부 서비스 구조 설명 (이 문서)</p>
</li>
</ul>
