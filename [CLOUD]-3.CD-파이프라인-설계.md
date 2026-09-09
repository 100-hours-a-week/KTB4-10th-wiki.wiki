# [ 1. CD 도입 목적 ]

- 배포하는 방식이 각각 다름
  - Frontend: Build 결과물을 S3에 배포
  - Backend: Docker Image 기반 EC2 배포
  - AI: Docker Image 기반 EC2 배포
- 배포를 담당할 수 있는 인원이 2명
  - 수동 배포 시 담당자에 따라 명령 실행 순서나 방법이 달라질 수 있음
  - 일부 단계가 누락될 가능성이 있음

따라서 배포 과정을 GitHub Actions Workflow로 정의하여 다음을 보장하고자 했음

- 담당자와 관계없이 동일한 배포 절차 수행
- Main Branch Merge를 기준으로 일관된 배포 수행
- 배포 단계 및 실행 결과 기록
- 배포된 Commit 및 Docker Image Version 추적
- 배포 실패 지점 확인 및 Rollback 절차 표준화

⇒ Workflow로 정의하여 담당자와 관계없이 항상 동일한 순서와 방식으로 배포하기 위해 필요

⇒ 배포 결과와 실행 기록을 GitHub Actions에서 확인 가능

⇒ 문제가 발생한 배포 단계와 사용된 도커 이미지 버전을 추적할 수 있어 장애 대응과 롤백이 쉬워짐

# [ 2. CD 구성 ]

- 고려사항
  - 현재의 상황(V1)
    - 567의 DAU, 최대 약 0.3RPS의 낮은 예상 사용자 및 사용량
    - 팀 내 인프라 담당 인원 2인, 제한된 비용
      - 작은 비용과 운영 복잡도로 빠르게 서비스를 출시하는 것이 v1의 목표
    - 서로 다른 배포 방식

| 대상 Artifact 배포 방식 배포 후 검증 | | | |
| --- | --- | --- | --- |
| Frontend | 정적 Build 결과물 | S3 → CloudFront | 실제 Service URL 응답 |
| Backend | Docker Image | GHCR → EC2 → Docker Compose | Container + Health check |
| AI | Docker Image | GHCR → EC2 → Container 갱신 | Container + Health check |

- CD는 메인 브랜치에 Merge시 동작
  - 즉, 메인 브랜치 Merge시 CI-CD 통합 작동

#### 2.1. 프론트엔드

Frontend는 CloudFront에 이전 버전의 Cache가 남아 있는 경우 Service URL에서 `2xx` 응답이 반환되더라도 실제 배포 대상 버전이 제공되고 있다고 보장할 수 없음

따라서 Frontend Build 시 현재 Git Commit SHA를 포함한 `version.json`을 생성하여 정적 파일과 함께 S3에 배포하고, GitHub Actions에서 CloudFront의 `/version.json`을 요청하여 실제 배포 버전을 검증

```
Frontend Build
- version.json 생성 (Git Commit SHA)
- S3 업로드
- CloudFront 캐시 무효화
- CloudFront /version.json 요청
- 배포 Commit SHA 일치 확인
- 서비스 응답 확인
```

- V1에서는 이전 버전의 정적 Asset에 대해 별도의 시간 기반 보존 정책을 두지 않음.
    - 배포 전환 과정에서 기존 페이지를 사용 중인 사용자에게 정적 Asset 불일치가 발생할 가능성을 수용함.
    - 사용자가 페이지를 새로고침하여 최신 `index.html`과 정적 Asset을 다시 받아 정상화 가능
    - 운영 과정에서 정적 Asset `404` 또는 흰 화면 문제가 반복적으로 관측되는 경우 이전 버전의 정적 Asset을 일정 기간 유지하는 정책 도입

#### 2.2. 백엔드

```
Docker Image Build
- GHCR Push
- Backend EC2에서 Image Pull
- Docker Compose Container 갱신
- Health Check
```

#### 2.3. AI

```
Docker Image Build
- GHCR Push
- AI EC2에서 Image Pull
- Health Check
```

- v1에서는 개발 속도를 고려하여 별도의 테스트 코드를 사용하지 않기에 Health Check를 이용하여 api에 대한 최소한의 검증을 진행하고자 함
- Health Check 항목

| **대상** **검증** | |
| --- | --- |
| Frontend | 실제 서비스 URL HTTP 응답 확인 |
| Backend | Container 실행 상태 + Health API |
| AI | Container 실행 상태 + Health API |
| Backend → AI | 필요한 경우 실제 통신 확인 |

#### 2.4. SSM을 통한 배포 명령 전달

##### 2.4.1.고려사항

