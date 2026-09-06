
<h3>1. CD 도입 목적</h3>
<ul>
<li>배포하는 방식이 각각 다름
<ul>
<li>Frontend: Build 결과물을 S3에 배포</li>
<li>Backend: Docker Image 기반 EC2 배포</li>
<li>AI: Docker Image 기반 EC2 배포</li>
</ul>
</li>
<li>배포를 담당할 수 있는 인원이 2명
<ul>
<li>수동 배포 시 담당자에 따라 명령 실행 순서나 방법이 달라질 수 있음</li>
<li>일부 단계가 누락될 가능성이 있음</li>
</ul>
</li>
</ul>
<p>따라서 배포 과정을 GitHub Actions Workflow로 정의하여 다음을 보장하고자 했음</p>
<ul>
<li>담당자와 관계없이 동일한 배포 절차 수행</li>
<li>Main Branch Merge를 기준으로 일관된 배포 수행</li>
<li>배포 단계 및 실행 결과 기록</li>
<li>배포된 Commit 및 Docker Image Version 추적</li>
<li>배포 실패 지점 확인 및 Rollback 절차 표준화</li>
</ul>
<p>⇒ Workflow로 정의하여 담당자와 관계없이 항상 동일한 순서와 방식으로 배포하기 위해 필요</p>
<p>⇒ 배포 결과와 실행 기록을 GitHub Actions에서 확인 가능</p>
<p>⇒ 문제가 발생한 배포 단계와 사용된 도커 이미지 버전을 추적할 수 있어 장애 대응과 롤백이 쉬워짐</p>
<h3>2. CD 구성</h3>
<ul>
<li>고려사항
<ul>
<li>현재의 상황(V1)
<ul>
<li>
<p>567의 DAU, 최대 약 0.3RPS의 낮은 예상 사용자 및 사용량</p>
</li>
<li>
<p>팀 내 인프라 담당 인원 2인, 제한된 비용</p>
<ul>
<li>작은 비용과 운영 복잡도로 빠르게 서비스를 출시하는 것이 v1의 목표</li>
</ul>
</li>
<li>
<p>서로 다른 배포 방식</p>

대상 | Artifact | 배포 방식 | 배포 후 검증
-- | -- | -- | --
Frontend | 정적 Build 결과물 | S3 → CloudFront | 실제 Service URL 응답
Backend | Docker Image | GHCR → EC2 → Docker Compose | Container + Health check
AI | Docker Image | GHCR → EC2 → Container 갱신 | Container + Health check


