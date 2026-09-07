# [ 1. 예상 사용자 수 ]

#### 1.1. tam - sam - som

- TAM : 진출하고자 하는 시장의 전체 규모
    - 국내여행 시장
        - 외국인 약 1,894만명 - 39조원 규모
            - 방한 외국인 관광객 규모 / 문체부,2025
            
        - 내국인 약 4,287만명 - 39조원 규모
            - 내국인 만 15세 이상의 93.2% / 국민여행조사 보고서,문체부 2025
            - 2025.12 기준(보고서) 만 15세 이상의 내국인 - 약 4,600만명
            - 93.2% → 2025년 한 해 현 거주지역을 벗어나 다른 지역으로 관광을 다녀온 비중
- SAM : 우리 서비스가 도달 가능한 시장의 크기
    - 국내여행앱 시장(해외앱 포함)
        - 총 이용자 약 969만명
            - wiseapp 2024.06기준
- SOM : 실제로 목표하는 시장 (진입시 목표 점유율)
    - 통상 SAM의 1~5%
        - 우리 서비스의 경우 1%로 가정
        - 목표 이용자 약 9.6만명


#### 1.2. MAU

- MAU : 기존 여행앱(트리플)의 경우 참고
    - 트리플 예시
        
        https://www.fnnews.com/news/201906100907376053
        
        - 트리플 2019, 가입자 400만, MAU 80만 , 20%
        - 트리플 2020, 가입자 600만, MAU 100만, 16.7%
→ 서비스의 MAU :  전체 가입자(SOM)의 18%로 가정

→ 9.6만명의 18% → 약 17,000명

⇒ 평균 MAU 약 17,000
 

#### 1.3. DAU
    - 여행앱의 특성상 매일 접속하는 환경이 아님
    - v1에서는 내국인의 국내여행이 타깃
    - 내국인 1인 연평균 6.5회 국내여행 / 평균 10.2일
        - 단순계산시 월 평균 약 0.5회 / 0.8일 이용
        - 1달에 약 1번 사용으로 가정

    
    → 17000 / 30 → 약 567
    

⇒ 평균 DAU 약 567

---

# [ 2. RPS ]
<h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"></h2><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p><strong><code inline="">고려사항</code></strong></p><ul><li><p><strong>생성한 가이드북을 다운로드하여 오프라인으로 이용할 수 있는 기능</strong>을 제공</p><ul><li><p>여행 계획 단계에서는 서비스 사용량이 상대적으로 높을 수 있음</p></li><li><p>가이드북 생성 및 수정 과정에서 API 요청이 집중됨</p></li><li><p>여행 당일에는 오프라인 가이드북을 활용하기 때문에 서버 요청이 상대적으로 감소할 수 있음</p></li><li><p>서비스 사용량이 몰리는 특정 시간대가 피크 RPS</p></li></ul></li></ul></blockquote>

- 사용자 1명의 최대 사용 시나리오

| 이용 과정 | API 요청 수 | R operation | W operation |
| --- | --- | --- | --- |
| 로그인·사용자 정보 | 1 | 1 | 0 |
| 취향/조건 설정 | 1 | 0 | 1 |
| 관광지·콘텐츠 추천 조회 | 4 | 4 | 0 |
| 상세 관광지 확인 | 3 | 3 | 0 |
| 가이드북 생성 | 1 | 0 | 1 |
| 수정·저장 | 5 | 0 | 5 |
| 다운로드/오프라인 저장 | 1 | 0 | 1 |
| 가이드북 조회 | 1 | 1 | 0 |
| **합계** | **17Req** | **9 R** | **8 W** |

**Read : Write = 53 : 47**

- 현재 서비스는 관광지 및 콘텐츠 조회와 같은 Read 요청이 존재
- 가이드북 생성·수정·저장 등의 기능으로 인해 Write 요청 역시 상당한 비중을 차지


#### 2.1. 평시 평균 RPS

- DAU = 567
- 하루 총 API 요청 ⇒ 567 × 17 = 9,639
    
    => 9,639 / 86,400 = 약 0.12
    

**Average RPS = 0.12 (약 9초에 한 번씩 요청이 들어가는 수준)**


#### 2.2. 평시 R/W RPS

- 사용자 한 명당 Read 9회
    - 하루의 총 Read ⇒ 5,103

