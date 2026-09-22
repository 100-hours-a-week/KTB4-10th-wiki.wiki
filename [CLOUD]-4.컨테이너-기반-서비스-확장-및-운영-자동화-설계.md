<h1>[ 1. V2 서비스 규모 산정 ]</h3>
<h4>1.1. 서비스 대상 시장 확대</h4>
<ul>
<li>V1: 내국인의 국내 여행</li>
<li>V2: 내국인의 국내 여행 + 외국인의 한국 여행
<ul>
<li>V2부터 방한 외국인을 서비스 대상으로 추가하여 SAM 재산정</li>
<li>TAM은 동일하게 약 6,200만명(국내여행을 하는 내국인 + 외국인)</li>
</ul>
</li>
</ul>
<h4>1.2. V2 SAM</h4>
<p>국내 여행을 하는 내외국인 중 앱을 사용하는 경우</p>
<ul>
<li>내국인
<ul>
<li>2024년 국내 여행 플랫폼 앱 사용자: 약 969만 명</li>
<li>출처: WiseApp</li>
</ul>
</li>
<li>외국인
<ul>
<li>
<p>2025년 방한 외국인 관광객: 약 1,894만 명</p>
</li>
<li>
<p>방한 전 한국 정보를 인터넷 사이트/앱을 통해 수집: 69.9%(한국문화관광연구원,2025)</p>
<p>⇒  1,324만 명</p>
</li>
</ul>
</li>
</ul>
<p>→ V2 SAM = 969만 + 1,324만<br>
→ 약 2,300만 명</p>
<h4>1.3. V2 SOM</h4>
<ul>
<li>v1대비 성장률 Y combinator 자료 고려
<ul>
<li>Y combinator - 유명 기업들을 배출한 미국의 대표적인 액셀러레이터
<ul>
<li>액셀러레이터? 초기 스타트업 성장 가속화 위해 투자하는 단체</li>
</ul>
</li>
</ul>
</li>
<li>폴 그레이엄(Y combinator 창업자), 성장률 측정 단위 (주간)
<ul>
<li>1% → 아직 방향을 못 찾은 신호</li>
<li>5~7% → 좋은 성장률</li>
<li>10% → 탁월한 성장률</li>
</ul>
</li>
<li>좋은 성장률(보수적 5%)보여 서비스를 확장한다고 상황을 가정
<ul>
<li>매주 5% 성장 → 연 12.6배 성장</li>
</ul>
</li>
<li>v2에서의 규모 산정
<ul>
<li>v1의 규모에서 연간의 성장 규모인 12.6배를 참고하여 v2성장 시나리오로 가정</li>
<li>v1에서의 SOM = 약 9.6만명</li>
<li>v2에서의 SOM = 약 120만명 (확장된 SAM의 약 5.3% 수준)</li>
</ul>
</li>
</ul>
<p>⇒ SOM = 1,200,000</p>
<h4>1.4. v2의 MAU</h4>
<ul>
<li>v1때와 마찬가지로 기존 여행앱(트리플)참고하여 전체 가입자(SOM)의 18%로 가정
<ul>
<li>참고한 실사례
<ul>
<li>트리플 2019, 가입자 400만, MAU 80만 , 20%</li>
<li>트리플 2020, 가입자 600만, MAU 100만, 16.7% → 서비스의 MAU : 전체 가입자(SOM)의 18%로 가정</li>
</ul>
</li>
</ul>
</li>
<li>120만명의 18% ⇒ 약 22만명</li>
<li>MAU = 220,000</li>
</ul>
<h4>1.5. v2의 DAU</h4>
<ul>
<li>
<p>여행 관련앱의 특성상 매일 접속하는 환경이 아님</p>
<ul>
<li>내국인의 국내 여행 연 평균 10.2일(문화체육관광부, 2025)</li>
<li>외국인의 여행/여가 목적 국내 체류일 수 평균 5.4일(한국문화관광연구원,2025)</li>
</ul>
</li>
<li>
<p>체류기간을 서비스 활성일로 간주하기는 어렵고, 연간 방문 빈도 알 수 없음</p>
<p>→ 계산에서는 사용자 1명이 월 평균 1일 활성으로 보수적 가정</p>
</li>
<li>
<p>DAU = 약 7,300</p>
</li>
</ul>
<hr>
<h1>[ 2. V2 예상 RPS 산정 ]</h1>
<h4>2.1.사용자 시나리오</h4>
<blockquote>
<p><strong>공통 행동:</strong> V2의 대표 활성 사용자가 일반적인 서비스 탐색 과정에서 수행한다고 가정하는 기본 행동</p>
</blockquote>
<blockquote>
<p><strong>선택 행동:</strong> 가이드북 신규 생성, 재생성, 생성권 결제 등 특정 사용자에게만 발생하는 행동으로, 각 행동의 예상 이용률을 별도로 적용</p>
</blockquote>
<p>2.1.1. 공통 행동</p>

