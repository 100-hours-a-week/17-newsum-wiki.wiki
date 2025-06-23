<h3>🧾 문제 개요</h3>
<ul>
<li><strong>문제 발생 시점:</strong> 2025-06-17 오전</li>
<li><strong>문제 증상:</strong>
<ul>
<li>도메인 <code>https://www.new-sum.com</code> 접속 시 프론트는 정상 로드됨</li>
<li><code>/api/*</code> 경로 호출 시 504 Gateway Timeout 발생</li>
</ul>
</li>
<li><strong>관련 아키텍처:</strong>
<ul>
<li>CloudFront + S3 (정적 프론트엔드)</li>
<li>CloudFront + ALB (백엔드 API)</li>
<li>ALB → EC2 (Spring Boot WAS: 8081 / 8082)</li>
</ul>
</li>
</ul>
<hr>
<h3>🛠️ 원인 분석</h3>

조사 항목 | 결과
-- | --
CloudFront 응답 로그 | 504, OriginConnectError 확인
ALB Access Log | 해당 요청 시간대에 로그 없음
ALB 보안그룹 | CIDR 6개 (서울·도쿄 POP IP만 수동 허용)
Health Check 상태 | 타깃그룹 Healthy, Blue/Green 배포 정상
Spring Boot 서버 상태 | 정상 응답, curl localhost:8081 → 200 OK


<hr>
<h3>🧩 교훈 및 개선 방향</h3>
<ul>
<li><strong>CloudFront → ALB 연동 시</strong> 반드시 Prefix List 기반 허용 적용 필요</li>
<li>수동 CIDR 허용은 유지보수 불가능 (POP 변경, IP 갱신 발생)</li>
<li>향후 모든 인바운드 접근 제어는 가능한 한 <strong>Prefix List 또는 보안그룹 참조 방식 사용 권장</strong></li>
</ul>
<!-- notionvc: 80506b4f-aa50-4f35-9cbc-16d0aff1e0fd -->