⇒ Average Read RPS = 0.059

- 사용자 한 명당 Write 8회
    - 하루 총 Write ⇒ 4,536

⇒ Average Read RPS = 0.052



#### 2.3. 예상 피크 RPS

- 실제 서비스 요청은 하루 24시간 동안 균등하게 발생하지 않음
- 특히 여행 계획이나 예약과 관련된 서비스는 사용자가 특정 시간대에 집중될 가능성이 있으므로 평시 RPS만으로 서버 부하를 판단하기 어려움

    1. 고속도로 통행량을 통한 피크 시즌 계산 지표
    - 연휴기간(성수기) 통행량 : 667만대 / 한국도로공사 (2025 추석)
    - 평시(일평균) 통행량 : 542만대 / 한국도로공사(2025)
        - 약 1.27배 → 성수기 트래픽 간접 지표로 활용가능 1.3을 계수로 사용
        - 9639 x 1.3 = 12,531
    2. 피크 요일 계산을 위해 야놀자의 이용 데이터를 활용
        - 야놀자의 주간 객실 판매량 중 토요일이 약 24.7%로 가장 높은 비중을 차지
            https://www.hankookilbo.com/news/article/201608071366769632
            
        - **여행 관련 서비스에서 특정 요일에 사용량이 집중될 수 있다는 것을 반영하기 위한 Peak 추정 기준**으로 사용
            - 요일별 요청이 균등하게 발생 할 경우 하루 평균 비중 14.3%
            - 피크 요일의 이용 집중도 24.7% (약 1.73배)
        - 피크 시즌의 피크 요일 = 12,531 x 1.73 = 21,679
    3. 피크 시간 계산을 위해 야놀자의 이용 데이터 활용
        - 전체 객실 판매량의 약 45.6%가 오후 6시~11시에 발생
        - 단일 시간 기준 오후 9시가 하루 판매량의 약 10%로 가장 높은 비중을 차지

        - 최종 Peak RPS는 5시간 평균인 45.6%를 적용한 뒤 다시 21시 비율을 적용하지 않고,
가장 이용량이 높은 단일 시간인 21시의 10%를 직접 적용
       - 21,679 의 10% = 약 2,168
       - 2,168 / 3600 = 약 0.6

=> Peak RPS = 0.6


#### 2.3.1 피크 시간대 사용자 세션

예상 Peak RPS → 0.6 RPS

이를 1시간 기준으로 환산하면

- 0.6 × 3,600 = 2,160 requests/hour

사용자 한 명의 최대 사용 플로우가 17개의 API 요청으로 구성되므로

- `2,160 / 17 = 127sessions/hour`

따라서 Peak 시간대에는 시간당 약

**127개의 사용자 세션**이 발생(전체 시나리오)

여행 앱의 이용시간 : 트리플의 평균 사용시간을 활용한다.

https://platum.kr/archives/145288

자료에서는 1인당 평균 사용시간이 약 25분 수준

`127 × (25 / 60) = 50.8`

⇒ Peak 시간대의 동시 활성 사용자는 약 50명


---

# [ 3. 서버 구성요소 ]

구성요소 | 역할
-- | --
CloudFront | 서비스의 진입점 및 프론트엔드 제공
Backend Server | 로직 처리
AI Server | LLM api 연결
S3 | 행사 정보 저장(행사 관련 이미지), 프론트엔드
DB(RDB) | 사용자 정보(회원정보, 취향정보)저장, 행사 정보(텍스트), 가이드북 내용




3.1. 현재의 상황 파악

3.1.1. 팀의 상황

- V1의 빠른 배포가 필요
- 지출 비용의 최소화 필요

3.1.2.서비스의 상황

- 낮은 RPS(평시 0.12/ 피크 0.6)
- V1에서는 빠른 개발 및 낮은 트래픽 고려하여 큐 미사용
    - 비동기 처리를 위한 별도의 워커용 EC2 불필요
- 주요 기능 행사 이미지 제공을 위한 별도의 저장공간 필요

 3.1.3. 구성

- Backend Server
    - 낮은 트래픽과 빠른 개발 지향을 고려
    
    ⇒ v1 단계에서는 단일 EC2로 진행
    