이용 과정 | 세부 행동 | API 성격 | 횟수 | 산정 근거
-- | -- | -- | -- | --
로그인·사용자 | 내 회원 조회 | Read | 1회 | 앱 진입 후 사용자 확인
취향 | 취향 옵션·기존 취향 조회 | Read | 2회 | 기존 취향 확인
관광지·콘텐츠 | 추천 콘텐츠 조회 | Read | 1회 | 대표 탐색 흐름
지도 | 반경 3km 주변 장소 최초 조회 | Read | 1회 | 지도 최초 진입
지도 | 주변 장소 추가 조회 | Read | 2회 | 추가 스크롤 2회 가정
지도 | 장소 상세 조회 | Read | 2회 | 후보 장소 2개 확인 가정
관심 장소 | 관심 장소 등록 | Write | 1회 | 장소 1개 저장 가정
행사 | 행사 목록 최초 조회 | Read | 1회 | 행사 화면 진입
행사 | 행사명 검색 | Read | 1회 | Enter 검색 1회
행사 | 지역 필터 변경 | Read | 1회 | 필터 적용
행사 | 월 필터 변경 | Read | 1회 | 필터 적용
행사 | 카테고리 필터 변경 | Read | 1회 | 필터 적용
행사 | 다음 페이지 조회 | Read | 1회 | 페이지 추가 탐색
행사 | 행사 상세 조회 | Read | 3회 | 후보 행사 3개 비교
가이드북 | 가이드북 목록 최초 조회 | Read | 1회 | 목록 진입
가이드북 | 목록 추가 조회 | Read | 1회 | 무한스크롤 1회 가정
가이드북 | 가이드북 상세 조회 | Read | 1회 | 기존 가이드북 1개 확인
합계 |   | Read 24 / Write 1 | 25회 | 공통 대표 행동


2.1.2. 선택 행동 A — 신규 가이드북 생성

| 세부 행동 | API 성격 | 횟수 | 산정 근거 |
| --- | --- | --- | --- |
| 남은 생성 횟수 조회 | Read | 1회 | 생성 화면 진입 |
| 지역 상세 조회 | Read | 1회 | 지역 선택 |
| 지역 추천 요청 | Read | 1회 | 추천 1회 사용 가정 |
| 생성 요청 | Write | 1회 | 생성 버튼 클릭 |
| 생성 상태 조회 | Read | 30회 | 300초 ÷ 10초 Polling |
| 생성 결과 조회 | Read | 1회 | 완료 후 결과 확인 |
| HTML Viewer 조회 | Read | 1회 | 생성 가이드북 열람 |
| PDF 다운로드 요청 | Write | 1회 | PDF 다운로드 1회 |
| **합계** | **Read 35 / Write 2** | **37회** |  |

2.1.3. 선택 행동 B — 가이드북 재생성

