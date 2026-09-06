<h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>1. CI 필요성</span></h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>1.1. 현 상황</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>V1에서는 빠른 개발 및 배포를 우선시</span></p><ul><li><p><span>별도의 자동화 테스트 코드 구성 없음</span></p></li></ul></li><li><p><span>Backend EC2에서는 BE와 DB를 각각 도커 컨테이너로 실행</span></p></li><li><p><span>백엔드 개발 2명, 인프라 관리 2명</span></p></li><li><p><span>개발이 진행되며 코드 변경 빈도 증가, 지속적인 merge 발생</span></p></li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>1.2. 도입 목적</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>여러 개발자의 변경사항 발생</span></p><ul><li><p><span>빌드나 컴파일 불가한 코드의 Merge</span></p></li><li><p><span>코드 규칙을 위반한 코드 변경의 반영</span></p></li><li><p><span>의존성 문제</span></p></li><li><p><span>잘못된 도커 설정</span></p></li></ul></li><li><p><span>이러한 문제 발생 가능성이 존재하기에 변경 사항이 있을때 검증을 하기 위해 CI 도입을 결정</span></p><ul><li><p><span>별도의 자동화 테스트 코드 구성이 없으므로 아래 내용으로 최소한의 검증진행</span></p><ul><li><p><span>Build 및 Compile 검증</span></p></li><li><p><span>Lint 검사</span></p></li><li><p><span>Docker Image Build 검증</span></p></li></ul></li></ul></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>2. CI 도구 선택</span></h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>2.1. 현재 상황</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>V1에서는 빠른 개발 및 배포를 우선한다.</span></p></li><li><p><span>초기 인프라 비용을 최소화해야 한다.</span></p></li><li><p><span>Cloud/Infrastructure 담당 인원은 2명이다.</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>현재 인프라 구성</span></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Frontend: S3 + CloudFront</span></p></li><li><p><span>Backend EC2: Backend Container + MySQL Container</span></p></li><li><p><span>AI API: EC2에서 직접 실행</span></p></li><li><p><span>외부 LLM API: AI EC2에서 호출</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>현재 V1의 CI Pipeline은 Build, Lint, Docker 설정 검증 및 Docker Image Build 수준으로 구성하며, GPU 등 특수한 CI 실행 환경을 필요로 하지 않는다.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>따라서 CI 도구 선정 시 다음 항목을 우선적으로 고려한다.</span></p><ol start="1" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><strong><span>추가 인프라 비용</span></strong></p></li><li><p><strong><span>CI 서버 운영 및 관리 부담</span></strong></p></li><li><p><strong><span>현재 GitHub 개발 Workflow와의 연동성</span></strong></p></li><li><p><strong><span>V1 CI 요구사항 충족 여부</span></strong></p></li></ol><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>2.2. CI 도구 비교</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Git actions / Jenkins</span></p></li><li><p><span>대표적인 두 가지 도구를 선택함에 있어 최우선으로 고려할 점 : “비용”</span></p></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>2.2.1. 비용비교</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>우리 서비스의 상황 ( 퍼블릭 저장소 사용, 퍼블릭 서브넷 사용, 간단한 v1구조)</span></p><ul><li><p><span>외부에서 접근하지 못하는 내부망이 아님</span></p></li><li><p><span>GPU, 고성능이 필요하지 않음 (LLM api 사용 및 0.25수준의 낮은 RPS)</span></p></li></ul></li><li><p><span>비용 비교에 있어 가장 큰 차이점은 도구용 서버의 필요 유무</span></p><ul><li><p><span>Jenkins의 경우 Jenkins를 실행 할 서버가 필요</span></p></li><li><p><span>Git actions는 Git저장소를 기반으로 작동</span></p></li></ul></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong><span>Jenkins</span></strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Jenkins를 사용할 경우 Jenkins를 실행할 환경을 직접 구성하고 관리해야 함</span></p><ul><li><p><span>(Jenkins 자체의 Version, Plugin, 실행 환경 및 장애에 대한 관리)</span></p></li></ul></li></ul><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p><a href="https://www.jenkins.io/doc/book/installing/linux/?utm_source=chatgpt.com"><span>Jenkins 공식 문서</span></a></p><p><span>소규모 팀의 권장 Hardware Configuration</span></p><ul><li><p><span>RAM: 4GB 이상</span></p></li><li><p><span>Drive Space: 50GB 이상</span></p></li></ul></blockquote><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Jenkins 전용 서버를 구성할 경우</span></p><ul><li><p><span>t3.medium + 별도 Storage 구성</span></p></li><li><p><span>월 약 5.5만원의 추가 인프라 비용 발생</span></p></li></ul></li><li><p><span>기존 서버에 Jenkins를 추가 할 경우</span></p><ul><li><p><span>비용을 줄이기 위해 기존 Backend EC2에 Jenkins를 구성하는 방법도 가능</span></p></li><li><p><span>현재 Backend EC2는<span class="Apple-converted-space"> </span></span><code><span>t3.medium</span></code><span>을 사용하며 Backend와 MySQL Container가 함께 실행 중</span></p></li><li><p><span>여기에 Jenkins와 Docker Build 작업까지 추가하면 CPU, Memory, Disk I/O, Storage를 공유하게 되므로 운영 서비스의 자원에 영향을 줄 가능성이 존재</span></p></li></ul></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong><span>Git Actions</span></strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>현재 Source Repository를 GitHub에서 관리하고 있으며 팀원들이 GitHub Actions 사용 경험을 가지고 있음</span></p></li><li><p><span>GitHub-hosted Runner를 사용할 경우 별도의 CI Server를 직접 구축하고 관리할 필요가 없으며 CI Build 작업을 운영 EC2와 분리할 수 있음</span></p></li></ul>
기준 | GitHub-hosted Runner | Self-hosted Runner
-- | -- | --
Runner 관리 | GitHub | 팀
실행 환경 | GitHub | 팀
운영 EC2 자원 영향 | 없음 | 운영 EC2 사용 시 영향 가능
CPU/Memory | 운영 환경과 분리 | 운영 EC2와 경쟁 가능
내부망 접근 | 제한적 | 유리
특수 환경 구성 | 제한적 | 자유로움
V1 관리 부담 | 낮음 | 상대적으로 높음

<ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>우리 서비스의 경우 퍼블릭 저장소, 퍼블릭, 서브넷, 간단한 v1구조(특수환경 없음)</span></p><p><span>⇒ Github-hosted Runner 적합</span></p><p><span>⇒ 퍼블릭 저장소의 경우 비용 없음</span></p></li><li><p><span>현재 Self-hosted Runner의 장점인 내부 Network 접근이나 특수 실행 환경 구성이 필요하지 않음</span></p><p><span>⇒ GitHub-hosted Runner를 사용하면 Runner 자체의 Provisioning, 실행 환경 관리 등의 운영 부담을 GitHub에 위임하고 CI 작업을 운영 EC2와 분리가능</span></p></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>2.2.2. 결론</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Git Actions / Github-hosted-Runner 사용</span></p><ul><li><p><span>팀의 요구 사항 충족</span></p></li><li><p><span>작업자에게 익숙한 관리 도구</span></p></li><li><p><span>비용 발생 없음</span></p></li></ul></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3. CI 구성</span></h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3.1. 고려사항</span></h4><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3.1.1. 우리팀은 git flow 방식을 사용</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>main(배포) - dev(중간 병합) - feature(기능)</span></p></li><li><p><span>브랜치에 따라 CI의 구성을 따로 고려</span></p></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3.1.2. 빌드 구성에서 캐시 정책</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>깃 공유 저장소는 프라이빗과 다르게 git actions 사용시간에 제한이 없음</span></p><ul><li><p><span>시간 제한이 없는 상태에서 빠른 배포를 위해 CI시간을 줄이는데 추가적인 작업을 진행해야할 필요를 못느낌</span></p></li></ul></li><li><p><span>v1은 기능이 간소</span></p><ul><li><p><span>프론트의 경우 정적 파일</span></p></li><li><p><span>ci에서 많은 시간이 걸리지 않을 것이라 가정</span></p></li></ul></li><li><p><span>실제 CI 실행시간을 측정한 후 Build 시간이 개발 및 배포 속도에 영향을 주는 수준으로 증가하면 도입을 검토</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>⇒ 초기에는 파이프라인의 단순성을 우선시, 별도의 Cache 최적화 미적용</span></p><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3.2. feature → dev (PR)</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>기능의 변경사항을 dev branch에 통합하는 단계</span></p></li><li><p><span>기본적인 검증만 수행</span></p><ul><li><p><span>애플리케이션 빌드 가능 여부</span></p></li><li><p><span>코드 규칙 검증</span></p></li><li><p><span>라이브러리, 패키지 검사</span></p></li></ul></li><li><p><span>실패시 Merge 차단</span></p></li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>3.3. dev → main (PR)</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>main은 실제 배포의 기준이 되는 branch</span></p></li><li><p><span>해당 단계에서는 마지막으로 도커 이미지 빌드 가능여부 확인</span></p><ul><li><p><span>애플리케이션 빌드 가능 여부</span></p></li><li><p><span>코드 규칙 검증</span></p></li><li><p><span>라이브러리, 의존성 검사</span></p></li><li><p><span>도커 이미지 빌드 가능 여부 확인</span></p><ul><li><p><span>배포 대상인 이미지만 레지스트리에서 관리하기 위해 최종 머지때 이미지 빌드 및 레지스트리에 푸시</span></p></li></ul></li></ul></li><li><p><span>실패시 Merge 차단</span></p></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4. 도커 레지스트리 및 이미지 관리</span></h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.1. Registry 도입 목적</span></h4><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>CI에서 생성한 도커 이미지 저장</span></p></li><li><p><span>도커 이미지의 버전 관리(롤백 대비)</span></p></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.1.2. EC2로의 직접 전달(SCP)를 선택하지 않은이유</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>EC2의 SSH 22번 포트는 운영자의 공인 IP만 허용</span></p><ul><li><p><span>github-hosted-runner는 고정 IP가 아님</span></p></li><li><p><span>SCP사용을 위해서는 인바운드 열어주거나 별도의 네트워크가 필요(보안문제 / 추가 비용 발생)</span></p></li><li><p><span>별도의 파일 관리가 필요</span></p></li></ul></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.1.3. 레지스트리 선택</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Docker hub, GHCR, ECR중 고려</span></p></li><li><p><span>고려사항</span></p><ul><li><p><span>우리 팀은 소스코드와 CI/CD를 모두 GitHub에서 관리</span></p></li><li><p><span>빠른 배포와 낮은 운영 복잡도가 우선</span></p></li><li><p><span>Registry는 Public</span></p></li></ul></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong><span>ECR</span></strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>AWS IAM, AWS ECS와 높은 통합성을 제공하지만 현재는 docker compose 기반의 단순한 배포 구조이므로 장점이 크게 작용하지 않음</span></p></li><li><p><span>만들어지는 Docker image가 Backend와 AI 2개인 상황에서 추가 설정과 비용을 감당할만큼의 이점을 찾지 못함</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong><span>DockerHub</span></strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>익숙하다는 장점 존재</span></p></li><li><p><span>액세스 토큰 발급등의 별도의 설정이 필요</span></p></li><li><p><span>무료 계정에는 Pull 횟수 제한</span></p></li><li><p><span>Private Repository 수 제한 1개</span></p></li></ul><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.1.4. 결론</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>레지스트리 : GHCR(GitHub Container Registry)</span></p><ul><li><p><span>소스코드, 커밋, GitHub Actions 실행 결과와 도커이미지를 하나의 플랫폼에서 연결</span></p></li><li><p><span>GitHub Action에서는 Workflow 실행 시 자동으로 생성되는 GITHUB_TOKEN을 이용해 GHCR에 이미지를 Push</span></p></li><li><p><span>GitHub 정책상 이미지 저장공간 무료제공</span></p></li></ul></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>⇒ 기존의 Github기반 구성과 잘 맞음</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>⇒ 추가적인 작업이 적음(토큰관련)</span></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Github Token을 사용하므로써 오는 인증 및 권한 관리의 단순함</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>⇒ 비용도 들지 않음</span></p><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.2. Docker Image 관리</span></h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Backend와 AI 이미지를 각각 별도의 레포지토리로 관리</span></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code><span>ex)
ghcr.io/kgb/backend
ghcr.io/kgb/ai</span></code></pre><h5 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>4.2.1 Tag 정책</span></h5><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>배포 버전을 명확하게 식별하기 위해 latest를 배포 기준으로 사용하지 않음</span></p></li><li><p><span>별도의 Release Version 관리 요구사항이 없으므로 Semantic Version은 미적용</span></p></li><li><p><span>Image Tag는<span class="Apple-converted-space"> </span></span><code><strong><span>Commit SHA + Image 생성일</span></strong></code><span><span class="Apple-converted-space"> </span>형식을 사용</span></p></li></ul><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code><span>ex)
backend:a81c29f-20260905
ai:921bf30-20260904</span></code></pre><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><span>Commit SHA는 정확한 이미지와 소스코드의 추적을 위해, 생성일은 Artifact의 생성시점의 가독을 높이기 위한 정보로 추가</span></p></li><li><p><span>v1에서는 별도의 릴리즈 버전 관리 요구사항이 없으므로 Semantic Version버전 관리 절차를 추가하지 않음</span></p></li></ul>### 1. CI 필요성