- DB
    - 우리 서비스는 지속적으로 변경되는 데이터 없음
    - 동시에 데이터 수정(트랜잭션)없음
    - 정적 컨텐츠 서빙
    
    ⇒ RDS의 비용 및 운영 복잡도를 감수할 이유가 없음
    
    - cpu,memory의 사용량으로 인한 DB자원 부족의 부담 적음
    - 단일 서버 백엔드로 DB를 공유할 필요가 없음
    - DB가 중단되어도 치명적인 오류 없음
        - 행사 검색 및 추천 불가, 생성 실패외 발생할 오류 없음
    
    ⇒ 안정성을 위해 별도의 EC2 비용을 지불하며 DB ec2 분리 불필요
    
- CloudFront
    - 우리 서비스는 SSR방식 (프론트에서 동적으로 처리할 필요가 없음)
    - 클라우드프론트의 캐시무효화(기존 파일 만료, 항상 새 버전 보게)
    - 비공개 S3접근가능(공개시 정책에 따라 권한 문제 발생, 최소권한)
    - 리버스프록시의 역할
        - 백엔드에서 직접 받는 것도 가능, 하지만 서버가 인터넷에 노출되며 EC2가 정적 파일도 관리해야하는 부담 존재
        - 그렇다면 nginx, alb는?
            - nginx 별도의 운영 및 설정 필요하며 특별히 프록시 할 것이 없음
            - alb 단일 ec2인 상태에서는 백엔드 서버의 부하분산을 할 일이 없음
        
        ⇒ 이미 써야하는 cloudfront 재사용하는 것이 빠른 설계 및 비용면에서 이득


---

# [ 4. 배포 빈도 ]

- v1의 목표 빠른 개발, 빠른 서빙
- 우리 서비스가 과연 무중단 배포가 필요할까?
    - 결제 시스템이 미존재(v3에 추가)
    - 낮은 트래픽, 특히 오후 5~11시 사이가 아닌 이상 더 낮은 트래픽으로 많은 동시접속자가 없음
    - 데이터 손실에 대한 위험도가 상대적으로 낮음
        - 데이터 재생성이 가능
        - 요청이 실패한 경우 시도 횟수 감소없이 재시도 가능
    - v1의 SLA목표 90%수준이면 월 약 70시간의 중단 허용
    
    → 일단 최소 v1에서는 중단 배포로 진행
    
- 중단 배포 시간은 추가적인 자료조사가 필요
    - 피크 시간대인 17:00~23:00 제외


---

# [ 5. 장애 허용 수준 ]
- 참고한 SLA 기준

| 가용성 | 최대 사용 불가(연간) | 애플리케이션 범주 |
| --- | --- | --- |
| 99% | 3일 15시간 | 배치 처리, 데이터 추출, 전송 및 로드 작업 |
| 99.9% | 8시간 45분 | 지식 관리, 프로젝트 추적과 같은 내부 도구 |
| 99.95% | 4시간 22분 | 온라인 상거래, POS(Point of Sale) |
| 99.99% | 52분 | 비디오 전송, 브로드캐스트 워크로드 |
| 99.999% | 5분 | ATM 트랜잭션, 통신 워크로드 |

- v1에서는 전송 및 로드 작업만 진행 : 99% 가정
- v3에서는 재생성 이용권 구매 기능 추가(트랜잭션이 필요) : 99.95% 수준까지 올려야 함
- 피드백 : v1의 SLA는 90% 수준도 충분 ->  구조설계 고도화 후 확정예정

- 발생하는 장애에 대한 허용 수준
  - SLA 99% : 약 7시간 / 월 | SLA 90% : 약 70시간 / 월
  - SLA 90% 기준 영향도에 따른 대응
    - 높음 : 즉시 대응 필요
    - 중간 : 발생 후 12시간이내 해결
    - 낮음 : 발생 후 1일 이내 해결

| 장애 유형 | 영향도 |
| --- | --- |
| 서비스 전체 접속 불가 | 높음 |
| 핵심 기능 일시 중단(가이드북 생성) | 중간 |
| 추천·검색·알림 등 보조 기능 중단 | 중간 |
| 일부 데이터 처리 실패 | 낮음 |
| 데이터 유실 | 중간(실패시 재생성 가능) |
| 잘못된 데이터가 사용자에게 노출 | 중간 |