| 세부 행동 | API 성격 | 횟수 | 산정 근거 |
| --- | --- | --- | --- |
| 기존 가이드북 상세 조회 | Read | 1회 |  |
| 남은 생성 횟수 조회 | Read | 1회 | 생성 화면 진입 |
| 재생성 요청 | Write | 1회 | 재생성 실행 |
| 재생성 상태 조회 | Read | 30회 | 300초 ÷ 10초 Polling |
| 재생성 결과 상세 조회 | Read | 1회 | 완료 후 결과 확인 |
| **합계** | **Read 33 / Write 1** | **34회** |  |

2.1.4. 선택 행동 C — 생성권 결제

| 세부 행동 | API 성격 | 횟수 | 요청 주체 |
| --- | --- | --- | --- |
| 생성권 상품 조회 | Read | 1회 | 사용자 |
| 생성권 지갑 조회 | Read | 1회 | 사용자 |
| 주문 생성 | Write | 1회 | 사용자 |
| 결제 시도 생성 | Write | 1회 | 사용자 |
| 주문 결과 조회 | Read | 1회 | 사용자 |
| 결제 후 지갑 조회 | Read | 1회 | 사용자 |
| 생성권 원장 조회 | Read | 1회 | 사용자 |
| PG Webhook | Write | 1회 | PG |
| **합계** | **Read 5 / Write 3** | **8회** | Backend 유입 기준 |

2.1.5. Peak 계산용으로 정리

| 구분 | 요청 수 |
| --- | --- |
| 공통 행동 | 25회 |
| 신규 생성 | 37회 |
| 재생성 | 34회 |
| 생성권 결제 | 8회 |
- 마이페이지 조회, 취향 수정, 알림 확인, 설정 변경 등의 저빈도 요청은 개별 요청 수가 적고 피크 부하에 미치는 영향이 제한적이라고 가정하여 대표 Peak RPS 시나리오에서는 제외

#### 2.2. RPS 계산

2.2.1. 1인당 요청 수:

- 공통 행동 25 + 신규 생성 37 = 62 requests
    - DAU 7,300명을 기준으로 하루 동안 요청이 균등하게 발생한다고 가정
    1. 평시 일일 요청량
        
        일일 요청 수 = DAU × 1인당 요청 수 = 7,300 × 62 = 452,600 requests/day
        
        → 약 45.3만 건
        
- Average RPS: 452,600 ÷ 86,400 = 5.24 RPS

⇒ **Average RPS = 5.2 RPS**

2.2.2. 피크 시즌 반영

- V2에서는 내국인과 외국인의 여행 성수기가 동일하지 않기 때문에 각각 다른 기준으로 피크 시즌 계수를 산정
    - V2 SAM의 구성 비율을 실제 서비스 사용자 비율에도 동일하게 적용한다고 가정
        - 내국인 = 969만 / 2,293만 = 42.3%
        - 외국인 = 1,324만 / 2,293만 = 57.7%
- 평시 일일 요청
    
    **내국인**: 452,600 × 42.3% = 191,450 requests/day
    
    **외국인**: 452,600 × 57.7% = 261,150 requests/day
    
- 내국인 피크 계수
    - 국내 여행 수요의 성수기 증가 정도를 확인하기 위해 한국도로공사의 평시 통행량과 추석 연휴 통행량을 비교
    - 667만 / 542만 = 1.23배 ⇒ 계산 결과 약 1.23배이며, 피크 상황을 보수적으로 반영하여 **1.3배**를 적용
        
        191,450 × 1.3 = 248,885 requests/day
        
    
    ⇒ **내국인 피크 시즌 약 24.9만 requests/day**
    

- 외국인 피크 계수
    
    외국인은 국내 연휴의 고속도로 통행량을 동일하게 적용하기 어렵기 때문에 월별 방한 외국인 수를 이용
    
    > 가장 많은 방한객이 방문한 월 ÷ 월평균 방한객 = **1.15배**
    > 
    
    (한국문화관광연구원, 2025)
    
    261,150 × 1.15 = 300,323 requests/day
    
    ⇒ **외국인 피크 시즌 약 30.0만 requests/day**
    

