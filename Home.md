# MULO Cloud (KTB4-16th-Cloud)

### 프로젝트 기간: 2026.08 ~ 2026.11 <br>
### [서비스 바로가기](https://www.mulostudio.com/)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 업무](#주요-업무)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [문서 목록](#문서-목록)
> - [관련 위키 보기](#관련-위키-보기)

<br>

## 프로젝트 소개
- **이름**: MULO Cloud
- **소개**: 위치 기반 감성 서비스 MULO(장소에 음악을 "자물쇠"로 걸어 기록하는 서비스)의 인프라 저장소다. 이 위키는 클라우드 파트의 **개발 문서**(구축 기록, 운영 절차, 장애 기록, 측정 결과)를 모은다. 설계 문서는 MULO 서비스 위키의 클라우드 페이지에 있다.
- **목표**: 서비스를 멈추지 않고 운영하는 인프라를 코드로 정의하고, 변경과 장애를 기록으로 남겨 같은 일이 반복되지 않게 한다.

<br>

## 주요 업무
- **인프라 구축**: GCP VM 2대로 시작해서(v1), 서비스별 인스턴스 그룹과 HTTPS 로드밸런서(v2), AWS 쿠버네티스(v3)로 단계에 맞게 다시 설계했다.
- **IaC와 배포 자동화**: Terraform으로 환경을 정의하고, GitHub Actions와 ArgoCD로 이미지 빌드부터 배포, 롤백까지 자동화했다.
- **무중단 이전**: 운영 중인 서비스를 점검 시간 없이 GCP에서 AWS로 옮겼다.
- **모니터링과 장애 대응**: Prometheus, Loki, Grafana로 지표와 로그를 보고 Discord로 알린다. 장애는 날짜별로 원인과 조치를 기록했다.
- **부하 테스트**: 서비스별로 처리 한계를 측정해서 서버 대수와 구성의 근거로 썼다.

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------------------|------|------------|
| 노민솔 | 클라우드 | 인프라 설계, 장애 대응, CI/CD, 부하 테스트, GCP에서 AWS로 무중단 이전 |
| 이대훈 | 클라우드 | 인프라 설계, 장애 대응, Terraform 인프라, 부팅 스크립트, 모니터링 |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Cloud | AWS (RDS, S3, ALB, ECR, Route 53), GCP (Compute Engine, Cloud SQL, Cloud Load Balancing, GCS, Cloud DNS, 2026.11 AWS로 이전) |
| IaC | Terraform (상태 저장소는 GCS에서 S3로 이전) |
| Container / Orchestration | Docker, Kubernetes (kubeadm), KEDA |
| CI/CD | GitHub Actions (OIDC), ArgoCD (GitOps), semantic-release |
| Secret | Vault, External Secrets Operator |
| DB 이전 | MySQL 바이너리 로그 복제, PostgreSQL 논리 복제, ProxySQL |
| Monitoring | Prometheus, Loki, Grafana, Alloy, Discord 알림 |
| Test | k6 (부하 테스트, 마이그레이션 검증) |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 2026.08 ~ 09 | v1 설계 (VM 2대, Docker Compose), 첫 배포(09.27) |
| 2026.09.27 ~ 10.04 | 운영 장애 분석 (회원가입 Flooding 09.29, 도메인 clientHold 10.04), v1 개선 |
| 2026.10.14 ~ 10.23 | v2 구축: Terraform으로 개발 · 스테이징 · 운영 환경 정의, 서비스별 인스턴스 그룹과 로드밸런서, 모니터링, CI/CD |
| 2026.10.26 ~ 11.04 | v3 설계: 쿠버네티스(kubeadm), 배포 전략, 운영 실패 시나리오 |
| 2026.11.20 ~ 11.21 | GCP에서 AWS로 무중단 이전 (프론트, Backend, 채팅, AI, DB 3개, 객체 저장소, DNS) |
| 2026.11.23 | 4개 저장소 CI/CD를 AWS(OIDC, ECR, ArgoCD)로 전환, GCP 리소스 정리 |

<br>

## 관련 위키 보기
- [MULO 서비스 위키 (클라우드 설계 문서)](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/Cloud-Wiki)
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-FE/wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-BE/wiki)
- [Chat Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-CHAT/wiki)
- [AI Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-AI/wiki)