# [ 6. 아키텍처 설계 ]
<h3>6.1 CSP 선정</h3>
<p>6.1.1. 요구 사항</p>
<ul>
<li>빠른 배포를 위한 빠른 작업이 가능해야함</li>
<li>비용적으로 합리적이어야 함</li>
<li>기본적인 기능을 구현하는데 무리가 없어야 함</li>
</ul>
<p>6.1.2. CSP 선정</p>
<ul>
<li>대표적인 CSP인 AWS, GCP 비교시 우리 서비스의 핵심기능 구현에는 전혀 문제가 없음
<ul>
<li>핵심기능 : 행사 목록 조회,가이드북 생성(LLM) → api 요청, 응답이 전부</li>
</ul>
</li>
<li>비용 고려
<ul>
<li>동일 수준 구성시 AWS, GCP 비교
<ul>
<li>서버 2대(t3.medium / e2-medium)</li>
<li>디스크 용량 60GB</li>
</ul>
</li>
<li>AWS 약 11만원/월 , GCP 약 10만원/월 → 근소한 차이</li>
</ul>
</li>
<li>빠른 작업
<ul>
<li>팀 내의 클라우드 담당 2인 모두 AWS에 대한 경험치가 GCP보다 높음</li>
</ul>
</li>
</ul>
<p>6.1.3. 결론</p>
<ul>
<li>빠른 배포가 목적인 현 상황에서 두 CSP가 비슷한 성능을 가진 상황일때, 빠른 작업이 가능한 AWS가 약 1만원의 비용을 감수하더라도 더 적합하다 판단</li>
</ul>
<h3>6.2. VPC</h3>
<ul>
<li>
<p>결론 : 퍼블릭 서브넷만 유지</p>
<ul>
<li>국내 사용자 대상이므로 - 리전은 서울을 선택</li>
<li>DB, S3의 보안을 생각하여 초기에는 프라이빗 서브넷을 고려
<ul>
<li>하지만 DB의 보안은 도커등을 이용하여 내부 네트워크로만 연결되게 처리하면 해결이 가능</li>
<li>S3의 경우도 무료 서비스인 S3 Gateway Endpoint로  s3통신이 인터넷을 타지 않도록 처리하거나 IAM Role 설정으로 접근을 제한할 수 있음</li>
</ul>
</li>
</ul>
<p>→ 굳이 비용을 내며 v1에서 프라이빗을 선택하여 바스티온이나 nat를 고려할 필요성이 없음</p>
</li>
</ul>
<h3>6.3. EC2</h3>
<h4>6.3.1. ec2 인스턴스 선택</h4>
<ul>
<li>
<p>여러 인스턴스 패밀리 중 우리 서비스에 맞는 유형을 선택해야함</p>