- 피크 시즌 요청량 합산
    
    내국인과 외국인의 피크 요청량을 합산
    
    248,885 + 300,323 = 549,208 requests/day
    
    ⇒ **피크 시즌 기준 일일 요청 약 54.9만 건**
    
    - 내국인은 연휴기간의 일평균 이동량, 외국인은 피크 월의 방문객 규모를 기준으로 산정했기 때문에 두 계수의 시간 단위는 다름
    - 해당 값은 특정 실제 날짜의 관측값이 아니라 각 사용자군의 성수기 특성을 동시에 고려한 Peak 시나리오 값으로 사용

2.2.3. 피크 요일 반영

- 여행 관련 서비스의 요청은 요일별로도 균등하게 발생하지 않음
    - 야놀자의 실제 객실 판매 데이터에서 토요일이 일주일 전체 객실 판매량의 약 24.7%를 차지
- 요일별 사용량이 균등한 경우 하루 평균 14.3% ⇒ 피크 요일의 집중 계수 = 1.73

549,208 × 1.73 = 950,130 requests/day

⇒ **피크 시즌 + 피크 요일 기준 약 95.0만 requests/da**

2.2.4. 피크 시간대 반영

기존과 동일하게 단일 시간 기준 가장 높은 **21시의 일일 판매량 약 10%**를 Peak 시간 집중 비율로 적용

950,130 × 10% = 95,013 requests/hour

RPS로 변환하면: 95,013 ÷ 3,600 = 26.39 RPS

⇒ **Peak RPS = 26.4 RPS**

- 동시 활성자수 628명

2.2.5. 결론

- Peak RPS = 26.4
- Worst-case RPS = 44.3
    - 모든 활성사용자가 재생성 및 결제(선택사항)까지 진행한다는 시나리오
        - 사용자 행동 가정을 극단적으로 적용한 상한 시나리오
    - 인프라 설계에서는 이 Worst-case를 안정적으로 처리할 수 있는 수준을 목표로 함

| 시나리오 | 요청/사용자 | Peak RPS |
| --- | --- | --- |
| **공통 + 신규 생성** | **62회** | **약 26.4 RPS** |
| 공통 + 생성 + 재생성 + 결제 | 104회 | 약 44.3 RPS |

---

# [ 3. V1 구조의 한계 분석 ]

#### 3.1 V1 구조의 한계

V1에서는 **빠른 서비스 출시**와 초**기 인프라 비용 최소화**를 우선함

당시 예상 사용자 규모와 트래픽이 낮았기 때문에 단순한 구조를 선택하고, 일부 장애 위험과 수동 운영 부담을 수용

| 항목 | V1 |
| --- | --- |
| MAU | 약 17,000명 |
| DAU | 약 567명 |
| 평균 RPS | 약 0.12 |
| 예상 Peak RPS | 약 0.6 |

v1 주요 구조

[](data:image/png;base64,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)

```
CloudFront
 ├─ S3 : Frontend
 │
 └─ Backend EC2 (t3.medium)
       ├─ Backend Container
       └─ MySQL Container

Backend
   ↓
AI EC2 (t3.medium)
   ↓
External LLM API
```

Backend와 DB를 하나의 EC2에서 Docker Compose로 운영하고 AI Server는 단일 EC2로 운영


#### 3.2. V2 서비스 성장 가설

V2에서는 서비스가 다음과 같이 성장

| 항목 | V1 | V2 |
| --- | --- | --- |
| MAU | 약 17,000 | 약 220,000 |
| DAU | 약 567 | 약 7,300 |
| 평균 RPS | 약 0.12 | 약 5.2 |
| 대표 Peak RPS | 약 0.6 | 약 26.4 |