<p>2.4. SSM을 통한 배포 명령 전달</p>
<p>2.4.1.고려사항</p>
<ul>
<li>GitHub-hosted Runner는 실행 시 Public IP가 고정되지 않음
<ul>
<li>Runner의 IP를 기준으로 EC2 SSH Port 접근을 허용하려면 Security Group Rule의 추가적인 관리가 필요</li>
</ul>
</li>
<li>레지스트리는 GHCR을 사용</li>
<li>v1단계에서 도커 이미지는 2개</li>
</ul>
<p>2.4.2. 명령 전달 방식</p>
<ul>
<li>
<p>운영 및 설정 복잡성을 최우선적으로 고려</p>
<ul>
<li>AWS codeDeploy, ECS사용은 오버엔지니어링에 가까운 상태</li>
<li>현재의 SSH 방식을 그대로 사용하거나 SSM을 사용하는 것이 최적이라 판단</li>
</ul>
</li>
<li>
<p>편리한 SSH를 그대로 사용하지 않는이유</p>
<ul>
<li>SSH 방식을 그대로 사용하면 편리
<ul>
<li>ec2의 SSH Port 접근을 허용하려면 보안그룹-인바운드를 오픈하거나 별도의 서버를 통해 전달해야함</li>
<li>별도의 서버를 이용하면 EIP, 서버의 비용이 추가로 발생</li>
</ul>
</li>
</ul>
</li>
<li>
<p>SSM을 사용하고자하는 이유</p>
<ul>
<li>Github Actions가 ec2에 직접 접근하지 않음</li>
<li>AWS System Manager 통해 SSM Agent에 배포 명령을 전달하여 실행</li>
</ul>
<p>⇒ 즉, 22번 포트를 열어 줄 필요가 없음</p>
</li>
</ul>
<p>2.4.3. 결론</p>
<ul>
<li>자동 배포의 Control Path로 SSM Run Command를 사용</li>
<li>운영자의 Server 접근은 기존과 같이 제한된 운영자 Public IP를 통한 SSH 방식을 유지</li>
</ul>
</li>
</ul>
<h3>3. 롤백</h3>
<p>3.1. 필요성</p>
<ul>
<li>V1에서는 자동화 테스트 범위가 없기 때문에 CI를 통과했더라도 런타임 오류나 환경 설정 문제 등이 배포 후 발견될 수 있음</li>
<li>배포에 문제가 발생할 경우 이전 Artifact를 이용하여 복구할 수 있도록 함</li>
</ul>
<p>3.2. Rollback 방식</p>
<ul>
<li><strong>중단 배포 + 수동 Rollback 적용</strong>
<ul>
<li>별도의 여유 서버 및 Load Balancer를 구성하지 않으므로 Blue/Green 등의 무중단 배포를 적용하지 않음</li>
<li>현재 V1의 SLA 목표는 **90%**이며, 이를 기준으로 계획된 배포 과정에서 발생하는 짧은 서비스 중단 위험을 수용</li>
</ul>
</li>
</ul>
<p>현재 V1 Availability 목표에서는 무중단 배포를 위해 추가 인프라를 구성하는 것보다 단순한 중단 배포를 적용하고 장애 발생 시 빠르게 Rollback하는 것을 우선</p>
<p>3.3. 롤백 과정</p>
<ul>
<li>프론트엔드
<ul>
<li>이전 정상 Commit 확인</li>
<li>해당 Commit 기준 Frontend 재빌드</li>
<li>S3 재배포</li>
<li>CloudFront Cache Invalidation</li>
<li>실제 Service URL 응답 확인</li>
</ul>
</li>
<li>백엔드 / AI
<ul>
<li>직전 정상 Image Tag 확인</li>
<li>EC2에 이전 정상 Image가 존재하면 해당 Image 사용</li>
<li>존재하지 않으면 GHCR에서 이전 Image Pull</li>
<li>이전 Image로 Container 재생성</li>
<li>Health Check를 통해 복구 여부 확인</li>
</ul>
</li>
</ul>
<h3>4. Secret 관리</h3>
<p>4.1. Secret 관리의 필요성</p>
<ul>
<li>실제로 배포를 하려면 환경변수들이 필요, 그것을 관리하는 Secret관리 또한 필수</li>
<li>CI/CD 및 실행 환경에서는 다음과 같은 Secret 및 Credential이 필요
<ul>
<li>GitHub Actions에서 AWS API에 접근하기 위한 AWS Credential</li>
<li>Private GHCR Image Pull을 위한 Credential</li>
<li>Database Credential</li>
<li>외부 API Key</li>
<li>기타 Runtime 환경변수</li>
</ul>
</li>
</ul>
<p>⇒ 이러한 값을 소스코드나 도커 이미지에 포함하면 Repository 또는 Image 노출 시 Credential도 함께 노출될 수 있으므로 Code 및 Artifact와 분리하여 관리</p>
<p>4.2. Github Secrets</p>
<ul>
<li>
<p>현재 CI/CD가 GitHub Actions를 기반으로 구성</p>
</li>
<li>
<p>관리해야 하는 Secret과 배포 환경의 수가 많지 않음</p>
<p>⇒ 별도의 Secret Management Service를 추가하지 않음</p>
</li>
<li>
<p>GitHub Actions에서 다음 작업을 수행하려면 AWS API 접근 권한이 필요</p>
<ul>
<li>S3 Upload</li>
<li>CloudFront Cache Invalidation</li>
</ul>
<p>⇒ 최소 권한을 가진 IAM을 GitHub Secrets에 저장하여 사용</p>
</li>
<li>
<p>Credential을 보관하는 보안 및 Rotation 부담이 존재하지만 V1에서는 구현 및 운영의 단순성을 우선하여 해당 문제 감수</p>
</li>
</ul>
<p>4.3. 결론</p>
<p>Secret은 다음 원칙으로 관리한다.</p>
<ul>
<li>Docker Image와 Git Repository에 Secret을 포함하지 않는다.</li>
<li><code>.env</code> 파일을 Docker Image에 복사하지 않는다.</li>
<li>AWS Access Key를 GitHub Secrets에 장기간 저장하지 않는다.</li>
<li>GitHub Actions 로그에 Token이나 환경변수를 출력하지 않는다.</li>
<li>각 권한은 Push, Pull, 배포 등 필요한 범위로만 제한한다.</li>
</ul>
<h3>5. 최종 파이프라인</h3>
<p><img src="attachment:a39dfc8f-5605-424f-a308-9af9a03d744b:image.png" alt="image.png"></p>
<!-- notionvc: 8eb23a14-c4b4-43b0-9747-75571a3d2c0c -->