#### 1.1. 현 상황

- V1에서는 빠른 개발 및 배포를 우선시
  - 별도의 자동화 테스트 코드 구성 없음
- Backend EC2에서는 BE와 DB를 각각 도커 컨테이너로 실행
- 백엔드 개발 2명, 인프라 관리 2명
- 개발이 진행되며 코드 변경 빈도 증가, 지속적인 merge 발생

#### 1.2. 도입 목적

- 여러 개발자의 변경사항 발생
  - 빌드나 컴파일 불가한 코드의 Merge
  - 코드 규칙을 위반한 코드 변경의 반영
  - 의존성 문제
  - 잘못된 도커 설정
- 이러한 문제 발생 가능성이 존재하기에 변경 사항이 있을때 검증을 하기 위해 CI 도입을 결정
  - 별도의 자동화 테스트 코드 구성이 없으므로 아래 내용으로 최소한의 검증진행
    - Build 및 Compile 검증
    - Lint 검사
    - Docker Image Build 검증

### 2. CI 도구 선택

#### 2.1. 현재 상황

- V1에서는 빠른 개발 및 배포를 우선한다.
- 초기 인프라 비용을 최소화해야 한다.
- Cloud/Infrastructure 담당 인원은 2명이다.

현재 인프라 구성

- Frontend: S3 + CloudFront
- Backend EC2: Backend Container + MySQL Container
- AI API: EC2에서 직접 실행
- 외부 LLM API: AI EC2에서 호출