<p>V2에서는 사용자 규모 증가와 결제, 생성권과 같은 비즈니스 기능이 추가되고 사용자들이 만든 가이드북 등 영속 데이터의 중요도가 증가</p>

<p>3.2.1 트래픽 증가</p>
<blockquote>
<p>사용자의 서비스 이용 행동을 기준으로 예상했을 때</p>
<p>본 서비스는 여행 서비스이므로 모든 시간대에 트래픽이 균일하게 발생하기보다 <strong>여행 성수기, 특정 요일 및 특정 시간대에 사용이 집중될 가능성이 있다고 가정함.</strong></p>
<p>또한 한 명의 사용자가 관광 정보 탐색, 행사 조회, 가이드북 생성 등의 여러 기능을 연속적으로 이용함.</p>
<p>이를 반영하여 대표 사용자 시나리오의 API 요청량과 성수기·요일·시간대 집중도를 적용하여 V2 대표 Peak를 약 26.4 RPS로 산정함. (worst-case : 44.3 RPS)</p>
</blockquote>
<p>V1에서는 낮은 트래픽과 제한된 비용 때문에 단일 서버의 장애와 수동 운영 위험을 수용했지만, V2에서는 사용자 규모 증가, 결제 기능 추가, AI 생성 작업 증가로 동일 장애의 영향도가 커졌기 때문에 기존 Docker 기반 구조를 유지하면서도 Application의 수평 확장과 장애 격리가 가능한 구조로 전환이 필요</p>

#### 3.3. V1에서 수용했던 한계 
<p>V1 구조는 초기 비용과 구축 복잡도를 줄일 수 있었지만 다음과 같은 위험을 수용</p>
<ul>
<li>Backend가 단일 EC2에 존재하므로 EC2 장애 시 전체 API가 중단</li>
<li>Backend와 DB가 같은 EC2의 CPU, Memory, Disk를 공유하므로 자원 경합 가능성 있음</li>
<li>Backend EC2 장애가 Application과 DB에 동시에 영향을 줄 수 있음</li>
<li>가이드북 생성은 장시간 외부 LLM 작업. 일반 API 요청과 동일한 처리 경로에 의존하면 AI 지연이나 요청 집중이 일반 Backend 처리에도 영향을 줌.</li>
</ul>
<p>V2에서는 MAU 약 22만, DAU 약 7,300, 대표 Peak 약 26.4 RPS, 상한 약 44.3 RPS를 가정하고 있으며 결제 및 생성권 등 비즈니스 상태가 추가됨.</p>
<p>→ 따라서 V1에서 비용 절감을 위해 수용했던 단일 장애 지점의 영향도가 더 커졌다고 가정함.</p>

<p>3.3.1. Backend의 단일 장애 지점</p>
<p>V1에서는 Backend가 단일 EC2에서 실행</p>
<p>따라서 해당 EC2에 장애가 발생하면 전체 Backend API가 중단되며, 요청을 처리할 대체 Instance가 존재하지 않음.</p>
<p>V1에서는 비용 절감을 위해 이를 수용했지만 V2에서는 사용자 규모가 증가하고 결제 및 생성권 등의 기능이 추가되므로 동일 장애의 영향 범위가 커짐.</p>
<p>이에 따라 V2에서는 <strong>단일 Backend Instance에 장애가 발생하더라도 전체 Backend API가 중단되지 않아야 함.</strong></p>

<p>3.3.2. Backend와 Database의 장애 영역 공유</p>
<p>Backend와 MySQL이 동일 EC2에서 실행됨</p>
<ul>
<li>EC2 장애가 Backend와 Database에 동시 영향</li>
<li>Backend와 MySQL이 CPU, Memory, Disk를 공유</li>
<li>Application과 Database를 독립적으로 확장하기 어려움</li>
<li>Database의 백업 및 복구를 수동 운영</li>
</ul>
<p>V2에서는 가이드북뿐 아니라 생성권, 결제 및 주문 상태 등 영속 데이터의 중요도가 증가하기 때문에 Backend와 Database의 장애 영역을 분리할 필요성이 있음.</p>

