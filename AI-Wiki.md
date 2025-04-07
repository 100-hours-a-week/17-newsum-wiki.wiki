# 프로젝트 이름 Cloud Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Cloud Repository](여기에_클라우드_레포_URL_삽입)


<br />

## 목차
> - [프로젝트 개요](#프로젝트-개요)  
> - [개발 일정](#개발-일정)  
> - [클라우드 인프라 구조](#클라우드-인프라-구조)  
> - [CI/CD 파이프라인](#cicd-파이프라인)  
> - [코드 품질 및 관리 도구](#코드-품질-및-관리-도구)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [운영 정책](#운영-정책)  
> - [컨벤션 룰](#컨벤션-룰)

<br />

## 프로젝트 개요
- Cloud Wiki는 클라우드 환경에서 안정적이고 자동화된 서비스 운영을 위한 인프라 관리 시스템입니다.
- IaC, CI/CD, 보안, 모니터링 등 **클라우드 운영 전반을 관리**합니다.

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ MM/DD | 요구사항 분석 및 인프라 설계 |
| MM/DD ~ MM/DD | Terraform 기반 IaC 구현 |
| MM/DD ~ MM/DD | GitHub Actions + CodeDeploy 연동 |
| MM/DD ~ MM/DD | CloudFront + Route 53 구성 |
| MM/DD ~ MM/DD | 모니터링 및 로깅 구축 (CloudWatch 등) |

<br />

## 클라우드 인프라 구조
- VPC/Subnet 구성
- EC2 Auto Scaling + ALB 구조
- RDS 보안 설정 및 접근 제어
- S3 정적 파일 호스팅
- CloudFront + Route 53 연결
- 보안 그룹 / IAM 역할 분리

> [구성도 보기](링크 삽입 예정)

<br />

## CI/CD 파이프라인

- GitHub Actions로 빌드 및 테스트
- S3 업로드 → CodeDeploy로 배포 자동화
- 배포 전후 Hook Scripts 사용
- IAM 최소 권한 정책 설정
- 상태 저장용 S3 & DynamoDB 구성

<br />

## 코드 품질 및 관리 도구

| 도구 | 역할 | 목적 |
|------|------|------|
| Terraform | IaC 관리 | 인프라 버전관리 및 재현성 확보 |
| tfsec | 보안 검사 | IaC 보안 점검 |
| GitHub Actions | CI | 테스트 및 빌드 자동화 |
| AWS CodeDeploy | CD | 무중단 배포 |
| CloudWatch | 모니터링 | 로그 수집 및 경보 설정 |
| S3 + DynamoDB | 상태 관리 | Terraform 백엔드 구성

<br />

## 트러블 슈팅
- [1. VPN 환경에서의 RDS 접근 불가 문제](링크)
- [2. ALB → EC2 연결 실패 이슈](링크)
- [3. GitHub Actions와 CodeDeploy 권한 오류](링크)

<br />

## 운영 정책
- 로그 보존 기간: 90일 (CloudWatch)
- 배포 승인 프로세스: PR → 리뷰 → 배포
- IAM 사용자 접근 정책: MFA + 정책 최소화
- 리소스 태그 정책: `Project`, `Owner`, `Environment`

<br />

## 컨벤션 룰
- [컨벤션 룰 자세히 보기](#)