현재 V1의 CI Pipeline은 Build, Lint, Docker 설정 검증 및 Docker Image Build 수준으로 구성하며, GPU 등 특수한 CI 실행 환경을 필요로 하지 않는다.

따라서 CI 도구 선정 시 다음 항목을 우선적으로 고려한다.

1. **추가 인프라 비용**
2. **CI 서버 운영 및 관리 부담**
3. **현재 GitHub 개발 Workflow와의 연동성**
4. **V1 CI 요구사항 충족 여부**

#### 2.2. CI 도구 비교

- Git actions / Jenkins
- 대표적인 두 가지 도구를 선택함에 있어 최우선으로 고려할 점 : “비용”

##### 2.2.1. 비용비교

- 우리 서비스의 상황 ( 퍼블릭 저장소 사용, 퍼블릭 서브넷 사용, 간단한 v1구조)
  - 외부에서 접근하지 못하는 내부망이 아님
  - GPU, 고성능이 필요하지 않음 (LLM api 사용 및 0.25수준의 낮은 RPS)
- 비용 비교에 있어 가장 큰 차이점은 도구용 서버의 필요 유무
  - Jenkins의 경우 Jenkins를 실행 할 서버가 필요
  - Git actions는 Git저장소를 기반으로 작동

**Jenkins**