<p>3.3.3. AI 작업의 동기 처리 구조</p>
<p>가이드북 생성은 일반 API와 달리 외부 LLM API를 사용하는 장시간 작업</p>
<p>생성 요청이 증가하거나 외부 LLM의 응답이 지연될 경우 Backend가 생성 완료까지 요청을 유지하는 구조에서는 장시간 실행되는 요청이 누적될 수 있음</p>
<p>이 경우 HTTP Connection, Thread 등의 Backend 자원을 장시간 점유할 수 있으며 로그인, 관광 정보 조회, 결제 등 일반 API 처리에도 영향을 줄 가능성이 있음.</p>
<p>V2에서는 <strong>생성 요청 접수와 AI 실행을 분리하는 비동기 처리 구조</strong>가 필요함.</p>
<hr>

<h1>[ 4. V2에서 변경된 가용성 요구사항 ]</h1>
<p>V1에서는 비용 절감을 위해 단일 Backend EC2 장애 시 전체 API가 중단되는 위험을 수용함. (SLA 90% 목표)</p>
<p>V2에서는 다음과 같은 변화로 인해 해당 위험을 동일하게 수용하기 어려움.</p>
<ul>
<li>MAU와 DAU 증가로 장애 발생 시 영향을 받는 사용자 범위가 증가</li>
<li>가이드북 생성 및 조회 등 핵심 기능 전체가 Backend에 의존</li>
<li>결제 및 생성권과 같은 비즈니스 상태를 다루는 기능 추가</li>
<li>단일 EC2 장애가 전체 API 중단으로 연결되면 서비스 이용 자체가 불가능</li>
<li>서비스 규모 증가에 따라 전체 서비스 장애가 사용자 경험과 서비스 신뢰도에 미치는 영향이 큼</li>
</ul>

### 4.1. v2 요구사항-1
<blockquote>
<p><strong>단일 Backend Instance에 장애가 발생하더라도 전체 Backend API가 중단되지 않는 구조 필요</strong></p>
</blockquote>
<p>이 요구사항을 바탕으로 이후 Application Scale-Out 및 Load Balancing 구조를 검토</p>
<p>4.1.1. Scale-Up vs Scale-Out</p>
<p>Backend의 확장 방식으로 Scale-Up과 Scale-Out을 비교</p>
<p>Scale-Up</p>
<pre><code>t3.medium -&gt; 더 높은 사양의 EC2 (인스턴스 수는 유지)
</code></pre>
<p>Scale-Up은 기존 구조를 크게 변경하지 않고 CPU와 Memory 등의 처리 자원을 증가시킬 수 있음.</p>
<p>구조 변경이 적고 운영이 단순하기 때문에 단일 Instance의 성능이 부족한 경우 비교적 간단하게 처리 용량을 증가시킬 수 있음.</p>
<p>하지만 Instance 수가 여전히 1대이므로 해당 Instance에 장애가 발생할 경우 전체 Backend API가 중단됨.</p>
<p>또한 Instance Type 변경 과정에서 재시작에 따른 일시적인 서비스 중단이 발생할 수 있음.</p>
<p>따라서 Scale-Up은 처리 성능을 개선할 수 있지만 V2에서 설정한 <strong>단일 Backend 장애로 전체 API가 중단되지 않아야 한다는 가용성 요구사항은 해결하지 못함.</strong></p>
<p><strong>Scale-Out</strong></p>
<pre><code>             ┌─ Backend 1
사용자 → ALB ┤
             └─ Backend 2
                  ↓
                 RDS