- GitHub-hosted Runner는 실행 시 Public IP가 고정되지 않음
  - Runner의 IP를 기준으로 EC2 SSH Port 접근을 허용하려면 Security Group Rule의 추가적인 관리가 필요
- 레지스트리는 GHCR을 사용
- v1단계에서 도커 이미지는 2개

##### 2.4.2. 명령 전달 방식

- 운영 및 설정 복잡성을 최우선적으로 고려
  - AWS codeDeploy, ECS사용은 오버엔지니어링에 가까운 상태
  - 현재의 SSH 방식을 그대로 사용하거나 SSM을 사용하는 것이 최적이라 판단
- 편리한 SSH를 그대로 사용하지 않는이유
  - SSH 방식을 그대로 사용하면 편리
    - ec2의 SSH Port 접근을 허용하려면 보안그룹-인바운드를 오픈하거나 별도의 서버를 통해 전달해야함
    - 별도의 서버를 이용하면 EIP, 서버의 비용이 추가로 발생
- SSM을 사용하고자하는 이유
  - Github Actions가 ec2에 직접 접근하지 않음
  - AWS System Manager 통해 SSM Agent에 배포 명령을 전달하여 실행

⇒ 즉, 22번 포트를 열어 줄 필요가 없음

##### 2.4.3. 결론

- 자동 배포의 Control Path로 SSM Run Command를 사용
- 운영자의 Server 접근은 기존과 같이 제한된 운영자 Public IP를 통한 SSH 방식을 유지

# [ 3. 롤백 ]

#### 3.1. 필요성

- V1에서는 자동화 테스트 범위가 없기 때문에 CI를 통과했더라도 런타임 오류나 환경 설정 문제 등이 배포 후 발견될 수 있음
- 배포에 문제가 발생할 경우 이전 Artifact를 이용하여 복구할 수 있도록 함

#### 3.2. Rollback 방식

- **중단 배포 + 수동 Rollback 적용**
  - 별도의 여유 서버 및 Load Balancer를 구성하지 않으므로 Blue/Green 등의 무중단 배포를 적용하지 않음
  - 현재 V1의 SLA 목표는 <b>90%</b>이며, 이를 기준으로 계획된 배포 과정에서 발생하는 짧은 서비스 중단 위험을 수용

현재 V1 Availability 목표에서는 무중단 배포를 위해 추가 인프라를 구성하는 것보다 단순한 중단 배포를 적용하고 장애 발생 시 빠르게 Rollback하는 것을 우선

#### 3.3. 롤백 과정

- 프론트엔드
    - 이전 정상 배포 버전 확인
    - 이전 정상 Commit 기준 재빌드
    - version.json 생성
    - S3 재배포
    - CloudFront Cache 무효화 및 확인
    - /version.json Commit SHA 재검증
    - 복구 확인

- 백엔드 / AI
  - 직전 정상 Image Tag 확인
  - EC2에 이전 정상 Image가 존재하면 해당 Image 사용
  - 존재하지 않으면 GHCR에서 이전 Image Pull
  - 이전 Image로 Container 재생성
  - Health Check를 통해 복구 여부 확인

# [ 4. Secret 관리 ]

#### 4.1. Secret 관리의 필요성

- 실제로 배포를 하려면 환경변수들이 필요, 그것을 관리하는 Secret관리 또한 필수
- CI/CD 및 실행 환경에서는 다음과 같은 Secret 및 Credential이 필요
  - GitHub Actions에서 AWS API에 접근하기 위한 AWS Credential
  - Private GHCR Image Pull을 위한 Credential
  - Database Credential
  - 외부 API Key
  - 기타 Runtime 환경변수

⇒ 이러한 값을 소스코드나 도커 이미지에 포함하면 Repository 또는 Image 노출 시 Credential도 함께 노출될 수 있으므로 Code 및 Artifact와 분리하여 관리

#### 4.2. Github Secrets

- 현재 CI/CD가 GitHub Actions를 기반으로 구성
- 관리해야 하는 Secret과 배포 환경의 수가 많지 않음

⇒ 별도의 Secret Management Service를 추가하지 않음

- GitHub Actions에서 다음 작업을 수행하려면 AWS API 접근 권한이 필요
  - S3 Upload
  - CloudFront Cache Invalidation

⇒ 최소 권한을 가진 IAM을 GitHub Secrets에 저장하여 사용

- Credential을 보관하는 보안 및 Rotation 부담이 존재하지만 V1에서는 구현 및 운영의 단순성을 우선하여 해당 문제 감수

# [5.최종 CI-CD 파이프라인]

<p>
  <img
    src="https://raw.githubusercontent.com/wiki/100-hours-a-week/KTB4-10th-wiki/images/ci-cd.png"
    alt="전체 ci-cd 파이프라인"
    width="800"
  >
</p>