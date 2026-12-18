# KGB
Korean-culture Guide Book

### 프로젝트 기간: 2026.08.24 ~ 2026.11.16 <br>
### [서비스 사용해보기](https://kguidebook.site/)
### [서비스 소개 페이지](https://kguidebook.site/about)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **이름**: KGB(Korean-culture Guide Book)
- **목표**: 여행객을 위한 맞춤 여행 가이드북 생성 서비스


<br>

## 주요 기능
- 기능 1 : 카카오맵 연동 위치 기반 검색/길찾기
- 기능 2 : 주변 장소 추천 큐레이션
- 기능 3 : 저장한 가이드북 관리 (즐겨찾기, 히스토리)
- 기능 4 : 다녀온 곳 후기/평점 (AI 추천 정확도 개선용 데이터로도 활용 가능)

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|:---:|:---:|----|
| sian.yang | 팀장, AI | AI 파이프라인 설계 및 구현 & 평가 |
| orbit.kim | AI | 자체 모델 엔진 학습 & 평가 |
| justin.kim | 풀스택 | 지도 조회 API · TourAPI 동기화 파이프라인 설계 · 가이드북 생성 비동기 처리 |
| jun.kim | 풀스택 | 카카오톡 로그인 · 회원 인증, 인가 · 지도 내 검색 · 마이페이지 · SSE, Web Push 알림 |
| ayden.jang | 클라우드 | AWS 인프라 구축, 백엔드 CI/CD, DB 마이그레이션, Gitops, 모니터링 구축 |
| mia.kang | 클라우드 | - |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Backend | Java 21, Spring Boot, Node.js 24, MySQL 8.4 |
| Frontend | React 19, Vite 8, TypeScript |
| DevOps | GitHub Actions, Docker, Nginx, AWS, Kubernetes, Prometheus & Grafana |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 26/08/24 ~ 26/08/28 | 기획 |
| 26/08/31 ~ 26/09/11 | 설계 |
| 26/09/14 ~ 26/09/25 | MVP 개발 |
| 26/09/28 ~ 26/10/02 | 1차 배포 및 출시 |
| 26/10/05 ~ 26/10/16 | v2 업데이트 개발 |
| 26/10/19 ~ 26/10/23 | 2차 업데이트 배포 |
| 26/10/26 ~ 26/11/06 | v3 업데이트 개발 |
| 26/11/09 ~ 26/11/13 | 3차 업데이트 배포 |
| 26/11/16 | 문서 총 정리 및 최종 점검 |

<br>

## 아키텍처 구조
- V1 (Docker Compose)
<img width="700" height="500" alt="KGB_V1_3 " src="https://github.com/user-attachments/assets/02640284-45ce-48a9-9b2a-6d6c62860a97" />

- V3 (EKS)
<img width="700" height="600" alt="v3_infra" src="https://github.com/user-attachments/assets/4554d153-2cfb-4adc-b255-cadc35e1f2d2" />


<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1RY_1fxOxc213bXCXtlB19B6LvXJ5TRT5tZsP0w6KU3Y/edit?usp=sharing)

<br>

## 하위 위키 보기
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-10th-FE/wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-10th-BE/wiki)
- [AI Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-10th-AI/wiki)
- [CLOUD Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-10th-CLOUD/wiki)