</code></pre>
<blockquote>
<p>Backend 서버를 t3.small로 두 개 두고, 요청을 분산하기 위해 앞단에 Load Balancer가 필요함.</p>
<p>Backend Instance 하나에 장애가 발생하더라도 다른 정상 Instance로 요청을 전달할 수 있기 때문에 단일 Backend Instance 장애가 전체 API 중단으로 이어지는 것을 방지할 수 있음.</p>
<p>필요에 따라 Instance 수를 수평적으로 확장할 수 있음.</p>
<p>24시간 켜놓는게 아니고 피크 시, 필요한 만큼만 서버 개수 조절함. 비용 효율적 (scale out ↔scale in)</p>
</blockquote>
<p>서버 한대가 죽어도 다른 웹 서버들이 살아있기 때문에 서비스 전체가 죽지 않음</p>
<p>⇒ 따라서 Backend는 <strong>가용성 요구사항을 충족하기 위해 Scale-Out 구조를 선택</strong></p>

<h3>4.2. v2 요구사항-2</h3>
<blockquote>
<p>생성권,결제정보등 영속 데이터의 중요도가 증가하기 때문에 Backend와 Database의 장애 영역을 분리할 필요성이 있음</p>
</blockquote>

### 4.3. v2 요구사항-3

V2에서 DB는 Backend와 AI Worker가 함께 사용하는 서비스 공통 데이터 저장소

4.3.1. 고려사항

사용자 규모 증가
가이드북 생성이 AI Worker로 분리됨
생성권 및 결제 시스템도입
Backend는 이후 확장을 고려해야 함

4.3.2. DB에 대한 요구사항

Backend에 장애 발생시 DB까지 사라지는 구조 피하고 싶음
Backend와 AI Woker가 동일한 데이터에 접근해야함
결제,생성권 데이터에 중복, 일부누락등이 발생하면 안됨
장애 발생시 해당 데이터 복구가 가능해야 함

4.3.3. 기존 구조 유지시 문제(Backend EC2내 DB)

Backend 서버에 문제가 생기면 DB도 같이 영향을 받음
v1에서는 저장 데이터의 중요도 높지 않아 영향 감수 가능
v2에서는 결제 상태, 생성권, 가이드북 생성 상태등을 보관
⇒ 성능이 문제여서 DB를 분리하는 것이 아님

⇒ Backend와 DB의 장애 범위를 분리하기 위해서 별도로 분리

4.3.4. DB 후보군

DB만 별도 EC2분리(DB on EC2) vs 완전관리형 DB 사용 (RDS)
선택 참고사항

시간당 1,532 세션 → DB장애시 분당 25세션 영향
결제/생성권은 최대한 데이터 유실 허용X
높은 복구 수준 필요(장애 이후 거래 상태 확인 후 복구 가능해야함)
팀 내 인프라관리자 2명(별도의 DB전문가 존재X)
현재 DB 자체의 처리 성능보다는 장애 대응과 운영 부담이 더 중요한 판단 요소
성능상의 차이

EC2방식도 오토스케일링(EBS용량 확장), 백업, 모니터링 직접 구성 가능
훅을 이용하여 알림 기능도 구현이 충분히 가능
⇒ 즉, 성능이나 기능의 차이로는 선택할 수가 없음

운영 책임의 차이

DB on EC2를 사용할 경우 팀에서 다음 항목을 직접 관리해야 함.
EC2 및 OS 관리
MySQL 설치 및 설정
OS / MySQL 업데이트
Backup 주기 및 보관 정책 구성
Backup 정상 수행 여부 확인
실제 복구 가능 여부 검증
EBS 사용량 모니터링 및 증설
DB 상태 및 장애 알림 구성
MySQL / EC2 / Disk 장애 시 원인 분석 및 복구
복구 이후 Backend / AI Worker 연결 및 데이터 정상 여부 확인
각 작업 자체는 충분히 자동화하거나 직접 수행할 수 있음.
기능을 한 번 구현하는 것이 아니라 지속적으로 정상 동작하도록 관리하고, 실제 장애가 발생했을 때 직접 복구까지 책임져야 한다는 점이 중요
RDS
DB Instance, OS, MySQL 설치 및 유지보수, 자동 Backup 등 DB 인프라 운영의 일부를 AWS에 위임