- Jenkins를 사용할 경우 Jenkins를 실행할 환경을 직접 구성하고 관리해야 함
  - (Jenkins 자체의 Version, Plugin, 실행 환경 및 장애에 대한 관리)

> [[Jenkins 공식 문서](https://www.jenkins.io/doc/book/installing/linux/?utm_source=chatgpt.com)](https://www.jenkins.io/doc/book/installing/linux/?utm_source=chatgpt.com)
>
> 소규모 팀의 권장 Hardware Configuration
>
> - RAM: 4GB 이상
> - Drive Space: 50GB 이상

- Jenkins 전용 서버를 구성할 경우
  - t3.medium + 별도 Storage 구성
  - 월 약 5.5만원의 추가 인프라 비용 발생
- 기존 서버에 Jenkins를 추가 할 경우
  - 비용을 줄이기 위해 기존 Backend EC2에 Jenkins를 구성하는 방법도 가능
  - 현재 Backend EC2는 `t3.medium`을 사용하며 Backend와 MySQL Container가 함께 실행 중
  - 여기에 Jenkins와 Docker Build 작업까지 추가하면 CPU, Memory, Disk I/O, Storage를 공유하게 되므로 운영 서비스의 자원에 영향을 줄 가능성이 존재

**Git Actions**

- 현재 Source Repository를 GitHub에서 관리하고 있으며 팀원들이 GitHub Actions 사용 경험을 가지고 있음
- GitHub-hosted Runner를 사용할 경우 별도의 CI Server를 직접 구축하고 관리할 필요가 없으며 CI Build 작업을 운영 EC2와 분리할 수 있음

| 기준 | GitHub-hosted Runner | Self-hosted Runner |
| --- | --- | --- |
| Runner 관리 | GitHub | 팀 |
| 실행 환경 | GitHub | 팀 |
| 운영 EC2 자원 영향 | 없음 | 운영 EC2 사용 시 영향 가능 |
| CPU/Memory | 운영 환경과 분리 | 운영 EC2와 경쟁 가능 |
| 내부망 접근 | 제한적 | 유리 |
| 특수 환경 구성 | 제한적 | 자유로움 |
| V1 관리 부담 | 낮음 | 상대적으로 높음 |

- 우리 서비스의 경우 퍼블릭 저장소, 퍼블릭, 서브넷, 간단한 v1구조(특수환경 없음)

  ⇒ Github-hosted Runner 적합

  ⇒ 퍼블릭 저장소의 경우 비용 없음

- 현재 Self-hosted Runner의 장점인 내부 Network 접근이나 특수 실행 환경 구성이 필요하지 않음

  ⇒ GitHub-hosted Runner를 사용하면 Runner 자체의 Provisioning, 실행 환경 관리 등의 운영 부담을 GitHub에 위임하고 CI 작업을 운영 EC2와 분리가능

##### 2.2.2. 결론

- Git Actions / Github-hosted-Runner 사용
  - 팀의 요구 사항 충족
  - 작업자에게 익숙한 관리 도구
  - 비용 발생 없음

### 3. CI 구성

#### 3.1. 고려사항

##### 3.1.1. 우리팀은 git flow 방식을 사용

- main(배포) - dev(중간 병합) - feature(기능)
- 브랜치에 따라 CI의 구성을 따로 고려

##### 3.1.2. 빌드 구성에서 캐시 정책

- 깃 공유 저장소는 프라이빗과 다르게 git actions 사용시간에 제한이 없음
  - 시간 제한이 없는 상태에서 빠른 배포를 위해 CI시간을 줄이는데 추가적인 작업을 진행해야할 필요를 못느낌
- v1은 기능이 간소
  - 프론트의 경우 정적 파일
  - ci에서 많은 시간이 걸리지 않을 것이라 가정
- 실제 CI 실행시간을 측정한 후 Build 시간이 개발 및 배포 속도에 영향을 주는 수준으로 증가하면 도입을 검토

⇒ 초기에는 파이프라인의 단순성을 우선시, 별도의 Cache 최적화 미적용

#### 3.2. feature → dev (PR)

- 기능의 변경사항을 dev branch에 통합하는 단계
- 기본적인 검증만 수행
  - 애플리케이션 빌드 가능 여부
  - 코드 규칙 검증
  - 라이브러리, 패키지 검사
- 실패시 Merge 차단

#### 3.3. dev → main (PR)

- main은 실제 배포의 기준이 되는 branch
- 해당 단계에서는 마지막으로 도커 이미지 빌드 가능여부 확인
  - 애플리케이션 빌드 가능 여부
  - 코드 규칙 검증
  - 라이브러리, 의존성 검사
  - 도커 이미지 빌드 가능 여부 확인
    - 배포 대상인 이미지만 레지스트리에서 관리하기 위해 최종 머지때 이미지 빌드 및 레지스트리에 푸시
- 실패시 Merge 차단

### 4. 도커 레지스트리 및 이미지 관리

#### 4.1. Registry 도입 목적

- CI에서 생성한 도커 이미지 저장
- 도커 이미지의 버전 관리(롤백 대비)

##### 4.1.2. EC2로의 직접 전달(SCP)를 선택하지 않은이유

- EC2의 SSH 22번 포트는 운영자의 공인 IP만 허용
  - github-hosted-runner는 고정 IP가 아님
  - SCP사용을 위해서는 인바운드 열어주거나 별도의 네트워크가 필요(보안문제 / 추가 비용 발생)
  - 별도의 파일 관리가 필요

##### 4.1.3. 레지스트리 선택

- Docker hub, GHCR, ECR중 고려
- 고려사항
  - 우리 팀은 소스코드와 CI/CD를 모두 GitHub에서 관리
  - 빠른 배포와 낮은 운영 복잡도가 우선
  - Registry는 Public

**ECR**

- AWS IAM, AWS ECS와 높은 통합성을 제공하지만 현재는 docker compose 기반의 단순한 배포 구조이므로 장점이 크게 작용하지 않음
- 만들어지는 Docker image가 Backend와 AI 2개인 상황에서 추가 설정과 비용을 감당할만큼의 이점을 찾지 못함

**DockerHub**

- 익숙하다는 장점 존재
- 액세스 토큰 발급등의 별도의 설정이 필요
- 무료 계정에는 Pull 횟수 제한
- Private Repository 수 제한 1개

##### 4.1.4. 결론

- 레지스트리 : GHCR(GitHub Container Registry)
  - 소스코드, 커밋, GitHub Actions 실행 결과와 도커이미지를 하나의 플랫폼에서 연결
  - GitHub Action에서는 Workflow 실행 시 자동으로 생성되는 GITHUB_TOKEN을 이용해 GHCR에 이미지를 Push
  - GitHub 정책상 이미지 저장공간 무료제공

⇒ 기존의 Github기반 구성과 잘 맞음

⇒ 추가적인 작업이 적음(토큰관련)

- Github Token을 사용하므로써 오는 인증 및 권한 관리의 단순함

⇒ 비용도 들지 않음

#### 4.2. Docker Image 관리

Backend와 AI 이미지를 각각 별도의 레포지토리로 관리

```bash
ex)
ghcr.io/kgb/backend
ghcr.io/kgb/ai
```

##### 4.2.1 Tag 정책

- 배포 버전을 명확하게 식별하기 위해 latest를 배포 기준으로 사용하지 않음
- 별도의 Release Version 관리 요구사항이 없으므로 Semantic Version은 미적용
- Image Tag는 **`Commit SHA + Image 생성일`** 형식을 사용

```yaml
ex)
backend:a81c29f-20260905
ai:921bf30-20260904
```

- Commit SHA는 정확한 이미지와 소스코드의 추적을 위해, 생성일은 Artifact의 생성시점의 가독을 높이기 위한 정보로 추가
- v1에서는 별도의 릴리즈 버전 관리 요구사항이 없으므로 Semantic Version버전 관리 절차를 추가하지 않음