<p>우리 서비스 정리</p>
<ul>
<li>게임, 빅데이터, 머신러닝등 특수한 용도 아님</li>
<li>CPU, Memory 중 하나만 특별하게 많이 쓰는 구조 아님</li>
<li>API처리, DB통신, 외부 API호출 : 서비스의 전체<br>
</ul>
<p>⇒ 리소스가 균형 있게 구성된 범용 패밀리 T,M 중에 골라야함</p>
</li>
<li>
<p>서비스 자체의 특성에는 버스터블이 필요없기에 M시리즈 선택이 맞지만 v1의 특성상 월에 약 8만원의 차이가 존재하는 m8i를 선택할 필요성이 없음</p>
</li>
<li>
<p>결론 : t3.medium</p>
</li>
</ul>
<h4>6.3.2. 필요한 인스턴스 개수 및 애플리케이션 선정</h4>
<p>서비스의 상황</p>
<ul>
<li>낮은 RPS(평시 0.12/ 피크 0.6)</li>
<li>V1에서는 빠른 개발 및 낮은 트래픽 고려하여 큐 미사용
<ul>
<li>비동기 처리를 위한 별도의 워커용 EC2 불필요</li>
</ul>
</li>
</ul>
<p>Backend Server</p>
<ul>
<li>낮은 트래픽과 빠른 개발 지향을 고려</li>
</ul>
<p>⇒ v1 단계에서는 단일 EC2로 진행</p>
<p>DB</p>
<ul>
<li>우리 서비스는 지속적으로 변경되는 데이터 없음</li>
<li>동시에 데이터 수정(트랜잭션)없음</li>
<li>정적 컨텐츠 서빙</li>
</ul>
<p>⇒ RDS의 비용 및 운영 복잡도를 감수할 이유가 없음</p>
<ul>
<li>cpu,memory의 사용량으로 인한 DB자원 부족의 부담 적음</li>
<li>단일 서버 백엔드로 DB를 공유할 필요가 없음</li>
<li>DB가 중단되어도 치명적인 오류 없음
<ul>
<li>행사 검색 및 추천 불가, 생성 실패외 발생할 오류 없음</li>
</ul>
</li>
<li>도커를 이용하여 내부 네트워크 통신으로 DB를 인터넷으로부터 숨길 수 있음</li>
</ul>
<p>⇒ 안정성을 위해 별도의 EC2 비용을 지불하며 DB ec2 분리 불필요</p>
<p>결론</p>
<ul>
<li>EC2 1(t3.medium) : Backend Server, DB(RDB)</li>
<li>EC2 2(t3.medium) : AI Server</li>
</ul>
<h3>6.4. ec2이외의 인프라 설정</h3>
<ul>
<li>현재는 백엔드 서버, AI 서버, DB에 대한 내용만 적힌 상태</li>
</ul>
<ul>
<li>실제로 서비스를 배포하려면 아래 내용을 추가 고려해야함
<ul>
<li>프론트엔드는 어떻게 배포할지</li>
<li>서비스에는 어떻게 진입하며, 어떤 방식으로 프론트와 백으로 나눠 요청할지</li>
<li>도메인 및 https 설정</li>
<li>보안그룹 설정<br>
</ul>
</li>
</ul>
<h4>6.4.1. CloudFront</h4>
<p>프론트엔드 아키텍처</p>
<ul>
<li>
<p>우리 서비스는 SSR방식 (프론트에서 동적으로 처리할 필요가 없음)</p>
</li>
<li>
<p>행사 및 관광지 이미지와 같이 서비스에서 사용하는 정적 이미지 저장을 위해 사용하는 S3가 이미 존재</p>
<p>⇒ 프론트엔드의 정적파일을 저장하는데 S3를 사용</p>
</li>
</ul>
<p>서비스의 진입점</p>
<ul>
<li>
<p>현재 우리서비스는 퍼블릭 서브넷 기반으로, 최초에 진입할때 백엔드의 ec2로 진입하는 형태</p>
</li>
<li>
<p>ec2로 들어오는 인바운드를 줄여줄 필요성이 있어 별도의 진입지점을 고려</p>
<ul>
<li>단일 ec2에 정적 파일 관리 부담 추가 방지</li>
</ul>
<p>⇒ 진입점 역할 및 요청을 백(ec2) 프론트(s3)로 분산할 리버스 프록시 필요</p>
</li>
</ul>
<p>결론</p>
<ul>
<li>전반적인 상황을 고려하여 CloudFront 선택
<ul>
<li>S3에서 website endpoint로 웹사이트 호스팅 가능하지만 https 지원X, S3 공개의 단점</li>
<li>리버스 프록시는 nginx, alb를 고려할 수 있지만 단일 인스턴스에는 의미있는 차이 없음</li>
</ul>
</li>
</ul>
<p>클라우드 프론트 설정</p>
<ul>
<li>
<p>behavior</p>