4.3.5. 선택

V2 초기에는 DB on EC2방식으로 시작, 필요시 RDS 전환

현재 서비스의 예상 DB 부하와 기능 요구사항만 놓고 보면 DB on EC2와 RDS 모두 사용 가능
우리 팀은 DB on EC2를 직접 구성하고 운영할 수 없는 상황 아님
현재는 비용을 가능한 한 낮게 유지하는 것이 중요하고, DB 자체의 처리 성능이나 Storage 확장이 문제가 되는 규모도 아님
⇒ 즉, 관리형 DB를 반드시 사용해야 할 수준은 아니라고 판단

RDS 전환 기준

DB 장애 발생 시 실제 복구 시간이 서비스에서 허용하는 목표치를 초과
SLA 목표 기준 (99.95% 약 22분 / 99% 약 7시간)
DB 운영을 직접 수행하는 데 발생하는 시간 및 운영 비용이 RDS의 추가 비용보다 커질경우 / 다른 인프라 업무에 영향이 발생한 경우
결제 규모가 증가하여 DB 장애가 사용자 및 매출에 미치는 영향이 커진 경우
생성권 1회 (1300원 수준)

4.3.6. DB의 인스턴스 설정

DB를 올려둘 인스턴스 선택

인스턴스를 고르기에 앞서 우리 서비스의 TPS/QPS를 먼저 계산하는게 순서
TPS(Transaction per second) : DB 트랜잭션 초당 몇개
QPS(Quries per second) : SQL이 초당 몇 개
인스턴스의 EBS사이즈

v2에서는 50GB 고려중
DB에 저장하는 것 : 텍스트 / 이미지 → S3
서비스의 SOM(전체 가입자) : 1,200,000

DB에 저장되는 데이터 (총 칼럼 : 190개)

회원
회원 정보 (11)
auth (7)
회원_취향 (3)
알림(8)
관광 콘텐츠, 탐색
지역(3)
관광(장소,행사,문화유산,명소)정보 (17)
행사 상세정보(6)
이미지관련(6)
관심장소(3)
가이드북
생성관련(13)
완성본정보(14)
일자별 일정(4)
일자별 장소 및 순서(7)
공유(5)
공유 가져오기(6)
평가, 랭킹
가이드북 평가(8)
장소 평가(6)
랭킹 스냅샷(6)
랭킹(8)
생성권, 결제
크레딧 지갑(5)
트랜잭션(9)
크레딧(8)
주문(13)
결제시도(14)
평균적으로 100Byte / 컬럼으로 보수적 가정

int, boolean등의 컬럼, 긴 설명 text 컬럼의 중앙값이라 가정
사용자별로 데이터가 각각 1row씩 존재한다 가정
→ 사용자 1명당 약 19KB의 데이터

→ 120만명 → 약 22GB

추가로 고려 할 사항

인덱스
운영상의 여유
DB오버헤드
DB가 데이터 저장, 관리 위해 추가로 사용하는 공간
→ 각각 raw대비 20~50%의 추가 공간을 할당

→ raw데이터 가정치의 약 2배를 초기 요구 용량으로 산정

→ 50GB

DB의 오토스케일링
우리서비스의 R:W 비율상 Read의 비율이 압도적
Read Replica(읽기 복제본)로 조회 분산이 가능
주의 : 데이터 복제 지연이 발생할 수 있음 / 지연을 허용할 수 있는 조회를 Replica로 보내야 함
일반적인 상황 : Scale-out을 고려
모니터링을 통해 DB 인스턴스 자체의 cpu/memory 부족 확인시
: Scale-up을 고려