Path Pattern | Origin
-- | --
/api/* | Backend EC2
Default * | S3


</li>
<li>
<p>사용자는 Frontend와 API에 동일한 DNS를 사용할 수 있음</p>
</li>
</ul>
<pre><code>&lt;https://example.com/&gt;
&lt;https://example.com/api/&gt;...
</code></pre>
<p>브라우저 기준으로 동일한 <code>scheme + host + port</code>를 사용할 수 있으므로 Frontend와 API를 same-origin으로 구성</p>
<h4>6.4.2. 도메인 및 https 설정</h4>
<ul>
<li>현재 서비스 도메인은 보유하고 있지 않으며 <strong>가비아에서 도메인을 구매</strong>할 예정</li>
<li>사용자와 CloudFront 사이의 통신은 HTTP가 아니라 <strong>HTTPS로 제공</strong></li>
</ul>

<p>CloudFront에서 HTTPS를 제공 위한 TLS 인증서는 AWS Certificate Manager(ACM)를 이용</p>
<pre><code>도메인 구매
    ↓
DNS 설정
    ↓
ACM 인증서 발급
(us-east-1)
    ↓
CloudFront 연결
    ↓
&lt;https://서비스도메인&gt;
</code></pre>
<ul>
<li>사용자가 직접 연결하는 HTTPS endpoint가 CloudFront이므로 도메인 인증서는 CloudFront에 연결
<ul>
<li>Backend와 AI EC2에 도메인 인증서를 각각 발급하는 구조는 사용하지 않음</li>
<li>CloudFront → Backend Origin 구간의 HTTP/HTTPS 여부는 별도로 확정</li>
</ul>
</li>
</ul>

#### 6.4.3. 보안 그룹 설정

Backend EC2

- 인바운드 규칙

| 유형 | 프로토콜 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- | --- |
| SSH | TCP | 22 | 개발자 또는 운영자의 공인 IP | 서버 관리용 SSH 접속 |
| Custom TCP | TCP | 8080 | CloudFront Origin 요청 | Spring Boot Backend API 호출 |

- 아웃바운드 규칙

| 유형 | 프로토콜 | 포트 | 대상 | 설명 |
| --- | --- | --- | --- | --- |
| Custom TCP | TCP | 8000 | AI Security Group | AI EC2의 API 호출 |
| HTTPS | TCP | 443 | `0.0.0.0/0` | 패키지 설치 및 외부 HTTPS 서비스 이용 |

AI EC2

- 인바운드 규칙

| 유형 | 프로토콜 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- | --- |
| SSH | TCP | 22 | 개발자 또는 운영자의 공인 IP | 서버 관리용 SSH 접속 |
| Custom TCP | TCP | 8000 | Backend Security Group | Backend EC2에서 들어오는 AI API 요청만 허용 |

- 아웃바운드 규칙

| 유형 | 프로토콜 | 포트 | 대상 | 설명 |
| --- | --- | --- | --- | --- |
| HTTPS | TCP | 443 | `0.0.0.0/0` | 패키지 설치, 모델 다운로드 및 외부 API 이용 |

- 접근 제한 정책

| 항목 | 적용 정책 |
| --- | --- |
| Backend API | `8080/tcp`를 `0.0.0.0/0`에 공개하지 않고 CloudFront Origin 요청만 허용 |
| AI API | `8000/tcp`를 외부에 공개하지 않고 Backend Security Group만 허용 |
| SSH | `22/tcp`를 `0.0.0.0/0`에 공개하지 않고 개발자 또는 운영자의 공인 IP만 허용 |
| 응답 트래픽 | AWS Security Group은 상태 저장 방식이므로 허용된 요청에 대한 응답 규칙은 별도로 설정하지 않음 |

> CloudFront 요청은 AWS 관리형 Prefix List인 `com.amazonaws.global.cloudfront.origin-facing`을 이용하여 제한

<h3>6.5. Docker Compose 사용</h3>
<h4>6.5.1 현재 상황</h4>

<ul>
<li>V1의 목표: 빠른 배포와 초기 인프라 비용 최소화</li>
<li>Backend와 DB 하나의 EC2에서 함께 운영하여 EC2 수를 최소화
<ul>
<li>DB를 내부 네트워크로만 접근하게 하여 외부에 비공개</li>
</ul>
</li>
<li>하나의 EC2에서 여러 프로세스를 직접 실행하면 실행환경과 배포 단위를 관리하기 불편하므로 Container로 분리</li>
<li>여러 Container의 실행 설정을 하나의 구성으로 관리하기 위해 Docker Compose를 사용<br>

</ul>
<p><strong>컨테이너 구성</strong></p>
<pre><code>Backend EC2
├─ Backend Container
└─ DB Container
</code></pre>
<h4>6.5.2 Backend EC2 구성</h4>
<pre><code>Backend Container -(Docker 내부 Network)-> DB Container
</code></pre>
<p>DB Port는 Host에 publish하지 않고 Docker 내부 Network에서만 Backend가 접근하도록 구성</p>
<p>따라서 외부 인터넷에서는 DB Port로 직접 접근할 수 없음</p>
<p>Backend 새 버전을 배포할 때는 Backend Container만 교체하고 DB Container는 유지</p>
<p>다만 DB Container가 업데이트되거나 재생성될 수 있으므로 DB 데이터는 Container 내부에만 저장하지 않고 Volume으로 분리 -&gt; 컨테이너 생명주기와 분리</p>

Compose 예시
<pre><code>// 백엔드 EC2

services:
  backend:
    image: backend-image
    ports:
      - &quot;8080:8080&quot;
    depends_on:
      - db

  db:
    image: &lt;DB_ENGINE&gt;
    volumes:
      - db-data:&lt;DB_DATA_경로&gt;
    restart: unless-stopped

volumes:
  db-data:
</code></pre>
<h4>6.5.3 Docker Container를 사용하는 이유</h4>
<p>V1에서는 비용과 구성 복잡도를 줄이기 위해 하나의 EC2에서 여러 애플리케이션을 함께 실행</p>

<p>Docker Container는 Host EC2의 Kernel을 공유하므로 각각 별도의 Guest OS를 실행하는 VM보다 상대적으로 가볍게 여러 실행환경을 구성 가능</p>
<p>또한 Linux의 <strong>Namespace</strong>를 통해 프로세스, 네트워크 등의 실행환경을 격리가능. 이를 이용해 DB눈 Host에 Port를 공개하지 않고 Docker 내부 Network에서 필요한 Container끼리만 통신하도록 구성</p>
<h4>6.5.4 결론</h4>
<p>EC2를 서비스마다 추가하면 비용이 증가하므로 V1에서는 하나의 EC2에 여러 프로세스를 배치. 이때 각 애플리케이션의 실행환경을 분리하기 위해 Container를 사용</p>
<p>한 EC2에 Backend+DB처럼 여러 Container를 함께 실행하므로 Port, Volume, 실행 관계 등을 하나의 설정으로 관리하기 위해 Compose를 사용</p>
<p>DB는 Backend만 사용하므로 외부에서 접근할 이유가 없음 따라서 Host Port를 publish하지 않고 Docker 내부에서만 통신</p>
<p>DB Container가 재생성되어도 데이터가 함께 삭제되지 않도록 Docker Volume을 사용해 Container와 데이터의 생명주기를 분리</p>
<p><a href="https://docs.docker.com/compose/intro/compose-application-model/">프론트 백엔드 웹앱 연결 예시</a></p>
<!-- notionvc: de608fc4-dc10-4c3e-bf04-d4999971f0f9 -->

 # [ 7. v1 아키텍처 구조와 한계 ]
### 7.1. 아키텍처 구조

  <p>
  <img
    src="https://raw.githubusercontent.com/wiki/100-hours-a-week/KTB4-10th-wiki/images/KGB_V1_3.png"
    alt="EC2 Docker Compose 초기 배포 설계"
    width="600"
  >
</p>

### 7.2. 장점

- RDS·NAT Gateway·ALB 등 추가 구성요소를 배제하고 Public EC2 + S3 + CloudFront 중심으로 구성하여 **빠른 V1 배포**
- Docker로 실행환경을 분리하고 DB Port를 publish하지 않아 **불필요한 외부 접근 경로 차단**
- Security Group으로 Backend는 CloudFront, AI는 Backend 등 **필요한 접근만 허용**
- 구성요소가 적고 구조가 단순하여 **배포 및 장애 원인 파악 범위가 작음**

### 7.3. 한계

- EC2 장애 시 해당 인스턴스의 서비스가 **함께 중단되며 자동 Failover가 없음**
- 같은 EC2의 Container들이 **CPU·Memory·EBS를 공유**하므로 자원 경합이 발생할 수 있음
- DB·로그 등이 EBS 용량을 소진하면 **같은 EC2의 다른 서비스에도 영향을 줄 수 있음**
- Docker Volume은 Container와 데이터의 생명주기만 분리하므로 **EBS 손실에 대한 Backup/복구를 보장하지 않음**
- Public EC2를 사용하므로 Private 구조보다 **인터넷에 직접 노출될 가능성이 크며 SG 설정에 의존**
- 단일 EC2 구조이며 RDS/ALB 등을 사용하지 않아 **장애 시 자동 전환이나 부하분산이 불가능함**
- 트래픽/데이터 규모가 증가하면 **Instance Scale-up 또는 DB 분리 등의 구조 변경이 필요할 수 있음**